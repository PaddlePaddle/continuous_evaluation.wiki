

### teamcity agent
https://github.com/PaddlePaddle/Paddle/wiki/PaddlePaddle-CI-on-TeamCity#setup-teamcity-agents  

按照上面wiki中的步骤配置、启动teamcity agent  
效果：


启动后， 在机器的work目录下会生成一个16位的hashcode目录。该目录是agent的工作目录。  
如：/home/teamcity/work/c2d32ca74e31c299， 在该目录下执行启动teamcity agent tasks的docker
```sh
nvidia-docker run -it --name=teamcity-agent --net=host \
-v $(pwd):/workspace \
-v /var/run/docker.sock:/var/run/docker.sock \
-v /home/teamcity/system/git/:/home/teamcity/system/git/ \ #在docker中git 查看teamcity 拉到宿主机的代码
-v /root/.cache/paddle/dataset/:/root/.cache/paddle/dataset/ \
-w /workspace/modelce \     
teamcity-agent-new:latest  #V100机器用cuda9.0的docker镜像
/bin/bash
```

### teamcity web
```sh
nvidia-docker run -it --name=teamcity-db --net=host \
-v $(pwd):/workspace \
-v /var/run/docker.sock:/var/run/docker.sock \
paddle_ce:latest /bin/bash
```

### teamcity db

效果
http://18.222.34.7:8080/viewLog.html?tab=buildLog&buildTypeId=PaddleCeLatestKpis_do_Build&buildId=911

踩过的坑
