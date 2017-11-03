# Overview
**Cardinal** is a Cyber Reasoning System that detects security issues in x86 binaries built for Linux or Windows platforms.

The system contains tools for _binary tracing_, _binary fuzzing_, _symbolic execution_, _testcase analysis_, _coverage analysis_ and _static analysis_. These tools are embedded in a distributed environment handled by [RabbitMq](https://www.rabbitmq.com/), [MongoDB](https://github.com/mongodb/mongo), and [pm2](https://github.com/Unitech/pm2). 

**Cardinal** shows user information via web ui.

# Getting Started
Information about Cardinal checkout and a short demo is provided in the following section.

1. Checkout **Cardinal**  
``` 
git clone https://github.com/teodor-stoenescu/distributed.tracer.git cardinal
cd cardinal
git submodule init && git submodule update --remote --recursive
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

2. Checkout River LibFuzzer  
```
git clone https://<bitbucket-handle>@bitbucket.org/symexec/river-libfuzzer.git fuzzer
```
3. Software Dependencies

**Cardinal** setup requires some extra packages installation and tools setup.
* MongoDB
