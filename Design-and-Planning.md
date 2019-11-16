# Design and Planning

![logo](https://user-images.githubusercontent.com/17061663/66859120-a0fc5d00-efc5-11e9-97b7-bc0cc60c5781.png)

### Revision History
```
Rev. 1.0 2019-10-15 - Initial version
Rev. 1.1 2019-10-17 - (1) Add whole document structure (2) Complete REST API and Model (3) Add several components
Rev. 1.2 2019-10-17 - Add profile, review(list), loan(list) components
Rev. 1.3 2019-10-17 - (1) Change loan(list) into completed-loan(list) (2) Add loan(list), create-loan, loan-information components
Rev. 1.4 2019-10-17 - Add revision history
Rev. 1.5 2019-10-18 - Add frontend relations img
Rev. 1.6 2019-10-18 - (1) Modify frontend relations img (2) Update revision history
Rev. 1.7 2019-10-18 - Add implementation plan
Rev. 1.8 2019-10-18 - Add view image and explanation
Rev. 1.9 2019-10-19 - Fix typos in Model description
Rev. 1.10 2019-10-19 - Added system architecture and testing plan
Rev. 2.0 2019-11-2 - Fix RESTful API list
Rev. 3.0 2019-11-16 - Fix RESTful API list (add 'account/user')
```

----



# System Architecture

![sysarch.svg](https://i.imgur.com/yQNyoKb.png)

Our system architecture consists of two major pieces, the **frontend** and the **backend**.

The **backend** exposes only a RESTful API, where clients may send requests to access and modify the underlying database. The API exposed by the backend and the concrete structure of the model is described later in this document. The actual user requests may be forwarded by a reverse proxy from a more robust HTTP server appliation, such as nginx.

The **frontend** will be implemented with React to create a SPA. The user will access the application through their browser, and whenever the application requires information from the backend or otherwise needs to update it (for instance, checking the user credentials or retrieving the list of loans. Overall, the user interface and the logic will be organized into components, each with their own state. The components may send requests to the backend on behalf of the user in order to implement their functionality, and the user may navigate between the different screens and the components.

Ensuring the security of the application will be a shared responsibility between both the frontend and the backend, where the backend will provide the CSRF tokens and the frontend needs to ensure that these tokens are sent in subsequent requests. Also, validating user input will be done at both ends, at the frontend to provide instant user feedback, but also at the backend to ensure actual security.

# Model

![스크린샷 2019-10-17 오전 2 10 03](https://user-images.githubusercontent.com/17061663/66942097-40cbf080-f083-11e9-85d3-e260c54e7e39.png)

The diagram above shows the specific fields in each table and the reference relations. `1` and `*` right beside the field names are the symbols representing the entity relations. For example, if the endpoints of a connecting line each have `1` and `*`, it means that it is a 1:N relation. In the same manner, a mapping between `1` and `1` is 1:1 relation. All of these models will be implemented in `models.py` of Django framework.





# View

![req](https://user-images.githubusercontent.com/17061663/66247985-63453c00-e75c-11e9-9443-20e6f8b0b78a.jpeg)

1. Index page(`/`)  
   - before login
     - click 'login' button leading to sign in page
     - click 'join us' button leading to sign up page
     - click github icon leading to github repository
   - after login
     - click '(username)' button leading to profile page
     - open side navigation for searching users
       - search user by user id and view
     - view list of loans the user participate in
     - click a loan list item to view detailed information
       - list of participants and their payments are shown
       - if the loan is completed, statistics of payments are shown
     - click '+' button to open a loan-create sheet
       - add participants by clicking 'add a user' button
       - write deadline of the repay
       - set additional options of the loan

2. Login page(`/login`)
   - sign in page
     - write ID and password
     - click 'login' button with valid ID and password leading to index page(after login)
     - click 'register' button leading to sign up page
   - sign up page
     - write information for register
     - click 'submit' button to register
   
3. Profile page(`/profile`)
   - view and change personal information
   - check user's credit rating and charge
   - view completed loans that the user participated in
     - can filter loans by date
   - view other people's review about the user
     - can filter positive/negative reviews


# Design Details
## Frontend Design

<img width="960" alt="component_table_ver7" src="https://user-images.githubusercontent.com/42795430/66965062-6244d080-f0b3-11e9-88d5-ede272ed4d98.png">

The diagram above shows an overview of the component structure. The details will be followed below.

### Frontend Components

#### (1) demo-index
- checkAuth: By Django API, check user authentication
- onClickSignup: Redirect to signup page.

#### (2) signin
- onClickSubmit: Call Django signin API. After authentication, redirect to the main-index page.
- onClickSignup: Redirect to signup page.

#### (3) signup
- onClickSubmit: Call Django signup API. After
- onClickSignin

#### (4) profile
- onClickEdit: convert to edit mode  
- onClickEditSubmit: call user information upload api and back to view mode 
- onClickEditCancel: no change and back to view mode 
- onClickCharge: pop up charge window and call deposit api, and update deposit 
- checkUser: show my page or other users’ profile page depending on user id 

#### (5) review
- getReview: call get a review api and show information (e.g. comment, time, rating) 

#### (6) review-list 
- onClickReview: pop up window and show the specific clicked review 
- onClickFilter: get user_id’s all review list and filter it by positive or negative 
- onCheckFilterOption: update selected box interactively when user selects one of the two check-box option (positive or negative) 
- onClickFilter: call filter function and show review list by selected option 

#### (7) completed-loan 
- getLoan: call get a loan api and show information (e.g. members, position, data, average rating)

#### (8) completed-loan-list 
- onClickLoan: pop up window and show the specific clicked loan 
- onSelectSearchOption: expand select option and update selected box interactively when user clicks specific date 
- onClickSearch: filter loan list by period 
- onClickDelete: hide the loan on the level of interface 

#### (9) loan-list 
- onClickCreateLoan: show the loan-create page on the right side of the screen 

#### (10) loan
- getLoan: call get a loan api and show information (members, money status, date status) 
- onClickShowLoanInfo: show detailed information of a loan on the right side of the screen

#### (11) create-loan
- onClickAddUser: add a user slot for who participated the loan
- onClickRegisterLoan: register a loan

 #### (12) loan-information
- getLoan: call get a loan api and show detailed information

### Frontend Subcomponents

#### (1) header
- onClickLogo: Check authentication by Django API, If authenticated, redirect to main-index page. Else, redirect to demo-index page.
- onClickSignin: Redirect to signin page
- onClickSignout: Call Django signout API. After logout, redirect to demo-index page.
- onClickUsername: Redirect to mypage.

#### (2) footer
- onClickContact: Link to github link (or Contact page. TBD)

#### (3) side-navigation
- onChangeSearchBar
- onClickSearchButton

#### (4) user-entry
- getFavorite: get and show all of the favorite user entries of the currently authenticated user to the drop-down box
- getAllUsers: get user list and filter it by the user-typed letter
- addFavorite: when user click the star of a user entry(add favorite button), then add that user to the favorite list of the currently authenticated user.
- getTransaction: get the list of currently authenticated user's transaction list, and show the top-5 of them to the drop-down box


### Frontend Relations

![components_relations](https://user-images.githubusercontent.com/25783415/67034454-ae931d80-f152-11e9-9903-e72cc8e11d33.png)






## Backend Design

### REST API

<img width="933" alt="스크린샷 2019-11-16 오후 2 32 12" src="https://user-images.githubusercontent.com/17061663/68988693-b1328100-087e-11ea-8c56-75d546d5f080.png">

The diagram above shows the whole API list of the service. All of the Django models will be made before the sprint#4, and we will make the Django views function that provides API to frontend when we make the corresponding pages.


# Implementation Plan

Since we wrote user stories classifying functions of the service, implementation plan is based on the user stories.
It is largely divided into three parts; Account part about user’s account information, Loan part related to making and managing loans, and Credit part about credit evaluation between users.
If tasks until Sprint 4 completes the basic structure, then Sprint 5 completes the basic specification, and Sprint 6 adds important additional features to complete development.  
The diagram below shows what we have to implement, dependency among tasks, and which task will we carry out on each sprints. 

<img width="1063" alt="implementation plan" src="https://user-images.githubusercontent.com/42795430/67028060-a8e30b00-f145-11e9-9d63-73760841a396.png">

The detailed plan for each implementation phase is as follows.

| Part | Feature | Difficulty | Time(Days) | Sprint | Asignee | Challenge |
| ---- | ------- | ---------- | ---------- | ------ | ------- | --------- |
| Account | registering the service | 1 | 1 | 2 | None | 
| Loan | registering a loan | 4 | 3 | 3 | None |
| Loan | viewing ongoing loans | 3 | 2 | 3 | None |
| Loan | confirming payback completions | 5 | 5 | 3 | None | bidirectional network |
| Credit | checking my credit | 1 | 1 | 4 | None |
| Credit | rating other people's credit | 2 | 2 | 4 | None |
| Loan | viewing completed loans | 2 | 1 | 5 | None |
| Credit | checking other people's credit | 1 | 1 | 5 | None |
| Account | writing/changing additional personal information | 3 | 1 | 6 | None | uploading photo |
| Loan | sending notification | 4 | 3 | 6 | None | server notification


# Testing Plan

We shall employ many levels of the testing pyramid in order to ensure the correct function of our application and for rapid development.

## Frontend

The frontend will have each component and each minor functionality of each component unit tested, in order to ensure that the features we have added work correctly and in order to rapidly detect regressions. In order to be able to do this, we shall use the jest testing framework along with enzyme in order to facilitate the tests. We shall also have end-to-end tests which test the entire frontend on a browser to ensure the correct functioning of our application.

## Backend

Each view and model, along with the interfaces they expose to other parts of the system (especially the public APIs) shall be tested extensively. We shall create unit tests that test each individual piece of code with external interfaces mocked out, and then we shall perform integration tests to make sure that the API as a whole does function when each individual piece is connected to each other. The tests will be written using the python `unittest` module, along with any of the testing utilities provided by Django itself.

Overall, we will follow TDD principles whenever possible, providiing tests for every new feature and bug fix we commit. Furthermore, we will set up a CI/CD pipeline to automatically execute the tests on every commit, in order to allow us to make fast and informed decisions on whether a changeset is ready to be merged or if it requires further work to match our quality standards. We will also use a code coverage tracking tool like coveralls in order to detect any trends in our code and allow us to react rapidly to any changes that occur.