## APIs and Controllers

1. Apple Vision Framework 
>* Call Apple Vision Framework to obtain scan of journal pages when the user points the camera at their journal. 
>* Send the text transcript to the flask backend server.

2. Flask Backend, NLTK
>* Receive text transcript from front end.
>* Use NLTK (or other NLP tools) to parse out keywords, including dates, locations, and other important words.
>* Send a list of keywords back to the frontend. 

3. Apple PhotoKit, EventKit, HealthKit
>* Using PhotoKit, retrieve photos and videos on the user's phone in accordance with the keywords, especially corresponding to date, locations, and other keywords using content recognition. 
>* Using EventKit, retrieve calendar events and reminders from the day or otherwise according to keywords.
>* Using HealthKit, retrieve fitness data from the day or otherwise associated with keywords.

4. Apple Augmented Reality
>* Display images, videos, calendar events, fitness data, and any other media using Apple's AR tools around the notebook. 

5. (tentatively) other APIs
>* Retrieve music from Spotify using Spotipy.
>* Find related content via MediaWiki Action API.
>* Access users' Google Calendar via its API. 