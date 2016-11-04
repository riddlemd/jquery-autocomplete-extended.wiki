Autocomplete Extended extends the basic jQuery UI Autocomplete Widget (See http://api.jqueryui.com/autocomplete/ for API) 
and all functionality listed for that widget should be usable.

## Data Attribute auto parsing

Autocomplete Extended can read the data attributes of elements and use them as it's callback functions.

All jquery autocomplete callbacks/events are supported:
* change = data-autocomplete-change
* close = data-autocomplete-close
* create = data-autocomplete-create
* focus = data-autocomplete-focus
* open = data-autocomplete-open
* response = data-autocomplete-response
* search = data-autocomplete-search
* select = data-autocomplete-select

as well as defining the source via data-autocomplete-source.

Example:

Put this in a script block in your footer or in your document loaded function

`$(document).find('input[data-autocomplete-source]').autocompleteExtended();`

Put an input elm with a data-autocomplete-source attribute in your document

`<input type='text' id='user_id' data-autocomplete-source='userSources'\>`

Somewhere on the page add a script block with the function you called in data-autocomplete-source

`function userSources(request, response) { response = []; } // Do an ajax call or something in here`

## Masking

Sometimes you need to present data other than what you are actually saving to the user. Perhaps you want to save a numeric user_id to your database, but want the person selecting the user to be able to search and view them as usernames or emails and not their underlying value. The normal jquery autocomplete widget allows you to search by different values than you are returning, but does not support any built in masking so once you select the user's email/username the field will be populated by the user's id#.

Masking can be done easily by simply adding `data-autocomplete-mask='DEFAULT_MASK_VALUE'` to your input attributes that have .autocompleteExtended called on them. Using an empty value with create an empty mask and is perfectly valid. Autocomplete Extended automatically handles using the label property of the item returned by your autocomplete source as the presentation name displayed to the user.

Autocomplete Extended uses local storage store label information to simulate normal form behavior when user submits a form that includes invalid elements and is returned with fields already filled out, this feature is still being worked on and has a few glitches.