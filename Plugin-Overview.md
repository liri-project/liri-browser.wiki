# Plugins
With Liri Browser version v0.4 there is initial Plugin support. Currently it is limited to Omniplets. An Omniplets are extensions for the browser Omnibox (the address bar container). They basically handle the suggestions you get when you search something in it. E.g. when you type `weather Paris` the `Weather Omniplet` you'll there will be a card showing some weather information. 

## Plugin Structure
Plugins are stored in the `plugins` folder. Each directory there represents a plugin. Inside of these directories there currently only two files. The `manifest.json` which holds plugin meta data and a `main.js` file which is the plugin main script.

## Plugin Manifest
As an example here is the manifest of the plugin `omniplet-history`.
```json
{
    "name": "omniplet-history",
    "title": "History Omniplet",
    "description": "Omniplet that provides browser history specific search suggestions",
    "version": "0.1", 
    "maintainer": "Tim Süberkrüb <tim.sueberkrueb@web.de>",
    "api": "0.1",
    "features": [
        "omniplet",
        "history"
    ]
}
```
* `name`: The name of the plugin. Should currently match the directory name
* `title`: The plugin's title
* `description`: The plugin described in one sentence
* `version`: The plugin's version. Should be a valid version number in format `x.x`.
* `maintainer`: The plugin's maintainer in format `Name <mail@provider.com>`
* `api`: The target api version. Currently this must be `0.1`
* `features`: A list of features the plugin claims access too. Features are granted individually for each plugin in `config/liri-conf.json`

## Scripting
Currently there is only on script file supported which must be named `main.js`. This JavaScript code is called on application start and loaded in an isolated `QJSEngine`. You will only have access to the features you set in `manifest.json` and that where granted in the configuration file.

## API
* v0.1: Initial JavaScript API that comes with Liri Browser v0.4. Supports basic Omniplet functionality.

[API Documentation](https://github.com/liri-project/liri-browser/wiki/Plugin-API)