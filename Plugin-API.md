# Liri Plugin API

## Features and Permissions
* `common`
* `network`
* `omniplet`
* `bookmarks`
* `history`

## Actions
```javascript
bool liri.fetchURL(string url, function callback(content))
```
Fetches web content. The text is returned as first argument of `callback`. Returns `false` if the access was blocked because of insufficient permissions else `true`. Requires feature `network`.

```javascript
bool liri.appendSearchSuggestion(string text, string icon, string insertMode="end")
```
Appends a search suggestion. Requires feature `omniplet`.

```javascript
array liri.getHistory()
```
Returns the browser history as array. Requires feature `history`.

```javascript
array liri.getBookmarks()
```
Returns the browser bookmarks as array. Requires feature `bookmarks`.

## Register events
```javascript
bool liri.on(string event, function callback)
```
Registers `callback` for event `event`. Returns `true` if the operation was successful or `false` if it failed. It will fail if `event` is unknown or the plugin has insufficient permissions.

## Events
* `load` Called on plugin load.
* `omnibox.search` Triggered when text of the omnibox has changed. Requires feature `omniplet`