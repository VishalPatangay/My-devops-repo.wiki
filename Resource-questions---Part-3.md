Implement devops development program
1. To configure a VM as a azure automation state configuration you need to run the

Register-AzureRmAutomationDSCNode cmdlet.

2. You have AKS cluster and you want to configure Helm and Tiller what 3 commands do you use in sequence:
1. **kubectl create **
syntax: kubectl create -f rbac-config.yaml
serviceaccount "tiller" created
Clusterrolebinding "tiller" created
2. **Helm init**-service-account tiller - to deploy a basic tiller in AKS cluster.
3. **Helm install** - to install Helm with charts, specify the name of the chart to install.

3. To continuously monitor the org's code base you recommend SonarCloud Analysis. To have this use the Azure devops extension for SonarCloud.
4. Octopus tentacle - for integration of projects with on-premises dependency management, git, Azure server artifacts.
5. Merge strategy to consolidate commit histories and merge the changes into a single commit use **squash merge**.


