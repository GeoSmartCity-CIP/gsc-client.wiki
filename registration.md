# User registration, accounts module

The module implements a dialog widget for registering new users and edit the profiles of existing users. It also implements the underlying functions to create/edit a user. The library can be used to create users programmatrically as well as interactively through the dialogue.

## API
The API is available at GitHub in the file [src/user/user.js](https://github.com/GeoSmartCity-CIP/gsc-client/blob/develop/src/user/user.js).

## Dependencies
* [jQuery](https://jquery.com/) for AJAX requests
* [Bootstrap](http://bootstrap.com) for dialogue css classes

## Examples
````HTML
<!-- The following mark-up will define an element to contain the registration widget -->
<body>
    ... <!-- other mark-up -->
    <div id="authForm"></div>
    ...
</body>
````

````JavaScript
// The following will add the widget to the specified element on startup
//
// The widget will consist of HTML mark-up, utilizing bootstrap CSS classes and component definitions.
//
// The method accepts an optional config object, if this is omitted, specify null in it's place
//
// Valid options include:
// 'bgColor': Background color of the widget
// 'textColor': The color of text in the widget
// ...
jQuery("document").ready(function() {
    gsc.user.registrationWidget("#authForm", {});
});
````

Example of user registration can be found in [registerUser.html](../blob/develop/examples/auth/registerUser.html).