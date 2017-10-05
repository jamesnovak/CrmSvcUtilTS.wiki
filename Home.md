# Welcome to the TypeScript Helper Class Utility wiki! #

## Overview
TypeScript Helper Class Utility (TS Helper) XrmToolbox plugin is intended to help developers generate TypeScript code to assist with CRM form and Web Resource scripting. We took a page out of the CRMSVCUTIL playbook, providing a method to generate TypeScript objects based on entities within your solution.  While the CRMSVCUTIL Naming Provider extensions allow overriding the output via hooks into the code generation process, we are provide a very simple templating tool to generate your TypeScript objects.

## The Template
The initial release of the TS Helper includes a template TypeScript leveraging the Angular framework with a focus on simplifying CRM WebAPI calls using generated entity script objects.  This template was originally developed by Brendon Colburn (<https://github.com/brendon-colburn>) as part of his work with MCS on several different projects. The goal was to provide a standard method for calling the WebAPI while providing some "strongly typed" objects in script, wrapped up in the magic of TypeScript!  On our current project, we have extended this template to address a few issues, streamline the generated objects, and provide a few more utility methods.


