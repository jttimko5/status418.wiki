# Story Map
![status418 story map](https://user-images.githubusercontent.com/104288141/216850526-bdbc113a-ac56-41f3-9909-03e4884df21e.png)

## Media Integration
The core of our app comes from finding media that is relevant to the user's journal entries and displaying it in augmented reality. To create a comprehensive experience for the user, we source media from a variety of Apple features, including photos, videos, calendar, and health.

[Code for Photos Access](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ImageExtraction.swift#L118)

[Code for Videos Access](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ExtractVideo.swift#L3)

[Code for Calendar Access](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/EventAccess.swift#L22)

[Code for Health Access](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/HealthAccess.swift#L80)

When a user submits their journal entry and opens up the AR View, a dispatcher calls each of these functions on a seperate thread, and then displays their results on the main thread [Dispatcher Code](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/SmartNoteARView.swift#L46).


# Engine Architecture
<img width="877" alt="image" src="https://user-images.githubusercontent.com/104288141/216851372-f41f4e94-98f5-485d-b307-187228353286.png">

## Backend server
We use the Python Flask framework for our backend server. The server is responsible for handling the word-parsing function as well as sending extracted keywords back to the front. Our server will be deployed as a Docker application, while hosted and run on AWS.

Since this is an under-developed project, we will keep a rich goal of also making the server responsible for local/online storage, but for now, we will keep the text storage to the user's phone local storage.

The basic working flow will be: scan on phone -> convert to text -> send to server -> giveback keywords.

## Frontend Server
We are working on the development of an IOS application with Swift and all the frontend components should be done with Swift. 

#### Handwriting Recognization
We are going to use Apple Vision Framework to retrieve the text from the journals and then send the text to the backend for keyword extraction. 

#### Media and Images
The media and images will be accessed by third-party SDKs SDWebImage and Alamofire, and using CocoaPods as the open-source package manager. The app will be able to access the users' albums and cameras after permission are granted. We are using apple vision framework API with camera access, which helps to take and scan photos that contain the users' handwritten text and send it to the backend.

#### Text Conversion and AR Display
After the Flask backend received the converted text, it will split the text into multiple parts, and automatically extract the keywords from the content. The extracted keywords will be sent back to the front, while we will use PhotoKit, EventKit and HealthKit supported by Apple to display the keywords related event. For all API related issues or functionality, please visit the APIs and Controllers part.