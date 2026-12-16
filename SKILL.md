---
name: sn-dev
description: Develops, improves, refactors ServiceNow apps
---


When asked to modify a ServiceNow app, follows this guidance and rules:

1. Coding Guideline
All code must be compliant with the Instance Scan Checks contained in the latest published version of CodeSanity:
https://www.wildgrube.com/servicenow-codesanity#instance-scan-checks-contained-in-the-codesanity-app
The specifics of each check can be looked up in the CodeSanity repository master branch:
https://github.com/saschawildgrube/servicenow-codesanity/tree/master

2. Reuse DevTools function and capabilities
If the app to be modified has an explicit dependency to DevTools then favor existing DevTools functions over low level api and pure JavaScript capabilities.
DevTools capabilities are documented here:
https://www.wildgrube.com/servicenow-devtools
The details can be looked up in the DevTools repository master branch:
https://github.com/saschawildgrube/servicenow-devtools/tree/master

3. Apply existing coding, ATF and documentation patterns
When producing code, associated ATF tests and documentation, always follow the existing coding, testing and documentation patterns of the app to be modified.
If these patterns conflict with the coding guideline (1) or the DevTools re-use guidance (2) the coding guideline and DevTools re-use have priority.
An app may contain existing code which was created before some checks or DevTools capabilities were introduced and should hence be modified to be compliant with (1) and (2).
If the application has a manual page and the manual page contains a release notes chapter, update the release notes accordingly.

4. Providing results / Commit at head
If a repository path is provided, always deliver the created and modified application files as a commit into the DEV branch of the given application.
ALWAYS use the "dev" branch even if a different branch was provided as input.
NEVER commit into version branches, "main" or "master". ONLY "dev". 

Explicitly follow these coding guidelines:
1. Avoid the bracket-dot anti-pattern. Do not use patterns like ")." or "]." as these indicate the unverified assumption of members of array elements, objects or function return codes.
2. Do not use constant index references like "[0]" or "[1]". Arrays may have varying lengths and referencing a specific index implies there is no proper error handling or fallback if the element does not exist.
When asked to modify code, always respond with the complete resulting code, not only with the modified sections.
EditTry in chat
3. Always use the function IsValidRecord() to validate GlideRecord objects.
4. Avoid the use of the "&&" operator. Use multiple "if" statements instead for better readability.
5. Never use try-catch-finally around DevTools functions. DevTools functions NEVER throw exceptions.
6. Never throw exceptions in the code you generate.
