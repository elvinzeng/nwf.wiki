# Create Project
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

# directory structure
<pre>
.                                --> project root directory                  
├── module_source_repos.conf     --> module source config file
├── dependencies.conf            --> configure all dependencies of this project
├── reinitialize.sh              --> reinitialize project util（init all git submodules）
├── npl_packages                 --> npl packages root directory
│   ├── main                     --> root dir of NPL main package
│   └── nwf                      --> root dir of nwf package
├── .nwf                         --> some data generate by nwf utils
│   ├── init_flag                --> a file to record initialization info
│   └── md5sum                   --> checksum of file generate by framework
├── pack.sh                      --> compress application source code to .tar.gz file
├── restart_debug.sh             --> restart webserver(linux)
├── shutdown.sh                  --> shutdown webserver(linux)
├── start.sh                     --> start webserver(linux)
├── start_win.bat                --> start webserver(Windows)
├── start_win_auto_update.sh     --> run webserver and auto update packages(Windows)
├── update_packages.sh           --> update packages(linux and Windows)
└── www                          --> web application source code root dir.
    ├── app_initialized.lua      --> this script will run after website started
    ├── controller               --> controllers
    │   ├── DemoController.lua
    │   └── RootController.lua
    ├── mvc_settings.lua         --> framework init file, used as a config file.
    ├── router.lua               --> framework core module
    ├── modules                  --> root dir of nwf modules
    ├── static                   --> root dir of css,js,fonts
    ├── validator                --> validators
    │   └── DemoValidator.lua
    ├── view                     --> templates
    │   └── test.html
    ├── webapp.lua               --> framework core module
    └── webserver.config.xml     --> NPL WebServer config file
</pre>

# modify configurations
```xml
  <config>
    <string name='DEV_MODE'>debug</string>
    <table name='db'>
      <string name='host'>localhost</string>
      <string name='user_name'>postgres</string>
      <string name='user_password'>123456</string>
      <string name='database'>test</string>
      <string name='port'>5432</string>
    </table>
  </config>

```

# Install all denpencies

First, configure dependencies [module](https://github.com/elvinzeng/nwf/wiki/nwf-modules) of this project.

```shell
elvin@elvin-idreamtech ~/workspace/testnwf $ cat dependencies.conf 
preload_controller_mod
helloworld
```

Then, execute below command to install all dependences [module](https://github.com/elvinzeng/nwf/wiki/nwf-modules).

```shell
~ $ ./nwf_module_manage.sh -I
```

If you are not familiar with [module](https://github.com/elvinzeng/nwf/wiki/nwf-modules), you could skip this step and start server directly.

# Run Web Server
* Linux: sh start.sh
* Windows: run update_packages.sh and then run start_win.bat
* Access "http://localhost:8099/ ". "it works!" means web application is start success.