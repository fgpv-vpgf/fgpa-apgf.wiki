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
>>User Interface configuration.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | UI | - | - |

>### [ui:_**fullscreen**_](#ui--fullscreen)
>>Indicates viewer takes up entire viewport.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *boolean* | `false` | `false` | UI/General | - | - |

>### [ui:_**logoUrl**_](#ui--logourl)
>>An optional image to be used in the place of the default viewer logo.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | - | `"data:image/png;base64,image encoded"` | UI/Side Menu | ✔️  | - |

>### [ui:_**title**_](#ui--title)
>>An optional title to be used in the place of the default viewer title.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | - | `My custom title` | UI/Side Menu | - | - |

>### [ui:_**restrictNavigation**_](#ui--restrictnavigation)
>>Will restrict the user from panning beyond the maximum extent.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *boolean* | `false` | `false` | UI/Navigation | - | - |

***

>### [ui:_**failureFeedback**_](#ui--failurefeedback)
>>Failure information.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | UI/General | Yes | - |

>ui:failureFeedback:_**failureMessage**_
>>An optional message to be used in place of the failure message.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | - |`"That's a fail :-("`| UI/General | Yes | - |

>ui:failureFeedback:_**failureImageUrl**_
>>An optional image to be used in place of the failure Image.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | - | `"https://path2Image/MyFailureImage.gif"` | UI/General | Yes | - |

>### [ui:_**appBar**_](#ui--appbar)
>>Provides configuration to the main app toolbar. If not supplied, the default appbar controls are displayed. To completely hide the toolbar, provide the following: { sideMenu: false, geoSearch: false, layers: false }.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | UI/Application Bar | - | - |

>appBar:_**sideMenu**_
>>Shows the side menu button in the main app toolbar.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *boolean* | `true` | `true` | UI/Application Bar | - | - |

>appBar:_**geoSearch**_
>>Shows the geosearch button in the main app toolbar. The button will be hidden if geosearch component is disabled or no search service URLs are provided.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *boolean* | `true` | `true` | UI/Application Bar | - | - |

>appBar:_**basemap**_
>>Shows the basemap selector button in the main app toolbar.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *boolean*  | `true` | `true` | UI/Application Bar | - | - |

>appBar:_**layers**_
>> Shows the layers button in the main app toolbar.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *boolean* | `true` | `true` | UI/Application Bar | - | - |

>### [ui:_**navBar**_](#ui--navbar)
>>Provides configuration to the nav bar. If not supplied the default nav bar buttons are shown.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | UI/Navigation | - | - |

>navBar:_**extra**_
>>Set visible navigation bar buttons. Possible values: _**"geoLocator", "home", "basemap", "help", "fullscreen", "geoSearch", "sideMenu", "layers"**_

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *array* | `["fullscreen", "geoLocator", "home", "help"]` | `["home", "help", "fullscreen", "geoSearch", "sideMenu", "layers"]` | UI/Navigation | - | - |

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

# **Services**

A set of service endpoints used by the viewer.

>### **Services JSON tree**

&emsp; [**"services"**](#services): **{**<br/>
&emsp;&emsp;&emsp; ["proxyUrl"](#servicesproxyurl): ...,<br/>
&emsp;&emsp;&emsp; ["exportMapUrl"](#servicesexportuapurl): ...,<br/>
&emsp;&emsp;&emsp; ["geometryUrl"](#servicesgeometryurl): ...,<br/>
&emsp;&emsp;&emsp; ["googleAPIKey"](#servicesgoogleapikey): ...,<br/>
&emsp;&emsp;&emsp; [**"search"**](#servicessearch): {<br/>
&emsp;&emsp;&emsp;&emsp; ["disabledSearches"](#servicessearchdisabledsearches): [...],<br/>
&emsp;&emsp;&emsp;&emsp; ["serviceUrls"](#servicessearchserviceurls): {<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;     ["geoNames"](#servicessearchserviceurlsgeonames): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;     ["geoLocation"](#servicessearchserviceurlsgeolocation): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;     ["geoSuggest"](#servicessearchserviceurlsgeosuggest): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;     ["provinces"](#servicessearchserviceurlsprovinces): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;     ["types"](#servicessearchserviceurlstypes): ...,<br/>
&emsp;&emsp;&emsp;&emsp; }<br/>
&emsp;&emsp;&emsp; },<br/>
&emsp;&emsp;&emsp; [**"export"**](#servicesexport): {<br/>
&emsp;&emsp;&emsp;&emsp;     ["title"](#servicesexporttitle): {<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelected"](#servicesexporttitle): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelectable"](#servicesexporttitle): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["value"](#servicesexporttitle): ...<br/>
&emsp;&emsp;&emsp;&emsp;     },<br/>
&emsp;&emsp;&emsp;&emsp;     ["map"](#servicesexportmap): {<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelected"](#servicesexportmap): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelectable"](#servicesexportmap): ...<br/>
&emsp;&emsp;&emsp;&emsp;     },<br/>
&emsp;&emsp;&emsp;&emsp;     ["mapElements"](#servicesexportmapelements): {<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelected"](#servicesexportmapelements): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelectable"](#servicesexportmapelements): ...<br/>
&emsp;&emsp;&emsp;&emsp;     },<br/>
&emsp;&emsp;&emsp;&emsp;     ["legend"](#servicesexportlegend): {<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelected"](#servicesexportlegend): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelectable"](#servicesexportlegend): ...<br/>
&emsp;&emsp;&emsp;&emsp;     },<br/>
&emsp;&emsp;&emsp;&emsp;     ["footnote"](#servicesexportfootnote): {<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelected"](#servicesexportfootnote): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelectable"](#servicesexportfootnote): ...<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["value"](#servicesexportfootnote): ...<br/>
&emsp;&emsp;&emsp;&emsp;     },<br/>
&emsp;&emsp;&emsp;&emsp;     ["timestamp"](#servicesexporttimestamp): {<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelected"](#servicesexporttimestamp): ...,<br/>
&emsp;&emsp;&emsp;&emsp;&emsp;         ["isSelectable"](#servicesexporttimestamp): ...<br/>
&emsp;&emsp;&emsp;&emsp;     }<br/>
&emsp;&emsp;&emsp; }<br/>
&emsp; *}*

>## **Services properties and definitions**

>## **services**
>>A set of service endpoints used by the viewer.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *object* ||| Services | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:_**proxyUrl**_](#services--proxyurl)
>>An optional proxy to be used for dealing with same-origin issues. URL must either be a relative path on the same server or an absolute path on a server which sets CORS headers.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"http://.../ProxyEndPoint"` | Services/Service End Points | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:_**exportMapUrl**_](#services--exportmapurl)
>>An ESRI service endpoint for generating map images.  Should point directly to an endpoint that can be consumed by ESRI PrintTask. NOTE: The PrintTask service has to be asynchronous.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"http://.../ExportMapEndPoint"` | Services/Service End Points | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:_**geometryUrl**_](#services--geometryurl)
>>A URL to an ESRI ArcGIS geometry service REST endpoint.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"http://.../GeometryEndPoint"` | Services/Service End Points | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:_**googleAPIKey**_](#services--googleapikey)
>>Google API key to enable geo location.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"AIzaSyBT6w4TvRdWFhFk35tc"` | Services/Service End Points | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:_**search**_](#services--search)
>>Search properties including ability to disable certain types of searches (NTS, FSA, and/or LAT/LNG) and to set service endpoint urls.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *object* ||| Services/Geo Search | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:search:_**disabledSearches**_](#services--search--disabledSearches)
>>Enable specific types of searches including: National Topographic System, Postal Code/Foward Sorting Area or Latitude/Longitude (e.g. 58.12;-100.67).

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *array* | `[]` | `["NTS","LAT/LNG"]` | Services/Geo Search | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:search:_**serviceUrls**_](#services--search--serviceurls)
>>Service endpoint urls.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *object* ||| Services/Geo Search | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:search:serviceUrls:_**geoLocation**_](#services--search--serviceurls)
>>Endpoint url for geoLocation service.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"https://.../en/locate?q="` | Services/Geo Search | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:search:serviceUrls:_**geoNames**_](#services--search--serviceurls)
>>Endpoint url for geoNames service.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"https://.../en/geonames.json"` | Services/Geo Search | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:search:serviceUrls:_**geoSuggest**_](#services--search--serviceurls)
>>Endpoint url for geoSuggest service.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"https://.../en/suggest?q="` | Services/Geo Search | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:search:serviceUrls:_**provinces**_](#services--search--serviceurls)
>>Endpoint url for provinces service

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"https://.../en/codes/province.json"` | Services/Geo Search | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:search:serviceUrls:_**types**_](#services--search--serviceurls)
>>Endpoint url for types service.

| Type | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- |
| *string* | `""` | `"https://.../en/codes/concise.json"` | Services/Geo Search | Yes | - |

>### [services:_**export**_](#services--export)
>>Export properties.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | Services/Export Map | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:export:_**title**_](#services--export--title)
>>Export title's properties.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | Services/Export Map | - | - |

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**title : isSelectable**](#services--export--title) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| [**title : isSelected**](#services--export--title) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| [**title : value**](#services--export--title) | *string* | Value to appear by default | `""` | `"My map title"` | Services/Export Map | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:export:_**map**_](#services--export--map)
>>Map component.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | Services/Export Map | Yes | - |

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**map : isSelectable**](#services--export--map) | *boolean* |  | `true` | `true` | Services/Export Map | Yes | - |
| [**map : isSelected**](#services--export--map) | *boolean* |  | `true` | `true` | Services/Export Map | Yes | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:export:_**mapElements**_](#services--export--mapelements)
>>North arrow and scalebar component.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* |  | Services/Export Map | - | - |

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**mapElements : isSelectable**](#services--export--mapelements) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| [**mapElements : isSelected**](#services--export--mapelements) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:export:_**legend**_](#services--export--legend)
>>Legend component.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | Services/Export Map | Yes | - |

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**legend : isSelectable**](#services--export--legend) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| [**legend : isSelected**](#services--export--legend) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:export:_**footnote**_](#services--export--footnote)
>>Foot notice to add to exported map.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | Services/Export Map | Yes | - |

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**footnote : isSelectable**](#services--export--footnote) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| [**footnote : isSelected**](#services--export--footnote) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| [**footnote : value**](#services--export--footnote) | *string* | Footnote value to appear by default | `""` | `"This is a foot notice"` | Services/Export Map | - | - |

[:arrow_up: back to Services](#services-json-tree)

>### [services:export:_**timestamp**_](#services--export--timestamp)
>>Timestamp component.

| Type | Author section | Advance | Required |
| ------- | ------- | ------- | ------- |
| *object* | Services/Export Map | - | - |

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**timestamp : isSelectable**](#services--export--timestamp)| *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| [**timestamp : isSelected**](#services--export--timestamp) | *boolean* |  | `true` | `true` | Services/Export Map | - | - |

[:arrow_up: back to Services](#services-json-tree)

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

[back to fullscreen](#uifullscreen)

>## **ui : logoUrl**

**Note:** if you want your custom logo to be shown, you have to set **"sideMenu" {"logo": true}** (see [sideMenu](#uisidemenu))

```js
    "ui"{
        ...,
        "logoUrl": "data:image/png;base64,image encoded",
        ...
    }
```

![logoUrl](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/ui-logo.png)

[back to logoUrl](#uilogourl)

>## **ui : title**

```js
    "ui"{
        ...,
        "title": "Custom title",
        ...
    }
```

![title](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/ui-title.png)

[back to title](#uititle)

>## **ui : restrictNavigation**

```js
    "ui"{
        ...,
        "restrictNavigation": true,
        ...
    }
```

[back to restrictNavigation](#uirestrictnavigation)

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

![failureFeedback](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/ui-failurefeedback.gif)

[back to failureFeedback](#uifailurefeedback)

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

![appBar](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/ui-appBar.PNG)

[back to appBar](#uiappbar)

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

![navBar](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/ui-navBar.PNG)

[back to navBar](#uinavbar)

>## **services : proxyUrl**

You can find more information about **proxy services** [here](https://developers.arcgis.com/documentation/core-concepts/security-and-authentication/working-with-proxies/).

```js
    "services"{
        ...,
        "proxyUrl": "http://.../ProxyEndPoint",
        ...
    }
```

[back to proxyUrl](#servicesproxyurl)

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

![download](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-download.PNG)

[back to exportMapUrl](#servicesexportmapurl)

>## **services : geometryUrl**

You can find more information about the **geometry services** [here](https://developers.arcgis.com/rest/services-reference/geometry-service.htm).

```js
    "services"{
        ...,
        "geometryUrl": "http://.../GeometryEndPoint",
        ...
    }
```

[back to geometryUrl](#servicesgeometryurl)


>## **services : googleAPIKey**

You can find more information about the **google API Key service** [here](https://developers.google.com/maps/documentation/embed/get-api-key).

```js
    "services"{
        ...,
        "googleAPIKey": "AIzaSyBT6w4TvRdWFhFk35tc",
        ...
    }
```

[back to googleAPIKey](#servicesgoogleapikey)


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

![search](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-search.PNG)

[back to search](#servicessearch)

>## services : search : disabledSearches

**Be cautious, the types of search identified in the array will be enabled in the viewer.**

```js
        "search": {
            "disabledSearches": ["NTS","LAT/LNG"],
            ...
        }
```

[back to search](#servicessearchdisabledSearches)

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

[back to serviceUrls](#servicessearchserviceurls)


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

![Access](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-access.gif)

Accessing the export settings can be done through the settings button ![Settings-buttons](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-settings-button.PNG). Each element of the settings panel can be selected or not by setting the attribute **"isSelected"** and show or hide in the panel with the use of **"isSelectable"**.

![Settings](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-settings.PNG)

[back to export](#servicesexport)

>## services : export : title

```js
    "export": {
      ...,
      "title": {
        "isSelectable": true,
        "isSelected": true,
        "value": "Export custom title"
      },
      ...
    }
```
![title](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-title.PNG)

[back to title](#servicesexporttitle)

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
![map](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-map.PNG)

[back to map](#servicesexportmap)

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
![mapElements](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-mapElements.PNG)

[back to mapElements](#servicesexportmapelements)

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
![legend](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-legend.PNG)

[back to legend](#servicesexportlegend)

>## services : export : footnote

```js
    "export": {
      ...,
      "footnote": {
        "isSelectable": true,
        "isSelected": true,
        "value": "This a footnote from the configuration file."
      },
      ...
    }
```
![footnote](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-footnote.PNG)

[back to footnote](#servicesexportfootnote)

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
![timestamp](https://github.com/ChrisLatRNCan/fgpa-apgf/blob/8-schemaDoc/wiki/images/services-export-timestamp.PNG)

[back to timestamp](#servicesexporttimestamp)