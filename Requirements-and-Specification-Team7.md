
# PillBox

## 05/10/2019 version 1.0

## Project Abstract
__PillBox__ is a health supplement management application that helps people manage their health supplements. Taking supplements is a good habit, but there is definitely quite some stress associated with this habit. Having to regularly remember taking supplements is definitely a burden. Checking the supplement label to find medication information and expiration date is even more stressful. We provide automatic reading and notification generating features to relieve users of this pain. __PillBox__ is a simple yet effective concept that provides solutions to real world problems. We expect future expansion of the idea into other areas such as medicine, cosmetics, or food. 

## Customer
* Generally, we expect people taking supplements to use this application
* Specifically, we expect people having a hard time remembering their supplement or reading information from labels to offload their burden on this application. This, combined with the fact that PillBox is a supplement managing application, leads us to target a relatively older generation, most likely people in their 4~50s.
* This target customer range and the fact that PillBox strives for a simpler supplement management suggests a goal of making the application as simple and intuitive as possible. 

## Competitive Landscape
There are many applications that aid medicine and supplement management. MyTheraphy and MedControl are million+ applications on application stores.  However, these applications commonly require users to perform certain tasks, which cause more agitation. We identify such tasks and propose solutions as follows:
* Users have to find out the expiration date and medication instructions on their own, having to squint through tiny letters in  labels. 
	* __PillBox__ provides an OCR feature which takes the label of the supplement and parses necessary info.
* Users have to input the supplement name and medication schedule one by one, which is cumbersome. 
	* From the parsed information __PillBox__ automatically generates notification schedules

We believe the above solutions will greatly lower barriers to entry of the application. They are concrete, achievable solutions that will make __PillBox__ a much more attractive solution compared to others.


## User Stories
### Major Feature 1: Label Parsing
1. Label Parsing through OCR
    * Actor: User, either authenticated user or those trying PillBox Label OCR service
    * Scenario  
        1. An image-upload widget containing **image slot placeholder**, and **upload button**  
           appears on the screen.  
        2. __WHEN__ the user either  
            - clicks on the **upload button** and uploads an image of pill container, or  
            - drags an image of pill container into the **slot placeholder**,
           __THEN__ the uploaded image is sent to the server. The server **fetches** the image,  
           and it reads label texts in the image, using an **external OCR API**. The server  
           then parses the text, and retrieves the **relevant pill information** from  
           **health supplement database**.
        3. __WHEN__ the information retrieval is over,  
           __THEN__ the user receives a **pop-up** to check whether retrieved supplement is the  
           **correct** one.
        4. __WHEN__ the information retrieval is over, and the user clicks on the cancel button,
           __THEN__ either of the following two happens:
           - if user is logged in, then he/she is redirected to his/her notification data page
           - if user is not logged in, then he/she is redirected to the initial page with
                 image-upload widget

    * Exception: 
        1. __WHEN__ the picture provided by user is too **blurry**, or the OCR API could not  
           extract any relevant text from the image,
           __THEN__ the user receives an alert dialog, instructing to **re-upload** an image.
        2. __WHEN__ the user clicks **'NO' button** in `Scenario c`,  
           __THEN__ the **image upload widget** appears back, along with **sorry message**
        3. __WHEN__ the OCR API did extract text from the image, but could not match any health
           supplement in DB from the text,
           __THEN__ the user receives an alert dialog, indicating that the uploaded commodity
           is not supported in current service.


    * Acceptance test:
 ```
 Feature: Label Parsing through OCR
    As a health-supplement taker,
    I want to easily get useful information on pill box labels
    
 Scenario:
    When the user clicks on the upload button and uploads image of a pill container
    Given that the information about the uploaded supplement is in DB
    Then a pop-up with a health-supplement commodity data is shown to user
    And the health-supplement data should match that of the uploaded image
    And the data contain the supplement's name
    And the data contain the supplement's dosage information
    And the popup contain the image uploaded by the user
    
 Scenario:
    When the user clicks on the upload button and uploads image of a pill container
    Given that the information about the uploaded supplement is NOT in DB
    Then a pop-up comes out and indicates that PillBox does not support the uploaded supplement
    
 Scenario:
    When the information retrieval is over,
    Given that the user checks NO in the result pop-up
    Then the image upload widget comes back on sight
    And the widget contains sorry message
 ```
### Major Feature 2: Supplement Data Management
1. Save Retrieved Pill Data In User Page
    * Actors: Registered User
    * Precondition: The user has to be registered and has finished retrieving correct data from the database.
    * Trigger: User clicks on the "save pill data" button after the uploaded photo is successfully scanned and pill data is fetched from the database
    * Scenario:
        1. __WHEN__ the user clicks on the "save pill data" button
           __THEN__ the user is redirected to user page, where the pill data is added at the bottom of the list.
    * Exception:
        1. __WHEN__ the user tries to add more pill data using the "Add Pills" button in the user page when the storage is already full (e.g. Maximum 20 pills)
           __THEN__ the user receives an alert dialog which says that the user should delete some pill data.
        2. __WHEN__ the user adds pill data which is already stored in the user page
           __THEN__ the user receives an alert dialog which says "Pill-Data already stored".
    * Acceptance test: 
```
 Feature: Save Retrieved Pill Data In User Page
    As a health-supplement taker,
    I want to store the data of the pills I am taking so that I can manage my pills easier.
    
 Scenario:
    When the user clicks on the "Save" button after information retrieval is over
    Given that the user has signed in
    Then the user will be redirected to the user page
    And the health-supplement data will be added to the supplement list with a photo, pill name, manufacturer, and schedule

 Scenario:
    When the user clicks on the "Save" button after information retrieval is over
    Given that the user has not signed in
    Then the user will be redirected to a Login/SignUp page
    And the user can choose whether to make a new account or login to a pre-existing account

 Scenario:
    When the user clicks on the "Add Pills" button after logging in
    Given that the user's storage is already full (e.g. 20 pills)
    Then an alert dialog pops up saying "Your pill list is full. Please delete a pill"
    And the alert dialog disappears without anything happening.
 ```
    
2. Delete Pill Data
    * Actors: Registered User
    * Precondition: The user has to be registered and there are preexisting pill data stored in the user page
    * Trigger: User clicks on "Delete pill data" button which exists for every component on the list
    * Scenario: 
        1. __WHEN__ the user clicks on the "Delete pill data"
           __THEN__ the user receives a popup which reads "Delete this data?" with two buttons underneath that reads "Yes" and "No" respectively.
        2. __WHEN__ the user clicks on the "Yes" button
           __THEN__ the pill data is deleted from the list.
    * Exceptions: None
    * Acceptance test: 
```
 Feature: Delete Pill Data
    As a PillBox user who registered my supplements
    I want to delete my pills which I am not taking anymore.
    
 Scenario:
    When the user wants to delete a pill he or she is not taking anymore
    And the user clicks the 'Delete' button which exists in every element on the list,
    Then the user receives a popup 'Delete this data?' with a Yes/No button underneath.

 Scenario:
    When the user clicks the 'Yes' button
    Given that the 'Delete this data?' popup pops up,
    Then the popup disappears, with the pill data deleted from the list.
 
 Scenario:
    When the user clicks the 'No' button
    Given that the 'Delete this data?' popup pops up,
    Then the popup disappears, without any changes.
```

### Major Feature 3: Notification Management
1. Receive Notification
    * Actors: Registered User
    * Precondition: The user has to be registered and supplements have to be registered in the user's DB
    * Trigger: The pre-registered medication notification time approaches
    * Scenario
        1. __WHEN__ a scheduled time in the supplement management section approaches
           __THEN__ the user receives a Chrome Notification which,  
               1. Has a text "Time to take the following supplements!"
               2. And below it a list of supplements at the format of 
           * {Name} - {Count} {Unit of Count}"  
           *  For example, 
                 > 정관장홍삼 - 1 포  
                 > 종합비타민 - 2 알 
             3. And an OK button below the list
        2. __WHEN__ the user clicks the OK button,  
           __THEN__ the popup disappears
    * Exception: 
        1. __WHEN__ there is only one supplement to be taken
         __THEN__ the title text is "Time to take the following supplement!"
      __WHEN__ There is no notification to be sent __THEN__ nothing happens and no notification is sent
      
    * Acceptance test:
```
 Feature: Receive Notification
    As a PillBox user who registered my supplements
    I want to recieve notifications when the time comes
    
 Scenario:
    When the user's registered supplements are 
	    * 정관장홍삼, 1포, {08:00, 12:00, 19:00}
	    * 종합비타민, 2알, {12:01, 20:01}
	    * 오메가-3, 2알, {12:02}
    And it becomes 12:00
    Then the user will receive a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     종합비타민 2알"
	
 Scenario:
    When the user's registered supplements are 
	    * 정관장홍삼, 1포, {08:00, 12:00, 19:00}
	    * 종합비타민, 2알, {12:00, 20:01}
	    * 오메가-3, 2알, {12:02}
    And it becomes 12:00
    Then the user will receive a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     정관장홍삼, 1포  
	     종합비타민, 2알"
 
 Scenario:
    When the user's registered supplements are 
	    * 정관장홍삼, 1포, {08:00, 12:00, 19:00}
	    * 종합비타민, 2알, {12:00, 20:01}
	    * 오메가-3, 2알, {12:02}
    And it becomes 12:04
    Then nothing will happen
 
 Scenario:
	 When the user has no registered supplements
	 Then nothing will happen
 ```
 
### Major Feature 4: Notification Customization Setting
1. Enable Notifications
    * Actors: Registered user
    * Precondition: The user has to be registered and logged in
    * Trigger: User clicks on the "Settings" button
    * Scenario:
        1. Among other options, there is an option titled "Enable Notifications" and an on/off switch at the right
        2. __WHEN__ the switch is marked "on" __AND__ the user clicks on the switch  
           __THEN__ the switch is marked "off"
           __AND THEN__ no notifications are sent, even when the time to send notifications approaches
        3. __WHEN__ the switch is marked "off" __AND__ the user clicks on the switch
           __THEN__ the switch is marked "on"
           __AND THEN__ notifications are sent, by the time defined by major feature 3.
    * Exceptions:
     1.  __WHEN__ The user has never modified this option __THEN__ the default is set to "on"  
     2. __WHEN__ "on" is set and the user clicks at "on" __THEN__ nothing happens. Same vice versa
    * Acceptance test:
```
 Feature: Enable Notifications
    As a PillBox user who registered my supplements
    I want to decide whether I want to receive notifications
    
 Scenario:
    When the switch (next to "Enable Notifications") is set to 'on'
    And the user clicks on 'off'
    Then the switch highlights 'off'
    And no notification will be sent
 
 Scenario:
    When the switch (next to "Enable Notifications") is set to 'off'
    And the user clicks on 'on'
    Then the switch highlights 'on'
    And notifications will be sent at the predefined time(Major feature 3 is enabled)
 
 Scenario:
    When the switch (next to "Enable Notifications") is set to 'off'
    And the user clicks on 'off'
    Then nothing happens
    
 Scenario:
    When the switch (next to "Enable Notifications") is set to 'on'
    And the user clicks on 'on'
    Then nothing happens
    
 ```
 2. Notification Interval Setting
    * Actors: Registered user
    * Precondition: The user has to be registered and logged in
    * Trigger: User clicks on the "Settings" button
    * Scenario:
        1. Among other options, there is an option titled "Enable Notification Intervals" and an on/off switch at the right
        2. __WHEN__ the switch is marked "on" __AND__ the user clicks on the switch  
           __THEN__ the switch is marked "off"  
           __AND THEN__ notifications are sent every 4 hours. Any notifications within a 4 hour period are sent at the beginning of the interval.
           > If there are notifications to be sent at 12:30, 12:45, 14:00, and 15:30, when the feature is enabled only 1 notification will be sent at 12:00. 
			>The notification will contain the supplement information of all notifications from 12:00 to 15:59

 


	   3. __WHEN__ the switch is marked "off" __AND__ the user clicks on the switch  
           __THEN__ the switch is marked "on"  
           __AND THEN__ each notifications are sent at the time saved at major feature 2.  
    * Exceptions:  
        __WHEN__ the option is enabled __AND__ there is no notification to be sent within the hour  
        __THEN__ no notification is sent
        __WHEN__ the option is disabled __between__ intervals
        __THEN__ no notification is sent within the interval
        __AND THEN__ notifications are sent from the __next__ interval with the feature turned off
    * Acceptance test:

```
 Feature: Notification Interval Setting
    As a PillBox user who registered my supplements
    I want to receive notifications once every 4 hours
    
 Scenario:
    When the user's registered supplements are 
	    * 정관장홍삼, 1포, {08:00, 12:00, 19:00}
	    * 종합비타민, 2알, {12:30, 19:15}
	    * 오메가-3, 2알, {13:30}
	And the switch is marked "off" 
    And it becomes 12:00
    Then the user will receive a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     정관장홍삼 1포"
    And it becomes 12:30
    Then the user will receive a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     종합비타민 2알"
    And it becomes 13:30
    Then the user will receive a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     오메가-3 2알"
	
 Scenario:
    When the user's registered supplements are 
	    * 정관장홍삼, 1포, {08:00, 12:00, 19:00}
	    * 종합비타민, 2알, {12:30, 19:15}
	    * 오메가-3, 2알, {13:30}
	And the switch is marked "on" 
    And it becomes 12:00
    Then the user will receive a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     정관장홍삼 1포  
	     종합비타민 2알  
	     오메가-3 2알"
    And it becomes 12:30
    Then nothing happens
    And it becomes 13:30
    Then nothing happens
	
 
 Scenario:
    When the user's registered supplements are 
	    * 정관장홍삼, 1포, {08:00, 12:00, 19:00}
	    * 종합비타민, 2알, {12:30, 19:15}
	    * 오메가-3, 2알, {13:30}
	And the switch is marked "on" 
    And it becomes 12:00
    Then the user will receive a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     정관장홍삼 1포  
	     종합비타민 2알  
	     오메가-3 2알"
    And the user marks the switch "off" 
    And it becomes 12:30
    Then nothing happens
    And it becomes 13:30
    Then nothing happens
	And it becomes 19:00
    Then the user will recieve a Chrome Notification
    With the text 
	    "Time to take the following supplement!
	     정관장홍삼 1포"
	And it becomes 19:15
    Then the user will recieve a Chrome Notification
    With the text 
	    "Time to take the following supplement!  
	     종합비타민 2알"
	
 
 Scenario:
	 When the user has no registered supplements
	 Then nothing will happen
 ```

3. Telegram Notification
    * Actors: Registered user
    * Precondition: The user has to be registered and logged in
    * Trigger: User clicks on the "Settings" button
    * Scenario:
        1. Among other options, there is an option titled "Telegram Notifications" and an on/off switch at the right
        2. __WHEN__ the switch is marked "on" __AND__ the user clicks on the switch  
            __THEN__ the switch is marked "off"
            __AND THEN__ notifications are sent through Major Feature 3
        3. __WHEN__ the switch is marked "off" __AND__ the user clicks on the switch
            __THEN__ the switch is marked "on"
            __AND THEN__ Notifications are sent through the Telegram API
    * Exceptions:
		1. __WHEN__ The user didn't register phone number __AND__ the switch is marked "off" __AND__ the user clicks the switch
        __THEN__ A popup appears with the message "Need to input phone number!"
	        * __AND THEN WHEN__ the user clicks on "OK" from the popup 
		        __THEN__ The user is redirected to Minor Feature 2
			* __OR WHEN__ the user clicks on "Cancel" from the popup
		        __THEN__ The popup closes __AND__ nothing happens(switch is set to "off")  
		2. __WHEN__ The switch is set to "on" __AND__ Telegram notification send fails
			__THEN__ The switch is set to "off"
			__AND THEN__ Notifications are sent through Feature 3.
		4. __WHEN__ The user has never modified this option __THEN__ the default is set to "off"  
		5. __WHEN__ "on" is set and the user clicks at "on" __THEN__ nothing happens. Same vice versa
  
	 * Acceptance Test:
```
 Feature: Enable Telegram Notifications
    As a PillBox user who registered my supplements
    I want to receive notifications through Telegram
    
 Scenario:
    When the switch (next to "Enable Telegram Notifications") is set to 'on'
    And the user clicks on 'off'
    Then the switch highlights 'off'
    And notifications will be sent through Chrome Notification
 
 Scenario:
    When the switch (next to "Enable Telegram Notifications") is set to 'off'
    And the user clicks on 'on'
    Then the switch highlights 'on'
    And notifications will be sent through Telegram Notification API
 
 Scenario:
    When the switch (next to "Enable Notifications") is set to 'on'
    And the Telegram Notification API fails to send
    Then the switch highlights 'off'
    And notifications will be sent through Chrome Notification
    
 Scenario:
    When the switch (next to "Enable Notifications") is set to 'on'
    And the user clicks on 'on'
    Then nothing happens
    
 ```


### Minor Feature 1: User Authentication
1. User Sign in / Sign up
    * Actors: Anyone including both the registered users, and the unregistered users
    * Precondition: None
    * Trigger: User clicks on the "Login" button in header in the landing page
    * Scenario:
        1. __WHEN__ the user clicks on the "Login" button, __THEN__ a "Sign-in" widget  
           pops up, which includes  
               - Login form (Email and Password input)
               - Anchor tag with text "Not registered? Sign up!"
        2. __WHEN__ the user types in the correct email and password, and then clicks  
           on the "OK" button, __THEN__ the user is redirected to his/her supplement  
           data page.
        3. __WHEN__ the user types in the wrong email or password, and then clicks on  
           the "OK" button, __THEN__ an error message indicating that login failed, comes  
           up below the "OK" button.
        4. __WHEN__ the user clicks on the "Sign-up" anchor tag, __THEN__ the "Sign-in"  
           widget transitions to "Sign-up" widget, which includes
               - Sign-up form (Email, Password, Name input)
               - Confirm button
        5. __WHEN__ the user types in an email, password and name into sign-up widget and
           clicks on the "Confirm" button, __THEN__ the user is registered to PillBox's user DB,
           and the user is redirected to his/her supplement data page.
    * Exceptions:
        __WHEN__ the user clicks on the "Login" button in sign-in widget or "Confirm" button
        in "Sign-up" widget without filling in either name, email or password, __THEN__ an
        alert indicating that the user hasn't typed in necessary information pops up.  
        __WHEN__ the user types in some text on every input area during Sign-up, but does not
        satisfy any of the following conditions,  
        1. Text in email-input should be in a form of valid email address. 
        2. Text in password-input should be at least 8-letters long, and should include at least
        one alphabet and one digit.

        __THEN__ the user is not signed up to the service, and an alert indicating that the text
        typed in was invalid, will come out.
    * Acceptance test:
 ```
 Feature: User Sign In / Sign Up
    As a PillBox user or one who want to use the service in the future,
    I want to be registered to the service
    
 Scenario:
    When the user clicks on the Login button (in the header)
    Then the sign-in widget pops up
    And the widget contains email input
    And the widget contains password input
    And the widget contains ok button
    And the widget contains anchor tag with text "Not registered? Sign up!"
 
 Scenario:
    When the user types in email and password, and push ok button
    Given the typed email and password is correct
    Then the user is redirected to his/her supplement management page
    
 Scenario:
    When the user types in email and password, and push ok button
    Given the typed email and password is wrong
    Then an error message indicating wrong email/password comes out
    And the sign-in widget holds still
    
 Scenario:
    When the user clicks on the anchor tag
    Then the sign-in widget changes into sign-up widget
    And the widget contains email input
    And the widget contains password input
    And the widget contains name input
    And the widget contains confirm button
    
 Scenario:
    When the user types in email, password and name, and then push confirm button
    Given the typed email and password satisfies condition a and b
    Then the user is registered to PillBox DB
    And the user is redirected to his/her supplement management page
    
 Scenario:
    When the user types in email, password and name, and then push confirm button
    Given the typed email or password does not satisfies condition a and b
    Then the user is not registered to PillBox DB
    And an alert indicating wrong condition comes out
 ```

### Minor Feature 2: User Account Settings
1. Change User Data(Email, PW, Name)
    * Actors: Registered users
    * Precondition: User should have logged in already
    * Trigger: User clicks on the "Account Setting" tab on the left bar of User Page
    * Scenario: 
        1. __WHEN__ the user clicks on the "Account Setting" on the left bar, __THEN__ the user is redirected to the "Account Setting" page, which shows the following fields:
            1. Current Email
            2. New Email input form
            3. Current PW input form
            4. New PW input form
            5. Confirm New PW input form
            6. Current Name
            7. New Name
            8. Confirm Changes button
        2. __WHEN__ the user types in a new valid email and clicks on the "Confirm Changes" button, __THEN__ the user gets a popup "Changes confirmed!" and is redirected to "My Pills" page.
        3. __WHEN__ the user types in the 'original password', the 'new password', and the 'confirm new password' fields correctly, and clicks on the "Confirm Changes" button, __THEN__ the user gets a popup "Changes confirmed!" and is redirected to "My Pills" page.
        4. __WHEN__ the user types in anything he or she wants in the 'New Name' field, and clicks on the "Confirm Changes" button, __THEN__ the user gets a popup saying "Changes confirmed!" and is redirected to "My Pills" page with the user name changed.
    * Exceptions
        1. __WHEN__ the user types in a non-valid email and clicks on the "Confirm Changes" button, __THEN__ the user gets a popup "New Email is not valid" and the popup disappears. Next to the 'New Email input form' a 'X' icon will appear. Hovering the mouse over the icon will tell what the conditions for a valid email address are.
        2. __WHEN__ the user misinputs any of the 'original password', the 'new password', or the 'confirm new password' fields, and clicks on the "Confirm Changes" button, __THEN__ the user gets a popup with a error message depending on which field is wrong. It is either "Original password is wrong", "The new password is not valid. Password should be at least 8-letters long, and should include at least one alphabet and one digit.", or "Confirm Password does not match the new Password". Then the popup message disappears and next to the wrong fields a 'X' icon will appear. Hovering the mouse over the icon will tell what the conditions for each fields are.
        
    * Acceptance Test
 ```
 Feature: Change User Data
    As a PillBox user with an account, 
    I want to change my login data or my name
    
 Scenario:
   When the user clicks on the 'Account Setting' tab (In User Page)
   Then the user is redirected to the Account Setting page
   And the page contains the fields: Current Email, New Email input, Current PW input, New PW input, Confirm New PW input, Current Name, New Name, and a Confirm Changes button
   
Scenario:
   When the user types in either the new email field or the new password and confirm password fields, and then pushes confirm button,
   Given the typed email or password satisfies the email and password conditions mentioned in Minor Feature 1,
   Then the user's email or password is changed and the user is alerted with a confirmation popup and the user is redirected to the My Pills page.
    
Scenario:
   When the user types in either the new email field or the new password and confirm password fields, and then pushes confirm button,
   Given the typed email or password does not satisfy the email and password conditions mentioned in Minor Feature 1,
   Then the user's email or password is not changed and the user is alerted with a warning popup. The user remains in the same page.
   
Scenario:
   When the user types in the new name field and pushes the confirm button,
   Then the user name is changed and the user is alerted with a confirmation popup and the user is redirected to the My Pills page.
```


## Iteration Plan
We plan to implement major feature 1, 2 and minor feature 1, 2 by the end of the second sprint.
Each team member will be responsible for around 2 features, making sure each member gets to cover all 
three development processes - model, view, and control. 

For future sprints, we will expand on our user stories as below:  
- Since web notification is sent in different platforms (e.g. desktop web browser / mobile web view),
  we aim to specify how the notifications should be represented across different devices and
  create acceptance test accordingly.
- We will modify our notification setting UI in order to more conveniently support users with
  setting notification time intervals. We also plan to add scenarios and acceptance tests
  to cover the modified UI.



## UI Requirements / Mockup
User Interface mockup looks as following:

(please enlarge the page to get a closer look at the mockup)


![Untitled Diagram (3)](https://user-images.githubusercontent.com/40828573/66250389-0f971a80-e77d-11e9-899c-7bf2378833bf.png)




## Revision History
* Rev.0.0.1 2019-09-28
    * initial version
* Rev.0.0.2 2019-09-29
    * added feature 1, as model form for our specification  
* Rev.0.0.3 2019-09-29
    * added feature 3, and supplementary features
* Rev.0.0.4 2019-10-03
    * added feature 2, and introduced minor feature 2
* Rev.0.0.5 2019-10-03
    * added minor feature 1
* Rev.0.0.6 2019-10-03
    * added acceptance test for major feature 1 / minor feature 1
* Rev.0.0.7 2019-10-04
    * added acceptance test for major feature 3,4 
    * added abstract, customer, competitive environment anaysis
* Rev.0.0.8 2019-10-05
    * added acceptance test for major feature 2
    * filled in the details of minor feature 2
* Rev.0.0.9 2019-10-05
    * added iteration plan
* Rev.0.1 2019-10-05
	* Final version for Sprint 1
* Rev.0.1.1 2019-12-15
    * Modified Kakaotalk Notification to Telegram Feature, as dev-related decisions have changed
* Rev.1.0.0 2019-12-17
    * Modified contents to match final project spec