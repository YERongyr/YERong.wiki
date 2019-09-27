Docker

10:19

仓库，镜像，容器 

容器运行载体或者称之为管理引擎，标准化的解决方案，通过对应用组件的封装、分发、部署、运行等生命周期的管理，使应用及其运行环境能够做到一次封装、到处运行
一：镜像技术：从系统环境开始，自底至上打包应用，只有通过这个镜像文件才能生成docker容器

Docker:"映像档即应用（for Win\Linux)平行耦合
映像档包括：运行文档、配置环境、运行环境、运行依赖包、操作系统发行版、内核


理念：解决了运行环境和配置问题软件容器，方便做持续集成并有助于整体发布的容器虚拟化技术

LXC：Linux 容器（另一种虚拟化技术）
containerd 是一个守护程序，它管理容器生命周期，提供了在一个节点上执行容器和管理镜像的最小功能集。



镜像：类似模板\类
容器：可以看做一个简易的Linux环境（包括root用户权限、进程空间、用户空间和网络空间）和运行在其中的应用程序。
容器的定义和镜像几乎一模一样，也是层的统一视角，唯一区别在于容器的最上面那一层是可读写的
仓库：是集中存放镜像文件的场所
仓库（repository）和仓库注册服务器（registry）是有区别的。仓库注册服务器上往往存放着多个仓库，每个仓库中又包含了多个镜像，每个镜像有不同的标签（tag）
仓库分为公开仓库（public）docker hub，阿里云、和私有仓库（private）两种

K8S:https://www.kubernetes.org.cn/k8s
Pod:https://www.kubernetes.org.cn/3965.html
配置阿里云镜像：https://blog.csdn.net/sanyuedexuanlv/article/details/78668795



Docker是一个client-server结构的系统，docker守护进程运行在主机上，然后通过socket连接从客户端访问，守护进程从客户端接受命令并管理运行在主机上的容器。
1.有更少的抽象层，
2.利用的是宿主机的内核，不需要GuestOS,所以新建容器时，不需要重新加载一个操作系统内核



镜像命令：docker images
		docker images -a
		docker images -q（当前镜像地址）
		docker images  -qa(全部镜像的ID）（可以进行批处理）
		docker images  --digests(显示镜像的摘要信息）
		Docker  images  --digests   --no-trunc  (显示完整的镜像信息）
		
		
		
		
		
		
		
		
		
		
		
		
		
		
		
		docker search 某镜像的名字
		docker pull  某镜像的名字  ：3.3 [：tag]版本号 
		docker rmi  某个镜像的名字  删除镜像1：单个：    docker  rmi  -f  镜像ID
										多个：docker rmi  -f 镜像名1：TAG  镜像名2：TAG
										全部：docker rmi  -f  $(docker images -qa)类似给参数
										
有镜像才能创建容器，这是根本前提
容器命令：
		1.新建并启动容器:docker run [options] IAMGES[Command][args..]
		
		2.列出当前所有正在运行的容器：docker ps（默认显示正在运行的）
		Ps -l :列出上一个运行的容器
		Ps -n 3:列出上3个运行的容器
		3.退出容器
			1）exit:容器停止退出
			2）CTRL+P+Q：容器不停止退出 
			
		
		4.启动容器：docker start  容器ID或者容器名
		5.重启容器：docker restart 容器ID或者容器名
		6.停止容器：docker stop 容器ID或者容器名
		7.强制停止容器：docker kill  容器ID或者容器名
		8.删除已停止的容器：docker rm 容器ID
						一次性删除多个容器  1）docker rm  -f $(docker ps -a -q)
										2)docker ps -a -q | xargs docker rm
		
		启动守护式容器： docker run -d 容器名
		查看容器日志：  docker logs -f -t --tail 容器ID
						-t:时间戳
						-f:跟随最新的日志打印
						--tail:数字  显示最后多少条
		查看容器内运行的进程：docker top 容器ID
		查看容器内部细节：docker inspect 容器ID
	
		进入正在运行的容器并以命令行交互：docker exec-it 容器ID bashShell
						重新进入 docker attach 容器ID exec比attach强些
						区别：attach ：直接进入容器启动命令的终端，不会启动新的进程
						
							Exec:是在容器打开新的终端，并且可以启动新的进程
							
		从容器内拷贝文件到主机：docker cp 容器ID：容器内路径 目的主机路径
		
		Docker commit 提交容器副本使之成为一个新的镜像
		Docker commit -m="提交的描述信息" -a="作者”容器ID要创建的目标镜像名：[标签名]
		
		
options说明（常用） ：有些是一个 - 有些是两个 --
1。 --name=“容器新名字”：为容器指定一个名称
	2. -d ：后台运行容器，并返回容器ID，也即启动守护式容器
	3. -i :（interact）以交互模式运行容器，通常与-t 同时使用
	4. -t :（tty)为容器重新分配一个伪输入终端，通常与-I 同时使用
	5. -P :随机端口映射 
	6. -p:指定端口映射，有以下四种格：
	  1）ip:hostPort:containerPort
	2）ip::containerPort
	3）hostPort:containerPort
	4）containerPort
	7. -a:列出当前所有正在运行的容器+历史上运行过的
	8. -l:显示最近创建的容器
	9. -n:显示最近n个创建的容器
	10. -q：静态模式，只显示容器编号
	11. -- no-trunc:不截断输出
	

docker：镜像
镜像是一种轻量级、可执行的独立软件包，用来打包软件运行环境和基于运行环境开发的软件，它包含运行某个软件所需的所有内容，包括代码、运行时、库、环境变量和配置文件 
联合文件系统（unionFS）：是一种分层、轻量级并且高性能的文件系统，支持对文件系统的修改作为一次提交来一层层叠加，同时可以将不同目录挂载到同一虚拟文件系统下。
Union文件系统是Docker镜像的基础。镜像可以通过分层来继承，基于基础镜像，可以制作各种具体的应用镜像。
镜像加载原理：docker的镜像是由一层一层的文件系统组成，，这种层级文件系统UnionFS
bootfs(boot file system)主要包含bootloader和kernel，bootloader主要是引导加载kernel，linux刚启动时会加载bootfs文件系统，在docker镜像的最底层是bootfs。这一层与我们典型的liunx/unix系统是一样的，包含boot加载器和内核。当boot加载完成之后整个内核就都在内存中了，此时内存的使用权已有bootfs转交给内核，此时系统也会卸载bootfs
rootfs(root file system),在bootfs之上，包含的就是典型liunx系统中的/dev，/proc,/bin,/etc等标准目录和文件，rootfs就是这各种不同操作系统发行版，比如ubuntu，centos等





Docker容器数据卷:为了使数据持久化，和容器之间的数据共享

a.数据卷可以在容器之间共享和重用
b.对数据卷的修改会立马生效
c.对数据卷的更新，不会影响镜像
d.卷会一直存在，直到没有容器使用


数据卷：容器内添加：1。直接命令添加：docker run -it -v /宿主机绝对路径目录：/容器内目录   镜像名
					查看是否挂载成功：docker inspect
					容器停止退出后，主机修改数据也同步
					命令（带权限）docker run -it - v /宿主机绝对路径目录：/容器内目录：ro镜像名（ro ：read only）
				2.dockerfile添加：1）根目录下新建mydocker文件夹并进入
							2）可在DockerFile中使用volume指令来给镜像添加一个或多个数据卷
										VOLUME["dataVolumeContainer","dataVolumeContainer2","dataVolumeContainer3"]
							3）file构建:docker build -f /mydocker/dockerfile2 -t namespace/镜像名 .
							4）build后生成镜像   获得一个新镜像
							5）run 容器
							如果报错提示不能写：docker run -it -v /myDataVolume:/dataVolumeContainer --privileged=true  镜像名
							
							数据卷容器：命名的容器挂载数据卷，其他容器通过挂载这个（父容器）实现数据共享，挂载数据卷的容器
							容器间传递共享（--volume-from）
							
							*容器之间配置信息的传递，数据卷的生命周期一直持续到没有容器使用它为止
				
				dockerfile是用来构建docker镜像的构建文件，是由一系列命令和参数构成的脚本
				基础：1.每条保留字指令都必须为大写字母且后面要跟至少一个参数
					2.指令从上到下，顺序执行
					3.#表示注释
					4.每条指令都会创建一个新的镜像层，并对镜像进行提交
						
				执行流程：1）docker从基础镜像运行一个容器
						2）执行一条指令并对容器做出修改
						3）执行类似docker commit 的操作提交一个新的镜像层
						4）docker再基于刚提交的镜像运行一个新容器
						5）执行dockerfile 中的下一条指令直到所有指令都执行完成
			保留字指令：FROM：基础镜像，当前新镜像是基于哪个镜像的
					MAINTAINER：镜像维护者的姓名和邮箱地址
					RUN：容器构建时需要运行的命令
					EXPOSE：当前容器对外暴露出的端口号
					WORKDIR：指定在创建容器后，终端默认登陆的进来工作目录，一个落脚点
					ENV：用来在狗酱镜像过程中设置环境变量
					ADD：将宿主机目录下的文件拷贝进镜像且ADD命令会自动处理URL和解压tar压缩包
					COPY：类似ADD，拷贝文件和目录到镜像中，将从构建上下文目录中<源路径>的文件/目录复制到新的一层的镜像内地<目标路径>位置
					VOLUME：容器数据卷，用于数据保存和持久化工作
					CMD：指定一个容器启动时要运行的命令，dockerfile中可以有多个CMD指令，但只有最后一个有效,CmD会被docker run之后的参数替换
					ENTRYPOINT：指定一个容器启动时要运行的命令，Entry point的目的和CMD 一样，都是在指定容器启动程       序及参数，会被追加
					ONBUILD：触发器：当构建一个被继承的dockerfile时运行命令，父镜像在被子继承后父镜像的on bulid 被触发
		Base镜像：docker hub 中99%的镜像都是通过在base镜像中安装和配置需要的软件构建出来的
		  
		
		
		
		把本地镜像推送到阿里云：
		
		$ sudo docker login --username= 名字！ registry.cn-hangzhou.aliyuncs.com
		$ sudo docker tag [ImageId] registry.cn-hangzhou.aliyuncs.com/docker_2019-09/repository01_y:[镜像版本号]
		$ sudo docker push registry.cn-hangzhou.aliyuncs.com/docker_2019-09/repository01_y:[镜像版本号]
