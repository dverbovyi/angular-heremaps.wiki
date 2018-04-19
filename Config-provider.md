# Config provider 

### default values example:

`HereMapsConfigProvider.setOptions({

                'app_id': 'your_app_id_here', // required
                'app_code': 'your_app_code_here', // required
                'apiVersion:' : '3.0',
                'useHTTPS': true,
                'useCIT': true,
                'mapTileConfig': {
                    scheme: 'normal.day', 
                    size: 256, 
                    format: 'png8',
                    metadataQueryParams: {}
                }
});`

Params _app_id_ and _app_code_ are required, other are optional.

Param _mapTileConfig_ allow as set up custom map style as per [documentation](https://developer.here.com/documentation/map-tile/topics/resource-base-maptile.html#resource-base-maptile__param-lg).

Fo example to add diferent view of the map we can set _scheme_ param:

    scheme: 'reduced.day'

To add support of the other language we can set _metadataQueryParams_ param:

    metadataQueryParams: {'lg2': 'ara'}
