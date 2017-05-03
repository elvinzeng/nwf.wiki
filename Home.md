# Welcome to the nwf wiki!
nwf is a simple and easy-to-use MVC framework for NPL Web application. Just a simple encapsulates of [NPL Server Page](https://github.com/LiXizhi/NPLRuntime/wiki/WebServer). If you are familiar with the jsp/servlet or asp.net mvc, you'll like it. Before start to create you nwf application, you should read [NPL Server Page wiki](https://github.com/LiXizhi/NPLRuntime/wiki/WebServer).   
[Chinese document](https://github.com/elvinzeng/nwf/blob/master/doc/zh-hans/index.md)

# Quick start
## Create Project
First, update you NPLRuntime to latest version and set up environment variables for NPL.  
Now, you only need to run the following command: 
```shell
~ $ cd ~/workspace
~/workspace $ curl -O https://raw.githubusercontent.com/elvinzeng/nwf/master/nwf_init.sh
~/workspace $ sh ./nwf_init.sh "project-name"  
```

Then, this script will use parameter "project-name" to create a directoty as project root directory, it will generate the necessary directory structure and the basic file automatically.  
tips: you can use git-bash to run script if you are Windows user.  

***Attention:***
Since the project auto update script will check the file changes by calculating the file checksum
, If the git client is configured to automatically convert the line style will cause the project auto update script be not available.
To resolve this issue, configure the git client line style conversion behavior in terminal or git-bash by executing the following command before creating or clone projects.
```Shell
git config --global core.autocrlf input
```

## Run Web Server
* Linux: sh start.sh
* Windows: run update_packages.sh and then run start_win.bat
* Access "http://localhost:8099/ ". "it works!" means web application is start success.

# Topic guides
* [create project](https://github.com/elvinzeng/nwf/wiki/create-nwf-application)
* [request mappings](https://github.com/elvinzeng/nwf/wiki/request-mappings)
* [controller](https://github.com/elvinzeng/nwf/wiki/controller)
* [validation](https://github.com/elvinzeng/nwf/wiki/validation)
* [special variables](https://github.com/elvinzeng/nwf/wiki/special-variables)
* [filter](https://github.com/elvinzeng/nwf/wiki/filter)
* [settings](https://github.com/elvinzeng/nwf/wiki/settings)
* [view template](https://github.com/elvinzeng/nwf/wiki/view-template)
* [database access](https://github.com/elvinzeng/nwf/blob/master/doc/en/database-access.md)
* [modules](https://github.com/elvinzeng/nwf/wiki/nwf-modules)

# See Also
* [NPL](https://github.com/LiXizhi/NPLRuntime) — Neural Parallel Language
* [NPLPackages main](https://github.com/NPLPackages/main) — NPL Common Lua library
* [lua-resty-template](https://github.com/bungle/lua-resty-template) — Templating Engine
* [lua-resty-validation](https://github.com/bungle/lua-resty-validation) — Validation and filtering library
