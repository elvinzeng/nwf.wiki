# general principle
The request mapping rule of nwf also adhere to the principle of convention over configuration like .NET.
# specific rules
| path           | function          | example path           |  example function    |
| ------------------- | ------------------ | ------------ | ------------ |
| /     | www/controller/RootController.index(ctx); | - |       -     |
| /xxx    | www/controller/RootController.xxx(ctx); | /about | www/controller/RootController.about(ctx); |
| /xxx/    | www/controller/XxxController.index(ctx); | /demo/ | www/controller/DemoController.index(ctx); |
| /xxx/aaa    | www/controller/XxxController.aaa(ctx); | /demo/sayHello | www/controller/DemoController.sayHello(ctx); |
| /aaa/bbb/ccc    | www/controller/aaa/BbbController.ccc(ctx); | /sys/config/update | www/controller/sys/ConfigController.update(ctx); |

you can nested any layers of directory, framework will use the last two section of path to search function.
# explicit register request mappings 
```lua
-- register request mapping
-- @param requestPath: request path
-- @param controllerFunc: function of controller
-- @param validatorFunc: function of validator
function nwf.registerRequestMapping(requestPath, controllerFunc, validatorFunc);
```
e.g. 
```lua
nwf.registerRequestMapping("/aaa/bbb/ccc/ddd", function(ctx)
    return "test", {message = "Hello, Elvin!"};
end, function(params) 
    -- do validation here
    -- return validation result here;
end);
```