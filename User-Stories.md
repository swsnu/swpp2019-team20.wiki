# Members 
- Koo Yunmo
- Lee Mineun
- Han Jinje
- Seong Yongun

----

# User Story

## Registering & User Information

### 1. Registering the Service

- **As** a non-member of the service
- **I want to** register to the service
- **So that** I can use this service
- **Acceptance Test**
   - The URL of our service leads the user to the index page(before login).
   - When a user with no membership clicks on [Join Us] button, the register page appears. Otherwise, the user can click [Login] 
button, move to a login page and click [Register] button there.
   - Users must fill out mandatory items to make a membership.
   - After filling out, there are two buttons that create an account. The difference is that [Submit] button will take the user to the login page, but [Login] will automatically log in and take the user to the index page(after login).


### 2. Writing/Changing Additional Personal Information

- **As** a member of the service
- **I want to** write additional personal information
- **So that** I can receive additional service
- **Acceptance Test**
   - A button that is written [(username)] is at the top right of index page(after login). When a user clicks it, the user can move into own profile page.
   - At the left top of the page, the user can upload or change the profile image.
   - Just below the profile image is a button that is written [Account Settings]. When the user clicks that button, an entry used to record additional personal information appears. If clicked again, the entry disappears.


## Loans

### 1. Registering A Loan

- **As** lender
- **I want to** enroll an official 'loan'
- **So that** I can get payback before a specific deadline date.
- **Acceptance Test**
  - The user(lender) has to fill out the required fields(IDs of users involved in this loan / checkbox(specifying lender or borrower) / amount of money / deadline)
  - When the user clicks on the "Register" button
  - Then the user should see the registered loan in the side navigation bar.

### 2. Sending Notification

- **As** lender
- **I want** this service **to** automatically notify other borrowers that they should pay me back before the deadline instead of me.
- **So that** the borrowers don't forget to pay me back.
- **Acceptance Test**
  - When a loan is registered, the server should calculate the amount of money that each user should pay back, the frequency of the notification, and starts the deadline countdown.
  - The borrowers should receive notification(email, Kakao-talk message, MMS) at the correct time.


### 3. Viewing Ongoing Loans

- **As** a participant of an ongoing loan
- **I want to** see the information of the loan
- **So that** know what I should do
- **Acceptance Test(member)**
  - On the left side of index page(after login), there are ongoing loans that the user participates in.
  - Loans that the user has done processing goes to the bottom. Between loans that haven't been processed, ones that have less time remaining go to the top.
  - If the user clicks the loan item, information about it appears on the right side of the screen.
- **Acceptance Test(non-member)**
   - When a member includes non-member to a loan, URL links are made and sent to non-members.
   - When a non-member clicks the URL, a page similar to index page(after login) is opened and can view loans.
   - However, a non-member can't create loans and rate credits.


### 4. Viewing Completed Loans

- **As** a participant of a completed loan
- **I want to** see the information of the loan
- **So that** I can confirm that a loan is completed & view historical loans.
- **Acceptance Test**
   - In the profile page, there is a part that is written "Recent Loan". Completed loans that I participated in are listed, recent ones at the top.
   - Users can select a period of time and view.


## Credits

### 1. Rating a Credit

- **As** a user
- **I want to** rate credits of other people
- **So that** I can incentivize users to pay me quickly.
- **Acceptance Test**
   - When the lender enters the loan info screen,
   - The lender should see the list of users participating in the loan.
   - The lender should see a rating field next to each unrated user.
   - After filling out the rate field and submitting, the lender should see that the user has been rated.

### 2. Checking my Credit

- **As** a user
- **I want to** see my credit
- **So that** I can verify that my actions are appreciated by other users.
- **Acceptance Test**
   - At the top of my profile page, my overall credit rating is written as a number out of 10.
   - There is a part that is written "Reviews". A user can see how other people rated and what they wrote about the loan with that user.


### 3. Checking Other people's Credit

- **As** lender
- **I want** check the credibility of other users that I borrow money and the expected day of payback completion.
- **So that** I can check whether I can get my money safely.
- **Acceptance Test**
   - When the lender clicks on the other users' profile button, go to the user profile page.
   - The profile page should show the credit rating score and the previous reviews written by other users.


----

# User Interface Requirements

![req](https://user-images.githubusercontent.com/17061663/66247985-63453c00-e75c-11e9-9443-20e6f8b0b78a.jpeg)