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


#### Redux Reducers


### Backend API
The following is our backend API design

| Model | API | GET | POST | PUT | DELETE | PATCH |
|-------|-----|-----|------|-----|--------|-------|
|       |     |     |      |     |        |       |
|       |     |     |      |     |        |       |
|       |     |     |      |     |        |       |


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