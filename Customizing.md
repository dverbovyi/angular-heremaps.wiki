### Map-ready event

To subscribe on `map-ready` event initialize an attribute with scope callback function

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
Navigate to specific place, setting it to the map center.

***

```javascript 
    map_public.setZoom(15)
```

Set map zoom value

***
Also, you can get directly all Here Maps instances and additional customize they according your requirements using official [Here Maps documentation](https://developer.here.com/javascript-apis/documentation/v3/maps/topics/user-guide.html)
```javascript
    map_public.getPlatform()
```
Returns Here Maps instances







