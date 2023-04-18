## APIs and Controllers

### Our APIs
>Our Flask backend server will have have a single endpoint that receives the 'raw' scanned text from the front end, which will obtain using Apple Vision Framework. On receiving the text, it will make calls to NLTK or other NLP tools to parse out keywords from the raw text. Important keywords include dates, times, locations, names, and other important words. Once the keywords have been collected and categorized, the server will package them into JSON and send them back to the frontend. Tentative plan for the json is [keyword, type, importance]. Importance would be a measure such as frequency within the text or specificity of the word (e.g. Australian Shepherd vs. dog)

### Apple Vision Framework
> The Vision framework is another Apple framework that provides an API for performing image analysis and recognition tasks on both still images and video frames. It includes powerful tools for various computer vision tasks, such as detecting faces and facial features, recognizing text, tracking objects, and classifying images. The framework uses machine learning models to perform these tasks, making it highly efficient and accurate. In the code, the Vision framework is used to:
>* Transcribe the photo selected by the user into digital text and send the text transcript to the Flask backend server to be parsed for keywords and dates.
>* Classify the content of images using the VNClassifyImageRequest class, which helps to identify the main subjects or objects in the image.
>* Perform the classification request on the image data with the help of the VNImageRequestHandler class.
>* Filter the classified images based on the given keywords and confidence levels, allowing the app to show only relevant images to the user.

> Code sources and links:
>* [The code for transcribing a photo into digital text](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ContentView.swift#L91-L102)
>* [The code for sending the transcribed text to the backend server](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/ContentView.swift#L104-L142)
>* [The code for classifying images based on dates and keywords](https://github.com/jttimko5/status418/blob/main/frontend/SmartNote/ImageExtraction.swift#L11-L219)

### Apple Photos Framework
> The Photos framework is an Apple framework that provides an API to access, manage, and organize the user's photo and video library. It allows developers to build applications that can interact with the user's media assets, such as fetching photos and videos, creating and managing albums, and editing asset metadata. The framework also handles user privacy and permissions, ensuring that the user has full control over which applications can access their media library. In the [code of image extraction](https://github.com/jttimko5/status418/blob/main/frontend/SmartNote/ImageExtraction.swift#L11-L219) and the [code of video extraction](https://github.com/jttimko5/status418/blob/main/frontend/SmartNote/ExtractVideo.swift#L3-L33), the Photos framework is used to:
>* Fetch the user's photos and videos using PHAsset.fetchAssets(with: .image, options: fetchOptions) and PHAsset.fetchAssets(with: fetchOptions).
>* Create and configure fetch options with filters, predicates, and sort descriptors to narrow down the search results.
>* Retrieve the local identifiers of the fetched assets, which can be used to display the images or videos in the app.

### Apple PhotoKit, EventKit, HealthKit
> Using PhotoKit, retrieve photos and videos on the user's phone in accordance with the keywords, especially corresponding to date, locations, and other keywords using content recognition. 
> Using EventKit, retrieve calendar events from the date(s) that are passed into the function. [The function](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/EventAccess.swift#L22) creates a window of a day on either side of each date, and accesses the event store to retrieve any calendar events within those windows. It concatenates these into a '\n' separated string and returns that.
> Using HealthKit, retrieve step count fitness data from the date input. [The function](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/frontend/SmartNote/HealthAccess.swift#L80) handles authorization and asynchronous retrieval of step data from the health store. It then sums the steps over the entire date and stores this in a published variable so it can be read.

### Apple Augmented Reality
> Display images, videos, calendar events, fitness data, and any other media using Apple's AR tools around the notebook. 

### Other APIs
> Although its results were never delivered to AR, we used googleNews API to fetch headlines from the relevant date. ([link to the function](https://github.com/jttimko5/status418/blob/4ddecbd808e992914d6a578685acbf2fd21ac9cc/backend/backend/get_news.py#L6-L25))