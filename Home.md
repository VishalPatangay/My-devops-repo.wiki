Welcome to the My-devops-repo wiki!


https://docs.microsoft.com/en-us/azure/devops/pipelines/create-first-pipeline-cli?view=azure-devops&tabs=browser

Create a new folder locally and fork a project from Git to the local folder

1. add azuredevops extension with CLI
az extension add --name azure-devops

2. az devops configure current organization and project
az devops configure --defaults organization=https://dev.azure.com/vishalpat2004 project=NewDevopsProject-Test

3. Fork the project on the git to your local folder

4. Add a pipeline to your project

az pipelines create --name "First-Java.CI" --repository "gitProject" --repository-type github --branch master


//Create a new web project locally

C://Users/Visha/Source/Repos/azops_1

1. Create a newe solution file from cmd
dotnet new sln -n MyApp

2. Create a new Web project
dotnet new mvc -n MyApp.web

3. Create a new Test project
dotnet new mstest -n MyApp.Test


4. Now add the reference to your solution:

dotnet sln add MyApp.Web\myapp.web.csproj
dotnet sln add MyApp.Test\myapp.Test.csproj

The above will add the myappweb and myapp test projects to our solution. check in visual studio code now.


5. You can open visual studio code:
code .

6. Now initiate git in the same directory.
git init ---- creates an empty folder (.git) in the same folder where your source code proj is present.

C:\Users\visha\Source\Repos\azops_1\Git

7. Build your solution  now

command: dotnet build MyApp.sln


8. Now run your web application(you may need to change to the directory where your webapp file is present)

C:\Users\visha\Source\Repos\azops_1\MyApp.web\

dotnet run MyApp.web

when you say run here, the web server has initialised and it lists down the port where it is listening
something like 

now listening on https://localhost:5001
open a webbrowser and type this in url you will see the website opening.

9. How to know the git status

C:\Users\visha\Source\Repos\azops_1\MyApp.web>git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ../Git/
        ../MyApp.Test/
        ../MyApp.sln
        ./

nothing added to commit but untracked files present (use "git add" to track)

It tells us which branch we are in with no commits yet to Git.

10. Add the project to staging using git add command.
git add .

11. Now commit your files to Git repository
git commit -m "Init"


12. Create a new branch
git branch -l - will give the list of all branches for this solution

git branch myfeature- creates a new branch

13. To Checkout(switch) the new branch created
git checkout myfeature

14. Merge your branch to Master
step 1: checkout master - git checkout master
Step 2: git merge myfeature
step 3: git log -v --graph to view the evolution of the changes.