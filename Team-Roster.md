## Team Roster

- Thomas Day

- Jack Timko
> - Contributions: In the first phase of development I made it so a hardcoded list of keywords would be displayed in a list in a second view. The keywords could be edited, deleted, and added to if necessary. In the second stage I made it so that the image selected in the ContentView was parsed for text using Vision which is a text recognition API. Once parsed, the view would change to KeywordView and make a call to the backend server with the recognized text and keywords and dates would be chosen from it and returned to the front end. The returned keywords would then populate the list and the date section on the KeywordView. 

- Tim Stauder
> - Contributions: During the skeleton stage of development, I created the components to obtain a photo in the app. The user could either take a picture or access photos that are already taken on their phone. The photo would be stored in the app so that it could later be used for scanning text. During the MVP stage of development, I worked to obtain access to various types of data on the user's phone based on keywords from the journal and user input. Specifically, I used the date of the journal entry to retrieve calendar events from around the relevant day and to retrieve the user's step count from the relevant day. All of this work occured in the frontend and handled user permissions and data store queries. Also for the MVP stage, I began work on a backend python file that would retrieve top news headlines from the relevant date. This was functional, but the headlines never reached AR display. Additionally, I initially proposed this project and heavily contributed to design decisions throughout development. 

- Baron Chen
> - Contributions: I developed code for analyzing and fetching photos and videos from the user's device based on specified keywords and dates. The code uses the Photos and Vision frameworks to access, filter, and classify the user's media assets. I implemented two main functions, showPhotosForKeywords and fetchVideoIdentifier, for finding and displaying relevant photos and videos alongside journal entries or other related information. Additionally, I created helper functions to keep the code modular and maintainable. My contributions focus on enhancing the app experience by providing contextually relevant media content.

- Zhihao Yang

- Kane Sweet