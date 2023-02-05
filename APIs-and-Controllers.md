## APIs and Controllers

### Our API
>Our Flask backend server will have have a single endpoint that receives the 'raw' scanned text from the front end, which will obtain using Apple Vision Framework. On receiving the text, it will make calls to NLTK or other NLP tools to parse out keywords from the raw text. Important keywords include dates, times, locations, names, and other important words. Once the keywords have been collected and categorized, the server will package them into JSON and send them back to the frontend. Tentative plan for the json is [keyword, type, importance]. Importance would be a measure such as frequency within the text or specificity of the word (e.g. Australian Shepherd vs. dog)

### Other APIs
1. Apple Vision Framework 
>* Call Apple Vision Framework to obtain scan of journal pages when the user points the camera at their journal. 
>* Send the text transcript to the flask backend server.

2. Apple PhotoKit, EventKit, HealthKit
>* Using PhotoKit, retrieve photos and videos on the user's phone in accordance with the keywords, especially corresponding to date, locations, and other keywords using content recognition. 
>* Using EventKit, retrieve calendar events and reminders from the day or otherwise according to keywords.
>* Using HealthKit, retrieve fitness data from the day or otherwise associated with keywords.

3. Apple Augmented Reality
>* Display images, videos, calendar events, fitness data, and any other media using Apple's AR tools around the notebook. 

4. (tentatively) other APIs
>* Retrieve music from Spotify using Spotipy.
>* Find related content via MediaWiki Action API.
>* Access users' Google Calendar via its API. 