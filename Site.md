# Class Reference/Site

## Description
Contains site-wide settings and information. Site extends class [Base](https://digitalservice.missouri.edu/mizzoumvc-docs/classes/MizzouMVC.models.Base.html).  
## Interacting with Site
Available as `$this->objSite` inside of extending classes of [Main](https://digitalservice.missouri.edu/mizzoumvc-docs/classes/MizzouMVC.controllers.Main.html) controller, and as `Site` inside of a view file.
## Usage


## Public Properties

`Name`

_String_. The site's name as defined in Settings -> General Settings -> Site Title. Same as WordPress get_option('blogname') 


`URL`

_String_. The site's home URL. Similar to wordpress get_option('home') except it includes ending forward slash (/).  


`CopyRightYear`

_Integer_. The current year.


`ParentThemeURL`

_String_. Parent theme's URL location.  Similar to wordpress get_template_directory_uri() except it includes ending forward slash (/).


`ChildThemeURL`

_String_. Child theme's URL location. Similar to wordpress get_stylesheet_directory_uri() except it includes ending forward slash (/).
 If a child theme is not in use, this will be the same value as ParentThemeURL.


`ActiveThemeURL`

_String_. Value of ParentThemeURL or ChildThemeURL based on which theme is currently in use.


`ParentThemePath`

_String_. Parent theme's server path. Similar to wordpress get_template_directory() except it includes the ending directory separator.  


`ChildThemePath`

_String_. Child theme's server path. Similar to wordpress get_stylesheet_directory() except it includes the ending directory separator.


`ActiveThemePath`

_String_. Value of ParentThemePath or ChildThemePath based on which theme is currently in use.


`IsChild`

_Boolean_. Returns true if a child theme is in use, false otherwise. Same as WordPress is_child_theme().


`IsMultisite`

_Boolean_. Based on defined constant MULTISITE as defined in wp-config.php


`LastModifiedDate`

_String_. If on a page or a single item, will be the date of the last modification to the page/item.  Everywhere else it is the 
last modified date of any item in the *_posts table.  Default format is M j, Y.


`TrackingCode`

_String_. Deprecated.  If the site has a site option of tracking_input, will contain the value.


`ParentName`

_String_. If IsMultisite is true, will contain the parent site's name/title. 


`ParentURL`

_String_.If `IsMultisite` is true, will contain the parent site's home URL.


## Public Methods

`currentPublicMembers()`

_Array_. All currently defined public properties.


`getLastModifiedDate( _$strDateFormat_ )`

_String_. Returns the value of `LastModifiedDate` but formatted with the date pattern defined from _$strDateFormat_.


`option( _$strOptionName_ )`

_Mixed_. If the framework has been instructed to flatten options (default is _true_. See [config.ini](https://github.com/MizzouCreative/mizzoumvc/blob/master/config.ini)),
this will retrieve an option value by option key name ( _$strOptionName_ ).  


`currentPublicMembers()`

_Array_. Returns a list of all public members of the object.


`getSidebar( _$strSidebarName_ )`

_String_. **To be deprecated and replace with a Widgets model**. Captures and returns the contents from the call to 
wordpress' dynamic_sidebar function for widget given via _$strSidebarname_.

## Theme Settings ##

Available as public properties using a settings group/page's slug (as delivered by wordpress 
[sanitize_title()](https://codex.wordpress.org/Function_Reference/sanitize_title).  This that if your settings 
 page name contains spaces, you will need to access the settings group via the attribute function in a view file 
 ( `attribute(Site,'foo-bar') )` or `$this->objSite->{'foo-bar'}` in a controller.  Value returned will be an _Array_ of
 all the settings in the settings group/page.

