## Model and Engine

# Story map
![status418 story map](https://user-images.githubusercontent.com/104288141/216850526-bdbc113a-ac56-41f3-9909-03e4884df21e.png)


# Engine architecture
<img width="877" alt="image" src="https://user-images.githubusercontent.com/104288141/216851372-f41f4e94-98f5-485d-b307-187228353286.png">

We use the Python Flask framework for our backend server. The server is responsible for handling the word-parsing function as well as sending extracted keywords back to the front. Our server will be deployed as a Docker application, while hosted and run on AWS.

Since this is an under-developed project, we will keep a rich goal of also making the server responsible for local/online storage, but for now we will keep the text storage to the user's phone local storage.

scan on phone -> convert to text -> send to server -> giveback keywords