## UI/UX Flow Chart
<img width="1231" alt="Screenshot 2023-03-20 at 11 19 10 AM" src="https://user-images.githubusercontent.com/57604132/226386015-75bb3112-118a-47e5-9cec-342e0c012033.png">

[Figma Link](https://www.figma.com/file/EdsJp3AdsvTaDFxrjYMWHy/SmartNote-Flow-Map?node-id=21-88&t=0p3zy6tG3X7sEW1q-0)

## UI/UX Design
Our UI/UX can be broken down into 3 different sections:
1. Scanning the journal entry
2. Correcting or adding keywords/dates
3. Interacting with relevant media displayed in AR

## Scanning the Journal Entry
![IMG_9788](https://user-images.githubusercontent.com/55719290/232631878-bd431793-d434-4764-b9b2-cf32c12ba955.PNG)

<img width="1157" alt="Screenshot 2023-03-20 at 11 25 07 AM" src="https://user-images.githubusercontent.com/57604132/226387610-89171a9d-117f-4a87-95c5-3af5f737eb5c.png">

When a user opens the app, they will be presented with a blank screen containing 3 buttons to choose from. There is a clear camera button, a photo gallery button, and an arrow which will bring them to the next view. We chose these buttons based on results from our usability testing. While 80% of our testers succeeded in opening up the camera and taking a scan of the journal, there was some confusing on whether or not the scan was taken automatically or not. In order to combat this, the camera button will open up the typical camera screen all iPhone users are familiar with. From here, they can take a picture and choose to either retake it or continue with that photo, thus allowing users to correct any mistakes they might make while taking the picture. 

<img width="283" alt="Screenshot 2023-03-20 at 11 29 31 AM" src="https://user-images.githubusercontent.com/57604132/226388842-3be7940d-8c03-488f-92d1-129e7a3c4fda.png">

In addition, we added a photo gallery button that allows users to choose a previously taken picture as their journal scan because we thought this gave more flexibility to the customer. We picked a common photo gallery picture to make this option clear to the user. Once the user is satisfied with their picture of their journal, they will click the arrow and move onto the next part of the UI/UX flow.

Our photo scanning UI/UX: [Here](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ContentView.swift#L22-L89)
and handlers for the photo objects: [Here](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ImageView.swift#L12-L49)

## Correcting or Adding Keywords/Dates

<img width="606" alt="Screenshot 2023-03-20 at 11 34 30 AM" src="https://user-images.githubusercontent.com/57604132/226390162-bb01696a-2b71-4e71-a15f-0af3f5b70cc1.png">

Now that a scan has been taken, keywords and dates will be parsed from the picture using a handwriting recognition API and displayed in a list. The user has the ability to edit any keywords that may have a spelling error using the edit button, or delete keywords that were chosen that are not actually all that relevant to their journal entry by swiping left on the list. Furthermore, any keywords that were not picked up by the API can be manually added by the user using the + button. 

Based on our usability testing, there was little to no confusion in how to navigate this part of the UI/UX flow (users had 100% success rate in adding and modifying keywords), however we wanted to make it extra clear by adding a text box to add keywords and a 'Edit' button so that they know they can edit. We added the delete feature since doing the usability testing but are confident users will be able to find this feature since it is a commonly used action on the iPhone.

## Interacting with Relevant Media Displayed in AR

<img width="723" alt="Screenshot 2023-03-20 at 11 52 13 AM" src="https://user-images.githubusercontent.com/57604132/226395269-cfe566e5-1fd2-40d9-849a-6e8f2c3450ca.png">

This part of the usability flow deals with the media displayed in AR. During the usability test, users only had a 40% success rate when trying to move AR objects around. While this is not good, we believe that this is a result of the tests being done with paper mockups of the UI. When you see AR objects on an actual phone it is much more clear that they can be moved around. For the AR objects that can be interacted with such as photos, videos, and calendar events, we make it clear that there is an action associated with them. For the calendar events, there is a finger that indicates you can click on it to expand it to find out more about the date. For the photos, there is clear swipe functionality indicated by the dots and any videos or audio that comes up will have a play button over it.

It is worthy to note that during the usability testing users struggled with starting a new journal scan (only a 60% success rate). As a result, in the AR view there is a back button that allows users to navigate back to the list of keywords to make other edits and in this view the back button takes the user back to the homepage to start a new scan. This is a much better design than what was used during the usability test and very intuitive for the user to go back to the start of the user flow. 



