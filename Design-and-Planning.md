



# PillBox
## 17/12/2019 ver 1.0
## System Architecture
![Copy of Sprint2-Poster Archi](https://user-images.githubusercontent.com/38969914/71001835-7348a700-2121-11ea-92c3-7b606bccfab9.png)
![Copy of Sprint2-Poster ver](https://user-images.githubusercontent.com/38969914/70997899-59a36180-2119-11ea-9d4d-7ba699db8a80.png)

### Model
The following is a diagram of our backend models. The lines with circles at the end indicate a one to many relationship. Lines with an arrow to the end indicate a one-to-one relationship. We have marked the foreign keys along the lines. 

![Copy of Sprint2-Page-2](https://user-images.githubusercontent.com/38969914/71001644-0af9c580-2121-11ea-8597-b2722ebb00e3.png)

The description of each model is as follows

**Users**
*	This model stores the basic information about each user. The keys in this model are self explanatory

**Pill**
* This model stores the published information of each supplement product. Each supplement product is represented uniquely in this model i.e. even if two users take the same supplement P, it will only be stored once in this model. 
* CustomPills are inherited models of Pill class. If a user adds own custom pill, then it inherits Pill, but serves all functions of Pill
* This model does not store user specific pill related parameters, such as 'The time user A will recieve a notification for pill P' Such data is stored in the `WebNotification` model.
* Excluding the pill `id` each columns are fixed string value obtained from our Database.
* The custom key is needed to see if a pill is a custom pill or not. This is necessary to show only database pills at `/manuallyadd` page.

**Notification & NotificationTime**
* This model stores the notification setting of each pill, per each user. 
* One `Notification` object stands for the notifications of a pill, for a specific user. 
* One `NotificationTime` object describes the *time*  of one notification. That is, there are many `NotificationTime` objects per one `Notification` object. 

**Notification Setting**
* This model stores setting information related to the notification per each user. We divided this model with the `Users` model in order to match the separation in the frontend client and maintain clarity. 
* Each column in this model, excluding the notificiationIntervalTime indicate `true/false` parameters of setting items that will be explained in more detail in the front section. 
* The `notificationIntervalTime` column stores the time which notifications should be sent, ignoring the notification time per each pill, a feature that will be explained in the front section. The times are stored in a string value, like in the  `Web Notification` model.

**Image**
* This model stores the image taken by the user and processed at the OCR widget. 
* The image stored is displayed on the `MyPill` and `PillDetail`
* Pill registration starts with uploading an image to the background through `UploadWidget`. If registration successfully ends
* We store the image with the `user` and `pill` foreignkey. We store many images for the same pill, because different users take different pictures of a single pill, and each user would want to see his/her own picture.

** Telegram User**
* This model stores the user's Telegram account information(endpoint of Telegram notification)
* The `auth_key` indicates the authentication key that the Telegram Server uses to authenticate users
* `chat_id` is used to identify the chat connection between the Telegram account and Telegram Bot, once authentication is complete

**FCMDevice**
* This model stores the user's Firebase token per each device(endpoint of Firebase notification)
* If an notification has to be sent for a user, the device information is read from this object.
* The model itslef is managed by Django External Plugin

### View
*Please zoom in on the image to see the details*. <br/><br/>
<img src = "https://user-images.githubusercontent.com/40828573/71000375-93c33200-211e-11ea-9e1b-fa400d74fca9.png"  />

<img src = "https://user-images.githubusercontent.com/40828573/67136780-3584ea80-f266-11e9-899b-61a7df0bda78.png" width ="740" height="640" />
<br/><br/>

#### 1. Landing Page For Unregistered Users
![image](https://user-images.githubusercontent.com/38969914/71004887-f9ff8300-2125-11ea-8a72-a280c091c1f2.png)
 * Landing page for unregistered users. 
 * Users can either:
     * Sign Up/In 
     * Or check out pill information by uploading an image.
 * Shows `Log In` and `Sign Up` buttons. 
 * Clicking on `Log In` button will redirect a user to Log In page.
 * Clicking on `Sign Up` button will redirect a user to Sign Up Page.
 * Shows `Upload Widget` that is used to take a picture of a user's pill labels. 
 * A user can also drag a pre-taken picture into the `Upload Widget`. Dragging an image will automatically start up the OCR program.
 * Clicking on `Confirm` button will upload the picture to backend and start up the OCR program.<br/><br/>


#### 2. Sign Up/Log In Page 
 * Shows `e-mail address`, `password`, and `username` input fields that will be used to creating a new user account.
 * Login shows `email` and `password` to accept login authentication tries.
 * Upon successful authentication, clicking `Log In`  or `Sign Up` will redirect users to `Dashboard(MyPills)`


#### 3. Image Upload Page
![image](https://user-images.githubusercontent.com/38969914/71004965-1ac7d880-2126-11ea-99c7-87e23d38d942.png)
 * User can either drag a pre-taken picture to the box or take a picture and upload it on the point. Dragging an image will automatically start up the OCR program.
 * Clicking on Confirm button will take a picture, and start up the OCR program. <br/><br/>

#### 4. Label Parsing Page
![image](https://user-images.githubusercontent.com/38969914/71005212-97f34d80-2126-11ea-8c1b-37942b4ed906.png)
 ![image](https://user-images.githubusercontent.com/38969914/71006272-7004e980-2128-11ea-8e80-43e92eaa9a2c.png)

 * Shows the image uploaded by the user. 
 * Shows retrieved pill information. 
 * Shows `Save`, `Retry` on success, and `Custom pill`, `Cancel` buttons on failuer:
     * Hitting on `Save` will save the pill to user's information and redirect to `Dashboard`(close Dialog)
     * Hitting on `Retry` will reload the `Upload Widget`
     * Hitting on `CustomPill` will redirect to `CustomPill` page
     * Hitting on `Cancel` will redirect a logged-in user back to the *My Pills Page*, whereas it will redirect an unregistered / logged-out user back to the *Landing Page*.<br/><br/>

#### 5. My Pills Page - Lading Page For Registered Users 
![image](https://user-images.githubusercontent.com/38969914/71004926-0aaff900-2126-11ea-9003-73f5eb616532.png)
 * Shows sidebar that can redirect a user to Account Setting, Notification Setting, Telegram Setting.
 * Shows pill items with pill image, pill name, and pill taking schedule. 
 * Hitting on inidivual pill item will redirect user to Pill Detail Page.
 * Inidivual pill item can be deleted with `Delete` button.
 * A new pill item can be added by hitting on the Plus button that reads `Add By Photo`. A Dialog will appear with the UploadWidget
 * A new pill item can be added without image by hitting on the Plus button that reads `Add Manually`. The User will be redirected to the Manually Add apge

#### 5-1. Add Manually Page
![image](https://user-images.githubusercontent.com/38969914/71006618-edc8f500-2128-11ea-88a9-8c6bc77898ba.png)
* This page allows the user to search from the service's database without actually uploading a picture. 
* The user can use the searchtab to search from the database and select the item (s)he wants to add. 
* Upon clicking on confirm the user is redirected to `Dashboard(MyPills).

#### 5-2. CustomPill Page
![image](https://user-images.githubusercontent.com/38969914/71006518-c40fce00-2128-11ea-828a-5c734058fca6.png)

* This page allows users whose pill photo failed the UploadWidget to add their own Pills
* The user can record as much as (s)he can. Only the PillName filed is required. The rest is upto the user
* When clicking on `Confirm` the user is redirected to `Dashboard`

#### 6. Pill Detail Page
![image](https://user-images.githubusercontent.com/38969914/71005312-cc670980-2126-11ea-8cd7-a84fe3888387.png)

* Shows pill image (uploaded by the user), manufacturer, expiration date, effects, cautions, and customized notification times.<br/><br/>
 
#### 7. Notification Settings Page
![image](https://user-images.githubusercontent.com/38969914/71005343-da1c8f00-2126-11ea-9b70-419bcb62b306.png)
 * Shows different Enable Notification switches.
 * Shows Set Notification Time Interval timeline.
 * Shows Set Individual Notification options for each of user's pills.
 * Shows time pickers for choosing individual notification/ interval notification time.
 * Clicking on the add button at interval/ individual notification respectively adds interval/ individual notification instance.
 * Clicking on delete button at interval/ individual notification respectively deletes interval/ individual notification instance.
 * Clicking on edit button at interval/ individual notification respectively edits interval/ individual notification instance.
 * Clicking on save button at interval/ individual notification respectively saves interval/ individual notification instance. <br/><br/>

#### 8. Account Settings Page
![image](https://user-images.githubusercontent.com/38969914/71005363-e4d72400-2126-11ea-88b6-9e3beb79eab9.png)
 * Shows input field for `Email`, `Password`, and `Name`.
 * Hitting on `Modify` saves modified user information.<br/><br/>

#### 9. Telegram Setting Page
![image](https://user-images.githubusercontent.com/38969914/71005377-eacd0500-2126-11ea-8736-7559e78a5425.png)

 * Shows input boxes for users' Telegram account to hook up to their PillBox account. 
 * Shows authentication token which is sent from Telegram PillBox chatbot.
 * Clicking on save button will send authentication token back to PillBox page.
 * Shows input box which users can fill in with received token.<br/><br/>

### Controller
The following is a diagram of the relation between the frontend `view` and the backend `model`.

![Copy of Sprint2-Page-5](https://user-images.githubusercontent.com/38969914/70998565-fa465100-211a-11ea-9b15-028720ac5b36.png)


We can see which backend api each view components use to access the models in the backend. Detailed API request information including the type of request or the information sent are explained in the `BackendAPI`  section. Rendered subcomponents are left out for clarity.

## Design Details

### Frontend Design


#### Components
The following is a diagram of the relationship between frontend components. Blue arrows denote a routing relationship and maroon arrows denote a rendering relationship. The purple arrows denote a special user flow when an unauthenticated user uses the `UploadImage` widget and *then* authenticates to store the pill info.
![Untitled Diagram-Page-1 (1)](https://user-images.githubusercontent.com/38969914/70997506-96bb2400-2118-11ea-985b-73b3c055ff28.png)


1. LandingPage
    The landing page only renders other components(UploadWidget and Header)
        
2. Login
    - onChangeEmail()
        - Called when `email` input typed
        - Action: change the `email` state of the container
    - onChangePassword()
        - Called when `password` input typed
        - Action: change the `password` state of the container
    - onClickLoginButton()
        - Called when email / password input typed, and `login-button` clicked
        - Action: Calls action `signinUser`
    - onClickSignupLink()
        - Called when `signup-link` is called (Don't have an account? signup)
        - Action: redirect to Signup page
        
3. Signup
    - onClickSignupButton()
        - Called when `email` / `password` / `confirm-password` input typed, and `signup-button` clicked
        - Action: checks if the input are valid(regex). Calls action `signupUser` 
        
4. UploadWidget (in LandingPage and UploadPage)
    - onClickUploadButton()
        - Called when `upload-button` is clicked
        - Triggers the upload process of the `image pond` external component. Calls Demowidget's `getNewPillId`, `updateProductInfo`, `toggleResultModal`, and `getImageId` in order
5. DemoWidget  
    Widget to upload image. Shows result through `modal` from `material-ui`.
	- getNewPillId()
		- calls `setNewPill(id)` action where id is the result from UploadWidget.
	- getImageId()
		- calls `setImageId(id)` action where id is the result from UploadWidget.
	- updateProductInfo()
		- Takes the response from UploadWidget and saves the pill info to current state.
	- onAddNewPill()
		- calls `addUserPill` action where id is the result from uploadWidget.
	- toggleAcceptPill()
		- redirects user to `/login` page
	- toggleResultModal()
		- Opens(closes) the result modal
	- toggleCustomPill()
		- redirects user to `/custompilladd` page

6. DashboardPage
	Landing page for existing users. Renders different subpages within this page. 
	The rendering decision is made by refering to an index stored at redux store
	- onChangeDashboard()
		- Calls the `changeDashboard` action and sets the index to render in redux store

7. NotificationSetting Widget (in Dashboard page)
	Displays user notification setting & notification time for individual pills. 
	
8. SettingItem
    Displays the name and on/off of a single notification setting
	- toggleChecked():
		- Called when `onoff-switch` is clicked
		- Calls `editNoti` action which changes the notification setting from on/off to off/on
		
9. MyPill Widget
    Works as a container for a list of 'PillComponent's. Shows a `material-ui Dialog` for adding pills, which renders `UploadWidget`
    - addPillHandler():
	    - Called when `add-new-pill-button` is clicked. 
	    - Open a `material-ui Dialog` which will render the usual `UploadWidget`
    - closeAddPillHandler():
	    - Called when `close-dialog` is clicked
	    - Close the `material-ui Dialog`
    - onClickManualButton():
	    - Called when `add-pill-manually` is clicked
	    - Redirect to `/manuallyadd`

10. PillComponent (on MyPill Widget)
	Pill item to show each of the pill in the pill list in `MyPill`
	- onClickDeletePillButton()
        - Called when `delete-pill-button` has been clicked
        - Action: call `deleteUserPill` action and delete the pill from the user
    - onClickPillHandler()
        - Called when the user clicks a pill item on the pill list
        - Action: call `getPill` and get pill detail from backend. 
        - Call `changeDashboard` and make `Dashboard` render `pillDetail`

11. PillDetail
    Shows pill data in detail. Get the pill detail from redux store
    - onChangeImage()
	    - Called when `askUpload` has been clicked
	    - Action: query for new image to change the original image of the pill
    - goBackHandler()
        - Called when `go-back-button` has been clicked
        - Action: Call `changeDashboard` and make `Dashboard` render `MyPill`
        

12.  PillNoti
     Manages pill notification schedule. Displays and edits what time each notification is to be made through `material-ui KeyboardTimePicker`. Maintains time of a pill in container state until write to backend
     
	 - editTimeHandler()
        - Called when time is edited in `KeyboardTimePicker`
        - Action: Sets the current state to reflect new time
	 - onClickEditButton()
        - Called as when `edit-button` is clicked. 
        - Action:Triggers edit mode(can change time through `KeyboardTimePicker`) on
	 - onDeletePillNoti()
       - Called when `delete-pillnoti-button` is clicked.
       - Action: delete a specific time item. from current state
     - onConfirm()
	     - Called when `done-button` is clicked
	     - Action: call `editWebnoti` action and apply change to backend
     - onCancel()
	     - Called when `cancel-edit-button` is clicked
	     - Action: restore all changes from container state
     - onAddPillNoti()
	     - Called when `add-button` is clicked
	     - Action: Add a new notification time to current pill through current state

14. AccountSetting 
    Page for changing email, password, and name
    - onEditInfoButtonClick()
        - Called when user clicks on `confirm-button` after editting user info
        - Action: Confirm user has input accordingly to regex and call `editUserInfo` action
    
15. TelegramSetting
    Page for registering telegram account and receiving Telegram token
    - onEditButtonClick()
        - Called when user clicks on `submit-button` after editting user info
        - Action: call `registerTelegramAccount` action. Verify telegram account and display token from telegram server
    

#### Redux Reducers
The following is a diagram of the connection between React component and Redux reducers. The circles indicate different components, as depicted above. The orange boxes indicate different reducers, and the arrow indicate a relation between the component and the reducers. 
#### Redux Reducers
The following is a diagram of the connection between React component and Redux reducers. The circles indicate different components, as depicted above. The orange boxes indicate different reducers, and the arrow indicate a relation between the component and the reducers. 
 
1. UserReducer
    - Reducer managing logged-in user's account information
    - Handles and provides current user nickname and miscellaneous information.

2. PillReducer
    - Reducer managing logged-in user's pill information
    - Handles and provides current user's pill list and specific pill detail, when asked to do so.

3. NotiReducer
    - Reducer managing logged-in user's notification setting information
    - Handles and provides current user's notification setting, when asked to do so.
    
4. IntervalSettingReducer
    - Reducer that manages each user's notification interval configuration
    - Holds and manipulates stored list of {start_time, send_time, end_time} per each notification interval.
    
5. DialogReducer
    - Reducer that manages end-user UI state of alert dialog
    - Is compatible with Material UI alert dialog state
    
6. DashboardReducer
    - Reducer that manages end-user UI state for currently showing page under dashboard
    - Is compatible and interacts with Material UI based components


#### Redux Action Creators
1. signinUser
    - Asynchronous Action Creator called when user tries to log in
    - Sends email & password to backend, and receives login `success | failure` status,  
    along with `session cookie`.

2. signupUser
    - Asynchronous Action Creator called when user tries to sign up
    - Sends account information to backend, and receives signup `success | failure` status
    
3. signoutUser
    - Asynchronous Action Creator called when user tries to log out
    - Sends account information to backend, and receives signup `success | failure` status
    
4. getUserInfo
    - Asynchronous Action Creator to fetch user based data from backend
    - Sends user information to backend, and receives user information along with status code

5. editUserInfo
    - Asynchronous Action Creator to modify user based data in backend
    - Sends user information to backend and receives modification `success | failure` status
    
6. editNoti
    - Called to edit notification configuration information of the logged in user
    - Sends notification configuration to modify and receives `success | failure` status
    
7. registerUserDevice
    - Called when user logs in, and sends his/her device information to backend
    - Sends received FCM token to backend and receives status accordingly
    
8. deleteUserDevice
    - Called to delete user's physical device after signing out
    - Sends user id with the token to delete the user's associated device from backend
    
9. getUserPills
    - Called to retrieve logged in user's registered pill information
    
10. addUserPill
    - As name suggests, called to add new pill to the logged in user
    
11. addLazyPill
    - Called to first handle the demo widget's product, then to add it to the logged in user
    
12. setNewPill
    - Called to modify the new pill status in frontend
    
13. setRenderCustomPill
    - Called to set the primary custom pill to render to the dashboard
    
14. setImageId
    - Asynchronous Action Creator called to set a new image id associated with a pill
    
15. addUserPillImage
    - Asynchronous Action Creator to register new pill image to the added pill
    
16. deleteUserPill
    - Called to remove the given pill from the user's registered pill list
    
17. getPill
    - Called to get all registered pill list in the database for auto-completed search list

18. getWebNoti
    - Called to get the current user's web notification setting configuration status from the backend
    
19. editWebNoti
    - Paired with getWebNoti, used to modify the logged in user's web notification configuration

20. handleDialogClose
    - Called to manage the logged in user's UI status, to close the opened alert dialog
    
21. handleDialogReset
    - Paired with handleDialogReset, used to open the alert dialog for the logged in user
    
22. changeDashBoard
    - Used for managing the end-user's UI status, to change the currently showing dashboard page



### Backend API
The following is our backend API design

| Model                | API                           | GET                                   | POST                                | PUT                                       | DELETE              | PATCH |
|----------------------|-------------------------------|---------------------------------------|-------------------------------------|-------------------------------------------|---------------------|-------|
| User                 | api/user/signin/              | x                                     | Processes user signin               | x                                         | x                   | x     |
|                      | api/user/signout/             | Signs out user                        | x                                   | x                                         | x                   | x     |
|                      | api/user/signup/              | x                                     | Adds new user                       | x                                         | x                   | x     |
|                      | api/user/                     | x                                     | x                                   | Updates setting of user #id               | x                   | x     |
|                      | api/user/noti-setting/         | x                                     | x                                   | Updates notisetting of user #id           | x                   | x     |
|                      | api/token/                    | x                                     | x                                   | x                                         | x                   | x     |
| Vision               | api/vision/                   | x                                     | Receives and sends image to google  | Change user's image to given one          | Delete user's image  | x     |
| Pill                 | api/pill/                     | Get pill list for user            |                                     | x                                         | x                   | x     |
|                      | api/pill/:pill_id/                 | x                         | Add new pill for user               | Update pill data                          | Delete the pill     | x     |
|                      | api/allpills/                 | Sends all pills to user             | x                                     | x                                         | x                   | x     |
| NotiSetting          | api/noti-setting/             | Sends user's notification setting   | x                                     | x                                         | x                   | x     |
| FCMDevice            | api/registerdevice/           | x                                     | Registers user's device             | x                                         | Delete user's device  | x     |
| TelegramChatbot      | api/telegram/                 | Receives telegram chat message        | Sends telegram chat message         | x                                         | x                   | x     |
| TelegramUser         | api/register-telegram/        | x                                     | Registers telegram user account     | x                                         | x                   | x     |
| WebNotification      | api/webnoti/                  | Get web notification list for user    | x                                   | |  | x     |
|                      | api/webnoti/:pill_id/         | x      | x                                   | Update webnotification of pill #pill_id |  | x     |
| NotificationInterval | api/notification-interval/    | Sends user's notification intervals   | Registers user's notification intervals  | Modifies notification intervals   | Deletes notification intervals   | x     |
|                      | api/notification-in-interval/:interval_id/   | Sends user's all notifications in the interval                      | x                                   | x       | x           | x     |



For each model, the JSON format should be as follows
* User: `{email: string, name: string, password: string}`
* Pill: `{pill_id: integer,` 
`take_method, product_name, expiration_date, functions, store_method, company_name, standards, precautions, take_method_preprocessed: all string}`
* NotificationSetting: `{enable_noti: boolean, enable_segregate: boolean, enable_kakao: boolean}`
* WebNotification: `{activated: boolean, datetime: string}` 
	* `datetime` takes form of any of the following examples: `[[900], [900, 1900], [900, 1300, 1900]]`
* Vision: `{filepond: binary file}`
* FCMDevice: `{token: FCM_Token}`
* TelegramChatbot: `{chat_id: int, username: string, message: string, image: binary file}`
* TelegramUser: `{telegram_username: string, telegram_first_name: string, telegram_last_name: string}`
* NotificationInterval: `{send_time: string time, start_time: string time, end_time: string time}` 

The implementation detail of the API should be as follows
* POST `api/user/signin/`:

	If successful, log in and return `NotificationSetting` of the user with `200` If fail, respose with `401`
* GET `api/user/signout/`:

	If the user is authenticated, log out and respond with `204` If user is not authenticated, respond with `401`
* POST `api/user/signup/`:

	Create a user with the information given and respond with `201`
* PUT `api/user/`:

	Modify the user setting given by input JSON and respond with `200`
* PUT `api/user/noti-setting/`:

	Modify the user's notification settings given by input JSON and respond with `200`
* POST `api/vision/`:

    Retrieve image file from binary file, and associates it with the user. Respond with `200`
* PUT `api/vision/`:

    Modifies the user's registered image on this pill to the given image file. Respond with `200`
* DELETE `api/vision/`:

    Deletes the associated user's image from DB, and respond with `200`
* GET `api/pill/`:

	Get a list of `Pill` conected with the user (obtained to request.user) and respond with `200`
* POST `api/pill/pill_id/`:

	Add a pill of `pill_id` (this is a global, DB wise index) to the user's pill list. Respond with `201` If pill already exists in user's list, respond with `400`
* DELETE `api/pill/pill_id/`:

	Delete a pill of `pill_id` from user's pill list. Respond with `204` If pill doesn't exist in user's list return `400`
* GET `api/allpills/`:

    Sends all pills in the dataset, and respond with `200`. Respond with `401` if user is not authenticated.
* POST `api/registerdevice/`:

    Receives FCM token from the request, and registers it with foreign key User. Respond with `200`
* DELETE `api/registerdevice/`:

    Delete the given users token from the request, and respond with `200`
* GET `api/telegram/`:

    Sends back the authenticated user's registered telegram, and respond with `200`. If user does not have any associated telegram account, respond with `404`
* POST `api/telegram/`:

    Logic for sending response chat messages from chatbot to telegram users. Always respond with `200`, since telegram API requires to do so.
* POST `api/register-telegram/`:

    Registers the given telegram account information with the requested user. Respond with `200`
* GET`api/web-noti/`:

	Get a list of `WebNotification` model of user and respond with `200`
* PUT `api/web-noti/pill_id/`:

	Modify the web notification setting of specific `pill_id` given by input JSON and respond with `200` If pill doesn't exist in user's list return `400`
* GET `api/notification-interval`:
    
    Sends back all intervals registered to this user. Respond with `200`
* POST `api/notification-interval`:

    Receives send/start/end time for the new interval, and create new interval for the requested user. Respond with `200`
* PUT `api/notification-interval`:

    Searches the given notification-interval with an id, and modifies it with the requested information. Respond with `200`
* DELETE `api/notification-interfval`:

    Searches the given notification-interval with an id, and deletes it from the user. Respond with `200`
* GET `api/notification-in-interval/:interval_id`:

    Quires all notifications that belong to the given interval, and sends them back. Respond with `200`


### Deployment Plan
![Copy of Sprint2-Poster Archi](https://user-images.githubusercontent.com/38969914/71001835-7348a700-2121-11ea-92c3-7b606bccfab9.png)

Deployment is done through `Nginx`. The specific details are as follows
* The domain name is `https://www.pillbox.me`. SSL encryption is supported for secure connection. 
* Backend server is built on `MySQL` for better security and robust response to a multitude of users
* `uWSGI is used to connect the `django` backend with `Nginx`. 
* The system uses `Firebase BAAS`, `Telegram Bot`, and `Google Cloud Vision API` as its external services. These services are triggered from the frontend/backend service(React/django), respectively. They are given the domain address, rather than `localhost`, to refer to. 
* Within frontend code, we need to change respective places refering to backend from `localhost:8000` to our domain address. 


## Implementation Plan

Our feature can be divided into largely two features: OCR product label parsing and Notification sending. Each features are independent of each other(provided we mock the counterpart) and so in essence they may be developed in parallel. However we choose to focus focus on a working OCR product label parsing feature as our short term goal before the mid term report. A detailed sprintwise implementation plan is as follows

Sprint 3: OCR product labeling, basic frontend structure(login, pill list, etc.)
Sprint 4: Notification sending
Sprint 5: Notificiation sending in accordance with advanced options
Sprint 6: Wrapup, debug, deploy

We intend to implement simple versions of features first, and then move on to advanced features. For example, regarding the NotificationInterval feature, we first confirm that the feature works at a static interval of 8 hours. After that we take user inputs to set intervals. For web notifications we first confirm the feature works with only one time per supplement, and then move on to multiple notificiations per day. This will give us a working prototype at the end of each sprint, and give us a hard ground from which we can move on to more dependent, advanced features. 

The challenges to the development is as follows: 
* We have to find an acceptable way to integrate the VisionAPI into our application
* We have to find a way to combine parsed text boxes from labels and form a query string to send to our database. 
* We have to find a way to effectively send notifications at designated times based on the string text we have stored in our models. 

Testing is to be done alongside development. This means unit test and functional test will be performed before committing and pulling. We believe in the sprit of testing as we code, and the time we can save in the long run by having code that is (comparatively) bug free. Acceptance/Integration tests will be conducted at the end of each sprint from Sprint 4. 



Below is our implementation plan. 

| *Page*              | *Feature*                                      | *Difficulty* | *Time(Hour)* | *Sprint* | *Assignee* |
|---------------------|------------------------------------------------|------------|------------|--------|----------|
| Landing             | Login/signin link                              | 1          | 3          | 3      | JinSun     |
|                     | Session Module(backend)                        | 2          | 5          | 3      | JeeHoon     |
| Login               | Login Feature                                  | 1          | 3          | 3      | JinSun     |
| Signin              | Signin Feature                                 | 1          | 3          | 3      | JeongWon     |
| UploadWidget        | Image accepting                                | 2          | 5          | 2      | JaeHun     |
|                     | OCR API trigger                                | 3          | 10         | 3      | JaeHun     |
| ConfirmWidget       | Widget frontend                                | 2          | 3          | 3      | JeeHoon     |
|                     | Parsing data from OCR API                      | 4          | 15         | 3      | JeeHoon     |
| Dashboard           | Render different tabs                          | 1          | 3          | 3      | JinSun     |
| MyPills             | Implement pill component                       | 1          | 4          | 4      | JeongWon     |
|                     | Implment pill list                             | 1          | 4          | 4      | JeongWon     |
|                     | Notification time input widget                 | 2          | 8          | 5      | JeeHoon     |
| PillData            | Implment pill data display(text)               | 1          | 4          | 4      | JaeHun     |
|                     | Implement pill data display(image)             | 2          | 5          | 4      | JaeHun     |
|                     | PillData module(backend)                       | 2          | 5          | 4      | JeongWon     |
| NotificationSetting | Notification setting change                    | 1          | 3          | 4      | JinSun     |
|                     | Notification Interval accept widget(basic)     | 2          | 6          | 5      | JinSun     |
|                     | Notification Interval accept widget(complex)   | 3          | 10         | 5      | JeongWon     |
| OtherSetting        | Setting change                                 | 1          | 3          | 3      | JaeHun     |
|                     | User module(backend)                           | 2          | 5          | 4      | JeeHoon     |
| Notification        | Sending notification(basic)                    | 2          | 6          | 4      | JinSun     |
|                     | Sending notification(complex behavior/setting) | 3          | 10         | 4      | JinSun     |
| Common              | CSS                                            | 1          | 10         | all    | all      |
| Common              | Logout Feature                                 | 1          | 5          | 4      | JeongWon     |

## Testing Plan
All test will be conducted in an automated manner using the tools discussed in class and in practice sessions. The automated tools allow us to cover a wider range of test items with ease. This will help us make a (relatively) safer code and save a lot of time in the long run.

### Unit Testing
EVERY components, reducers, and modules will be tested BEFORE being committed. A code coverage percentile of more than 90% is expected. Unlike HW2, we will focus on making *good* tests that are robust and will capture unexpected behavior. Different units and external connections(database, JSON request, etc. ) will be mocked, and each units are going to be tested separately. 

* Frontend: Jest
* Backend: Python Unit Test
### Functional Testing
EVERY API will be tested with Jasmine and Python Unit Test. We will especially check the functional behavior of our OCR API. We will mock our models while conducting API tests. We will also place our focus on preventing nonexpected malicious behaviors from unauthorized users. 

### Acceptance & Integration Testing
We will test our user stories with Travis CI. 

## Revision History

* Rev.0.2.1 2019-10-15
    * initial version
* Rev.0.2.2 2019-10-17
    * added components for landing page / login / upload widgets
* Rev.0.2.3 2019-10-17
    * added redux action creators / reducers for landing page / login / upload widgets
* Rev.0.2.4 2019-10-17
    * added redux action creators / reducers & backend API for notification setting widgets & /notification
* Rev.0.2.5 2019-10-18
    * added redux action creators / components for receiving pill data after user logs in
* Rev.0.2.6 2019-10-18
    * added notification action creator/reducer & minor modifications
* Rev.0.2.7 2019-10-18
    * added testing
* Rev.0.2.8 2019-10-18
    * added frontend diagrams & implementation plan
* Rev.0.2.9 2019-10-18
    * added descriptions for Model&Control of the MVC architecture
* Rev.0.2.10 2019-10-18
    * added more description for testing & implementation detail
* Rev.0.4.1 2019-11-12
    * edited backend API to match current development status
* Rev.0.5.0 2019-12-17
    * edited backend API to match the final project specifications
* Rev.1.0.0 2019-12-17
    * edited frontend API to match final project specifications & add deployment plan info