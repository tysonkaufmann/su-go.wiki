# Test Plan For Su;Go

ChangeLog
| Version | Change Date | By | Description
| --- | --- | --- | --- |
| 0.1 | Feb 25 2021 | Tyson Kaufmann + Cheng Li | Initialization of testing plan documentation
| 0.2 | Mar 26 2021 | Tyson Kaufmann | Revision
| 1.0 | April 13 2021 | Tyson Kaufmann | Final Release

Table of Contents:

- 1 [Introduction](#introduction)
- 1.1 [Scope](#scope)
- 1.1.1 [In-Scope](#in-scope)
- 1.1.2 [Out-of-Scope](#out-of-scope)
- 1.2 [Quality Objective](#quality-objective)
- 1.3 [Roles and Responsibilities](#roles-and-responsibilities)
- 2 [Test Methodology](#test-methodology)
- 2.1 [Overview](#overview)
- 2.2 [Test Levels](#test-levels)
- 2.3 [Test Completeness](#test-completeness)
- 3 [Test Deliverables](#test-deliverables)
- 4 [Resource & Environment Needs](#resource--environment-needs)
- 4.1 [Testing Tools](#testing-tools)
- 4.2 [Test Environment](#test-environment)
- 5 [Terms/Acronyms](#terms/acronyms)


## Introduction

Our testing strategies for Su;Go will be to use Jest as the main testing library for unit and integration testing. Automated tests will be set up with GitHub Actions. One workflow will be responsible for running unit and integration testing and gather code coverage metrics as well. Acceptance testing for front end interaction will be done manually with steps present on each individual user story.

For code linting - a workflow will handle running ESLint to check the main branch as well as any PR for static code errors. The code standards used with ESLint will be the JavaScript Standard format. [Info available here.](https://github.com/standard/standard)

### Scope

#### In-Scope
All individual developer made functions for back-end logic should have associated unit and integration tests.

#### Out-of-Scope
Libraries or interfaces that are not directly related to a developer task / user story / feature will not have associated tests. E.g. pre-existing database logic.

### Quality Objective
Objective of our testing:
- Bugs and issues are identified (and fixed) before changes are made to the main branch
- Ensure no static-code inefficiencies or errors
- Verify the operability of Su;Go

### Roles and Responsibilities

| Name | Net ID | GitHub username | Role
| --- | --- | --- | --- |
| Tyson Kaufmann | umkaufmt | tysonkaufmann | Team Lead
| Cheng Li | lic2 | chucklee9693 | Back-end Developer
| Harsh Patel | patelh8 | harsh071 | Front-end Developer
| Mitul Patel | patelm5 | mitul264 | Full-Stack Developer

## Test Methodology

### Overview
We use a combination of TDD and incremental testing as our testing methodology. Before a new functionality is implemented, developers are responsible for writing unit tests and integration tests for any new code to be added. The associated developer tasks are only considered complete if all new and existing tests are passed. We repeat the process when each new functionality is introduced, in order to consistently maintain a healthy codebase.

### Test Levels
- Unit Testing: Automated tests for individual functions that ensure proper exception handling of edge cases and expected functionality.
- Integration Testing: Automated testing for components to ensure proper implementation with other components and database logic.
- Acceptance Testing: Manual user testing to ensure expected functionality from front-end combined with back-end logic.

### Test Completeness
Test completeness criteria is below:
- All open bugs are fixed or have corresponding issues created
- All current tests (manual and automated) pass
- Acceptance testing for front-end components pass and are approved by the user/customer


## Test Deliverables
- Test plan
- Continuously accumulated test cases
- Test results / report
- Code coverage statistics
- Linting results / report

## Resource & Environment Needs

### Testing Tools
GitHub Actions
- Automated tests

Jest
- Testing framework

ESLint
- Linting framework

### Test Environment
Minimum hardware requirements to test:
- N/A

Additional software required for testing:
- MongoDB
- NodeJs
- ESLint

## Terms/Acronyms
List of terms or acronyms used in the project

| Term/Acronym | Definition
| --- | --- |
| API | Application Programming Interface
| UI | User Interface
| CI | Continuous Integration
| Code Coverage | Proportion of code covered by testing
| CRUD | Create, Read, Update, Delete
| TDD | Test-Driven Development
| Unit Testing | Testing for a unit (module)
| Integration Testing | Testing for behavior across modules
| Functional/non-functional Testing |  Testing of functional/non-functional aspects of a system