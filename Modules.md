###Here Maps modules

* [Controls](#controls)
* [Events](#events)

#### Controls

Initialize directive with 'controls' attribute for adding UI Components to the Map:

```html
    <div heremaps options="mapOptions" controls></div>
```

The result will be next:

![Maps with default controls](https://developer.here.com/javascript-apis/documentation/v3/maps/graphics/map-controls-default.png)

####Managing controls position
Here are supported further values for setting alignment relatively top-left corner of map: `top-left`, `top-right`, `bottom-left` and `bottom-right`.

The result of example below will set controls position relatively the bottom-right corner:

```html
    <div heremaps options="mapOptions" controls="bottom-right"></div>
```

### Events
To enable Here Maps event system the attribute 'events' should be added.

```html
    <div heremaps options="mapOptions" controls="bottom-right" events></div>
```
To enable dragging map, the option ```draggable``` should be equal `true` in [options](https://github.com/dverbovyi/angular-heremaps/wiki/Options#options-overriding)


