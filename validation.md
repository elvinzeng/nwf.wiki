Server-side validation is a common and tedious task, in order to separate server-side validation code from controller, we made a new concept, a compoent that we call it validator.
# File and function
[the request mapping rules](https://github.com/elvinzeng/nwf/wiki/request-mappings) and define a function with corresponding name.
# request context
A function of a Controller we call it action. Every action has a parameter "ctx". it is a table like below:  
```lua
{
    request = {},
    response = {}, 
    session = {id = "xxxxxxx"},
    validation = {isValid = false, errors = {}, isEnabled = true}
}
```