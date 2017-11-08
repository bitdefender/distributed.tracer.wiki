# Overview
This wiki shows how to use and extend Cardinal.
If your Cardinal installation is not complete, follow the instructions in [Getting Started](https://github.com/teodor-stoenescu/distributed.tracer/wiki/Getting-Started).

Please check that your Cardinal installation works and the executables database is not empty.  
```
cd $CARDINAL_ROOT_DIR
./scripts/run.sh <binary-id> 10000 1 1 norebuild genetic
# monitor execution and make sure all tools are up and running
pm2 list
pm2 monit
```
Check the execution result in web ui. Display the control flow graph and show stats for your binary.

# river.genetic development guide
The following information shows river.genetic integration in Cardinal, how input data is obtained and parsed and how output data is stored and sent in Cardinal pipeline flow.  

To connect to Mongo, use:
```
mongo -u <user> -p --authenticationDatabase=admin
```
Cardinal input is represented by target programs that are analyzed with static and dynamic tools. Target programs are named _executables_.  
Each Cardinal executable is stored in mongo _executables_ database. Explore the layout:
```
> db.executables.findOne();
```
In each Cardinal tool, executables are referenced via their mongo id.
```
db.executables.findOne({}, {_id:1});
```
For Cardinal integration, river.genetic has three extra command-line parameters:
```
--config <config-path>
--driver [0|1]
--executableId <executable-id>
```
The configuration file contains information about database connection and layout and also rabbit queues connection and layout.  
Each river.genetic process can run for one single executable, so the executable id stored in mongo must be passed.  