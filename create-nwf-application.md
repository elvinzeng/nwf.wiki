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
# directory structure
<pre>
.                                --> project root directory
├── init_flag                    --> a file to record initialization info
├── npl_packages                 --> npl packages root directory
│   ├── main                     --> root dir of NPL main package
│   └── nwf                      --> root dir of nwf package
├── pack.sh                      --> compress application source code to .tar.gz file
├── restart_debug.sh             --> restart webserver(linux)
├── shutdown.sh                  --> shutdown webserver(linux)
├── start.sh                     --> start webserver(linux)
├── start_win.bat                --> start webserver(Windows)
├── start_win_auto_update.sh     --> start webserver and auto update packages(Windows)
├── update_packages.sh           --> update packages(linux and Windows)
└── www                          --> web application source code root dir.
    ├── controller               --> controllers
    │   ├── DemoController.lua
    │   └── RootController.lua
    ├── mvc_settings.lua         --> framework init file, used as a config file.
    ├── router.lua               --> framework core module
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

# Run Web Server
* Linux: sh start.sh
* Windows: run update_packages.sh and then run start_win.bat
* Access "http://localhost:8099/ ". "it works!" means web application is start success.