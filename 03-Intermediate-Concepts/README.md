# Intermediate Azure Pipelines Concepts

This section covers more advanced concepts and features of Azure Pipelines.

## Contents

1. **Pipeline Triggers**
   - Branch triggers
   - Pull request triggers
   - Scheduled triggers
   - Pipeline triggers (CI/CD)

2. **Variables and Parameters**
   - Pipeline variables
   - Variable groups
   - Runtime parameters
   - Secret variables

3. **Conditions and Expressions**
   - Conditional jobs
   - Conditional tasks
   - Expression syntax
   - Template expressions

## Example: Advanced Triggers and Conditions

```yaml
trigger:
  branches:
    include:
    - main
    - releases/*
    exclude:
    - releases/old*
  paths:
    include:
    - src/*
    exclude:
    - docs/*

pr:
  branches:
    include:
    - main
    - feature/*
  paths:
    exclude:
    - README.md

variables:
  - name: environment
    value: 'development'
  - group: common-vars

stages:
- stage: Build
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - job: BuildJob
    steps:
    - script: echo Building $(environment)
      condition: succeeded()
```

## Exercises

1. Create a pipeline with different trigger types
2. Implement variable groups and secret variables
3. Use conditions to control pipeline flow

## Best Practices

- Use clear naming conventions for variables
- Secure sensitive information using secret variables
- Implement appropriate trigger conditions
- Use path filters to optimize pipeline execution

## Next Steps

Once comfortable with these concepts, proceed to the Advanced Topics section for more complex implementations.