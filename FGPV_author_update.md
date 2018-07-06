Work in progress...
Show examples

### 1. Update constants
In [/src/app/core/constant.service.js](https://github.com/fgpv-vpgf/fgpa-apgf/blob/develop/src/app/core/constant.service.js#L51) change constants value:

Set the new develop and production versions

``` 
devVersion: 2.4
```
``` 
prodVersion: 2.3
```

### 2. Update version.{language}.json
[](src/schemas/schemaForm/version.fr-CA.json)

```js 
        "version": {
            "title": "Version",
            "type": "string",
            "enum": [
                "2.3",
                "2.4"
            ],
            "default": "2.3",
            "description": "The viewer version used to validate the configuration file."
        }
```

### 3. Remove development version tag in schemas

Remove existing **av-version-dev** tags in forms

> { 'key': 'layers[].refreshInterval', 'htmlClass': 'av-form-advance hidden ~~av-version-dev~~' },


### 4. Simplify forms 

```
  { 'key': 'baseMaps[].attribution.logo' }
      // { 'key': 'baseMaps[].attribution.logo' }
     // To be brought back with version 2.5 since we want the new element altext (v2.4) to be hide with prod version (2.3)
           { 'key': 'baseMaps[].attribution.logo', 'items': [
           { 'key': 'baseMaps[].attribution.logo.enabled' },
           { 'key': 'baseMaps[].attribution.logo.value' },
           { 'key': 'baseMaps[].attribution.logo.altText', 'htmlClass': 'av-form-advance hidden  av-version-dev  av-version-dev-hide' },
           { 'key': 'baseMaps[].attribution.logo.link' }
           ]}
```
### 5. Add/remove objects in schemas depending on schema modifications

### 6. Update forms and add classes for added objects

Add **av-version-dev** tags to new elements in forms

> { 'key': 'layers[].refreshInterval', 'htmlClass': 'av-form-advance hidden **av-version-dev**' },

### 7. Add wathever is needed to process new parameters