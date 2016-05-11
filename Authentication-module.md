The module implements a login widget for authenticating users. It also implements the underlying functions to login, logout and send a password reminder for a user. The library can be used to authenticate users programmatrically as well as interactively through the dialogue.

## Technologies
Developed in JavaScript with minimal underlying dependencies

## Current Status
Module under development

## Dependencies
* [jQuery](https://jquery.com/) for AJAX requests
* [Bootstrap](http://bootstrap.com) for dialogue CSS classes

## Issues

## Overall Readiness
?

## Testing
* Testing is implemented using Jasmine for unit test

## Examples
````javascript
    gsc.user.register('runarbe@gmail.com',
    'runarbe2',
    'pwd',
    'pwd',
    [
        {
            'organization': 1
        }
    ]).then(function(res) {
     // do something
    });
````