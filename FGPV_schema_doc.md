# **The Federal Geospatial Platform Viewer (FGPV) schema V. 2.3**

The schema.json file can be found [here](https://github.com/fgpv-vpgf/fgpv-vpgf/blob/develop/schema.json)

1. `[Map](#map)`
2. [UI](#ui)
3. [Services](#services)
4. [Version](#version)
5. [Language](#language)

- [Appendix](#appendix)

# **UI**

User Interface configuration

```js
"ui": {
    "fullscreen": ...,
    "logoUrl": ...,
    "title": ...,
    "restrictNavigation": ...,
    "failureFeedback": {
        "failureMessage": ...,
        "failureImageUrl": ...
    },
    "appBar": {
        "sideMenu": ...,
        "geoSearch": ...,
        "basemap": ...,
        "layers": ...
    },
    "navBar": {
        "extra": ...
    },
    "sideMenu": {
        "logo": ...,
        "items": [   ]
    },
    "about": {
            "content": ...,
        OR
            "folderName": ...
    },
    "help": {
        "folderName": ...,
    },
    "legend": {
        "reorderable": ...,
        "allowImport": ...,
        "isOpen": {
                "large": ...,
                "medium": ...,
                "small": ...
        }
    },
    "tableIsOpen": {
        "id": ...,
        "large": ...,
        "medium": ...,
        "small": ...
    }
}
```

>## **ui**

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| **ui** | *object* | User Interface configuration. ||| UI | - | - |

>### fullscreen

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : fullscreen**_](#ui--fullscreen) | *boolean* | Indicates viewer takes up entire viewport. | `false` | `false` | UI/General | - | - |

>### logoUrl

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : logoUrl**_](#ui--logourl) | *string* | An optional image to be used in the place of the default viewer logo. | - | `"data:image/png;base64,image encoded"` | UI/Side Menu | Yes | - |

>### title

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : title**_](#ui--title) | *string* | An optional title to be used in the place of the default viewer title. | - | `My custom title` | UI/Side Menu | - | - |

>### restrictNavigation

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : restrictNavigation**_](#ui--restrictnavigation) | *boolean* | Will restrict the user from panning beyond the maximum extent. | `false` | `false` | UI/Navigation | - | - |

>### failureFeedback

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : failureFeedback**_](#ui--failurefeedback) | *object* | Failure information. ||| UI/General | Yes | - |
| **failureFeedback : failureMessage** | *string* | An optional message to be used in place of the failure message | - |`"That's a fail :-("`| UI/General | Yes | - |
| **failureFeedback : failureImageUrl** | *string* | An optional image to be used in place of the failure Image. | - | `"https://path2Image/MyFailureImage.gif"` | UI/General | Yes | - |

>### appBar

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : appBar**_](#ui--appbar) | *object* | Provides configuration to the main app toolbar. If not supplied, the default appbar controls are displayed. To completely hide the toolbar, provide the following: { sideMenu: false, geoSearch: false, layers: false }. ||| UI/Application Bar | - | - |
| **appBar : sideMenu** | *boolean* | Shows the side menu button in the main app toolbar. | `true` | `true` | UI/Application Bar | - | - |
| **appBar : geoSearch** | *boolean* | Shows the geosearch button in the main app toolbar. The button will be hidden if geosearch component is disabled or no search service URLs are provided. | `true` | `true` | UI/Application Bar | - | - |
| **appBar : basemap** | *boolean* | Shows the basemap selector button in the main app toolbar. | `true` | `true` | UI/Application Bar | - | - |
| **appBar : layers** | *boolean* | Shows the layers button in the main app toolbar. | `true` | `true` | UI/Application Bar | - | - |

>### navBar

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : navBar**_](#ui--navbar) | *object* | Provides configuration to the nav bar. If not supplied the default nav bar buttons are shown. ||| UI/Navigation | - | - |
| **navBar : extra** | *array* | Set visible navigation bar buttons. Possible values: _**"geoLocator", "home", "basemap", "help", "fullscreen", "geoSearch", "sideMenu", "layers"**_ | `["fullscreen", "geoLocator", "home", "help"]` | `["home", "help", "fullscreen", "geoSearch", "sideMenu", "layers"]` | UI/Navigation | - | - |

>### sideMenu

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**ui : sideMenu**_](#ui--sidemenu) | *object* | Specifies which options are available in the left side menu. ||| UI/Side Menu | - | - |
| **sideMenu : logo** | *boolean* | Indicates if the logo should be shown in the left side menu. | `true` | `true` | UI/Side Menu | Yes | - |
| **sideMenu : items** | *array* | Side Menu set of buttons. Divide the menu using array symbols _**[]**_.  Possible values are _**"layers", "basemap", "geoSearch", "about", "fullscreen", "export", "share", "touch", "help", "language", "plugins"**_| `[["layers", "basemap"], ["fullscreen", "export", "share", "touch", "help", "about"], ["language"], ["plugins"]]` |`[["layers", "basemap"], ["fullscreen", "export", "about"], ["language"]]`| UI/Side Menu | - | - |

>### about

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| _**about**_ | *object* | Specifies the location/content of the about section. ||| UI/Side Menu | - | - |
| **about : content** | *string* | The content of the about section. | - | `"This is about about"` | UI/Side Menu | - | - |
| **about : folderName** | *string* | The folder which contains the content for the about section. | - | `\aboutIsHere\` | UI/Side Menu | - | - |

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| _**help**_ | *object* | Specifies details for the Help section. ||| UI/Side Menu | Yes | - |
| **help : folderName** | *string* | Help folder name which contains the help description and images. || `\HelpIsHere\` | UI/Side Menu | Yes | Yes |

>### legend

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| _**legend**_ | *object* | Specifies options for the legend like reordering, importing, etc. ||| UI/General | - | - |
| **legend : reorderable** | *boolean* | Specifies if the items in the legend can be reordered; structured legend ignores this property. | `true` | `true` | UI/General | - | - |
| **legend : allowImport** | *boolean* | Specifies if the user-added layers are allowed. | `true` | `true` | UI/General | - | - |
| _**legend : isOpen**_ | *object* | Specifies whether the legend is opened by default on initial loading of the map for small, medium, and large viewports. ||| UI/General | - | - |
| **isOpen : large** | *boolean* | Whether the legend is opened by default on initial loading of the map for large viewports. | `false` | `false` | UI/General | - | - |
| **isOpen : medium** | *boolean* | Whether the legend is opened by default on initial loading of the map for medium viewports. | `false` | `false` | UI/General | - | - |
| **isOpen : small** | *boolean* | Whether the legend is opened by default on initial loading of the map for small viewports. | `false` | `false` | UI/General | - | - |

>### tableIsOpen

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| _**tableIsOpen**_ | *object* | A set of service endpoints used by the viewer. ||| UI/General | Yes | - |
| **id** | *string* | The id of the layer for referencing within the viewer. | - | `"mylayerID"` | UI/General | Yes | Yes |
| **large** | *boolean* | Whether the table panel is opened by default on initial loading of the map for large viewports. | `false` | `false` | UI/General | Yes | - |
| **medium** | *boolean* | Whether the table panel is opened by default on initial loading of the map for medium viewports. | `false` | `false` | UI/General | Yes | - |
| **small** | *boolean* | Whether the table panel is opened by default on initial loading of the map for small viewports. | `false` | `false` | UI/General | Yes | - |

[back to UI top](#UI)

# **Services**

A set of service endpoints used by the viewer.
```js
"services": {
    "proxyUrl": ...,
    "exportMapUrl": ...,
    "geometryUrl": ...,
    "googleAPIKey": ...,
    "search": {
        "disabledSearches": [...],
        "serviceUrls": {
            "geoNames": ...,
            "geoLocation": ...,
            "geoSuggest": ...,
            "provinces": ...,
            "types": ...,
        }
    },
    "export": {
        "title": {
            "isSelected": ...,
            "isSelectable": ...,
            "value": ...
        },
        "map": {
            "isSelected": ...,
            "isSelectable": ...
        },
        "mapElements": {
            "isSelected": ...,
            "isSelectable": ...
        },
        "legend": {
            "isSelected": ...,
            "isSelectable": ...
        },
        "footnote": {
            "isSelected": ...,
            "isSelectable": ...,
            "value": ...
        },
        "timestamp": {
            "isSelected": ...,
            "isSelectable": ...
        }
    }
}
```

>## **services**

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| **services** | *object* | A set of service endpoints used by the viewer. ||| Services | - | - |

>### proxyUrl

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : proxyUrl**_](#services--proxyurl) | *string* | An optional proxy to be used for dealing with same-origin issues. URL must either be a relative path on the same server or an absolute path on a server which sets CORS headers. | `""` | `"http://.../ProxyEndPoint"` | Services/Service End Points | Yes | - |

>### exportMapUrl

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : exportMapUrl**_](#services--exportmapurl) | *string* | An ESRI service endpoint for generating map images.  Should point directly to an endpoint that can be consumed by ESRI PrintTask. NOTE: The PrintTask service has to be asynchronous. | `""` | `"http://.../ExportMapEndPoint"` | Services/Service End Points | Yes | - |

>### geometryUrl

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : geometryUrl**_](#services--geometryurl) | *string* | A URL to an ESRI ArcGIS geometry service REST endpoint. | `""` | `"http://.../GeometryEndPoint"` | Services/Service End Points | Yes | - |

>### googleAPIKey

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : googleAPIKey**_](#services--googleapikey) | *string* | Google API key to enable geo location. | `""` | `"AIzaSyBT6w4TvRdWFhFk35tc"` | Services/Service End Points | Yes | - |

>### search

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : search**_](#services--search) | *object* | Search properties including ability to disable certain types of searches (NTS, FSA, and/or LAT/LNG) and to set service endpoint urls ||| Services/Geo Search | - | - |
| **search : disabledSearches** | *array* | Enable specific types of searches including: National Topographic System, Postal Code/Foward Sorting Area or Latitude/Longitude (e.g. 58.12;-100.67) | `[]` | `["NTS","LAT/LNG"]` | Services/Geo Search | - | - |

>### search : serviceUrls

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**search : serviceUrls**](#services--search--serviceurls) | *object* | Service endpoint urls ||| Services/Geo Search | Yes | - |
| **serviceUrls : geoLocation** | *string* | Endpoint url for geoLocation service | `""` | `"https://.../en/locate?q="` | Services/Geo Search | Yes | - |
| **serviceUrls : geoNames** | *string* | Endpoint url for geoNames service | `""` | `"https://.../en/geonames.json"` | Services/Geo Search | Yes | - |
| **serviceUrls : geoSuggest** | *string* | Endpoint url for geoSuggest service | `""` | `"https://.../en/suggest?q="` | Services/Geo Search | Yes | - |
| **serviceUrls : provinces** | *string* | Endpoint url for provinces service | `""` | `"https://.../en/codes/province.json"` | Services/Geo Search | Yes | - |
| **serviceUrls : types** | *string* | Endpoint url for types service | `""` | `"https://.../en/codes/concise.json"` | Services/Geo Search | Yes | - |

>### export

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : export**_](#services--export) | *object* | Export properties. ||| Services/Export Map | - | - |

>### export : title

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : title**_](#services--export--title) | *object* | Export title's properties. ||| Services/Export Map | - | - |
| **title : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **title : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **title : value** | *string* | Value to appear by default | `""` | `"My map title"` | Services/Export Map | - | - |

>### export : map

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : map**_](#services--export--map) | *object* | Map component. ||| Services/Export Map | Yes | - |
| **map : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | Yes | - |
| **map : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | Yes | - |

>### export : mapElements

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : mapElements**_](#services--export--mapelements) | *object* | North arrow and scalebar component. ||| Services/Export Map | - | - |
| **mapElements : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **mapElements : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |

>### export : legend

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : legend**_](#services--export--legend) | *object* | Legend component. ||| Services/Export Map | Yes | - |
| **legend : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **legend : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |

>### export : footnote

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : footnote**_](#services--export--footnote) | *object* | Foot notice to add to exported map. ||| Services/Export Map | Yes | - |
| **footnote : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **footnote : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **footnote : value** | *string* | Footnote value to appear by default | `""` | `"This is a foot notice"` | Services/Export Map | - | - |

>### export : timestamp

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : timestamp**_](#services--export--timestamp) | *object* | Timestamp component. ||| Services/Export Map | - | - |
| **timestamp : isSelectable**| *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **timestamp : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |


[back to Services top](#services)

## **Version**

The schema version used to validate the configuration file.  The schema should enumerate the list of versions accepted by this version of the viewer.

```js
"version": "2.2"
```

## **Language**

ISO 639-1 code indicating the language of strings in the schema file.

ISO 639-1 code | Language | Default
----|----|----
"en"| English | Yes
"fr"| French |

```js
"language": "en"
```

## **Appendix**

>## **ui : fullscreen**

```js
    "ui"{
        ...,
        "fullscreen": true,
        ...
    }
```

[back to fullscreen](#fullscreen)

>## **ui : logoUrl**

**Note:** if you want your custom logo to be shown, you have to set **"sideMenu" {"logo": true}** (see [sideMenu](#sidemenu))

```js
    "ui"{
        ...,
        "logoUrl": "data:image/png;base64,image encoded",
        ...
    }
```

![logoUrl](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/ui-logo.PNG)

[back to logoUrl](#logourl)

>## **ui : title**

```js
    "ui"{
        ...,
        "title": "Custom title",
        ...
    }
```

![title](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/ui-title.PNG)

[back to title](#title)

>## **ui : restrictNavigation**

```js
    "ui"{
        ...,
        "restrictNavigation": true,
        ...
    }
```

[back to restrictNavigation](#restrictnavigation)

>## **ui : failureFeedback**

```js
    "ui"{
        ...,
        "failureFeedback": {
            "failureMessage": "That's a fail :-(",
            "failureImageUrl":"https://files.gitter.im/AleksueiR/eR5s/dinoscream.gif"
        },
        ...
    }
```

![failureFeedback](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/ui-failurefeedback.gif)

[back to failureFeedback](#failurefeedback)

>## **ui : appBar**

The application bar could be found at the top left corner of the viewer.

```js
    "ui"{
        ...,
        "appBar": {
            "sideMenu": true,
            "geoSearch": true,
            "basemap": true,
            "layers": true
        },
        ...
    }
```

Putting false to an element will hide it.

![appBar](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/ui-appBar.PNG)

[back to appBar](#appbar)

>## **ui : navBar**

The application bar could be found at the bottom right corner of the viewer.

```js
    "ui"{
        ...,
        "navBar": {
            "extra": ["fullscreen", "geoLocator", "home", "help", "basemap", "geoSearch", "sideMenu", "layers"]
        },
        ...
    }
```

![navBar](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/ui-navBar.PNG)

[back to navBar](#navbar)

>## **services : proxyUrl**

You can find more information about **proxy services** [here](https://developers.arcgis.com/documentation/core-concepts/security-and-authentication/working-with-proxies/).

```js
    "services"{
        ...,
        "proxyUrl": "http://.../ProxyEndPoint",
        ...
    }
```

[back to proxyUrl](#proxyurl)

>## **services : exportMapUrl**

You can find more information about **exporting map to image services** [here](https://developers.arcgis.com/rest/services-reference/export-web-map-task.htm).


```js
    "services"{
        ...,
        "exportMapUrl": "http://.../ExportMapEndPoint",
        ...
    }
```

This service is used when you push the **DOWNLOAD** button of the [export](#services--export) dialog window.

![download](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-download.PNG)

[back to exportMapUrl](#exportmapurl)

>## **services : geometryUrl**

You can find more information about the **geometry services** [here](https://developers.arcgis.com/rest/services-reference/geometry-service.htm).

```js
    "services"{
        ...,
        "geometryUrl": "http://.../GeometryEndPoint",
        ...
    }
```

[back to geometryUrl](#geometryurl)


>## **services : googleAPIKey**

You can find more information about the **google API Key service** [here](https://developers.google.com/maps/documentation/embed/get-api-key).

```js
    "services"{
        ...,
        "googleAPIKey": "AIzaSyBT6w4TvRdWFhFk35tc",
        ...
    }
```

[back to googleAPIKey](#googleapikey)


>## **services : search**

```js
    "services"{
        ...,
        "search": {
            "disabledSearches": [...],
            "serviceUrls": {...}
        }
        ...
    }
```
Searches can be done through the search bar.

![search](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-search.PNG)

[back to search](#search)

>## services : search : disabledSearches

**Be cautious, the types of search identified in the array will be enabled in the viewer.**

```js
        "search": {
            "disabledSearches": ["NTS","LAT/LNG"],
            ...
        }
```

[back to search](#search)

>## services : search : serviceUrls

Default search services are provided by Natural Resources Canada and cover Canadian territories. You can find more information about thoses services here:

[GeoLocation API](https://www.nrcan.gc.ca/earth-sciences/geography/topographic-information/free-data-geogratis/geogratis-web-services/17216#g3): **"geoLocation"** and **"geoSuggets"**

[GeoNames API](https://www.nrcan.gc.ca/earth-sciences/geography/place-names/tools-applications/9249): **"geoNames"**, **"provinces"** and **"types"**

```js
    "search": {
        "serviceUrls":{
            "geoNames":"https://geogratis.gc.ca/services/geoname/en/geonames.json",
            "geoLocation":"https://geogratis.gc.ca/services/geolocation/en/locate?q=",
            "geoSuggest":"https://geogratis.gc.ca/services/geolocation/en/suggest?q=",
            "provinces":"https://geogratis.gc.ca/services/geoname/en/codes/province.json",
            "types":"https://geogratis.gc.ca/services/geoname/en/codes/concise.json"
        },
        ...
    }
```

[back to serviceUrls](#search--serviceurls)


>## **services : export**

```js
    "services"{
        ...,
        "export": {
            "title": {...},
            "map": {...},
            "mapElements": {...},
            "legend": {...},
            "footnote": {...},
            "timestamp": {...}
        },
        ...
    }
```

Accessing export dialog window

![Access](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-access.gif)

Accessing the export settings can be done through the settings button ![Settings-buttons](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-settings-button.PNG). Each element of the settings panel can be selected or not by setting the attribute **"isSelected"** and show or hide in the panel with the use of **"isSelectable"**.

![Settings](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-settings.PNG)

[back to export](#export)

>## services : export : title

```js
    "export": {
      ...,
      "title": {
        "isSelectable": true,
        "isSelected": true,
        "value": "Title"
      },
      ...
    }
```
![title](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-title.PNG)

[back to title](#export--title)

>## services : export : map

```js
    "export": {
      ...,
      "map": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![map](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-map.PNG)

[back to map](#export--map)

>## services : export : mapElements

```js
    "export": {
      ...,
      "mapElements": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![mapElements](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-mapElements.PNG)

[back to mapElements](#export--mapelements)

>## services : export : legend

```js
    "export": {
      ...,
      "legend": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![legend](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-legend.PNG)

[back to legend](#export--legend)

>## services : export : footnote

```js
    "export": {
      ...,
      "footnote": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![footnote](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-footnote.PNG)

[back to footnote](#export--footnote)

>## services : export : timestamp

```js
    "export": {
      ...,
      "timestamp": {
        "isSelectable": true,
        "isSelected": false
      },
      ...
    }
```
![timestamp](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-timestamp.PNG)

![timestamp](https://github.com/ChrisLatRNCan/fgpa-apgf/tree/8-schemaDoc/src/locales/help/images/services-export-timestamp.PNG)

[back to timestamp](#export--timestamp)