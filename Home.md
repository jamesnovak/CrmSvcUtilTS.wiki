# Welcome to the TypeScript Helper Class Utility wiki! #

## Overview
TypeScript Helper Class Utility (TS Helper) XrmToolbox plugin is intended to help developers generate TypeScript code to assist with CRM form and Web Resource scripting. We took a page out of the CRMSVCUTIL playbook, providing a method to generate TypeScript objects based on entities within your solution.  While the CRMSVCUTIL Naming Provider extensions allow overriding the output via hooks into the code generation process, we are provide a very simple templating tool to generate your TypeScript objects.

## Angular Template
The initial release of the TS Helper includes a template TypeScript leveraging the Angular framework with a focus on simplifying CRM WebAPI calls using generated entity script objects.  This template was originally developed by Brendon Colburn (<https://github.com/brendon-colburn>) for his work at Microsoft Consulting Services (MCS) on various xRM projects. Bendon's goal was to provide a standard method CRM WebAPI calls using "strongly typed" script objects, wrapped up in the magic of TypeScript!  On our current project, we have extended this template to address a few issues, streamline the generated objects, and provide a few more utility methods.  

Another reason for using this model is to ensure we have all related resources loaded at the time we invoke our scripts.  With the async model used by the CRM forms rendering engine, resource loading could be problematic.

The Angular based template consists of 3 main files: 
* index.html - HTML web resource that loads and references the script resources, provides Angular app and controller elements, and provides any UI elements if required.
* app.ts/app.js - script web resource that provides the main business logic behind the solution, such as form scripts, WebAPI calls, or additional UI elements.
* Xrm.ts/Xrm.js - script web resource that provides the baseline methods for the WebAPI calls, helper utilities, and the generated script objects used by the app.ts and the WebAPI calls.  This relates roughly to the CRMSVCUTIL output used by CRM Plugins, Workflow activities, etc.

Using this solution is straightforward: include the index.html web resource on your entity form... and that's it!
