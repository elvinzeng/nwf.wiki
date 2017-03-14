Server-side validation is a common and tedious task, in order to separate server-side validation code from controller, we made a new concept, a compoent that we call it validator.
# File and function
the mapping rules of validator is the same as [controller's request mapping rules](https://github.com/elvinzeng/nwf/wiki/request-mappings). the file name of validator always has a suffix Validator, such as "DemoValidator.lua". the root dir of validator is "www/validator", like "www/controller" the root dir of [controller](https://github.com/elvinzeng/nwf/wiki/controller).
# function and parameter
Every function of controller witch used to process a POST request should have a corresponding function in the validator, like below:  
```lua
local userValidator = commonlib.gettable("nwf.validators.UserValidator");

function userValidator.login(params)
	print("~~~~~~~~~~~~~~~~~~~~~~ 1");
        log(params);
	print("~~~~~~~~~~~~~~~~~~~~~~ 2");
	return false, {
	                username = "field username could not be nil",
	                password = "field password could not be nil"
	              }
end
```