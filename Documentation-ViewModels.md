## Description
This is the code documentation to the city game Hunted mobile app. This app provides a front-end to participants in the game and consumes an API through HTTP requests and a [Pusher](https://pusher.com/) socket connection to synchronise the game.
The codebase is structured using the Model, View, Viewmodel (MvvM) architecture.

## ViewModels
### EnterUsernameViewModel
#### IsValid (property: get, set)
Checks if the username is valid
#### UserModel (property: get, set)
Model of the class User
#### SubmitButtonIsEnable (property: get, set)
Enables/disables the submit button

#### CreateUser
Method that creates the user when the username is valid.

#### ButtonSelectedCommand
Method that navigates to the lobby with a new user.


### LobbyViewModel
#### GameModel (property: get, set)
Property for the model class Game
#### IsLoading (property: get, set)
Boolean property which alters the IsLoading boolean
#### Users (property: get, set)
List of all users which are to be shown in the lobby
#### Thiefs
List of all thieves in the Users property
#### Police
List of all police in the Users property

#### StartSocket
Connects to the WebSocketService and listens to the StartGame message.

#### StartGame
Calls the method which navigates to the map page.

#### NavigateToMapPage
Navigates to the map page and approaches the main thread to manually achieve this.

#### LoadUsers
Asynchronious method which gets all the users from the repository and assigns them to the Users property.


### MainPageViewModel
#### InviteKeyModel (property: set, get)
Property for the model class InviteKey

#### SubmitButtonIsEnable (property: get, set)
Enables/disables the submit button

#### IsOverlayVisible (property: get, set)
This property will disable the interaction between the user and the map view

#### SelectedPreferenceGame (property: get, set)
Property which stores the invite key of the game of preference

#### InviteKeys (property: get, set)
Observable collection of invite keys

#### IsValid
Validates the invite key.

#### GetAll
Gets all the invite keys.

#### ButtonSelectedCommand
Command that navigates to the EnterUsernamePage view with a valid invite key.

#### EnterGamePreference
Calls the method to the next page and stores the right invite key in the model.

#### NavigateToEnterUsernamePage
Navigates to the EnterUsernamePage view.


### MapViewModel
#### IsEnabled (property: get, set)
Enables/disables the touch of the user with the mapView
#### GameHasEnded (property: get, set)
Wether the game has ended

#### StartSocket
Connects to the WebSocketService and listens to the ResumeGame, PauseGame and EndGame messages.

#### EndGame
Method which gets called by the EndGame socket and alters the properties of the game.

#### PauseGame
Method which gets called by the PauseGame socket and alters a property of the game.

#### ResumeGame
Method which gets called by the ResumeGame socket and alters a proprty of the game.

#### MyLocationUpdated
Action to execute when the device location has updated.

Parameters:
* newLocation: the new location that has been detected.

#### CenterMapOnLocation
Makes sure the map shows the right location when it starts.

Parameters:
* center: the location which should be the center of the map.
* zoomResolution: the zoom resolution the map has to has.

#### LimitMapViewport
Ensures the map panning is limited to a given number around a given center location.

Parameters:
* center: the location which could be considered the middle of the playing field.
* limit: the maximal limit the map can scroll outside of the playing field.

#### ZoomMap
Zooms the map to a certain zoom resolution.

Parameters:
* resolution: a double which defines the zoom resolution to which will be zoomed.

#### AddGameBoundary
Adds the visual game boundary as a polygon.

#### CreateBoundaryLayer
Creates a layer to display the game boundary.

#### DisplayPins
Displays pins for all game objects with a location.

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

#### ExitGameCommand
Command which disconnects the websocket and navigates to the homescreen of the app.