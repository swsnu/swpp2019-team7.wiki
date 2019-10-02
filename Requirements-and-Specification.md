# PillBox

## 29/09/2019 version 0.1

## Project Abstract

## Customer

## Competitive Landscape

## User Stories
### Major Feature 1: Label Parsing
  * Title: Label Parsing through OCR
  * Actor: User, either authenticated user or those trying PillBox Label OCR service
  * Scenario  
      1. An image-upload widget containing **image slot placeholder**, and **upload button**  
         appears on the screen.  
      2. __WHEN__ the user either  
          - click on the **upload button** and uploads an image of pill container, or  
          - drag an image of pill container into the **slot placeholder**,  
         __THEN__ the uploaded image is sent to the server.  
      3. __WHEN__ the server **fetches** the image,  
         __THEN__ the server reads label texts in the image, using an **external OCR API**.
      4. __WHEN__ the server finishes reading the texts,  
         __THEN__ it parses the text, and retrieves the **relevant pill information** from  
         **health supplement database**.
      5. __WHEN__ the retrieval is over,  
         __THEN__ the user receives a **pop-up** to check whether retrieved supplement is the  
         **correct** one.

  * Exception: 
      1. __WHEN__ the picture provided by user is too **blurry**, or the OCR API could not  
         extract any relevant text from the image,
         __THEN__ the user receives an alert dialog, instructing to **re-upload** an image.
      2. __WHEN__ the user clicks **'NO' button** in `Scenario v.`,  
         __THEN__ the **image upload widget** appears back, along with **sorry message**


  * Acceptance test:

### Major Feature 2: Supplement Data Management
1. Save Retrieved Pill Data In User Page
    * Actors: Registered User
    * Precondition: The user has to be registered and has finished retrieving correct data from the database.
    * Trigger: User clicks on the "save pill data" button after the uploaded photo is successfully scanned and pill data is fetched from the database
    * Scenario:
        1. __WHEN__ the user clicks on the "save pill data" button
           __THEN__ the user is redirect to user page, where the pill data is added at the bottom of the list.
    * Exception:
        1. __WHEN__ the user tries to add more pill data to the user page when the storage is already full
           __THEN__ the user receives an alert dialog which says that the user should delete some pill data.
        2. __WHEN__ the user adds pill data which is already stored in the user page
           __THEN__ the user receives an alert dialog which says that the data is redundant.
    * Acceptance test: 
    
2. Delete or Edit Pill Data
    * Actors: Registered User
    * Precondition: The user has to be registered and there are preexisting pill data stored in the user page
    * Scenario: 
        1. __WHEN__ the user clicks on the "Delete pill data" button which exists for every component on the list
           __THEN__ the user receives a popup which reads "Delete this data?" with two buttons underneath that reads "Yes" and "No" respectively.
        2. __WHEN__ the user clicks on the "Yes" button
           __THEN__ the pill data is deleted.
        3. __WHEN__ the user clicks on the "No" button
           __THEN__ the popup disappears.
        4. __WHEN__ the user clicks on the "Edit pill data" button which exists for every component on the list
           __THEN__ the user receives a popup which reads "Make sure you are well-informed enough to edit pill-data". The user is then redirected to the "/pills/:id/edit" page.
    * Exceptions: 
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
### Major Feature 4: Settings and misc.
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