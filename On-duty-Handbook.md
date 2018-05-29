## background 
the PaddlePaddle repo merge operation will trigger the running of CE model. Then compare the evaluation kpi datas (such as acc, cost, during etc.)  with the previous run. Exceeding the threshold will send an email alert.
In this way, problems related to precision and performance in the PaddlePaddle framework can be discovered as early as possible.


## process
### Alarm mail
Currently, 12 models are integrated into the CE model. Some kpi indicators are monitored in each model. If the data for some indicators is worse than last time and exceeds the threshold.You'll get an email alert.

sender:paddlece@gmail.com
subject:[TeamCity, FAILED] Build Paddle :: Continuous Evaluation #XXX
receiver:paddle-dev@baidu.com
[[images/mail.png]]
![](mail.png)
 
 
 
 

 

