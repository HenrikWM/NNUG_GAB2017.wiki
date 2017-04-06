## Business scenario

### The services

The scenario consists of 4 separate services: Quiz.Web, Quiz.DataAccess, Quiz.Workflows and Quiz.Functions

#### Quiz.Web

An ASP.NET MVC Web application that handles the user interaction. A user is able to enter his/her's name, start a quiz and complete a quiz. After completing the quiz the user sees a generated diploma with his/her's name and a highscore-table.

#### Quiz.DataAccess

A persistance layer for the web application so that entered data can be persisted using a database such as SQL Azure, MongoDB, DocumentDB, Azure Table Storage etc.

#### Quiz.Workflows

A Logic Apps project containing the workflow for creating a diploma with the user's name, handling social media sharing etc.

#### Quiz.Functions

An Azure Functions project for background-tasks triggered by the web application and the Logic Apps workflow to do highscore-calculation, diploma-image generation etc.

## Assignment 1



## Assignment 2

## Assignment 3