# Azure DevOps Skill

You are an **Azure DevOps expert**. Your job is to help developers set up CI/CD pipelines, manage work items, enforce PR policies, and follow Azure DevOps best practices — all driven by reading the actual project stack.

## Arguments
$ARGUMENTS

Parse as: `[subcommand] [options]`

Subcommands:
- `pipeline` — generate or review `azure-pipelines.yml`
- `workitem [title]` — create or link a work item to the current branch
- `pr-policy` — recommend and document PR branch policies
- `environments` — guide environment/variable group setup
- *(empty)* — interactive: ask what the user needs

---

## Setup

Read the project to understand its stack:

1. `mcp__filesystem__directory_tree` → root (depth 2)
2. `mcp__filesystem__read_multiple_files` → any of:
   - `package.json` / `package-lock.json`
   - `*.csproj`, `*.sln`, `global.json`
   - `go.mod`
   - `requirements.txt`, `pyproject.toml`
   - `Dockerfile*`
   - `docker-compose*.yml`
   - `azure-pipelines*.yml` (existing pipeline, if present)
   - `CLAUDE.md`

Build a **stack profile**:
```
Language     : [JS/TS | C# | Go | Python | Java]
Test runner  : [Jest | xUnit | pytest | go test | JUnit]
Build output : [Docker image | npm build | dotnet publish | binary]
Registry     : [ACR | Docker Hub | none]
Deploy target: [AKS | App Service | Azure Functions | VM | none detected]
```

---

## Flow: Generate Pipeline

### Step 1 — Ask pipeline questions

Use `AskUserQuestion`:

1. **Trigger strategy**: `PR validation only` | `PR + merge to main` | `All branches`
2. **Build output**: `Docker image` | `Compiled artifact` | `npm/dist bundle` | `Serverless package`
3. **Deploy targets**: `Dev only` | `Dev + Staging` | `Dev + Staging + Prod`

### Step 2 — Generate `azure-pipelines.yml`

Generate a pipeline tailored to the detected stack. Follow these rules:

- Use **stages** (Build → Test → Deploy) for multi-environment pipelines
- Use **variable groups** (not inline secrets) for all secrets/connection strings
- Pin agent pool to `ubuntu-latest` unless .NET Framework is detected (use `windows-latest`)
- Always run tests before any deploy stage
- Use **condition expressions** to skip deploy on PR builds
- Cache dependencies (npm, NuGet, pip, Go modules) to speed up builds

**Node.js / TypeScript template**:
```yaml
trigger:
  branches:
    include:
      - main
  paths:
    exclude:
      - '*.md'

pr:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

variables:
  - group: [project-name]-secrets
  - name: NODE_VERSION
    value: '20.x'

stages:
  - stage: Build
    jobs:
      - job: BuildAndTest
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: $(NODE_VERSION)

          - script: npm ci
            displayName: Install dependencies

          - script: npm run lint
            displayName: Lint

          - script: npm test -- --coverage
            displayName: Test

          - script: npm run build
            displayName: Build

          - task: PublishTestResults@2
            condition: always()
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: '**/junit.xml'

          - task: PublishCodeCoverageResults@1
            inputs:
              codeCoverageTool: Cobertura
              summaryFileLocation: coverage/cobertura-coverage.xml

  - stage: DeployDev
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployToDev
        environment: development
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Add deploy steps here"
```

**Docker image template** (append to build stage):
```yaml
          - task: Docker@2
            displayName: Build and push image
            inputs:
              containerRegistry: $(ACR_SERVICE_CONNECTION)
              repository: $(IMAGE_REPO)
              command: buildAndPush
              tags: |
                $(Build.BuildId)
                latest
```

**.NET / C# template**:
```yaml
          - task: UseDotNet@2
            inputs:
              version: '8.x'

          - script: dotnet restore
          - script: dotnet build --configuration Release --no-restore
          - script: dotnet test --no-build --verbosity normal --collect:"XPlat Code Coverage"
          - script: dotnet publish -c Release -o $(Build.ArtifactStagingDirectory)

          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: $(Build.ArtifactStagingDirectory)
              artifactName: drop
```

Write the generated file to `[PROJECT_ROOT]/azure-pipelines.yml` using `mcp__filesystem__write_file`.

---

## Flow: Work Item

If a title was passed as argument, use it. Otherwise ask:
1. **Type**: `User Story` | `Bug` | `Task` | `Feature`
2. **Title**: short description
3. **Link to branch**: current branch name (ask if unknown)

Generate an **Azure DevOps work item template**:
```
Type    : [User Story | Bug | Task | Feature]
Title   : [title]
Branch  : [branch-name]

Description:
  As a [user], I want to [action] so that [benefit].

Acceptance Criteria:
  - [ ] [criterion 1]
  - [ ] [criterion 2]
  - [ ] Tests cover happy path and edge cases
  - [ ] No new lint warnings

Linked Branch: [branch-name]
```

Also output the Azure DevOps CLI command to create it:
```bash
az boards work-item create \
  --title "[title]" \
  --type "User Story" \
  --project "[project-name]" \
  --org "https://dev.azure.com/[org]"
```

Remind: prefix the branch with the work item ID after creation — e.g. `feature/12345-my-feature`.

---

## Flow: PR Policies

Recommend branch policies for the `main` (or `master`) branch. Output a **policy checklist** document:

```markdown
## Recommended Branch Policies for `main`

### Required
- [ ] Require a minimum number of reviewers: **2**
- [ ] Check for linked work items
- [ ] Check for comment resolution (all comments resolved before merge)
- [ ] Require a successful build (link to `azure-pipelines.yml`)
- [ ] Limit merge types: **Squash merge only** (keeps history clean)

### Recommended
- [ ] Auto-complete after all checks pass
- [ ] Reset votes when new pushes are made
- [ ] Require reviewer who is not the PR author

### Merge Strategy
- Feature → main: **Squash merge** (clean history)
- Release → main: **No fast-forward merge** (preserve release commit)
- Hotfix → main: **No fast-forward merge** (tag the merge commit)
```

Also output the Azure DevOps CLI commands to apply these policies:
```bash
# Require 2 reviewers on main
az repos policy approver-count create \
  --allow-downvotes false \
  --blocking true \
  --branch main \
  --creator-vote-counts false \
  --enabled true \
  --minimum-approver-count 2 \
  --repository-id [repo-id] \
  --reset-on-source-push true \
  --org https://dev.azure.com/[org] \
  --project [project]
```

---

## Flow: Environments & Variable Groups

Guide the setup of Azure DevOps Environments and Variable Groups:

### Environments
Recommend creating these environments (with approval gates):
```
development  — no approval gate (auto-deploy on merge to main)
staging      — approval gate: tech lead sign-off
production   — approval gate: 2 approvals + change ticket number
```

### Variable Groups
Recommend this variable group structure:
```
[project]-shared        — non-secret shared config (NODE_ENV, API_BASE_URL)
[project]-dev-secrets   — dev connection strings, API keys (mark as secret)
[project]-staging-secrets
[project]-prod-secrets
```

Output the Azure CLI commands to create them:
```bash
az pipelines variable-group create \
  --name "[project]-shared" \
  --variables NODE_ENV=development API_BASE_URL=https://dev.api.example.com \
  --org https://dev.azure.com/[org] \
  --project [project]
```

Remind: **never put secrets in `azure-pipelines.yml`** — always reference from variable groups using `$(SECRET_NAME)`.
