https://docs.microsoft.com/en-us/azure/devops/pipelines/get-started/key-pipelines-concepts?view=azure-devops

Key concepts overview

What are Azure Pipelines tasks?
In Azure Pipelines, a task is a packaged script or procedure that's been abstracted with a set of inputs.

Here's an example that uses the DotNetCoreCLI@2 task to build a C# project that targets .NET Core:

task: DotNetCoreCLI@2
  displayName: 'Build the project'
  inputs:
    command: 'build'
    arguments: '--no-restore --configuration Release'
    projects: '**/*.csproj'

Let's break this task down a bit more:

The DotNetCoreCLI@2 task maps to the dotnet command.
displayName defines the task name that's shown in the user interface. You'll see this in action soon.
inputs defines arguments that are passed to the command.
command specifies to run the dotnet build subcommand.
arguments specifies additional arguments to pass to the command.
projects specifies which projects to build. This example uses the wildcard pattern **/*.csproj. Both ** and *.csproj are examples of what are called glob patterns. The ** part specifies to search the current directory and all child directories. The *.csproj part specifies any .csproj file. Wildcards let you act on multiple files without specifying each one. If you need to act on a specific file only, you can specify that file instead of using wildcards.

"@" in the command refers to the version of the task.

https://docs.microsoft.com/en-gb/learn/modules/create-a-build-pipeline/4-plan-build-tasks

## How are tasks used in a pipeline?

To add tasks to a pipeline you can drag and drop each task and configure as per your requirement.
or
A YAML file. YAML is a compact format that makes it easy to structure the kind of data that's in configuration files. You typically maintain this YAML file directly with your application's source code.
Visual Studio code can be used to build a YAML file.

_Below is the list of all the tasks using different tools listed:_
_https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/?view=azure-devops_

key concepts graphic

A trigger tells a Pipeline to run. This could be a push to a repository.
A pipeline is made up of one or more stages. A pipeline can deploy to one or more environments.
A stage is a way of organizing jobs in a pipeline and each stage can have one or more jobs.
Each job runs on one agent. A job can also be agentless.
Each agent runs a job that contains one or more steps.
A step can be a task or script and is the smallest building block of a pipeline.
A task is a pre-packaged script that performs an action, such as invoking a REST API or publishing a build artifact.
An artifact is a collection of files or packages published by a run.![](https://docs.microsoft.com/en-us/azure/devops/pipelines/get-started/media/key-concepts-overview.svg?view=azure-devops).

Task Types:
https://docs.microsoft.com/en-us/azure/devops/pipelines/process/tasks?view=azure-devops&tabs=yaml
A task is a building block for defining automation in a pipeline.  A task is simply a packaged script or procedure that has been abstracted with a set of inputs.

In YAML pipelines, you refer to tasks by name. If a name matches both an in-box task and a custom task, the in-box task will take precedence. You can use a fully-qualified name for the custom task to avoid this risk:

YAML

Steps:
- task: myPublisherId.myExtensionId.myContributionId.myTaskName@1
In Yaml when you use '@' it is used to represent a major version. And a number next to it tells which version is getting released.

Task Control Options:
We can control the steps in the task by adding 'Keys' in the task section. example(https://docs.microsoft.com/en-us/azure/devops/pipelines/process/tasks?view=azure-devops&tabs=yaml#task-control-options) 
- task: string  # reference to a task and version, e.g. "VSBuild@1"
  condition: expression     # see below
  continueOnError: boolean  # 'true' if future steps should run even if this step fails; defaults to 'false'
  enabled: boolean          # whether or not to run this step; defaults to 'true'
  timeoutInMinutes: number  # how long to wait before timing out the task
  target: string            # 'host' or the name of a container resource to target


Types of Jobs and syntax in Yaml:
https://docs.microsoft.com/en-us/azure/devops/pipelines/process/phases?view=azure-devops&tabs=yaml

Script command	Azure Pipelines task
npm install	Npm@1
node-sass	CmdLine@2
gulp	gulp@1
echo `date`	CmdLine@2
dotnet restore	DotNetCoreCLI@2
dotnet build	DotNetCoreCLI@2
dotnet publish	DotNetCoreCLI@2
There's no built-in task type that runs node-sass or prints the date to a file. For those, Mara uses the CmdLine@2 task, which lets her run any command that she wants.

_A build task can compile source code, run unit tests, deploy an application to a staging environment, and more._

## Exercise - Create the pipeline
When you create a pipeline, the process prompts you for your YAML file. The project doesn't have this file yet. Based on the selections and project type 
below Yaml file is created for you.

In Azure DevOps, go to your project.

Select Pipelines, either from the project page or from the left pane.

Select Create Pipeline.

On the Connect tab, select GitHub.

When prompted, enter your GitHub credentials.

On the Select tab, select your mslearn-tailspin-spacegame-web repository.

You might be redirected to GitHub to install the Azure Pipelines app. If so, scroll to the bottom and select Approve and install.
On the Review tab, select Save and run. Then select Save and run a second time to commit your changes to GitHub and start the build.

Once you have a pipeline, you can add tasks to this pipeline
https://docs.microsoft.com/en-gb/learn/modules/create-a-build-pipeline/6-create-the-pipeline

Remember that you're working from the master branch. You'll now create a branch named build-pipeline to hold your work. The branch gives you a place to experiment and get your build working completely without affecting the rest of the team.

You can add build tasks to azure-pipelines.yml directly from Azure Pipelines. Azure Pipelines will commit your changes directly to your branch. But here you'll modify azure-pipelines.yml locally and push, or upload, your changes to GitHub. Doing it this way lets you practice your Git skills. Watch the pipeline automatically build the application when you push up changes.
In practice, you might add build tasks one at a time, push up your changes, and watch the build run. Here, you'll add all the build tasks we identified earlier at one time.

1. git pull origin master - get the latest code from github, this checkout includes your yaml file.
2. git checkout -b build-pipeline - to create a new branch named build-pipeline.
3. 

