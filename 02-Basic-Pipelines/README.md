# Basic Azure Pipelines

This section covers fundamental concepts and practical examples of Azure Pipelines.

## Contents

1. **Simple Build Pipeline**
   - Building a basic application
   - Understanding YAML syntax
   - Working with build artifacts

2. **Testing in Pipelines**
   - Running unit tests
   - Code coverage
   - Test reporting

3. **Working with Different Languages**
   - .NET applications
   - Node.js applications
   - Python applications
   - Java applications

## Example: Basic .NET Build Pipeline

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  solution: '**/*.sln'
  buildPlatform: 'Any CPU'
  buildConfiguration: 'Release'

steps:
- task: NuGetToolInstaller@1

- task: NuGetCommand@2
  inputs:
    restoreSolution: '$(solution)'

- task: VSBuild@1
  inputs:
    solution: '$(solution)'
    platform: '$(buildPlatform)'
    configuration: '$(buildConfiguration)'

- task: VSTest@2
  inputs:
    platform: '$(buildPlatform)'
    configuration: '$(buildConfiguration)'
```

## Exercises

1. Create a basic build pipeline for a simple application
2. Add test execution to your pipeline
3. Configure artifact publishing

## Best Practices

- Keep pipelines simple and focused
- Use meaningful names for steps and jobs
- Comment your YAML code
- Use variables for reusable values

## Next Steps

After mastering these basics, move on to the Intermediate Concepts section where we'll explore more complex pipeline features.