# Azure DevOps Integration

## **Azure Pipeline**

The YAML pipeline script is available in the azure-pipelines-1.yml file. This pipeline syncs the GitHub repository with Azure DevOps, automating the process of building, testing, and deploying the models.

## **Setting Up the Azure Pipeline**

### Create a new pipeline in Azure DevOps:

    - Go to your Azure DevOps project.

    - Navigate to Pipelines > Pipelines.

    - Click "New pipeline".

    - Select "GitHub" as the location of code.

    - Authenticate and select repository.

    - Configure the pipeline by selecting "Existing Azure Pipelines YAML file".

    - Select azure-pipelines-1.yml from the repository.

    - Run the Pipeline:

After setting up, you can manually trigger the pipeline or set it to trigger automatically on code changes.

## Pipeline Script
Sample code and the Azure pipeline for syncing GitHub and Azure DevOps have been added. The YAML pipeline script is available in azure-pipelines-1.yml.

