# Real-World Azure Pipelines Examples

This section provides practical, real-world examples of Azure Pipelines implementations.

## Contents

1. **Web Application CI/CD**
   - .NET Core web app deployment
   - Node.js application with React frontend
   - Container-based deployments

2. **Mobile App Deployment**
   - iOS app building and deployment
   - Android app pipeline
   - Cross-platform mobile apps

3. **Infrastructure as Code**
   - ARM template deployment
   - Terraform pipeline
   - Bicep deployment

4. **Database Deployments**
   - SQL Database changes
   - Database migration tools
   - Backup and restore

5. **Microservices Architecture**
   - Multi-container deployments
   - Service mesh integration
   - API management

## Example: Full-Stack Web Application Pipeline

```yaml
trigger:
  branches:
    include:
    - main
    - release/*

variables:
  - group: web-app-variables
  - name: solution
    value: '**/*.sln'
  - name: buildPlatform
    value: 'Any CPU'
  - name: buildConfiguration
    value: 'Release'

stages:
- stage: Build
  jobs:
  - job: BuildBackend
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: DotNetCoreCLI@2
      inputs:
        command: 'restore'
        projects: '$(solution)'
        
    - task: DotNetCoreCLI@2
      inputs:
        command: 'build'
        projects: '$(solution)'
        arguments: '--configuration $(buildConfiguration)'

    - task: DotNetCoreCLI@2
      inputs:
        command: 'test'
        projects: '**/*Tests/*.csproj'
        arguments: '--configuration $(buildConfiguration)'

  - job: BuildFrontend
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: '14.x'
    
    - script: |
        cd frontend
        npm install
        npm run build
        
    - task: ArchiveFiles@2
      inputs:
        rootFolderOrFile: '$(System.DefaultWorkingDirectory)/frontend/build'
        includeRootFolder: false
        archiveType: 'zip'
        archiveFile: '$(Build.ArtifactStagingDirectory)/frontend.zip'
        
    - task: PublishBuildArtifacts@1
      inputs:
        pathToPublish: '$(Build.ArtifactStagingDirectory)'
        artifactName: 'drop'

- stage: Deploy
  jobs:
  - deployment: DeployWebApp
    pool:
      vmImage: 'ubuntu-latest'
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs:
              azureSubscription: '$(azureSubscription)'
              appName: '$(webAppName)'
              package: '$(Pipeline.Workspace)/drop/frontend.zip'
```

## Best Practices

1. **Source Control**
   - Use feature branches
   - Implement branch policies
   - Regular merging with main branch

2. **Security**
   - Secure service connections
   - Manage secrets properly
   - Implement least privilege access

3. **Performance**
   - Optimize build times
   - Use caching
   - Parallel job execution

4. **Monitoring**
   - Set up alerts
   - Monitor deployment health
   - Track pipeline metrics

## Exercises

1. Implement the full-stack web application pipeline
2. Create a mobile app deployment pipeline
3. Set up an Infrastructure as Code pipeline
4. Configure a database deployment pipeline

## Additional Resources

- Azure DevOps documentation
- Pipeline troubleshooting guide
- Community forums and support