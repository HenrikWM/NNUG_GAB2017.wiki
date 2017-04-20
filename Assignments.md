## Business scenario

You are a developer tasked with integrating an existing application with Azure services. The user-facing application is a simple ASP.NET Web Application that lets users create quizes, add questions and answers, and finally take quizes. They will also be able to see the history of previous quizes with scores. This application will be published and hosted in Azure.

The customer wants the end-product to use some kind of storage in Azure, which one of the storage services is up to you. SQL Azure, Table Storage, MongoDB, DocumentDB and more will work fine.

The customer also wants you to use Logic Apps and workflows. They should be triggered after a quiz is completed. At the moment the intent is to use a workflow to create a diploma-image with the quiz-participant's name and score, and show this to the user after the quiz is completed. It's fine if the workflow takes a moment, the quiz app already has a polling mechanism in place on the final quiz-page so you only need to provide it with a URL to where the diploma will exist once it is generated. Other ideas for steps in the workflow include posting the quiz-results to social media, sending an "Congratulations!" e-mail with quiz-results or maybe posting quiz-results to a Slack-channel.

There are ideas of using Azure Functions and triggering them from the Logic App workflow. Maybe move the diploma-generation to a Function, or extend the functionality of existing workflow-steps and put those in a Function. Or implement your own idea as a Function!

### The services

The scenario consists of 4 separate services: Quiz.Web, Quiz.DataAccess, Quiz.Workflows and Quiz.Functions

#### Quiz.Web

An ASP.NET MVC Web application that handles the user interaction. A user is able to enter his/her's name, start a quiz and complete a quiz. After completing the quiz the user sees a generated diploma with his/her's name and a highscore-table.

#### Quiz.DataAccess

A persistance layer for the web application so that user data can be persisted using a database such as SQL Azure, MongoDB, DocumentDB, Table Storage etc. 

There are abstractions in `Quiz.DataAccess.Abstractions` that provide the repository interfaces, so you need add your own implementations using the storage service you choose. E.g. if you choose SQL Azure with EntityFramework then create a new class library `Quiz.DataAccess.Ef` and create your implementation-classes there. And then replace all of the InMemory-references in `Quiz.Web` with your own.

#### Quiz.Workflows

A Logic Apps project containing the workflow that will use quiz-results for diploma-generation, social media sharing etc. 

#### Quiz.Functions

An Azure Functions project for asynchronous tasks triggered by the Logic Apps workflow. Generate a diploma image, calculate high-scores etc.

### Data flow between services
![](https://github.com/HenrikWM/NNUG_GAB2017/blob/master/src/Assets/Diagrams/Diagram%20with%20data%20flow.png)

[View large version](https://github.com/HenrikWM/NNUG_GAB2017/blob/master/src/Assets/Diagrams/Diagram%20with%20data%20flow.png)

## Assignments

Tip: Make sure you are logged-in with your Azure-account in Visual Studio before you begin.

Clone the [GAB2017-repository](https://github.com/HenrikWM/NNUG_GAB2017) and checkout the `start-here` branch.
The `master` branch contains a final solution reference if you need inspiration or get stuck. It uses SQL Azure as storage service and has sample-functionality for the Logic Apps and Azure Functions.

## Assignment 1 - Deploying Quiz.Web to Azure

Take-away: You will have published the Quiz.Web ASP.NET MVC web application to Azure using Web Deploy.
Goal: Your `quizweb` app exists on http://nnug-gab2017-<your initials>-quizweb.azurewebsites.net

1. Navigate to `\src\QuizApp` and open `QuizApp.sln`. Right-click on the `Quiz.Web`-project and choose `Publish`.
2. Choose "Microsoft Azure App Service" as the publish target.
3. You should see the "App Service" window pop-up, and you should see your logged-in user in the upper-right corner.
4. Click the "New"-button to the lower-right to create a new resource group.
5. You should see the "Create App Service"-window pop-up. Enter the following details:
* Web App Name: "nnug-gab2017-<your initials>-quizweb"
* Resource group: "nnug-gab2017-<your initials>"
* App Service Plan: Click "New", enter:
** App Service Plan: "nnug-gab2017-<your initials>"
** Location: West Europe
6. Click on the "Ok"-button. Click "Create" on the "Create App Service"-window. It will create an App Service, Resource Group and App Service Plan.
7. Wait until you see the "Publish"-window. Click the "Validate connection"-button to ensure that the Azure-resources are ready. Click "Publish" to publish the web app.
8. A browser-window will open the deployed Quiz.Web-app once Web Deploy is complete.

For more details on these steps, see the [detailed guide](https://github.com/HenrikWM/NNUG_GAB2016/wiki/Publishing-to-Azure) from last year's Web Deploy guide.

Now that you have your app hosted and deployed, you can start adding Azure Services!

## Assignment 2 - Adding a storage service

Take-away: Have implemented persistence with storage service in the quiz application using an Azure service such as Azure SQL, Table Storage, MongoDB, DocumentDB etc.
Goal: Your `quizweb` app in Azure is storing quizes, questions, answers and quiz-attempts using an Azure storage service.

1. Create a new class library project in the `30 - Infrastructure` folder in Visual Studio. Its name should reflect the storage service you have chosen. E.g. `Quiz.DataAccess.Ef` if using SQL Azure with EntityFramework, or `Quiz.DataAccess.DocumentDB` if using DocumentDB.
2. Implement a similar folder-structure and class-naming as the `Quiz.DataAccess.InMemory` project for your storage implementation.
3. In the `Quiz.Web` project replace every `private readonly IQuizItemRepository _quizItemRepository = InMemoryQuizItemRepository.Instance` (or similar) with your implementation. Hint: find the controllers in `Quiz.Web.Areas.Quiz.Controllers` and `Quiz.Web.Areas.Scores.Controllers`.
4. In `Global.asax.cs`, remove `InMemoryDbConfiguration.Seed()` and replace it with your own optional Db-initialization.
5. Update the `web.config` `connectionStrings` section in `Quiz.Web` with your DB-connectionstring for a local DB-instance, or use just one that will be the same for production. If local testing looks good, try publishing the `Quiz.Web` app again and test the deployed app.

Tip: Even though Microsoft's [own documentation](https://docs.microsoft.com/en-us/aspnet/web-forms/overview/deployment/visual-studio-web-deployment/deploying-to-production) sometimes shows you Web Deploy Publish Profils with secrets (database username and password), it doesn't mean it's a good idea to check-in the Publish Profiles into a source code repository. See [](https://blog.falafel.com/keeping-secrets-with-azure-key-vault) for inspiration on how to obtain a connectionstring using Azure KeyVault. Azure KeyVault is the preferred service to store your Azure app secrets.

## Assignment 3 - Create a Logic App workflow

Take-away: Have created a Logic App workflow and configured workflow steps to run custom C#-code, do social media updates etc.
Goal: Create a Logic App workflow that generates a diploma with the quiz-participant's name and score.

xx. Create a diploma-image with user's name and score.
xx. Save it as an image and place it into a new `quizweb` Public Blob Container in your Azure Storage Account.
xx. In `web.config` in `Quiz.Web`, update the `QuizAppBlobContainerUrl` appsetting with your Blob Container Url.
xx. In the `src\QuizApp\Quiz.Web\Areas\Quiz\Views\QuizTaking\QuizCompleted.cshtml` view, make sure that the `expectedDiplomaFileUrl` will contain the correct path for the user's diploma.

## Assignment 4 - Create an Azure Function