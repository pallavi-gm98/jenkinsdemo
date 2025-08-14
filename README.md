Jenkins & Azure Container Registry (ACR) Integration Notes


1. Setup Azure Client & Login
	• Install Azure CLI (az).
	• Log in to Azure with:

az login

2. Create Azure Container Registry (ACR)
	• Create an ACR instance:

az acr create --resource-group DemoMbbl --name mbbcontregistry --sku Basic --admin-enabled true
	• This creates a basic ACR with admin enabled.

3. Login to ACR
	• Log in to your ACR instance:

az acr login --name mbbcontregistry

4. Push Docker Images to ACR
	• Tag your local image with the ACR login server name:

docker tag mbbimage mbbcontregistry.azurecr.io/mbbimage
	• Push the image:

docker push mbbcontregistry.azurecr.io/mbbimage

5. Push Docker Hub Image to ACR
	• Import a Docker Hub image directly into ACR:

az acr import --name mbbcontregistry --source docker.io/raj050178/pallavi/mbbimage

6. Managing ACR Repositories
	• List repositories:

az acr repository list --name mbbcontregistry --output table
	• List tags for a repository:

az acr repository show-tags --name mbbcontregistry --repository mbbimage --output table

7. Integrate ACR with AKS
	• Attach ACR to AKS cluster for image pull permissions:

az aks update --name myAKSCluster --resource-group DemoMbbl --attach-acr mbbcontregistry

8. Jenkins and ACR Integration
	• Create Azure Service Principal (SP) for Jenkins to authenticate and push to ACR:

az ad sp create-for-rbac --name "jenkins_Acr_sp" --role acrpush --scopes /subscriptions/<subscriptionId>/resourceGroups/DemoMbbl/providers/Microsoft.ContainerRegistry/registries/mbbcontregistry
	• From the output, note tenantId, appId, and password to configure Jenkins credentials.
	• In Jenkins, add these credentials (usually under Manage Jenkins > Credentials).
	• Use Jenkins pipeline or freestyle job to build Docker image and push to ACR using the SP credentials.

9. Jenkins Pipeline Concepts:
	• Build Triggers:
		○ Periodic Build: Schedule builds using cron syntax.
		○ Poll SCM: Jenkins checks for source code changes periodically.
		○ GitHub Hook Trigger: Automatically trigger build when a push happens.

10. Setting up GitHub Webhook for Jenkins
	• In Jenkins:
		○ Go to Manage Jenkins > Configure System.
		○ Set Jenkins URL (e.g., http://your-jenkins-url/).
	• In GitHub:
		○ Go to your repo Settings > Webhooks.
		○ Add webhook with:
			§ Payload URL: http://your-jenkins-url/github-webhook/
			§ Content type: application/json
			§ SSL verification: Disable (if necessary)
			§ Events: Select Just the push event
		○ Save webhook.

11. Using Ngrok for Local Jenkins
	• Ngrok exposes your local Jenkins server via a public HTTPS URL.
	• Steps:
		1. Sign up for ngrok and get your auth token.
		2. Configure ngrok:

ngrok authtoken <your_token>
		3. Run ngrok to expose Jenkins port (default 8080):

ngrok http 8080
		4. Copy the HTTPS URL provided by ngrok.
		5. Use this URL as your Jenkins URL in Manage Jenkins > Configure System.
		6. Update GitHub webhook payload URL to use this ngrok URL.
Note: If Jenkins is running on the cloud, ngrok is usually not needed since the cloud provider provides a public URL.

12. Summary of Key Jenkins Pipeline Commands
	• Poll SCM trigger schedule:
In pipeline triggers, you can add:

triggers {
    pollSCM('H/5 * * * *') // Poll every 5 minutes
}
