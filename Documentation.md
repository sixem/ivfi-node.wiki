## Functions
* ***nodexer*.run**(`[port]`, `'directory'`, `{options} = {}`) ⇒ *server*<br><br>**Returns** the *server* instance.<br><br>Starts a webserver with the indexer on the set port browsing the set directory.<br>To see what options can be passed see [options](#options).<br>

* ***server*.switch**(directory)<br><br>Changes the directory of the indexer.

* ***server*.stop**()<br><br>Stops the webserver.


* ***server*.start**()<br><br>Starts the webserver.

## Options
Here you'll find a list of the various options that can be used to customize the script.<br><br>
* ***options*.authentication** `{Object}`<br><br>Enables a basic authentication system.

    * ***options*.authentication.users** `{Object}`<br><br>An object containing users. Example: `{ 'user1' : 'pass1', 'user2' : 'pass2' }`
<br><br><br>
* ***options*.readme** `{Object}`<br><br>An object containing readme options.
    * ***options*.readme.enabled** `[Boolean]`<br><br>Whether `README.md` files should be parsed and displayed as a notice above the list of files.<br><br>**Default:** `true`

    * ***options*.readme.hidden** `[Boolean]`<br><br>Hides the `README.md` file from the list of files.<br><br>**Default:** `false`
<br><br><br>
* ***options*.format** `{Object}`<br><br>An object containing different formatting options.

    * ***options*.format.sizes** `<Array>`<br><br>**Default:** `[' B', ' kB', ' MB', ' GB', ' TB']`

    * ***options*.format.date** `<Array>`<br><br>Format as per [function.date.php](https://www.php.net/manual/en/function.date.php).<br>First key is the desktop format, second key is the mobile format.<br><br>**Default:** `['d/m/y H:i', 'd/m/y']`
<br><br><br>
* ***options*.sorting** `{Object}`<br><br>Default sorting options (server-side).<br>These will be overwritten once the client sets their own sorting preference.

    * ***options*.sorting.enabled** `[Boolean]`<br><br>If default sorting options should be enabled.<br>This only applies to default sorting, it will always be enabled if the client has any sorting preferences set.<br><br>**Default:** `false`

    * ***options*.sorting.types** `[Integer]`<br><br>What item types that should be sortable.<br>`0` = Both. `1` = Files only. `2` = Directories only.<br><br>**Default:** `0`

    * ***options*.sorting.sort_by** `'String'`<br><br>What to sort by.<br>Available options are `name`, `modified`, `type` and `size`.<br><br>**Default:** `'name'`

    * ***options*.sorting.ascending** `[Integer]`<br><br>Sorting order. `1` = Ascending, `0` = Descending.<br><br>**Default:** `1`
<br><br><br>
* ***options*.gallery** `{Object}`<br><br>Gallery settings. This will open an interactable gallery when images and videos are opened.

    * ***options*.gallery.enabled** `[Boolean]`<br><br>**Default:** `true`

    * ***options*.gallery.fade** `[Integer]`<br><br>Fade duration in `ms` when navigating the gallery. `0` will disable the effect.<br><br>**Default:** `0`

    * ***options*.gallery.reverse_options** `[Boolean]`<br><br>Whether gallery images should have reverse search options or not.<br><br>**Default:** `false`

    * ***options*.gallery.scroll_interval** `[Integer]`<br><br>Adds a forced break between scroll events in the gallery (`ms`).<br><br>**Default:** `50`

    * ***options*.gallery.list_alignment** `[Integer]`<br><br>Gallery list alignment where `0` is `right` and `1` is `left`.<br><br>**Default:** `0`

    * ***options*.gallery.fit_content** `[Boolean]`<br><br>If images and videos should be forced to fill the available screen space.<br><br>**Default:** `0`
<br><br><br>
* ***options*.preview** `{Object}`<br><br>Preview settings. This will display a hoverable preview on videos and images if enabled.

    * ***options*.preview.enabled** `[Boolean]`<br><br>**Default:** `true`

    * ***options*.preview.hover_delay** `[Integer]`<br><br>How long in `ms` before the preview is being shown after hovering.<br><br>**Default:** `75`

    * ***options*.preview.window_margin** `[Integer]`<br><br>Forces a `px` margin between the preview and the edges of the viewport.<br><br>**Default:** `0`

    * ***options*.preview.cursor_indicator** `[Boolean]`<br><br>Displays a loading cursor while the preview is loading.<br><br>**Default:** `true`

    * ***options*.preview.static** `[Boolean]`<br><br>Whether the preview should follow the cursor or not.<br><br>**Default:** `true`
<br><br><br>
* ***options*.media** `{Object}`

    * ***options*.media.extensions** `{Object}`<br><br>This setting decides which extensions will be marked as `"media"`.<br>This basically means that the extensions included here will have previews and will be included in the gallery mode.

        * ***options*.media.extensions.image** `<Array>`<br><br>Extensions marked as `image`.<br><br>**Default:** `['jpg', 'jpeg', 'gif', 'png', 'ico', 'svg', 'bmp', 'webp']`

        * ***options*.media.extensions.video** `<Array>`<br><br>Extensions marked as `video`.<br><br>**Default:** `['webm', 'mp4']`
<br><br><br>
* ***options*.style** `{Object}`<br><br>Styling options. These options can be changed by the client by opening the settings menu (top right corner).

    * ***options*.style.themes** `{Object}` or `[Boolean]`<br><br>**Default:** `false`

        * ***options*.style.themes.path** `'String'`<br><br>Can be set to a path containing `.css` files. Every .css in the set folder will be treated as a separate theme.<br><br>

        * ***options*.style.themes.default** `'String'`<br><br>Optional. A theme that will be used as default for any new clients. Takes a filename without the `.css` extension.<br><br>

    * ***options*.style.compact** `[Boolean]`<br><br>Enables a more compact and centered style.<br><br>**Default:** `false`
<br><br><br>
* ***options*.filter** `{Object}`<br><br>Filter what filenames to show.

    * ***options*.filter.file** `'String'` or `[Boolean]`<br><br>A `regex` used when filtering filenames. Every filename passing the `regex` will be shown.<br><br>**Default:** `false`

    * ***options*.filter.directory** `'String'` or `[Boolean]`<br><br>A `regex` used when filtering directory names. Every name passing the `regex` will be shown.<br><br>**Default:** `false`

    * ***options*.filter.sensitive** `[Boolean]`<br><br>Whether the `regex` should be case-sensitive or not.<br><br>**Default:** `false`
<br><br><br>
* ***options*.exclude** `<Array>`<br><br>Separate from the filter. These extensions will be completely excluded from the file list and will also not be directly accessible as a URL.
<br><br><br>
* ***options*.debug** `[Boolean]`<br><br>Enables some very basic`console.log()` output in the browser.<br><br>**Default:** `false`