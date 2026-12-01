# Lab: Implement Open-Source Security and License Compliance with Mend Bolt in Azure Pipelines (eShopOnWeb)

**Repository:** https://github.com/MicrosoftLearning/eShopOnWeb
**Platform:** Azure DevOps Services + Azure Pipelines (YAML)

---
## The problem: open-source risk

Modern applications are mostly made of open-source code. eShopOnWeb, for example, pulls in dozens of NuGet packages (ASP.NET Core, Entity Framework Core, MediatR, Ardalis libraries, test frameworks), and each of these brings its own **transitive dependencies** — packages you never referenced directly.

Using open source brings three kinds of risk:

| Risk | Example |
|---|---|
| **Security** | A package version has a known CVE (for example, a deserialization or denial-of-service flaw). Attackers scan for apps that use it. |
| **License compliance** | A package uses a copyleft license (for example GPL) that may conflict with how your company distributes software. |
| **Quality / maintenance** | A package is outdated or abandoned, so security fixes stop arriving. |

You cannot manage these risks by reading `.csproj` files by hand, because most of the dependency tree is transitive.


## What is Software Composition Analysis (SCA)?

Most of an application is open-source code. eShopOnWeb uses many NuGet packages, and each one pulls in more **transitive dependencies** (packages you never referenced directly). These packages can bring **known vulnerabilities (CVEs)**, **risky licenses** (for example GPL) and **outdated code**.

**SCA** automatically finds every open-source component (direct and transitive), checks it against vulnerability and license databases, and reports the risk and the fix version.

| Scan type | What it checks | Example tools |
|---|---|---|
| **SAST** (Static Application Security Testing) | Your own source code for insecure patterns | SonarQube, CodeQL |
| **SCA** (Software Composition Analysis) | Third-party / open-source dependencies | **Mend Bolt**, Dependabot, OWASP Dependency-Check |
| **Container scanning** | OS packages and libraries inside a Docker image | Trivy, Microsoft Defender for Containers |
| **DAST** (Dynamic Application Security Testing) | A running application, from the outside | OWASP ZAP |

## What is Mend Bolt?

**Mend** (formerly **WhiteSource**) is a commercial SCA platform. **Mend Bolt** is its **free**, lightweight edition built specifically for **Azure Pipelines** (there is also a GitHub edition).

Mend Bolt lets you:

- Detect vulnerable open-source components and see how to fix them.
- Generate an open-source **inventory** report for each build.
- Check **license compliance**, including the licenses of dependencies.
- Identify **outdated** libraries with update recommendations.

## How Mend Bolt works in a pipeline

```
 ┌───────────────┐   ┌──────────────┐   ┌──────────────────────┐   ┌──────────────────┐
 │ Restore/Build │ → │ Mend Bolt    │ → │ Mend cloud service   │ → │ Report in Azure  │
 │ (NuGet graph) │   │ task (agent) │   │ (vuln + license DB)  │   │ DevOps (Mend tab)│
 └───────────────┘   └──────────────┘   └──────────────────────┘   └──────────────────┘
```

1. The **Mend Bolt task** runs on the build agent. It uses Mend's scanner (the *Unified Agent*) and runs its own pre-step to resolve dependencies through the project's package manager. For .NET, it reads the restored NuGet dependency graph.
2. The scanner identifies each component (name, version, file hash). It sends only this **metadata** to Mend — not your source code.
3. Mend matches the components against its vulnerability and license database.
4. The results appear in Azure DevOps as a **Mend Bolt report** for the build.

## What the report contains

- **Security vulnerabilities** — number of vulnerable libraries, grouped by severity (High / Medium / Low), with CVE IDs and CVSS scores.
- **Vulnerable libraries** — each affected package, its version, and the **top fix** (the version that resolves the issue).
- **License risks and compliance** — the license of every component and its risk level.
- **Outdated libraries** — components with newer versions available.
- **Inventory** — the full list of open-source components in the build.
---

## Lab scenario

You are a DevOps engineer for the eShopOnWeb team. Security has asked you to add open-source vulnerability and license scanning to the CI pipeline. You will use Mend Bolt, run the pipeline, and review the report.

## Prerequisites

- An **Azure DevOps organization**, with **Project Collection Administrator** (or Organization Owner) rights — needed to install and activate extensions.
- At least one **Microsoft-hosted parallel job** (or a self-hosted agent). New organizations may need to request the free grant.
- A web browser.

> **Notes from the Mend documentation:**
> - Mend Bolt does **not** support Azure DevOps Server (TFS).
> - Mend lists connecting the Azure DevOps organization to **Microsoft Entra ID** (Azure Active Directory) as a prerequisite: **Organization Settings > Microsoft Entra**.
> - Uninstall any other Mend/WhiteSource extension in the organization first.
> - A **self-hosted agent behind a web proxy** is not supported.

---

## Exercise 0: Prepare the Azure DevOps project

### Task 1: Create the project

1. Sign in to `https://dev.azure.com/<your-organization>`.
2. Click **+ New project**.
3. Enter:
   - **Project name:** `eShopOnWeb`
   - **Visibility:** Private
   - **Advanced > Version control:** Git
4. Click **Create**.

### Task 2: Import the eShopOnWeb repository

1. In the `eShopOnWeb` project, go to **Repos > Files**.
2. Under **Import a repository**, click **Import**.
3. Enter the clone URL: `https://github.com/MicrosoftLearning/eShopOnWeb.git`
4. Click **Import** and wait until the import finishes.
5. Verify that the repository contains these folders:

| Folder | Contents |
|---|---|
| `.ado` | Azure Pipelines YAML files (including `eshoponweb-ci-mend.yml`) |
| `infra` | Bicep templates (including `webapp.bicep`) |
| `src` | The .NET 8 web application (`Web`, `PublicApi`, `ApplicationCore`, `Infrastructure`, …) |
| `tests` | `UnitTests`, `FunctionalTests`, `IntegrationTests`, `PublicApiIntegrationTests` |

6. Go to **Repos > Branches**. Make sure `main` is the default branch. If not, open the **…** menu next to `main` and select **Set as default branch**.

---

## Exercise 1: Install and activate Mend Bolt

### Task 1: Install the extension

1. In Azure DevOps, click the **Marketplace** icon (shopping bag, top right) > **Browse marketplace**.
2. Search for **Mend Bolt**.
3. Open **Mend Bolt (formerly WhiteSource)** and click **Get it free**.
4. Select your Azure DevOps organization and click **Install**.
5. Click **Proceed to organization**.

### Task 2: Activate the extension

1. Go to **Organization Settings** (bottom left).
2. Under **Extensions**, select **Mend**.
3. Fill in the activation form: first name, last name, work email, company name, country (phone is optional).
4. Accept the terms and click **Create Account**.

> Activation is a one-time step per organization. If you skip it, the Mend Bolt task fails at run time.

---

## Exercise 2: Create the CI pipeline with Mend Bolt

The repository already contains `.ado/eshoponweb-ci-mend.yml`. In this exercise you update it to the final version, then create a pipeline from it.

### Task 1: Check the Mend task name

The Mend Bolt task name has changed over time (`WhiteSource@21` in older versions, `mend@21` in current Mend documentation). Confirm the name your installed extension uses:

1. Go to **Pipelines > Pipelines > New pipeline > Azure Repos Git > eShopOnWeb > Starter pipeline**.
2. Click **Show assistant** on the right.
3. Search for **Mend** and select the **Mend Bolt** task.
4. Click **Add**, and note the task line that is inserted — for example `- task: mend@21` or `- task: WhiteSource@21`.
5. Close the editor **without saving**.

### Task 2: Update the pipeline YAML

1. Go to **Repos > Files** and open `.ado/eshoponweb-ci-mend.yml`.
2. Click **Edit** and replace the content with the YAML below.
   If Task 1 showed a different task name, change the `- task: WhiteSource@21` line to match.

```yaml
#NAME THE PIPELINE SAME AS FILE (WITHOUT ".yml")
# trigger:
# - main

resources:
  repositories:
    - repository: self
      trigger: none

stages:
- stage: Build
  displayName: Build .Net Core Solution
  jobs:
  - job: Build
    pool:
      vmImage: ubuntu-latest
    steps:
    - task: DotNetCoreCLI@2
      displayName: Restore
      inputs:
        command: 'restore'
        projects: '**/*.sln'
        feedsToUse: 'select'

    - task: DotNetCoreCLI@2
      displayName: Build
      inputs:
        command: 'build'
        projects: '**/*.sln'

    - task: DotNetCoreCLI@2
      displayName: Unit Tests
      inputs:
        command: 'test'
        projects: 'tests/UnitTests/*.csproj'

    - task: DotNetCoreCLI@2
      displayName: Functional Tests
      inputs:
        command: 'test'
        projects: 'tests/FunctionalTests/*.csproj'

    - task: DotNetCoreCLI@2
      displayName: Publish
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '-o $(Build.ArtifactStagingDirectory)'

    - task: PublishPipelineArtifact@1
      displayName: Publish Artifacts ADO - Website
      inputs:
        targetPath: '$(Build.ArtifactStagingDirectory)'
        artifact: 'Website'
        publishLocation: 'pipeline'

    - task: PublishPipelineArtifact@1
      displayName: Publish Artifacts ADO - Bicep
      inputs:
        targetPath: '$(Build.SourcesDirectory)/infra/webapp.bicep'
        artifact: 'Bicep'
        publishLocation: 'pipeline'

    - task: WhiteSource@21
      displayName: Mend Bolt - OSS Scan
      inputs:
        cwd: '$(System.DefaultWorkingDirectory)'
        projectName: 'eShopOnWeb'
```

3. Click **Commit**, keep the `main` branch, and click **Commit** again.

### Task 3: Understand the pipeline

| Step | What it does |
|---|---|
| `resources … trigger: none` | The pipeline runs only when you start it manually (CI trigger is commented out). |
| **Restore** | Downloads NuGet packages for `eShopOnWeb.sln` and creates `obj/project.assets.json` — the full dependency graph that Mend reads. |
| **Build** | Compiles the solution (.NET 8, defined in `global.json`). |
| **Unit Tests / Functional Tests** | Runs the two test projects. |
| **Publish** | Publishes the web project to `$(Build.ArtifactStagingDirectory)`. |
| **Publish Artifacts — Website** | Uploads the published app as the `Website` artifact. |
| **Publish Artifacts — Bicep** | Uploads `infra/webapp.bicep` as the `Bicep` artifact for a later CD pipeline. |
| **Mend Bolt — OSS Scan** | Scans the source folder (`cwd`), resolves NuGet dependencies, and sends component metadata to Mend. `projectName` names the project in Mend — you **cannot change it after the first run**. |

**Why is the Mend step at the end?**
Mend Bolt only reports, so its position does not change the build result. It only needs restored packages, and those exist after the Restore step. If you later add a step that **can fail the build** (Exercise 4), put it **before Publish**. Then the build fails fast, and a vulnerable build is never published as an artifact.

### Task 4: Create and run the pipeline

1. Go to **Pipelines > Pipelines** and click **New pipeline** (or **Create Pipeline**).
2. Select **Azure Repos Git (YAML)**.
3. Select the **eShopOnWeb** repository.
4. Select **Existing Azure Pipelines YAML file**.
5. Choose branch `main` and path `/.ado/eshoponweb-ci-mend.yml`, then click **Continue**.
6. Click **Run**.
7. Open the job and watch the steps.

### Task 5: Rename the pipeline

1. Go to **Pipelines > Pipelines**.
2. Next to the new pipeline, open the **…** menu and select **Rename/move**.
3. Enter `eshoponweb-ci-mend` (same as the file name, without `.yml`) and click **Save**.

---

## Exercise 3: Review the Mend Bolt report

### Task 1: Open the report

1. Open the completed pipeline run.
2. Select the **Mend Bolt** tab on the run summary page.
   You can also open **Pipelines > Mend Bolt** from the left menu.

### Task 2: Analyze the report

Review each section and answer the questions:

1. **Security vulnerabilities**
   - How many vulnerable libraries were found?
   - How many are High, Medium and Low severity?
2. **Vulnerable libraries**
   - Pick one library. Which version is used? What is the CVE ID?
   - What **top fix** (version) does Mend recommend?
   - Is it a **direct** dependency (in a `.csproj` / `Directory.Packages.props`) or **transitive**?
3. **License risks and compliance**
   - Which licenses appear? Are any High risk?
4. **Outdated libraries**
   - Which packages have newer versions?
5. **Inventory**
   - How many open-source components does eShopOnWeb use in total?

> eShopOnWeb manages package versions centrally in `Directory.Packages.props` (Central Package Management). To fix a direct dependency, change its version there.

### Task 3 (optional): Fix one vulnerability

1. Choose a vulnerable **direct** dependency from the report.
2. In **Repos > Files**, open `Directory.Packages.props`.
3. Update the package `Version` to the recommended fixed version and commit.
4. Run the pipeline again.
5. Confirm that the library is no longer listed as vulnerable. (Mend keeps only the **latest build** of each pipeline.)

---

## Exercise 4 (optional): Fail the build on High/Critical vulnerable packages

Mend Bolt cannot block a build. The .NET SDK can list vulnerable NuGet packages itself, so you can add a simple gate.

1. Edit `.ado/eshoponweb-ci-mend.yml`.
2. Add this step **after Build and before Publish**:

```yaml
    - script: |
        dotnet list "$(find . -name '*.sln' | head -1)" package --vulnerable --include-transitive 2>&1 | tee vuln.txt
        if grep -q -E "High|Critical" vuln.txt; then echo "##vso[task.logissue type=error]Vulnerable packages found"; exit 1; fi
      displayName: Fail on High/Critical NuGet vulns
```

3. Commit and run the pipeline.

How it works:

- `dotnet list … --vulnerable --include-transitive` lists direct and transitive packages that have known vulnerabilities.
- `tee` prints the report to the log and saves it to `vuln.txt`.
- `grep -q` (quiet) prints nothing and only sets an exit code: `0` if it finds a match, `1` if not.
- If a High or Critical package is found, the step logs an error and runs `exit 1`, which fails the build. The Publish steps do not run, so no vulnerable artifact is published.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `A task is missing … WhiteSource@21` (or `mend@21`) | The extension is not installed, or the task name differs. Install Mend Bolt, then use the name from the task assistant (Exercise 2, Task 1). |
| Activation / account error in the Mend step | Activate the extension: **Organization Settings > Extensions > Mend**. |
| Task name is ambiguous | Another Mend/WhiteSource extension is installed. Uninstall it, or use the fully qualified task name from the assistant. |
| `No hosted parallelism has been purchased or granted` | Request the free Microsoft-hosted grant for your organization, or use a self-hosted agent. |
| Scan finds no packages | Make sure **Restore** succeeded and `cwd` is `$(System.DefaultWorkingDirectory)`. |
| Functional tests fail | Remove the **Functional Tests** step to continue the lab; Mend does not depend on it. |
| Self-hosted agent cannot run the scan | The agent needs direct outbound internet access (a web proxy is not supported). |

---
## Cleanup

1. Delete the pipeline: **Pipelines > eshoponweb-ci-mend > … > Delete**.
2. (Optional) Uninstall the extension: **Organization Settings > Extensions > Mend Bolt > Uninstall**.
3. (Optional) Delete the project: **Project Settings > Overview > Delete**.
