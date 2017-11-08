# Overview
**Cardinal** is a Cyber Reasoning System that detects security issues in x86 binaries built for Linux or Windows platforms.

The system contains tools for _binary tracing_, _binary fuzzing_, _symbolic execution_, _testcase analysis_, _coverage analysis_ and _static analysis_. These tools are embedded in a distributed environment handled by [RabbitMq](https://www.rabbitmq.com/), [MongoDB](https://github.com/mongodb/mongo), and [pm2](https://github.com/Unitech/pm2). 

**Cardinal** shows user information via web ui.

# Getting Started
Information about Cardinal checkout and a short demo is provided in the following section.

### 1. Checkout **Cardinal**  
``` 
git clone https://github.com/teodor-stoenescu/distributed.tracer.git cardinal
cd cardinal
git submodule init && git submodule update --remote --recursive
(cd tracer.node/deps/node-river && git submodule init && git submodule update --remote --recursive)
(cd tracer.node/deps/node-river/serial.tracer && git submodule init && git submodule update --remote --recursive)
cd -
```

Repository tree has the following layout:  
- _cardinal_ 
  - _mongo.rabbit.bridge_ - tool based on [oplog](https://docs.mongodb.com/manual/core/replica-set-oplog/) that adds new tests and traced tests from mongo in corresponding RabbitMq queues  
  - _process.manager_ - tool based on pm2 that manages binary tracer processes, fuzzer processes, testcase analyzer processes and coverage analyzer processes  
  - _river.clang.ginfer_ - extention of [Orthrus](https://github.com/test-pipeline/orthrus) that produces the  initial corpus for testing each binary, using static analysis  
  - _river.genetic_ - distributed tool that analyzes binary traces and produces improved testcases using a genetic algorithm based on basic block costs  
  - _state.manager_ - tool that analyzes each binary traces and produces the control flow graph of each testcase execution  
  - _state.aggregator_ - tool that uses MapReduce to merge intermediate per trace control flow graphs into a per binary control flow graph  
  - _tracer.node_ - distributed tool that produces binary traces by executing testcases of the corresponding binary  
     - _node-river_ - [nodejs](https://nodejs.org/en/) stub for serial.tracer that sends input and output between nodejs tracer.node and C River library  
       - _serial.tracer_ - wrapper system for River tracing engine 
       - _river.format_ - library that defines trace format, both in binary and text options

### 2. Checkout River LibFuzzer  
```
git clone https://<bitbucket-handle>@bitbucket.org/symexec/river-libfuzzer.git fuzzer
(cd fuzzer && git checkout libfuzzer-fast)
```
Get clang as shown [here](https://llvm.org/docs/LibFuzzer.html#versions).  
Configure _mongoc_, _libbson_ and _mongocxx_ for libfuzzer mongo option.  
```
# get mongocxx
git clone https://github.com/mongodb/mongo-cxx-driver.git     --branch releases/stable --depth 1
# install mongo-c
wget https://github.com/mongodb/mongo-c-driver/releases/download/1.6.0/mongo-c-driver-1.6.0.tar.gz
tar xvf mongo-c-driver-1.6.0.tar.gz && cd mongo-c-driver-1.6.0/
sudo apt install libsasl2-dev:i386 libssl-dev:i386
mkdir build; cd build
cmake -DCMAKE_CXX_FLAGS=-m32 -DCMAKE_C_FLAGS=-m32 -DENABLE_SSL=OPENSSL -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local  ..
cmake --build .; sudo make install
cd -
# install libbson
wget https://github.com/mongodb/libbson/releases/download/1.6.1/libbson-1.6.1.tar.gz
tar xvf libbson-1.6.1.tar.gz; cd libbson-1.6.1
# install dependencies
sudo apt install automake1.11 automake
# fix automake error with a symlink from existing automake to the required one
./configure --prefix=/usr/local
make CFLAGS=-m32 LDFLAGS=-m32
sudo make install
cd -
# install mongo-cxx
cd mongo-cxx-driver/; mkdir build; cd build
cmake -DCMAKE_CXX_FLAGS=-m32 -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local  ..
sudo make EP_mnmlstc_core; make; sudo make install
echo "export LD_LIBRARY_PATH=/usr/local/lib/" >> ~/.bashrc; source ~/.bashrc
cd -
```
Test installation by building a fuzzer and running it:   
```
cd fuzzer
./river-scripts/build-all.sh <target-name>
../build/target-<target-name>-build/fuzzer
cd -
```

### 3. Setup Github API token  
Follow instructions from [here](https://github.com/settings/tokens) to generate token  
```
echo 'export GITHUB_API_TOKEN=<your_github_api_token>' >> ~/.bashrc
```
### 4. Software Dependencies

**Cardinal** setup requires some extra packages installation and tools setup.
* NodeJs  
```
## add i386 support
sudo dpkg --add-architecture i386
sudo apt update
sudo apt-get install libc6:i386 lib32stdc++-5-dev
wget https://nodejs.org/dist/v7.1.0/node-v7.1.0-linux-x86.tar.xz
tar xvf node-v7.1.0-linux-x86.tar.xz
cd node-v7.1.0-linux-x86/
echo 'export PATH=$PATH:/home/ubuntu/node-v7.1.0-linux-x86/bin' >> ~/.bashrc
echo 'export LC_ALL="en_US.UTF-8"' >> ~/.bashrc
source ~/.bashrc
## test installation
node
```
* MongoDB   
```
echo 'deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse' | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
sudo apt update
## if key is required, run:
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys <key>
## and then rerun apt update
sudo apt install mongodb-org mongodb-org-mongos mongodb-org-server mongodb-org-shell mongodb-org-tools

## modify mongod configuration file, /etc/mongod.conf
## mongo path
storage:
  dbPath: <mongod-path>
## network interfaces
 net:
  port: 27017
  bindIp: [127.0.0.1, <host ip>]
# restart system
sudo systemctl restart mongod
# verify system:
systemctl status mongod
# set locale
export LC_ALL=C

#setup admin user
mongo
> db.createUser({user:"<user>", pwd:"<pass>", roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]});
Ctrl + D
# command-line connection to db
mongo -u <user> -p --authenticationDatabase=admin

# setup replicaset in /etc/mongod.conf. add:
 replication:
  replSetName: rs0
  oplogSizeMB: 100
#restart mongod
sudo systemctl restart mongod
# configure replicaset
mongo -u <user> -p --authenticationDatabase=admin
> rs.initiate( {
   _id : "rs0",
   members: [ { _id : 0, host : "mongodb0.example.net:27017" } ]
})
> rs.conf();
```
* RabbitMq  
```
echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
echo 'deb https://packages.erlang-solutions.com/debian wheezy contrib' | sudo tee /etc/apt/sources.list.d/esl.list
sudo apt update
## if key is required, run:
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys <key>
## and then rerun apt update
# some other packages may be needed - init-system-helpers, socat
sudo apt install esl-erlang rabbitmq-server
# setup rabbitmq user via ui
sudo rabbitmqctl add_user <user> <pass>
sudo rabbitmqctl set_user_tags <user> administrator
sudo rabbitmqctl set_permissions -p / <user> ".*" ".*" ".*"

# enable web ui
sudo rabbitmq-plugins enable rabbitmq_management
```
* Pm2   
```
npm install pm2@latest -g
# test installation
pm2 list
```   

* Other packages
```
sudo apt install cmake g++ unzip libc6-dev-i386 python python3 zip jq pkg-config libtool
```

### 5. Modify config.json accordingly

### 6. Setup river.sdk
_river.sdk_ is a [repo](https://github.com/teodor-stoenescu/river.sdk) that contains all River libraries for binary tracing and symbolic execution   
```
git clone https://github.com/teodor-stoenescu/river.sdk.git
cd river.sdk
# run and follow the instructions
./config.sh
source ~/.profile
```
Look for river.sdk [latest version](https://github.com/teodor-stoenescu/river.sdk/releases).
```
./install.sh 0.1.8
cd -
```
### 7. Build serial.tracer
```
## add exports to bashrc
echo export SIMPLETRACER_ROOT_PATH=$(readlink -f cardinal)/tracer.node/deps/node-river/serial.tracer >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=$SIMPLETRACER_ROOT_PATH/build-river-tools/lib:$RIVER_SDK_DIR/lin/lib:$LD_LIBRARY_PATH' >> ~/.bashrc
##  build serial.tracer
cd cardinal/tracer.node/deps/node-river/serial.tracer
./scripts/clean_build.sh master
cd -
```

### 8. Build tracer.node
```
cd cardinal/tracer.node
npm install 
cd -
```
### 9. Build process.manager
```
cd process.manager
npm install
cd -
```
### 10. Build state.aggregator
```
cd state.aggregator
npm install
cd -
```
### 11. Build web ui
```
npm install -g @angular/cli
cd web.interface
npm install
ng build
cd -
cd web.api
npm install
# generate certificates
mkdir server/ssl && cd server/ssl
openssl req -newkey rsa:2048 -new -nodes -keyout key.pem -out csr.pem
openssl x509 -req -days 365 -in csr.pem -signkey key.pem -out server.crt
mv key.pem server.key
cd -
# start webapi using pm2
pm2 start server.js --name webapi -- -c ../config.json
cd ..
```
### 12. Start mongo.rabbit.bridge
```
cd mongo.rabbit.bridge
npm install
pm2 start index.js --name mongo.rabbit.bridge -- -c ../config.json
cd -
```

### 13. Upload executable and start analysis
* upload executable using web api _/uploadexecutable_
* upload initial corpus using _./scripts/setup-initial-corpus.sh_
* generate fuzzer
```
cd fuzzer
./river-scripts/build-all.sh <target-name>
cd -
```
* upload fuzzer using  _./scripts/upload-fuzzers.sh_

### 14. Check [Developer's Guide](https://github.com/teodor-stoenescu/distributed.tracer/wiki/Developer's-Guide) for demo and extra tools information