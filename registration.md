# User registration, accounts module

The module implements a dialog widget for registering new users and edit the profiles of existing users. It also implements the underlying functions to create/edit a user. The library can be used to create users programmatrically as well as interactively through the dialogue.

## Technologies
Developed in JavaScript with minimal underlying dependencies

## Current Status
Module implemented, technical and user documentation to be added below

## Dependencies
* [jQuery](https://jquery.com/) for AJAX requests
* [Bootstrap](http://bootstrap.com) for dialogue css classes

## Issues

## Deadline
end of May

## Testing
tbd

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
jQuery("document").ready(function() {
    gsc.User.RegistrationForm("#authForm", {color: "Blue"});
});
````