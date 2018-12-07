### HereMaps modules

* [Controls](#controls)
* [Events](#events)

#### Controls

Initialize directive with the 'controls' attribute for adding UI Components to the Map:

```html
    <div heremaps options="mapOptions" controls></div>
```

Result:

![Maps with default controls](https://developer.here.com/javascript-apis/documentation/v3/maps/graphics/map-controls-default.png)

#### Managing controls position
Supported values for aligning controls in relation to map corners are: `top-left`, `top-right`, `bottom-left` and `bottom-right`.

The result of the example below will position controls in the bottom-right corner:

```html
    <div heremaps options="mapOptions" controls="bottom-right"></div>
```

### Events
To enable Here Maps event system, the 'events' attribute should be added.

```html
    <div heremaps options="mapOptions" controls="bottom-right" events="listeners"></div>
```

```js
    $scope.listeners = {
        click: function(){},
        mousemove: function() {},
        mouseleave: function() {},
        mouseenter: function() {},
        drag: function() {},
        dragstart: function() {},
        dragend: function() {},
        mapviewchange: function() {},
        mapviewchangestart: function() {},
        mapviewchangeend: function() {}
    }
```
To enable map dragging, the ```draggable``` option should be equal to `true` in [options](https://github.com/dverbovyi/angular-heremaps/wiki/Options#options-overriding)


