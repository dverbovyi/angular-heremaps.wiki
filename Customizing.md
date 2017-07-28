### Map-ready event

Use the `map-ready` callback to get object with public API.

```javascript
    @param {Object} map_public - directive object with public API
    $scope.onMapReady = function(map_public){
         ...
    }
```

```html
    <div heremaps controls events
         options="mapOptions"
         places="markers" 
         map-ready="onMapReady">
    </div>
```

#### Directive public API

The API available from argument object of map-ready callback.

```javascript
    map_public.setCenter({
        lat: 52.508249, 
        lng: 13.33893
    })
```
Navigate to a specific place, setting it to the map center.

***

```javascript 
    map_public.setZoom(15)
```

Set map zoom value

*** 

#### Rest available API methods
Docs in progress. Use code for signatures examples https://github.com/dverbovyi/angular-heremaps/blob/master/src/heremaps.directive.js#L165

- refresh
- calculateRoute
- addRouteToMap
- getZoom
- getCenter
- getViewBounds
- setViewBounds
- cleanRoutes
- getUserLocation
- geocodePosition
- geocodeAddress
- geocodeAutocomplete
- findLocationById
- updateMarkers

***

Also, you can directly get all Here Maps instances and additionally customize them according to your requirements using official [Here Maps documentation](https://developer.here.com/javascript-apis/documentation/v3/maps/topics/user-guide.html)
```javascript
    map_public.getPlatform()
```
Returns Here Maps instances
