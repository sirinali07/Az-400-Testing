# Lab: Scan Container Images for Vulnerabilities with Trivy in Azure Pipelines (eShopOnWeb)

**Repository:** https://github.com/MicrosoftLearning/eShopOnWeb
**Platform:** Azure DevOps Services + Azure Pipelines (YAML) + Azure Container Registry

---

## What is container image scanning?

A Docker image contains more than your app. The eShopOnWeb image is built on `mcr.microsoft.com/dotnet/aspnet:8.0`, which includes a Linux OS (Debian) with its own packages (`openssl`, `libc`, `zlib`, …) plus the .NET runtime and your NuGet dependencies. Any of these can have **known vulnerabilities (CVEs)**.

**Container image scanning** checks every layer of the image against vulnerability databases **before** the image is pushed to a registry or deployed.

| Scan type | What it checks | Example tool |
|---|---|---|
| SAST | Your own source code | SonarQube |
| SCA | Open-source dependencies in the source | Mend Bolt |
| **Container scanning** | OS packages + app libraries inside the image | **Trivy** |

## What is Trivy?

**Trivy** is a free, open-source security scanner from **Aqua Security**. It is a single binary with no server to install. For images, it finds:

- Vulnerabilities in **OS packages** (Debian, Ubuntu, Alpine, RHEL, …).
- Vulnerabilities in **application libraries** (for .NET, from the `*.deps.json` files in the image).
- Optionally: secrets and misconfigurations.

**How it works:** Trivy downloads its vulnerability database, reads the image from the local Docker engine (or a registry), lists every package in every layer, and matches them against the database. The result is a table with the CVE, severity, installed version and **fixed version**.

**Key options used in this lab:**

| Option | Meaning |
|---|---|
| `--severity HIGH,CRITICAL` | Report only these severities. |
| `--ignore-unfixed` | Hide CVEs that have no fix yet (you cannot act on them). |
| `--exit-code 1` | Return exit code `1` when findings exist, so the pipeline step **fails**. Default is `0` (report only). |
| `--scanners vuln` | Scan vulnerabilities only (skip the slower secret scan). |
| `--no-progress` | Clean pipeline logs. |
| `--format template --template "@junit.tpl"` | Write results as JUnit XML for the Azure DevOps **Tests** tab. |

> **Security note — pin the Trivy version.** In March 2026, Trivy itself was hit by a supply-chain attack: release **v0.69.4** was malicious and stole CI credentials. Never install "latest" from the `main` branch. Always pin a version you have checked, and never use v0.69.4.

---

## Lab scenario

You are a DevOps engineer for the eShopOnWeb team. The team builds the web app as a Docker image and pushes it to Azure Container Registry (ACR). Security wants every image scanned before it reaches the registry, and wants vulnerable images blocked.

## Objectives

After you complete this lab, you will be able to:

- Create an Azure Resource Manager service connection.
- Build a pipeline that deploys ACR with Bicep, builds the eShopOnWeb image, scans it with Trivy, and pushes it to ACR.
- Read the Trivy results in the logs and in the **Tests** tab.
- Add a security gate that stops vulnerable images from being pushed.
- Fix vulnerabilities by changing the base image.

## Prerequisites

- An **Azure subscription** where you have the **Owner** role (needed to create the service connection and its role assignment).
- An **Azure DevOps organization** with at least one Microsoft-hosted parallel job.
- **Project Administrator** rights in the Azure DevOps project.

---

## Exercise 0: Prepare the Azure DevOps project

> Skip this exercise if you already imported eShopOnWeb in the Mend Bolt lab.

### Task 1: Create the project

1. Sign in to `https://dev.azure.com/<your-organization>`.
2. Click **+ New project**.
3. Enter **Project name:** `eShopOnWeb`, **Visibility:** Private, **Version control:** Git.
4. Click **Create**.

### Task 2: Import the repository

1. Go to **Repos > Files**.
2. Under **Import a repository**, click **Import**.
3. Enter the clone URL: `https://github.com/MicrosoftLearning/eShopOnWeb.git`
4. Click **Import** and wait until it finishes.
5. Verify these files exist:

| File | Purpose |
|---|---|
| `infra/acr.bicep` | Creates a Basic ACR named `cr<unique-suffix>` and outputs `acrLoginServer`. |
| `src/Web/Dockerfile` | Multi-stage build: `dotnet/sdk:8.0` to publish, `dotnet/aspnet:8.0` to run. |
| `.ado/eshoponweb-ci-docker.yml` | The original Docker CI pipeline (without Trivy). |

---

## Exercise 1: Create the Azure service connection

The pipeline uses a service connection named **`azure subs`** to deploy ACR and push the image.

1. In the project, go to **Project settings** (bottom left) **> Service connections**.
2. Click **New service connection** (or **Create service connection**).
3. Select **Azure Resource Manager** and click **Next**.
4. Select **Workload Identity federation (automatic)** and click **Next**.
5. Configure:
   - **Scope level:** Subscription
   - **Subscription:** your subscription
   - **Resource group:** leave **empty** (the pipeline creates the resource group, so the connection needs subscription scope)
   - **Service connection name:** `azure subs`
   - Select **Grant access permission to all pipelines**
6. Click **Save**.
7. Note your **Subscription ID** — you need it in the next exercise. You can find it in the Azure portal under **Subscriptions**.

---

## Exercise 2: Create the pipeline with Trivy

### Task 1: Create the YAML file

1. Go to **Repos > Files** and select the `.ado` folder.
2. Click **…** > **New > File**, name it `eshoponweb-ci-docker-trivy.yml`, and click **Create**.
3. Paste the YAML below.
4. Replace `YOUR-SUBSCRIPTION-ID` with your subscription ID.
5. Check `trivyVersion`. The YAML uses `0.69.3`, the last release before the March 2026 incident that advisories list as safe. Newer releases exist (v0.77.0 at the time of writing). To use one, open https://github.com/aquasecurity/trivy/releases, check its release notes and the security advisories, and then update the value. **Never use 0.69.4.**
6. Click **Commit** (branch `main`).

```yaml
# NAME THE PIPELINE SAME AS FILE (WITHOUT ".yml")

resources:
  repositories:
    - repository: self
      trigger: none

variables:
  azureServiceConnection: 'azure subs'
  subscriptionId: 'a56376f3-73a3-42a1-96cd-e03e98b9d724'
  resourceGroup: 'demo-RG'
  location: 'centralus'

stages:
- stage: Build
  jobs:
  - job: Build
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: AzureResourceManagerTemplateDeployment@3
      displayName: Deploy ACR using Bicep
      inputs:
        deploymentScope: 'Resource Group'
        azureResourceManagerConnection: $(azureServiceConnection)
        subscriptionId: $(subscriptionId)
        action: 'Create Or Update Resource Group'
        resourceGroupName: '$(resourceGroup)'
        location: '$(location)'
        templateLocation: 'Linked artifact'
        csmFile: 'infra/acr.bicep'
        deploymentMode: 'Incremental'
        deploymentOutputs: 'outputJson'
    - task: PowerShell@2
      displayName: Parse Bicep Output
      inputs:
        targetType: 'inline'
        script: |
          $var=ConvertFrom-Json '$(outputJson)'
          $value=$var.acrLoginServer.value
          Write-Host "##vso[task.setvariable variable=acrLoginServer;]$value"
    - task: Docker@0
      displayName: 'Build the docker image'
      inputs:
        azureSubscription: $(azureServiceConnection)
        azureContainerRegistry: $(acrLoginServer)
        dockerFile: 'src/Web/Dockerfile'
        defaultContext: false
        context: $(Build.SourcesDirectory)
        includeLatestTag: true
        imageName: eshoponweb/web:$(Build.BuildId)


    - task: Bash@3
      displayName: "Install and Scan using Trivy"
      inputs:
        targetType: inline
        script: |
          # Install Trivy
          curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b ./bin

          # Add Trivy to PATH
          export PATH="$PWD/bin:$PATH"

          # Verify installation
          trivy --version

          # Scan locally built Docker image
          trivy image  --severity HIGH,CRITICAL,MEDIUM --ignore-unfixed  $(acrLoginServer)/eshoponweb/web:$(Build.BuildId)

    - task: Docker@0
      displayName: 'Push the docker images'
      inputs:
        azureSubscription: $(azureServiceConnection)
        azureContainerRegistry: $(acrLoginServer)
        action: 'Push an image'
        imageName: eshoponweb/web:$(Build.BuildId)
        includeLatestTag: true

```

### Task 2: Understand the pipeline

| Step | What it does |
|---|---|
| **Deploy ACR using Bicep** | Creates `demo-RG` (if needed) and deploys `infra/acr.bicep`. Saves the outputs to the `outputJson` variable. |
| **Parse Bicep Output** | Reads `acrLoginServer` (for example `crabc123.azurecr.io`) from the outputs and makes it a pipeline variable. |
| **Build the docker image** | Builds `src/Web/Dockerfile` and tags it `<acrLoginServer>/eshoponweb/web:<BuildId>` and `:latest`. The image stays on the agent — it is **not** pushed yet. |
| **Install Trivy** | Installs the **pinned** Trivy version and adds it to `PATH` for the next steps (`task.prependpath`). |
| **Trivy - Scan image (report)** | Scans the local image twice: once as a table in the log, once as JUnit XML. `--exit-code 0` means the step never fails. |
| **Publish Trivy results** | Shows each vulnerability as a test in the **Tests** tab. `condition: always()` publishes even if an earlier step failed. |
| **Push the docker images** | Pushes the image to ACR. It runs only if all earlier steps succeeded. |

**Why scan before push?** If you push first, a vulnerable image is already in the registry and can be deployed. Scanning the local image on the agent stops it before it leaves the build.

### Task 3: Create and run the pipeline

1. Go to **Pipelines > Pipelines** and click **New pipeline**.
2. Select **Azure Repos Git (YAML)** > **eShopOnWeb**.
3. Select **Existing Azure Pipelines YAML file**.
4. Choose branch `main` and path `/.ado/eshoponweb-ci-docker-trivy.yml`, then click **Continue**.
5. Click **Run**.
6. If you see **"This pipeline needs permission to access a resource"**, click **View > Permit > Permit**.
7. Wait for the run to finish.

### Task 4: Rename the pipeline

1. Go to **Pipelines > Pipelines**.
2. Open the **…** menu next to the pipeline and select **Rename/move**.
3. Enter `eshoponweb-ci-docker-trivy` and click **Save**.

---

## Exercise 3: Review the scan results

### Task 1: Read the log

1. Open the run and select the **Trivy - Scan image (report)** step.
2. Find the result sections. Trivy shows one section per **target**:
   - **OS packages** — for example `…/eshoponweb/web:<id> (debian 12.x)`
   - **.NET libraries** — for example `app/Web.deps.json`
3. Each section shows a summary line (`Total: N (MEDIUM: x, HIGH: y, CRITICAL: z)`) and a table:

| Column | Meaning |
|---|---|
| Library | The vulnerable package |
| Vulnerability | CVE ID |
| Severity | LOW / MEDIUM / HIGH / CRITICAL |
| Installed Version | Version in the image |
| Fixed Version | Version that fixes the CVE |
| Title | Short description and a link |

### Task 2: Use the Tests tab

1. Open the run summary and select the **Tests** tab.
2. Each vulnerability appears as a failed test in the **Trivy image scan** run.
3. Select a test to see the CVE details.

### Task 3: Answer these questions

1. How many HIGH and CRITICAL vulnerabilities did Trivy find?
2. Are most findings in **OS packages** or in **.NET libraries**?
3. For one CRITICAL or HIGH finding: which package, which installed version, and which fixed version?
4. Was the image pushed to ACR? (Check the **Push the docker images** step, or the ACR **Repositories** blade in the Azure portal.)

---

## Exercise 4: Add a security gate

Right now Trivy only reports. In this exercise you make the pipeline **fail** on HIGH or CRITICAL vulnerabilities, so the image is **not** pushed.

1. Edit `.ado/eshoponweb-ci-docker-trivy.yml`.
2. Add this step **after** **Publish Trivy results** and **before** **Push the docker images**:

```yaml
    - task: Bash@3
      displayName: 'Trivy - Gate (fail on HIGH/CRITICAL)'
      inputs:
        targetType: inline
        script: |
          trivy image --no-progress --scanners vuln --ignore-unfixed \
            --severity HIGH,CRITICAL --exit-code 1 \
            "$(acrLoginServer)/eshoponweb/web:$(Build.BuildId)"
```

3. Commit and run the pipeline.
4. Check the result:
   - **HIGH/CRITICAL found:** the gate step fails (red), and **Push the docker images** is **skipped**. The vulnerable image never reaches ACR.
   - **None found:** the gate passes, and the image is pushed.

Why MEDIUM is not in the gate: almost every image has some MEDIUM findings. If you gate on MEDIUM, the build fails all the time and teams start ignoring it. Report MEDIUM, block HIGH and CRITICAL.

---

## Exercise 5 (optional): Fix vulnerabilities with a smaller base image

Most findings usually come from OS packages in the base image. A **chiseled** .NET image contains only the files needed to run .NET — no shell and no package manager — so it has far fewer packages to be vulnerable.

1. Open `src/Web/Dockerfile`.
2. Change the runtime stage:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0-noble-chiseled AS runtime
```

3. Commit and run the pipeline.
4. Compare the Trivy summary with the previous run. The number of OS findings should drop.

Other ways to fix findings:

- Rebuild often, so you get the latest patched base image.
- Update vulnerable NuGet packages in `Directory.Packages.props` to the **Fixed Version** that Trivy shows.

---

## Knowledge check

1. Why do container images have vulnerabilities even if your own code is secure?
2. What does `--ignore-unfixed` do, and why is it useful?
3. What is the default exit code of `trivy image`, and why does that matter in a pipeline?
4. Why should the scan run **before** the push to ACR?
5. Why should you pin the Trivy version instead of installing the latest?
6. How does a chiseled base image reduce vulnerabilities?


---

## Cleanup

> **Warning:** deleting the resource group permanently deletes the ACR and all images in it. This cannot be undone.

1. Delete the Azure resources: in the Azure portal, open **Resource groups > demo-RG > Delete resource group**, type the name, and confirm.
   Or in Azure Cloud Shell: `az group delete --name demo-RG --yes`
2. Delete the pipeline: **Pipelines > eshoponweb-ci-docker-trivy > … > Delete**.
3. (Optional) Delete the service connection: **Project settings > Service connections > azure subs > … > Delete**.
