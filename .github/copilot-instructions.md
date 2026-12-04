# Project Overview

There are two repository projects that comprise the web application for the homeowners association.  They are hosted under Azure cloud and use Microsoft technologies.  One of the projects is the frontend static web application (SWA), and the other is the backend API functions for database access, document uploads, and email notifications.  This document describes the structure, libraries, frameworks, coding standards, UI guidelines, and backend API functions.

The SWA project (GrhaWeb) is a single page application (SPA) that contains a main public page under /src, an admin page under /src/admin, and a database application page for the treasurer under /src/hoadb.  It provides public information about the homeowners association, allows users to pay their dues through paypal, allows an admin to update web information and upload documents, and provides a database for the treasurer to manage property, member, and financial records.  The web application uses cloudflare DNS for domain name resolution, and is hosted on Azure Static Web Apps.  The frontend is written using Bootstrap 5, Font Awesome 4, and JavaScript ES6+ modules.  It uses the Fetch API to call the backend API functions for database access, document uploads, and email notifications.

The backend API project (grhaWebFunctions) is a set of Azure Functions that provide endpoints for the frontend to access the database, upload documents, and send email notifications.  It uses Cosmos DB for data document storage, Azure blob storage for file uploads, and Azure Event Grid for queued processing tasks such as sending emails.  The backend API is written in C# and uses .NET 10 isolated process.

## Folder Structure for SWA Project

- `/src`: Contains the source code for the public frontend.
- `/src/admin`: Contains the source code for the admin page.
- `/src/hoadb`: Contains the source code for the database application page for the treasurer.

## Folder Structure for Backend API Project

- `/api`: Contains the source code for the backend C# Azure functions API.
- `/api/Model`: Contains the data models for the backend API.
- `/api/HoaDbCommon.cs`: Contains common code for the HOA database API.

## Libraries and Frameworks

The frontend is an azure static web SPA app written using:

-  Bootstrap 5, including tab navigation, modals, and forms.
-  Font Awesome 4 for icons.
-  JavaScript (ES6+) modules (.mjs files) running vanilla JavaScript in the browser.

The backend is written using:
- C# with Azure Functions for serverless API endpoints.
- Functions run as .NET 10 isolated process.
- Uses Azure Functions HTTP triggers for API endpoints in WebApi.cs which makes calls to functions in HoaDbCommon.cs to handle database operations, and other common processing tasks.
- Uses Azure Functions Timer triggers for scheduled tasks.
- Used Azure Event Grid for queued processing tasks such as sending emails.
- Cosmos DB for data document storage.
- Azure Blob Storage for file uploads and static content.

Local development uses:
- Azure Static Web Apps CLI for running the frontend locally.
- Azure Functions Core Tools for running the backend locally.
- Node.js and npm for package management.

## Coding Standards

- Use proper indentation (4 spaces).
- Use camelCase for variable and function names with lowercase first letter to match JavaScript conventions and JSON transformations.
- Add new functions to WebApi.cs and HoaDbCommon.cs as needed but put them at the bottom of the class in the file.
- Use async/await for asynchronous operations in C#
- Use try/catch blocks for error handling in C# but not in HoaDbCommon.cs which should throw exceptions to be caught in WebApi.cs.
- Use comments to explain complex logic and document functions.

## UI guidelines

- Responsive web design supporting mobile and desktop devices.
- Use Bootstrap 5 for layout and styling.
- Data for backend API should be fetched using the Fetch API, and passed using FormData.
- Use modals for user interactions like payments and admin actions.
- Use tabs for navigation between different sections of the application.
- Use Font Awesome 4 for icons.
- Use a consistent color scheme that matches the homeowners association branding.
