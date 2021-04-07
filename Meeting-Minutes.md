(Regular team meetings every Monday and Friday at 4:00pm on team Discord)


## Jan 25 @4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Discuss potential project ideas
- Past experience with technologies / frameworks
- Confirm everyone's schedules to plan future meeting times

### Discussion:
- Everyone is available at 4:00pm Mondays and Fridays
- Everyone has experience with NodeJS and MongoDB
- Cheng, Mitul, Harsh have experience with React
- Potential project ideas should be able to follow a MERN stack given everyone is comfortable with the technologies
- Project ideas:
  - Adventure Guide
    - Web application where users can create and share routes for outdoor exercise
  - Personal Finance Budgeter
    - Web application where a user can upload financial details and help with budgeting
  - Selling Application
    - Web application where users can sell goods / services - like Kijiji
- Decided to go with the "adventure guide" application for project
- Project name will be Stand Up; Get Out (Su;Go)

### Outcomes:
- Regular meetings scheduled for 4:00pm each Monday and Friday
- Decided to pursue the "adventure guide" web application for project
- Project name chosen: Stand Up; Get Out

### Assigned Tasks:
- All:
  - Create project proposal
  - Discuss features and user stories
- Tyson:
  - Create meeting with TA


## Jan 29 @2:00pm (TA meeting (Ximing))
Scribe: Tyson Kaufmann

### Agenda:
- Propose adventure guide idea to Ximing

### Discussion:
- Project idea seems great
- Too many features listed
- Confirmation that everyone has experience in the technology stack

### Outcomes:
- Ximing liked the idea of the project
- Stated that we have too many features, and should cut some down
- Given the go-ahead on the project

## Jan 29 @4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Discuss TA meeting
- Distribute tasks to do over weekend

### Discussion:
- TA liked our project proposal, but need to reduce features
- Instead of having "adventures" - we can cut those out completely for now and focus on routes
- Since we are given the go-ahead, we should start getting our GitHub environment set up
- Tyson will set up GitHub environment
- Mitul will write and add in issues for future work items
- Harsh will set up the back-end boilerplate to build off of for the project
- Cheng will set up the front-end boilerplate to build off of for the project

### Outcomes:
- Features on project cut down for a more manageable project (removed adventures)
- Tasks distributed to each team member for the weekend

### Assigned Tasks:
- Tyson:
  - Set up GitHub environment
    - Create issue templates
    - Create milestones
    - Create Kanban automated project board
  - Add in documentation artifacts
    - Project proposal
    - Commit / coding standard
- Mitul:
  - Create and add in issues on GitHub for:
    - Features
    - User Stories
    - Developer Tasks
    - Documentation Requirements
- Harsh
  - Research and set up NodeJS + express boilerplate code
    - Create branch for issue number
    - Initialize pull request with linked issue
    - After review - squash and merge commits
- Cheng
  - Research and set up react boilerplate code
    - Create branch for issue number
    - Initialize pull request with linked issue
    - After review - squash and merge commits


## Feb 1 @4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Discuss completed tasks
- Any issues or concerns need to be raised

### Discussion:
- GitHub environment is now live
- Front-end and back-end boilerplate still needs to be merged into the main branch
- Need to create standard for commit messages (squashed commits should reference the affected issue numbers with # sign)
- Issues are being added for the 4 core features
- Had a logo custom made! (thanks Cheng!)
- Unsure if project is set up correctly (meeting required standards), should meet with TA to discuss

### Outcomes:
- Meeting created with Tanbir for Feb 2

## Feb 2 @10:00am (TA meeting (Tanbir))
Scribe: Tyson Kaufmann

### Agenda:
- Discuss project layout if it is meeting required standards
- Ask if there are any foreseen issues with project idea / planned features and functionality

### Discussion:
- Project idea was well received
- TA stated the project idea would translate well for a mobile application
- Could see to implement "mobile friendly" interface for the web application
- GitHub layout seems great - no issues with how features / user stories / dev tasks are designed
- Stated to make sure everyone on the team has at least one commit to the repo

### Outcomes:
- Project setup is on a good track, no foreseeable issues with GitHub environment

### Assigned Tasks:
- Tyson:
  - Set up meeting with Ximing for sprint evaluation

## Feb 4 @5:15pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Discuss plan for Sprint 2
- Assign issues on GitHub

### Discussion:
- User login and user profile features (issues #5 and #31) go hand-in-hand. Should focus work on those first for the sprint.
- Cheng and Mitul will focus on logic / database functionality
- Harsh will focus on front-end
- Tyson will focus on upcoming presentation + documentation

### Outcomes:
- GitHub issues distributed to all team members

### Assigned Tasks:
- Tyson:
  - Add in branching, commit, and coding standard documentation before start of next week

## Feb 19 @4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- General check-in
- How to run tests?
- Fix commit message (reference from 122 to 95)

### Discussion:
- Running Jest tests: navigate to backend and run 'npm test'
  - Make sure you do an 'npm install' first
- Marking rubric for sprint 2 - not required to do functional tests
- Should refine user stories (no user profile picture on signup)

### Outcomes:
- Fixed commit message
- Tyson to review stories / tasks and create architecture diagrams
- Cheng to finish logout dev task on weekend

## Feb 22 @4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Discussion about route completion functionality
- Testing plan for sprint 3
- What work still needs to be done

### Discussion:
- Route completion functionality does not mesh with our project vision
  - The application is not designed to track user progress, no reason to save completed routes, does not provide any value to the user
  - If this functionality is omitted, it will not affect the project in any major way
- Automated testing is now implemented (GitHub Actions) - testing plan document still needs to be created
- First draft of API diagram presented and discussed - no fundamental issues - may change message representation variables at a later date when more development has been completed
- Testing plan document reviewed
  - We already have automated tests live as well as unit tests for individual functions - will need to brainstorm integration test methods and document a plan within this document

### Outcomes:
- Agreement from all members to remove route completion from the project scope - it does not align with our project vision
- Tyson:
  - Will work on finishing up the sequence diagrams for each user story and draft/review testing plan document
  - Remove route completion related issues [(User Story: #44)](https://github.com/tysonkaufmann/su-go/issues/44)
    - Marking as "Out Of Scope" and closing
- Harsh:
  - Will work on UI and front end functionality
- Mitul:
  - Add risk tags and user story points to issues
- Cheng:
  - Create route model for user created routes issue

## Feb 25 2021 @ 4:30pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- MongoDB Atlas database issues
- Profile picture on signup
- Review of documentation (class diagram / sequence diagrams)

### Discussion:
- If 2 people run tests at the same time, they have inconsistencies since they are both using the same database. Should change it to use a local database during the beginning of the next sprint
- Harsh: User login and signup should be done tonight
- Back-end endpoints are completed
- Server responses are all in string format - (e.g. status is "200" not int 200) - should be changed at a later date 
- Add redux persistence so token is not lost on refresh
- username and timestamp are used to produce token, token is not stored on backend (yet) - thus to logout token will just need to be deleted from local user data
- username required to reset password - does not check with email yet
- Need to check for duplication of emails during signup
- Remove ability for user to change username when editing user profile
- Remove password + new password from editing user profile
- Story points were added as issue tags for easy viewing and tally-ing at end of sprint

### Outcomes:
- Tyson:
  - Finishing up initialization of testing plan with Cheng
  - Will create branch and PR to add in documentation images + update the wiki
- Harsh:
  - Finishing up front-end implementation for this sprint
- Mitul:
  - Adding user story points to issues + risk

## March 2 2021 @ 5:15pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Plan for next sprint

### Discussion:
- Issue 50
  - One route can be active per time per user
  - Traffic
    - 6h timer
    - Start button becomes End button
  - Remove distance from route object, but keep time as required component

### Outcomes:
- Tyson
  - Add acceptance criteria to user stories
  - Look into acceptance testing
    - Do we automate them? Are they text only?

## March 8 2021 @ 4:15pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Work done so far
- Any issues / confusion
- Leaflet progress

### Discussion:
- Harsh:
  - Starting on Leaflet, trying to get it working and a small example ready
- Should create custom icons for leaflet (map pointers)
- Not much progress can be made until we understand what kind of objects leaflet will be passing
  - But can start some back-end work prior to implementation (Route will just have a "mapdata" field)

### Outcomes:
- Do some experimentation with Leaflet and have a quick check-in meeting on Wednesday

## March 10 2021 @ 4:15pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Mitul taking over back-end development work
- Leaflet progress
- Technique seminar ideas
- Local MongoDB instance

### Discussion:
- Mitul spoke with Cheng - Cheng will be assisting Harsh on front-end development on this sprint as there is less back-end work to do this sprint
- Harsh working on viewing route functionality - almost done
- Cheng will look into adding a local MongoDB database so we can get rid of the Atlas connection
- Traffic data will be a collection of traffic objects to be queried which should make for a simpler implementation
- Technique seminar ideas: Verification code system or on react-leaflet

### Outcomes:
- Check out MongoDB local - how easy is it? Is it possible to have a test collection for tests so we don't interfere with regular data? Is that a good idea?
- Make issue ticket for technique seminar
- User stories need acceptance testing
- Assign people to issues

## March 12 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Traffic endpoint discussion and confirmation
  - To start a route, do we want individual endpoints for `POST` requests like `/api/routes/{routeid}/startroute` or an endpoint to handle `POST` and `DELETE` requests such as /api/routes/{routeid}/traffic
  - See issue 66 ([Start and End a route](https://github.com/tysonkaufmann/su-go/issues/66))

### Discussion:
- The specifics of the traffic endpoints do not really matter - as users are not browsing to the specific endpoints by themselves. The only thing changing endpoints would do is change the strings within the routing tables - so it is not a big issue to worry about.
  - However, it will most likely be better to remove the `DELETE` endpoints as sending a `POST` request to a delete endpoint is more common. 
  - Example:
    - `DELETE` request to `/api/routes/{routeid}` 
    - `POST` request to `/api/routes/{routeid}/delete`
    - The functionality would be identical.

### Outcomes:
- Tyson:
  - Finish fixing issues and normalize the endpoint change across all issues
  - Update API diagram
  - Create sequence diagrams for new user stories for last 2 features
  - Work on seminar PowerPoint for Tuesday 

## March 15 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- WebEx test-run for seminar (Tyson speaks while another member presents slides)

### Discussion:
- Did a run through of the presentation. Cheng will be presenting slides and Tyson will be speaking. Our test run was finished on time. 

## March 19 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Traffic endpoints and how to handle objects

### Discussion:
- Filter functionality will be added to front end, no need to make an additional API call. Closing issue [#81](https://github.com/tysonkaufmann/su-go/issues/81).
- Distance has been removed from route info - possibly see if a plugin exists to get a distance between two points, and add distance between all points in the polyline. (Most likely a sprint 4 task if we want to add that functionality)
- Getting traffic for a route has an endpoint. Could pose performance issues at a later date. Possibly see to refactor and change how objects are stored/retrieved come sprint 4.
- Back-end api endpoints are pretty much finished, most work left is on the front-end.

### Outcomes:
- Closed issue [#81](https://github.com/tysonkaufmann/su-go/issues/81) (not applicable anymore)

## March 22 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- General check-in for last week of sprint / work remaining
- Sequence diagram walkthrough for sprint 3 user stories
- Overview of remaining issues

### Discussion:
- Cheng got heatmap plugin working!
- Front-end still needs to be connected to the back-end. Work on this will be happening after Tuesday
- Filter and sort functionality still need to be implemented

### Outcomes:
- This week will be focused on finalizing the front-end functionality and connecting it to the back-end

## March 24 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- General check-in for last week of sprint / work remaining

### Discussion:
- Cheng & Harsh
  - Working on start and end route endpoints
  - Sort functionality
  - Work is on track for being completed by tomorrow
- Future work idea: Auto-calculate distance and time based on route type (walking has a set speed, cycling has a set speed, etc.)
  - There should be a plugin that exists which can calculate distance based on two co-ordinates 

## March 25 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- General check-in for end of sprint 3 work / issues

### Discussion:
- Final work has been completed (see PR [#111](https://github.com/tysonkaufmann/su-go/pull/111))
- All core features / functionality working as intended
- Ideas for Sprint 4
  - Refactor to add clicking route marker to get details functionality
  - Need to separate testing database from user database
  - Change default co-ordinate setting to north America rather than the default (near Africa)
    - Will minimize time to go to the users current location
  - Voting system for routes

## March 26 2021 @ 2:00pm (Sprint 3 evaluation)
Scribe: Tyson Kaufmann

### Discussion:
- No issues with work so far, got a thumbs up for work completed / testing suite / plans for sprint 4
- Need to double-check we have integration testing for sprint 4
  - We do have integration tests, but they are ran alongside unit tests
  - Should separate unit and integration tests into separate workflows

## March 26 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- Sprint 4 prep

### Discussion:
- Sprint 4 objectives - priority in descending order
  - Refactor map container and implement marker clicking to retrieve route information
  - Refactor tests to not use existing data within the database
  - Automatically get distance from marker points when creating a route
  - Create sticky header when user starts route - indicating time left and easy access to go to route
  - Implement a voting system for routes (feature)
  - Implement on-click marker dragging when creating a route
  - Implement title searching using existing search box within landing page and route page (currently not in use)
  - Custom image uploading for user profile pictures and routes

## March 31 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- General check-in

### Discussion:
- Cheng has refactored the map container to allow route details to be gathered on marker click
- Functions exist to get distance - don't need to use a plugin
- Separate unit tests and integration tests into different workflows
- Start on release documentation

## April 5 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- General check-in

### Discussion:
- Cheng
  - Finished countdown timer ([Issue #121](https://github.com/tysonkaufmann/su-go/issues/121))
  - Has most of voting system implemented for front-end. Will finish rest of dev tasks by end of day today
  - PR will bundle both of these issues together
- Harsh
  - Implemented route distance calculation functionality ([PR #127](https://github.com/tysonkaufmann/su-go/pull/127))
  - Fixed marker draggable issue ([PR #126](https://github.com/tysonkaufmann/su-go/pull/126))
- Mitul
  - Finished back-end system to implement voting functionality ([PR #123](https://github.com/tysonkaufmann/su-go/pull/123))
  - Refactored tests to not use existing data (tests will run on fresh database) (same PR as above)

## April 7 2021 @ 4:00pm (team meeting)
Scribe: Tyson Kaufmann

### Agenda:
- General check-in
- Project release documentation
- Static analysis tools

### Discussion:
- All functionality for final release is complete
  - Should remove search bar - is unused
- Peer programming with Harsh
  - Setting up eslint
  - Ran into configuration issues, draft PR is failing
  - Will continue with fixes for the linter tomorrow