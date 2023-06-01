![Tile Layer](https://github.com/TileLayerJS/TileLayer/blob/main/img/logo.png) - v0.1
# Plugins

Tile Layer supports plugins through Userscripts, which use the JavaScript programming language. To run / create userscripts, you need a userscript manager browser extension (e.g. [Tampermonkey](https://www.tampermonkey.net/index.php), [Greasemonkey](https://www.greasespot.net/), [Violentmonkey](https://violentmonkey.github.io/), etc).

Tile Layer's Plugin API allows for toolbar tabs and buttons to be created, as well as custom menus. See [Example Plugin.user.js](https://github.com/TileLayerJS/Plugins/blob/main/Example%20Plugin.user.js) for a guide on how to use the API.


## Documentation
API source code can be found in [plugin.js](https://github.com/TileLayerJS/TileLayer/blob/main/plugin.js).


***
### `plug.infoIni(name, ver, author, desc, link)`
Provides information about plugins and adds it to a self named object in `plug.info` (e.g. "Example" is accessed via `plug.info.Example` or `plug.info["Example"]`).

`name`
> Display name

`ver`
> Plugin version

`author`
> Plugin authors

`desc`
> Plugin description

`link`
> Website / download URL


***
### `plug.addTab(name, title)`
Create a tab in the toolbar and pushes name to `tabNames` array.

`name`
> Display name / ID of tab

`title`
> Description when hovering over tab


***
### `plug.addButton(tab, name, func, title)`
Creates a `<button>` element and appends it to either a toolbar tab or menu div.

`tab`
> Which tab the button should go to. Prefix with "menu" to add to a menu instead (e.g. "menuExample" will go to "Example" menu).

`name`
> Display name / ID of tab

`func`
> Function to run on button click. To run `changeMenu()`, use "menu:_[menu name]_".

`title`
> Description when hovering over tab


***
### `plug.addMenu(name)`
Creates a menu as a `<div>` element and appends element DOM to the `menu` object under its own name (e.g. "Example" menu is accessed via `menu.Example`).

`name`
> Menu ID