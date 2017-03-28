# what is nwf modules
In order to reuse the business function module, we abstract a concept that called nwf module. A nwf module is a software package that can be manage by framework and reuse between projects.
# helloworld module
To demonstrate the nwf module functions, we gives an example here. The helloworld module.  
## install
### list all available module
```shell
elvin@elvin-idreamtech ~/temp/nwf/demoproject $ ./nwf_module_manage.sh -a


db_postgres
数据库访问层api-postgres版
-------
helloworld
A demo module for nwf.
-------
```
### install
```shell
elvin@elvin-idreamtech ~/temp/nwf/demoproject $ ./nwf_module_manage.sh -i helloworld
Already up-to-date.
Already up-to-date.
module 'helloworld' founded in repository 'nwf'
start install module helloworld...
copy files...
executing www/modules/helloworld/install.sh
helloworld module install...
module helloworld installattion completed.
```
### run server
```shell
elvin@elvin-idreamtech ~/temp/nwf/demoproject $ sh ./start.sh
Already up-to-date.
/home/elvin/temp/nwf/demoproject
            ---ParaEngine Server V1.1---  
```
### evaluate effects
open in you browser: http://localhost:8099/helloMod/test1
# module management commands
run script without any parameter will output help info.
```shell
elvin@elvin-idreamtech ~/temp/nwf/demoproject $ ./nwf_module_manage.sh
options:
    -i 'module name'
        install module
    -d 'module name'
        delete module
    -u 'module name'
        reinstall module
    -m
        list all installed modules
    -a
        list all available modules
```
now, we provide these parameters. but we may add some parameters or options. remember if you want to get latest help info, run script directly and find in output info.
# configuration of module source
Module has two possible sources, one is the NWF built-in module, the other is the user's own private module source.  
Here is how to configure the private source module.  
Modify file module_source_repos.confproject under the root directory of project, change the following configuration:   
```shell
elvin@elvin-idreamtech ~/temp/nwf/demoproject $ cat module_source_repos.conf
nwfModules git@git.idreamtech.com.cn:rddept/nwfModules.git
nwfm git@git.xxxx.com:rddept/nwfm.git
```
You can add multiple modules source, therefore only need to add more lines of configuration to the configuration file. Each line corresponds to a module source. Each line is divided into two fields, with a space division. The first field is repository name, the second field is the path of the repository. Repository name will decide the directory name of repository in project, this is not allowed to repeat, so we suggest repository name consistent with repository name on url. In order to avoid making mistakes, pay attention to using the newline of Unix style at configuration file, encoding to utf-8. If it is operating under Windows, please use the text editor for programmers, such as notepad++.
Then, run the script again with option '-a'. Now you can see all the new data.
# create module
