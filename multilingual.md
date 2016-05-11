# Concept for multi-language support throughout the library

This is less of a module than a coding principle that has to be adhered to by all contributing partners. Using the concepts of i18n language supprot.

The basic principle is to load a global dictionary that is language specific and that defines a key for each string label to be used throughout the application. An accessor function that returns the corresponding value for a given key is then used wherever strings are coded into the library.

A simple concept is illustrated as:

````
var dictionaryNoNb  = {
    'Hello': 'Hallo',
    'World': 'Verden'
    // additional entries, 1 000s
};

var i18n = function(key) {
    // quasi code
    // lookup value in loaded dictionary for Norwegian language ('no-nb' / 'no-nn')
    return value;
}
````

Instead of hard-coding the value 'Hello' into the application code, it is used as follows:

````
console.log(i18n('Hello') + ' ' + i18n('World');
````

This will return 'Hallo Verden' if the dictionary dictionaryNoNb is loaded -- or 'Hello World' if the dictionary dictionaryEnUk is loaded

## Technologies
Developed in JavaScript

## Current Status
Concept under development

## Dependencies
None

## Issues

## Overall Readiness
?

## Testing
tbd

## Examples
tbd
