主要包括三部分

### teamcity agent
/home/teamcity/work/c2d32ca74e31c299目录下执行
```sh
nvidia-docker run -it --name=teamcity-agent --net=host \
-v $(pwd):/workspace \
-v /var/run/docker.sock:/var/run/docker.sock \
-v /home/teamcity/system/git/:/home/teamcity/system/git/ \
-v /root/.cache/paddle/dataset/:/root/.cache/paddle/dataset/ \
-w /workspace/modelce \
teamcity-agent-new:latest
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
