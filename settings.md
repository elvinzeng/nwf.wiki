# settings
## www/mvc_settings.lua
nwf settings should be set in www/mvc_settings.lua. this file will load while framework loading and it load before modules loading.
### e.g.
```lua
local nwf = commonlib.gettable("nwf");
local config = commonlib.gettable("nwf.config");

config.echoDebugInfo = true;  -- 是否在页面上显示调试信息

local moduleSearchPath = '../nwfModules/nwf_modules/';
table.insert(nwf.mod_path, 1, moduleSearchPath);
```
### properties
| name           | value| type | desc |
| ------------------- | ------------------ | ------------ |------------ |
| nwf.config.echoDebugInfo | true/false | boolean | set true to enable echo of debug info in response stream |
| nwf.config.redirectToErrorPage | true/false | boolean | redirect to error page when errors happen if true, it only valid when nwf.config.echoDebugInfo set to false |
| nwf.mod_path | path | string array | Each element of this array is a relative path, relative to the root directory of project. Framework will search modules in these path. In the array, the more forward the path, the higher the priority of search. |
| nwf.config.session_cookie_key | session id key | string | session id will persist to cookie with specified key |
| nwf.config.session_timeout | session timeout seconds | integer | specified session timeout seconds |

## www/app_initialized.lua
this file will load after framework loaded and web server started.
### e.g.
```lua
------------------------------------------------------------------
--      desc: 服务器、框架完全加载之后的处理脚本
--      author: zenghui
--      date: 2017-3-27
--      attention: 网站启动时将自动执行此文件一次。
--      注意此文件执行之时服务器、框架、模块已经完全加载完毕。
--      可以在这个文件里加入一些业务脚本
------------------------------------------------------------------
local nwf = commonlib.gettable("nwf");

------------------------------------------------------------------
--  这里加载web应用需要的公共模块
--	e.g. NPL.load("(gl)www/utils/stlutil.lua");
------------------------------------------------------------------


------------------------------------------------------------------
--  这里注册web应用的各种过滤器
------------------------------------------------------------------

--[[
    nwf.registerFilter(function(ctx, doNext)
        local req = ctx.request;
        local res = ctx.response;
        doSomething();
        doNext();
        doSomething();
    end);
]]

------------------------------------------------------------------
--  这里加载业务组件
--	e.g. NPL.load("(gl)www/service/xxx.lua");
------------------------------------------------------------------


------------------------------------------------------------------
--  网站启动成功的提示信息
------------------------------------------------------------------
print("nwf application starting completed.");

```