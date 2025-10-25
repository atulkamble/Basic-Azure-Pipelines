# Introduction to Azure Pipelines

## What are Azure Pipelines?

Azure Pipelines is a cloud service that automatically builds and tests your code project and makes it available to other users. It works with just about any language or project type and integrates with GitHub, Azure repos, and other version control systems.

## Key Concepts

1. **Pipelines**: A pipeline defines your continuous integration and deployment process.
2. **Stages**: Logical groupings of steps (jobs) in a pipeline.
3. **Jobs**: A series of steps that run sequentially as a unit.
4. **Steps**: The smallest building block of a pipeline.
5. **Tasks**: The specific actions that are performed in steps.

## Environment Setup

### Prerequisites Installation

1. Azure DevOps Account Setup
2. Installing Azure CLI
3. Setting up Visual Studio Code with Azure Pipelines extension

## Your First Pipeline

```yaml
# Basic pipeline example
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

steps:
- script: echo Hello, Azure Pipelines!
  displayName: 'Run a one-line script'

- script: |
    echo Running a multi-line script
    echo This is the second line
  displayName: 'Run a multi-line script'
```

## Exercise

1. Create a new project in Azure DevOps
2. Create your first pipeline using the example above
3. Trigger the pipeline and observe the results

## Next Steps

Once you're comfortable with these concepts, proceed to the Basic Pipelines section where we'll create more practical examples.