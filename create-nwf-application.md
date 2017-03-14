# Create Project
You only need to run the following command:  
* ~ $ cd ~/workspace
* ~/workspace $ curl -O https://raw.githubusercontent.com/elvinzeng/nwf/master/nwf_init.sh
* ~/workspace $ sh ./nwf_init.sh "project-name"  

Then, this script will use parameter "project-name" to create a directoty as project root directory, it will generate the necessary directory structure and the basic file automatically.  
tips: you can use git-bash to run script if you are Windows user.  
# directory structure
<pre>
.                                --> project root directory
├── init_flag                    --> a file to record initialization info
├── npl_packages                 --> npl packages root directory
│   ├── main                     --> root dir of NPL main package
│   └── nwf                      --> root dir of nwf package
├── pack.sh                      --> compress application source code to .tar.gz file.
├── restart_debug.sh             --> restart webserver(linux)
├── shutdown.sh                  --> shutdown webserver(linux)
├── start.sh                     --> start webserver(linux)
├── start_win.bat                --> start webserver(Windows)
├── update_packages.sh           --> restart webserver(linux and Windows)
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