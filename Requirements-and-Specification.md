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
         __THEN__ the **image upload widget** appears back, along with **Sorry Message**


  * Acceptance test:

### Major Feature 2: Supplement Management
### Major Feature 3: Notification Management
### Major Feature 4: Misc.


## Iteration Plan

## UI Requirements

## Revision History
* Rev.1 2019-09-28
    * initial version
* Rev.2 2019-09-29
    * added feature 1, as model form for our specification  
    `TODO: add acceptance test for feature 1`
