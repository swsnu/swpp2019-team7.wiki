# PillBox
## 15/10/2019 version 0.2
## System Architecture
General high level picture

### Model
one table in DB = 1 model. Relations

### View
![Untitled Diagram (3)](https://user-images.githubusercontent.com/40828573/66250389-0f971a80-e77d-11e9-899c-7bf2378833bf.png)

### Controller
What part of frontend connects to what part of backend?

## Design Details

### Frontend Design
components, subcomponents, services, : block of component title v. content
 frontend relations The picture with arrows  
TODO: delete above statements

#### Components
1. LandingPage
    - getSession()
        - Checks if session cookie is in local storage
        - Retrieves cookie if exists, else return null

    - onLoginClicked()
        - Pops up the LoginWidget

    - onSignUpClicked()
        - Pops up the SignupWidget
        
2. LoginWidget (in LandingPage)
    - onLoginButtonClicked()
        - Called when email / password input typed, and `login-button` clicked
        - Action: sendLogin
        
3. SignUpWidget (in LandingPage)
    - onSignupButtonClicked()
        - Called when email / password input typed, and `signup-button` clicked
        - Action: sendSignUp
        
4. UploadWidget (in LandingPage and UploadPage)
    - onUploadButtonClicked()
        - Called when `upload-button` in landing page clicked
        - Shows browser's upload UI unit
        
    - onUploadCallback()
        - Called when image file selected from browser's upload UI unit
        - Fetches image file from local directory
        - Action: SendImageForParsing

#### Redux Action Creators
1. sendLogin
    - Asynchronous Action Creator called when user tries to log in
    - Sends email & password to backend, and receives login `success | failure` status,  
    along with `session cookie`.

2. sendSignUp
    - Asynchronous Action Creator called when user tries to sign up
    - Sends account information to backend, and receives signup `success | failure` status
    
3. sendImageForParsing
    - Called when user uploads image in `UploadWidget`
    - Sends serialized image file to backend, and asynchronously receives fetched commodity  
    data.


#### Redux Reducers
1. SessionReducer
    - Store Reducer managing end-users' session information
    - __INVARIANT__: If unexpired session cookie is stored in local storage,  
    it is always synchronized with cookie info managed by SessionReducer.
    
2. AccountReducer
    - Reducer managing logged-in user's account information
    - Handles and provides current user nickname and miscellaneous information.

### Backend API
The following is our backend API design

 Model | API            | GET | POST | PUT | DELETE | PATCH |
|-------|-----|-----|------|-----|--------|-------|
| User | api/user/login | x | Provides session cookie | x | x | x |
|  | api/user/signup | x | Invalidates session cookie | x | x | x |
| Image & VisionAPILog | api/parse/image | x | Receives image and calls vision API | x | x | x |


### Deployment Plan

## Implementation Plan

Below is our implementation plan

| Page  | Feature | Difficulty | Developer Day(s) | Sprint | Person | Challenge |
|-------|-----|-----|------|-----|--------|-------|
|       |     |     |      |     |        |       |
|       |     |     |      |     |        |       |
|       |     |     |      |     |        |       |

## Testing Plan
### Unit Testing
### Functional Testing
### Acceptance & Integration Testing

## Revision History

* Rev.0.0.1 2019-10-15
    * initial version
* Rev.0.0.2 2019-10-17
    * added components for landing page / login / upload widgets
* Rev.0.0.3 2019-10-17
    * added redux action creators / reducers for landing page / login / upload widgets