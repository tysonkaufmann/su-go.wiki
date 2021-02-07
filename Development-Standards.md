Below are the development standards we will be following for our project.


## Coding:
- Please follow the w3schools style guides for the following:
  - [JavaScript](https://www.w3schools.com/js/js_conventions.asp)
  - [HTML](https://www.w3schools.com/html/html5_syntax.asp)
  - [CSS](https://www.w3schools.com/css/css_syntax.asp)


## Commit messages:
- Commit message will be written in present tense
  - e.g. "Fix alignment issue with nav bar"
- [Follow the 50/72 rule](https://p5v.medium.com/what-s-with-the-50-72-rule-8a906f61f09c)
  - First line of your commit message must be a maximum of 50 characters long
  - Leave a blank line
  - Start writing your description, maximum 72 characters long per line. (description is not necessary on all commit messages - only if extra detail is needed)
- State **why** the commit is done, not what code has changed - that is what looking at the code diff is for
- If a commit needs to be done to the main branch which does not require a separate branch or pull request (such as documentation) - reference the issue in brackets as is done with pull requests
  - e.g. "(#31) Add user guide documentation"


## Branching:
- Branch names will be based off of issue number
  - e.g. issue5
- During development of features and user stories, branches will be based on the individual developer tasks
- On completion - submit a pull request
  - If conflicts are stated in the pull request - pull master into your branch to solve the conflicts and then commit the changes - the PR will be automatically updated
  - **After** pull request has been accepted - **delete the issue branch**


## Pull Requests:
- Title of the pull request should be the same as the title of the developer task or issue (not just "issue x")
  - Issue will be referenced in pull request
- Complete generated checklist tasks if applicable
- Pull requests must be reviewed and accepted by a minimum of 2 other team members before being merged into the main branch after checklist tasks are completed
- On merging a pull request:
  - Squash git commit messages
  - Commit title will follow the following standard: <PR#> <Title>
    - e.g. "(#122) Adding some tests"
