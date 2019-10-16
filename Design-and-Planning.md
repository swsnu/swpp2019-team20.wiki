# Design and Planning

![logo](https://user-images.githubusercontent.com/17061663/66859120-a0fc5d00-efc5-11e9-97b7-bc0cc60c5781.png)

### Revision History
```
Rev. 1.0 2019-10-15 - Initial version
Rev. 1.1 2019-10-17 - (1) Add whole document structure (2) Complete REST API and Model (3) Add several components
```

----



# System Architecture




# Model

![스크린샷 2019-10-17 오전 2 10 03](https://user-images.githubusercontent.com/17061663/66942097-40cbf080-f083-11e9-85d3-e260c54e7e39.png)

The diagram above shows the specific fields in each table and the reference relations. `1` and `*` right beside the field name is a symbol representing the entity relation. For example, if the endpoints of the connecting line each have `1` and `*`, it means that it is a 1:N relation. In the same manner, a mapping between `1` and `1` is 1:1 relation.





# View






# Design Details
## Frontend Design

![스크린샷 2019-10-17 오전 2 00 09](https://user-images.githubusercontent.com/17061663/66941499-f302b880-f081-11e9-915a-46fee482f85e.png)

```
Please update the diagram above
```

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

#### (4) user_entry
- getFavorite: get and show all of the favorite user entries of the currently authenticated user to the drop-down box
- getAllUsers: get user list and filter it by the user-typed letter
- addFavorite: when user click the star of a user entry(add favorite button), then add that user to the favorite list of the currently authenticated user.
- getTransaction: get the list of currently authenticated user's transaction list, and show the top-5 of them to the drop-down box


### Frontend Relations

```
Please add a frontend component relation diagram here...!
```





## Backend Design

### REST API

<img width="740" alt="스크린샷 2019-10-16 오전 3 34 31" src="https://user-images.githubusercontent.com/17061663/66859246-e3be3500-efc5-11e9-8880-cd2a2852b945.png">

The diagram above shows the whole API list of the service. All of the Django models will be made before the sprint#4, and we will make the Django views function that provides API to frontend when we make the corresponding pages.




# Implementation Plan





# Testing Plan