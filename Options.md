* [Default options](#default-options)
* [Options overriding](#options-overriding)

####Default options

```javascript
        height: 480,
        width: 640,
        zoom: 12,
        maxZoom: 2,
        draggable: false,
        resize: false,
        coords: {
            longitude: 0,
            latitude: 0
        }
```
***

    @prop {Number} height - height of map DOM node
    @prop {Number} width - width of map DOM node

By default map's height and width are getting from parent node sizes. If they are not specified map will initialize with default ones.

***

    @prop {Number} zoom - map zoom value

Map zoom value is inversely proportional to scale

***

    @prop {Number} maxZoom - map zoom value for initialized map without longitude and latitude value or zero equal

***

    @prop {Boolean} draggable - specifies is the map can be draggable or not

Only works in pair with [events](https://github.com/dverbovyi/angular-heremaps/wiki/Modules#events) attribute

***

    @prop {Boolean} resize - resize map if window size has been changed

***

    @prop {Object} coords - map initialization geo coordinates
    @prop {Number} coords.latitude - geo latitude
    @prop {Number} coords.longitude - geo longitude

####Options Overriding

Initialize directive with you own options scope:

```javascript

    $scope.mapOptions = {
        height: 640,
        width: 960,
        draggable: true,
        coords: {
            longitude: 13.338931,
            latitude: 52.508249
        }
    };
```

```html
    <div heremaps options="mapOptions"></div>
```