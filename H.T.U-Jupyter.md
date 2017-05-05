# 如何在天河二号上使用 Jupyter

## 环境加载
这里是直接通过脚本来加载。其实就是设置环境变量 PATH .
```
$ source /WORK/app/jupyter/set.sh
```
> 第一次启动时，set.sh 脚本会调用脚本 /WORK/app/jupyter/genpw.py  来让用户创建密码。
以后登录时，用户可以直接用以前的密码，不用再重设。如果需要重设密码，主动调用脚本 /WORK/app/jupyter/genpw.py  。

如果一切顺利，执行 which jupyter 会显示结果 ： /WORK/app/jupyter/pyenv/versions/3.5.1/bin/jupyter

## 启动

在计算节点上启动Jupyter 环境 ：

```
$ yhrun -n 1 -c 24  jupyter notebook --no-browser --ip=0.0.0.0 --port 8000
```

出现类似 “[I 11:32:02.526 NotebookApp] The Jupyter Notebook is running at: http://0.0.0.0:8000/” 的字样时即说明Jupyter 已经成功启动了 。

## 端口转发 

由于用户在外网无法直接访问计算节点，需要通过跳板进行端口转发。目前可用于端口转发的节点是 ln9 , 用户需通过如下操作来进行端口转发的操作 。
1. 在另外一个窗口中使用yhqueue 命令查看jupyter 启动的节点 
```
$ yhqueue
             JOBID PARTITION     NAME         USER ST       TIME  NODES NODELIST(REASON)
            462490      work  jupyter nscc-gz_jian  R       1:22      1 cn12181
```
如此例中查得在cn12181 结点

2. 通过ssh 登录到此结点执行端口转发的命令 

```
$ ssh cn12181
[cn12181]$ ssh -R 9701:$HOSTNAME:8000 ln9
[ln9]$ 
```
注意其中执行的端口转发的命令ssh -R 9701:$HOSTNAME:8000 ln9 ， 将 ln9 的 9701 端口转发到了 当前节点的8000 端口（启动Jupyter 的端口） 。 转发成功后就可以在本地通过 http://172.16.23.19:9701 来访问这个计算节点上的Jupyter 了 。

说明 ： 如果端口被占用ssh 不会给出提示，并导致无法访问，所以不行的时候端口转发多尝试几次不同的端口（ 即尝试9701之后的其他端口 ）。 

## 关闭　

使用完记得退出任务，不然会一直计费。




