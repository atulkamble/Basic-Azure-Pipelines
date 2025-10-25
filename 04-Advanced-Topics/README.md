# Advanced Azure Pipelines Topics

This section covers advanced features and implementations in Azure Pipelines.

## Contents

1. **Template Reuse**
   - Creating pipeline templates
   - Parameter passing
   - Template expressions
   - Nested templates

2. **Multi-Stage Pipelines**
   - Environment configuration
   - Approval gates
   - Deployment strategies
   - Stage dependencies

3. **Container Jobs**
   - Docker container jobs
   - Custom container images
   - Service containers
   - Container registries

4. **Security and Compliance**
   - Pipeline permissions
   - Service connections
   - Secure variables
   - Compliance checks

## Example: Multi-Stage Pipeline with Templates

```yaml
# Template file: steps-template.yml
parameters:
  environment: ''
  
steps:
- script: echo Deploying to ${{ parameters.environment }}
- task: AzureWebApp@1
  inputs:
    azureSubscription: '${{ parameters.environment }}-connection'
    appName: '$(webAppName)'
    package: '$(System.ArtifactsDirectory)/**/*.zip'

# Main pipeline file
trigger:
- main

variables:
  webAppName: 'myapp'

stages:
- stage: Build
  jobs:
  - job: Build
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - script: echo Building application
    - task: PublishBuildArtifacts@1

- stage: DeployDev
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: Deploy
    environment: development
    strategy:
      runOnce:
        deploy:
          steps:
          - template: steps-template.yml
            parameters:
              environment: development

- stage: DeployProd
  dependsOn: DeployDev
  jobs:
  - deployment: Deploy
    environment: production
    strategy:
      runOnce:
        deploy:
          steps:
          - template: steps-template.yml
            parameters:
              environment: production
```

## Exercises

1. Create a multi-stage pipeline with templates
2. Implement container jobs
3. Configure security and compliance checks

## Best Practices

- Use templates for reusable components
- Implement proper security measures
- Configure appropriate approval gates
- Use container jobs for consistent builds
- Implement proper error handling

## Next Steps

After mastering these advanced concepts, check out the Real-World Examples section for practical implementations.