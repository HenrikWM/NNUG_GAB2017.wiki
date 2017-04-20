## Business scenario

### The services

The scenario consists of 4 separate services: Quiz.Web, Quiz.DataAccess, Quiz.Workflows and Quiz.Functions

#### Quiz.Web

An ASP.NET MVC Web application that handles the user interaction. A user is able to enter his/her's name, start a quiz and complete a quiz. After completing the quiz the user sees a generated diploma with his/her's name and a highscore-table.

#### Quiz.DataAccess

A persistance layer for the web application so that user data can be persisted using a database such as SQL Azure, MongoDB, DocumentDB, Azure Table Storage etc.

#### Quiz.Workflows

A Logic Apps project containing the workflow for creating a diploma with the user's name and handling social media sharing.

#### Quiz.Functions

An Azure Functions project for asynchronous tasks triggered by the Logic Apps workflow to generate a diploma image and to calculate high-scores.

### Data flow between services

### Data flow between services
![](https://github.com/HenrikWM/NNUG_GAB2017/blob/master/src/Assets/Diagrams/Diagram%20with%20data%20flow.png)

[View large version](https://github.com/HenrikWM/NNUG_GAB2017/blob/master/src/Assets/Diagrams/Diagram%20with%20data%20flow.png)

## Assignment 1 - Deploy to Azure

## Assignment 2

## Assignment 3