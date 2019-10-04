# PillBox

## 29/09/2019 version 0.1

## Project Abstract
PillBox is a supplement managing application that helps people manage their health supplements. Taking supplements is a good habit, but there is definitely quite some stress associated with this habit. To begin with, having to regularly remember taking supplements is definitely a burden. Checking the supplement label to find medication information and expiration date is also stressful, since the information is written in tiny letters. We identify these burdens and provide automatic reading/notification generating features to relieve users of this stress. PillBox is a simple yet effective concept that provides solutions to real life problems. We expect future expansion of the idea into other areas such as medicine, cosmetics, or food. 

## Customer
* Generally, we expect people taking supplements to use this application to aid their everyday life
* Specifically, we expect people having a hard time remembering their supplement or reading information from labels to offload their burden on this application. This, combined with the fact that PillBox is a supplement managing application, leads us to target a relatively older generation, most likely people in their 4~50s.
* This target customer, and the fact that PillBox strives for a simpler supplement management, poses a goal of making the application as simple and intuitive as possible. 

## Competitive Landscape
There are many applications that aid medicine and supplement management. (Example, from proposal)  However, these applications require more tasks from users, causing, not relieving, stress. Users still have to find out the expiration date and medication instructions on their own, having to squint through tiny letters in  labels. After doing so, they would have to input the period(twice a day, etc) one by one, which acts as barriers to entry. PillBox provides a one-stop solution to this problem. With just a single picture of the product's label, the application identifies medication information, expiration date through OCR and automatically generates notifications with this information. This greatly lowers the barriers and makes PillBox a much more attractive choice among other applications.


## User Stories
### Major Feature 1: Label Parsing
1. Label Parsing through OCR
    * Actor: User, either authenticated user or those trying PillBox Label OCR service
    * Scenario  
        1. An image-upload widget containing **image slot placeholder**, and **upload button**  
           appears on the screen.  
        2. __WHEN__ the user either  
            - click on the **upload button** and uploads an image of pill container, or  
            - drag an image of pill container into the **slot placeholder**,  
           __THEN__ the uploaded image is sent to the server. The server **fetches** the image,  
           and it reads label texts in the image, using an **external OCR API**. The server  
           then parses the text, and retrieves the **relevant pill information** from  
           **health supplement database**.
        3. __WHEN__ the information retrieval is over,  
           __THEN__ the user receives a **pop-up** to check whether retrieved supplement is the  
           **correct** one.

    * Exception: 
        1. __WHEN__ the picture provided by user is too **blurry**, or the OCR API could not  
           extract any relevant text from the image,
           __THEN__ the user receives an alert dialog, instructing to **re-upload** an image.
        2. __WHEN__ the user clicks **'NO' button** in `Scenario v.`,  
           __THEN__ the **image upload widget** appears back, along with **sorry message**
        3. __WHEN__ the OCR API did extract text from the image, but could not match any health
           supplement in DB from the text,
           __THEN__ the user receives an alert dialog, indicating that the uploaded commodity
           is not supported in current service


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
        1. __WHEN__ the user tries to add more pill data to the user page when the storage is already full
           __THEN__ the user receives an alert dialog which says that the user should delete some pill data.
        2. __WHEN__ the user adds pill data which is already stored in the user page
           __THEN__ the user receives an alert dialog which says "Pill-Data already stored".
    * Acceptance test: 
    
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

### Major Feature 3: Notification Management
1. Recieve Notification
    * Actors: Registered User
    * Precondition: The user has to be registered and supplements have to be registered in the user's DB
    * Trigger: The preregistred medication notification time approaches
    * Scenario
        1. __WHEN__ a scheduled time in the supplement management section approaches
           __THEN__ the user recieves a web notification which,  
               1. Has a text "Time to take the following supplements!"
               2. And below it a list of supplements at the format of "*{Name} - {Count} {Unit of Count}"  
                  For example, 
                 > 정관장홍삼 - 1 포  
                 > 종합비타민 - 2 알 
               3. And an OK button below the list
        2. __WHEN__ the user clicks the OK button,  
           __THEN__ the popup disappears
    * Exception: 
        1. __WHEN__ there is only one supplement to be taken
         __THEN__ the title text is "Time to take the following supplement!"
    * Acceptance test:
        > TBD
### Major Feature 4: Notification Customization Setting
1. Notification Time Coalescing
    * Actors: Registered user
    * Precondition: The user has to be registered and logged in
    * Trigger: User clicks on the "Settings" button
    * Scenario:
        1. Among other options, there is an option titled "Time Coalescing" and an on/off switch at the right
        2. __WHEN__ the switch is marked "on" __AND__ the user clicks on the switch  
           __THEN__ the switch is marked "off"  
           __AND THEN__ notifications are sent every hour. The alarms show all of the supplement notifications to be sent within the hour, with the same list format as Major feature 3-1. 
        3. __WHEN__ the switch is marked "off" __AND__ the user clicks on the switch  
           __THEN__ the switch is marked "on"  
           __AND THEN__ each notifications are sent at the time shown at major feature 2.  
    * Exceptions:  
        __WHEN__ the option is enabled __AND__ there is no notification to be sent within the hour  
        __THEN__ no notification is sent
    * Acceptance test:
        > TBD
2. Notification Enable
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
           __AND THEN__ notifications are sent, by the time defined by large feature 3.
    * Exceptions:
      __WHEN__ The user has never modified this option __THEN__ the default is set to "on"  
      __WHEN__ There is no notification to be sent __THEN__ nothing happens and no notification is sent
    * Acceptance test:
        > TBD
3. KakaoTalk Notification
    * Actors: Registered user
    * Precondition: The user has to be registered and logged in
    * Trigger: User clicks on the "Settings" button
    * Scenario:
        1. Among other options, there is an option titled "KakaoTalk Notifications"
        2. __WHEN__ the user clicks on the option
           __THEN__ the KakaoTalk API is loaded
           __AND THEN__ notifications are sent through the KakaoTalk API
    * Exceptions:
        __WHEN__ The user quits during KakaoTalk registration __OR__   
        __WHEN__ The KakaoTalk API quits due to invalid KakaoTalk ID, etc.  
        __THEN__ A popup appears with the message "KakaoTalk Registration Failed!"
        __AND THEN__ Nothing happens
    * Acceptance Test:
        > TBD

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
    I want to be registrated in the service
    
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
1. Change User Login Data(ID, PW)
2. Change User Name
3. Change User Email address
//To be added

## Iteration Plan

## UI Requirements


## Revision History
* Rev.0.1.1 2019-09-28
    * initial version
* Rev.0.1.2 2019-09-29
    * added feature 1, as model form for our specification  
    `TODO: add acceptance test for feature 1`
* Rev.0.1.3 2019-09-29
    * added feature 3, and supplementary features
    `TODO: add acceptance tests`
* Rev.0.1.4 2019-10-03
    * added feature 2, and introduced a minor feature 1
    `TODO: add acceptance tests and fill in minor feature 1`
* Rev.0.1.5 2019-10-03
    * added minor feature 1
* Rev.0.1.6 2019-10-03
    * added acceptance test for major feature 1 / minor feature 1