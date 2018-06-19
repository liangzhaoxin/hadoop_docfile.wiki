dockerfile 开发学习测试使用，内包含三方jdk，等都已经打包号，直接运行docker build -t .即可生成置顶的images
相关命令如下：

docker run --name hadoop_master --hostname hadoop_master -p 50070:50070 -p 8088:8088  -itd 镜像id

docker run --name hadoop.master --hostname hadoop.master --net myhadoop_default -p 50070:50070 -p 8088:8088  -itd 镜像id

172.19.0.2 /usr/sbin/init

--add-host hadoop.master:172.19.0.2

docker run  --privileged
 --name hadoop.master --hostname hadoop.master --net myhadoop_default -p 50070:50070 -p 8088:8088  -itd 镜像id /usr/sbin/init

docker run  --privileged
 --name hadoop.master --hostname hadoop.master --net myhadoop_default -p 50070:50070 -p 8088:8088  -itd 镜像id

生成免密登录 key
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa


authorized_keys


启动镜像相关代码：
docker run --name h.m --hostname h.m --net myhadoop_default --ip 172.19.0.3 --add-host h.m:172.19.0.3 --add-host h.sl1:172.19.0.4 --add-host h.sl2:172.19.0.5 -p 50070:50070 -p 8088:8088 -p 9000:9000 -p 60000:60000 -p 16010:16010 -p 60010:60010 -itd myhadoop


docker run --name h.sl1 --hostname h.sl1 --net myhadoop_default --ip 172.19.0.4 --add-host h.m:172.19.0.3 --add-host h.sl1:172.19.0.4 --add-host h.sl2:172.19.0.5  -itd myhadoop





docker run --name h.sl2 --hostname h.sl2 --net myhadoop_default --ip 172.19.0.5 --add-host h.m:172.19.0.3 --add-host h.sl1:172.19.0.4 --add-host h.sl2:172.19.0.5  -itd myhadoop