This is the code documentation to the city game Hunted mobile app. This app provides a front-end to participants in the game and consumes an API through HTTP requests and a [Pusher](https://pusher.com/) socket connection to synchronise the game.
The codebase is structured using the Model, View, Viewmodel (MvvM) architecture.

## Xamarin.Forms project

### ViewModel
***
### MapViewModel
#### MyLocationUpdated
Action to execute when the device location has updated.

Parameters:
* newLocation: the new location that has been detected.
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