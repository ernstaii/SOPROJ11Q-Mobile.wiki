## Description
This is the code documentation to the city game Hunted mobile app. This app provides a front-end to participants in the game and consumes an API through HTTP requests and a [Pusher](https://pusher.com/) socket connection to synchronise the game.
The codebase is structured using the Model, View, Viewmodel (MvvM) architecture.

## ViewModels
### MapViewModel
#### IsEnabled (property: get, set)
Enables/disables the touch of the user with the mapView
#### GameHasEnded (property: get, set)
Wether the game has ended
#### MyLocationUpdated
Action to execute when the device location has updated.

Parameters:
* newLocation: the new location that has been detected.
#### SetMapView
Sets the map view and initializes the map.
#### StartIntervalTimer
Starts the timer that goes off 5 seconds before the game's interval duration.
#### StopIntervalTimer
Stops the timer that goes off 5 seconds before the game's interval duration.
#### IntervalUpdate
Handles the game interval update.
#### LimitMapViewport
Ensures the map panning is limited to given number around a given center location.

Parameters:
* center: the center location to limit the viewport around.
* limit: the range the map is allowed to be moved from the given center location.
#### AddOsmLayerToMapView
Adds the required OpenStreetMap layer to the mapView.
#### UpdateLoot
Gets all the loot from the database and updates the model field with it.

Parameters:
* gameId: game id to request loot from.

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