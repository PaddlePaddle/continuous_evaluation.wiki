The [teamcity platform](http://ec2-18-219-250-190.us-east-2.compute.amazonaws.com) helps to schedule the execution of Continuous Evaluation(CE) tasks.

There is also a [web monitor](http://ec2-18-219-250-190.us-east-2.compute.amazonaws.com:8080) displaying some analysis information.

# how to start the teamcity
Start the [official docker](https://hub.docker.com/r/jetbrains/teamcity-server/) task, load from a backup project configuration.

# how to start the agent
Start a paddle gpu docker image (the current working image on AWS is https://hub.docker.com/r/chunweiyan/dev9/)

install dependencies

```sh
apt install mongodb python3 python3-pip
pip3 install xonsh numpy pymongo
```

*the mongodb service should be started before*

install the agent follow the [official guide](https://confluence.jetbrains.com/display/TCD9/Setting+up+and+Running+Additional+Build+Agents).

ATTENTION: the `agent/work` should be bind to an path outside the docker.

# how to run web server
dependencies

```sh
apt install python3 python3-pip mongodb openjdk-8-jdk
pip3 install flask flask-cache pymongo
```

*the mongodb service should be started before*

run

```sh
cd web
python3 main.py
```