## APIs and Controllers

### Our API
>Our Flask backend server will have have a single endpoint that receives the 'raw' scanned text from the front end, which will obtain using Apple Vision Framework. On receiving the text, it will make calls to NLTK or other NLP tools to parse out keywords from the raw text. Important keywords include dates, times, locations, names, and other important words. Once the keywords have been collected and categorized, the server will package them into JSON and send them back to the frontend. Tentative plan for the json is [keyword, type, importance]. Importance would be a measure such as frequency within the text or specificity of the word (e.g. Australian Shepherd vs. dog)

### Other APIs
1. Apple Vision Framework 
>* Call Apple Vision Framework to transcribe the photo selected by the user into digital text [the call to vision](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ContentView.swift#L91-L102)
>* Send the text transcript to the flask backend server to be parsed for keywords and dates [the call to backend server](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ContentView.swift#L104-L142).

2. Apple PhotoKit, EventKit, HealthKit
>* Using PhotoKit, retrieve photos and videos on the user's phone in accordance with the keywords, especially corresponding to date, locations, and other keywords using content recognition. 
>* Using EventKit, retrieve calendar events from the date(s) that are passed in to the function. The function creates a window of a day on either side of each date, and accesses the event store to retrieve any calendar events within those windows. It concatenates these into a '\n' separated string and returns that. [the function](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/EventAccess.swift#L22-L64)
>* Using HealthKit, retrieve step count fitness data from the date input. The function handles authorization and asynchronous retrieval of step data from the health store. It then sums the steps over the entire date and stores this in a published variable so it can be read. [the function](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/HealthAccess.swift#L11-L97)

3. Apple Augmented Reality
>* Display images, videos, calendar events, fitness data, and any other media using Apple's AR tools around the notebook. 

4. other APIs
>* Although its results were never delivered to AR, we used googleNews API to fetch headlines from the relevant date. [the function](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/backend/backend/get_news.py#L6-L25)