Server-side validation is a common and tedious task, in order to separate server-side validation code from controller, we made a new concept, a compoent that we call it validator.
# File and function
the mapping rules of validator is the same as [controller's request mapping rules](https://github.com/elvinzeng/nwf/wiki/request-mappings). the file name of validator always has a suffix Validator, such as "DemoValidator.lua". the root dir of validator is "www/validator", like "www/controller" the root dir of [controller](https://github.com/elvinzeng/nwf/wiki/controller).
# function and parameter
Every function of controller witch used to process a POST request should have a corresponding function in the validator, like below:  
www/validator/UserValidator.lua
```lua
local userValidator = commonlib.gettable("nwf.validators.UserValidator");
local validation = nwf.validation;

local function isNull(model, fieldName)
	if (model[fieldName]) then
		return false;
	else
		return true, string.format("field %s can not be nil", fieldName);
	end
end

function userValidator.checkPassword(params)
	local isNilValue, msg = isNull(params, "username");
	if (isNilValue) then return false, msg; end; 
	isNilValue, msg = isNull(params, "password");
	if (isNilValue) then return false, msg; end;
end

function userValidator.register(params)
	local isNilValue, msg = isNull(params, "username");
	if (isNilValue) then return false, msg; end; 
	isNilValue, msg = isNull(params, "password");
	if (isNilValue) then return false, msg; end;

	local valid, fields, errors = validation.new{
		username = validation.string:len(5, 10),
		password = validation.string:len(8, 16)
	}(params);

	return valid, fields;
end
```
it is a validator of "www/controller/UserController.lua"  
you can validate parameters by you self or use [resty-validation](https://github.com/bungle/lua-resty-validation), we have load [resty-validation](https://github.com/bungle/lua-resty-validation), you just need to do like belw to import [resty-validation](https://github.com/bungle/lua-resty-validation):
```lua
local validation = nwf.validation;
```  
the second parameter of validator function is request object.
```lua
-- @param params: request parameters
-- @param req: http request object
function userValidator.login(params, req)
	return true;
end
```
you can also directory access [special variables](https://github.com/elvinzeng/nwf/wiki/special-variables).
# return value
first return value is 'isValid', second return value is 'fields', it is a table that carries error messages.