# Test Plan For Su;Go

ChangeLog
| Version | Change Date | By | Description
| --- | --- | --- | --- |
| 0.1 | Feb 25 2021 | Tyson Kaufmann | Initialization of testing plan documentation

Table of Contents:

1 [Introduction](#introduction)

1.1 [Scope](#scope)

1.1.1 [In-Scope](#in-scope)

1.1.2 [Out-of-Scope](#out-of-scope)


## Introduction

Our testing strategies for Su;Go will be to use Jest as well as the React Testing Library for the testing of the front-end as well as back-end. Automated tests will be setup with GitHub Actions. Two separate workflows will be created in order to test the back-end as well as the front-end.

### Scope

#### In-Scope
All individual developer made functions should have an associated test.

#### Out-of-Scope
None so far.

### Quality Objective
Objective of our testing:
- Bugs and issues are identified (and fixed) before changes are made to the main branch
- 