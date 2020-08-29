Design a devops Strategy

1. Technical debt can be reduced by reducing the **code complexity**.

https://dzone.com/articles/fight-through-the-pain-how-to-deal-with-technical
the term technical debt refers to the cumulative result of postponing work and cutting corners in software development.

2. **Microsoft Teams** helps as a Communication channel - ability to isolate members of different Teams, Avaialble on windows, mac, IOS, 
   Ability to add external contractors, integrate directly with devops. Slack also is the right option.

3. If your project users TFS and you want to migrate to Azure Devops preserving the dates of the TFS change sets, preserve the change dates of the work items, minimize migration effort, Migrate TFS artifacts. On the TFS server you will:
Upgrade TFS to the most recent RTM release - so that it is as close to the Azure devops version as possible.
and use the TFS database import service in Azure.

4. YOu need to increase the security of your teams development process, we use 
* 1. Static code analysis for Continuous Integration
* 2. Threat Modeling for pull requests
* 3. Penetration testing for Continous Delivery

5. During code review if you see many issues with code like unused variables, empty catch blocks, to recommend a better solution
**In Maven build task, select Run PMD**.  PMD is a source code analyser used to find unused variables, empty catch blocks, unnecessary object creation etc.

6. Which project metrics will you use in azure dashboards:
**Leadtime:** The elapsed time from the creation of the work items to their completion.
Cycle Time: The elapsed time to complete work item once they are active.
Remaining Work: Burn Down

7. When developers introduce open source libraries it may cause an issue with the licenses, how to detect any such anamolies in a build pipeline
**Use Whitesource Bolt**. This is a open source security management solution designed specifically for azure devops.
https://www.azuredevopslabs.com/labs/vstsextend/whitesource/

8. If you have a bitbucket for Git based source control and is protected by firewall which blocks Internet Traffic, you plan to have azure devops for projects. How do you integrate bit bucket and azure devops? 
A self hosted agent and External Git connection is required.

Ref: https://docs.microsoft.com/en-us/azure/devops/pipelines/repos/pipeline-options-for-git?view=azure-devops

9. To make a custom package available to all the developers centrally managed and is with the latest version.
Solution: 
Publish the package to the feed - We can publish, pack and push the built project to our Nuget project.
 
Create a new feed - By using NuGet package feed with in devops, u will be able to distribute your packages in your organization with ease. 
 
Add the package URL to NuGet package manager - Consume your private Nuget Feed - Go to packages area in Axzure devops - select your feed and hit "Connect your feed". 
https://medium.com/medialesson/get-started-with-private-nuget-feeds-in-azure-devops-8c7b5f022a68 

10. You store source code in a Git repository in Azure devops. If you are using a third party Continuous Integration tool to manage builds then Azure devops authorises the toll authentication using Personal Access Token(PAT). Using PAT you can connect to Azure without using Username and password.

https://docs.microsoft.com/en-us/azure/devops/repos/git/auth-overview?view=azure-devops

11.  If you have to manage the user management process(ever increasing team needs) except for **Procurement of Licenses**, most of the other tasks can be automated.

12. You are developing Multi Tier application and using Azure web services as front end and 
