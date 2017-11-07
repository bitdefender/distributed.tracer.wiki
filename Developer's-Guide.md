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

