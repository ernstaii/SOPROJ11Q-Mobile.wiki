## Description
This is the code documentation to the city game Hunted mobile app. This app provides a front-end to participants in the game and consumes an API through HTTP requests and a [Pusher](https://pusher.com/) socket connection to synchronise the game.
The codebase is structured using the Model, View, Viewmodel (MvvM) architecture.

## Services
### WebSocketService
A socket connection to our API that will be reused during the runtime of the application. It will initialize on a static scope to enforce no more than one connection per running app.
This class contains all available socket events to which handlers can be added and/or removed at any time.
#### Connected (property: get)
Whether or not the socket is currently connected to the API.
#### Connect
Connects the socket globally in the app instance.
#### Disconnect
Disconnects the socket globally in the app instance.

### GpsService
#### LocationChangedEvent (event)
Event called whenever the GPS has started and the current device's location changes.
#### StartGps
Start listening to location updates from the device's GPS. 
#### GpsHasStarted
Returns whether the app is currently listening to GPS location updates.

### HttpClientRequestService
#### Get
Makes a Get request to the API and returns its response.

Parameters:
* path: the relative path to the request you want to make.
#### GetAll
This methode is exactly like the Get request, but it can be extended with pagination, filtering and sorting.

Parameters:
* path: the relative path to the request you want to make.
#### Create
Makes a Create (Post) request to the API.

Parameters:
* path: the relative path to the request you want to make.
* parameters: extra parameters to add to the request.
#### Update:
Makes an Update (Put) request to the API.

Parameters:
* path: the relative path to the request you want to make.
* parameters: values to update. Can be an anonymous object.
#### Delete
Makes a Delete request to the API.

Parameters:
* path: the relative path to the request you want to make.
#### GetUrl
Prepares a URL with the IPAdress and API path.

Parameters:
* path: the relative path to the request you want to make.
#### GetHttpClient
Always returns a HttpClient with the DefaultHeaders "application/json".
#### FormUrlEncodedContent
Gets the properties of a class and puts them in a FormUrlEncodedContent.

Parameters:
* parameters: the parameters to convert to FormUrlEncodedContent.