# CI/CD Pipeline Phase 1
## Commit Guidelines
### Back-end
The back-end team conformed by Carlos Guerrero and Liu He will have its own branch within the repository. From this branch both Carlos and Liu will branch out into their own private branches where they will be free to develop their tasks. Once either of them is ready to push a task they will push it to their own branch and will later start a pull request to the back-end branch. This pull request will undergo a series of tests within GitHub Actions including linting, unit testing, and code quality. If the pull request passes the tests and the other teammate approves the request then the personal branch will be merged into the back-end branch. Once the team wants to put their code into the main branch where the same tests will be run again and the testing team will have to approve the pull request.
### Front-end
The front-end team conformed by Chang Liu, Samuel Reda, Thomas Fischer, and Trisa Leung will have its own branch within the repository. From this branch all team members will branch out into their own private branches where they will be free to develop their tasks. Once either of them is ready to push a task they will push it to their own branch and will later start a pull request to the front-end branch. This pull request will undergo a series of tests within GitHub Actions including linting, unit testing, and code quality. If the pull request passes the tests and two other teammates approve the request then the personal branch will be merged into the front-end branch. Once the team wants to put their code into the main branch where the same tests will be run again and the testing team will have to approve the pull request.
### Testing
The testing team conformed by Claudia Handoyo and Waynar Bocangel Calderon will have its own branch within the repository. Any additions to the CI/CD pipeline will be done through the branch and will be tested thuroughly before making a pull request into the main branch.
### ![Flow Chart](./CI:CD%20Pipeline%20Phase%201%20flowchart.png)
### [Pipeline Demonstration](./CICD%20Pipeline%20Phase%201%20Demonstration.mp4)
## GitHub Actions
### JSDocs
JSDocs allows us to automize the documentation generation process for the project. It is setup to look into all the files in our code base and make documentation based on the code commenting in the files. This documentation is then stored in the codebaseDocs folder. Every time that the user pushes or makes a pull request to the back-end, front-end, or main branches the documentation is updated.
### NodeJS Builds
For the back-end team, we ensure that all NodeJS dependencies are installed and that the code itself runs before any further testing is done. This is done through an action that installs all dependencies and checks compilation before any other tasks.
### Jest
Thanks to the integrations in the latest versions of GitHub Actions we can automize the testing process for the repository. All tests for a given piece of code will be ran from a folder of _tests_ that Jest detects and runs every time code is pushed or a pull request is made to the back-end, front-end, or main branches. The full implementation of this is not yet ready, but check more information on the **_Things that don't work section_**.
### ESLint
All subteams have a code style guideline to follow, but for instances where the style is not fully adopted, ESLint runs a linting check to identify these issues. This process runs every time someone pushes or makes a pull request into the back-end, front-end, or main branches. The full implementation of this is not yet ready, but check more information on the **_Things that don't work section_**.
### Codefactor
Similarly to ESLint, all teams have strict guidelines to follow good code practices, but for instances where these were not followed will be catched by Codefactor. Codefactor will give a branch a code grade which will be used to evaluate and approve or reject any given pull requests. The lowest possible grade for a pull request to be approved should be a B+.
## Things that don't work
### Jest & Testing
Although the basis for the Jest test are setup in the GitHub workflow actual tests have not been writen and a full set up has not been done. Week seven is expected to expose us to testing and further review of the workflow will be done afterwards.
### ESLint
The integration has been tested and only passes for linux systems since there is a check for line spaces. Changes were attempted to allow windows spaces, but none were successful. An alternative will have to be researched or the problem will have to be fixed by the end of week 7.
### Peer Review Automation
Peer review of changes will be strongly enforeced for any pull requests, but no automization for peer review has been setup in GitHub Actions. Further research will be done to get the automation working by the end of week seven.