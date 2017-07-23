# 1.Mininet常用用法
## mininet启动

如下指令展示Mininet启动选项帮助信息

>$ sudo mn -h

显示信息如下：

>Options:
-h, --help show this help message and exit
--switch=SWITCH default|ivs|lxbr|ovs|ovsbr|ovsk|user[,param=value...]
ovs=OVSSwitch default=OVSSwitch ovsk=OVSSwitch
lxbr=LinuxBridge user=UserSwitch ivs=IVSSwitch
ovsbr=OVSBridge
--host=HOST cfs|proc|rt[,param=value...]
rt=CPULimitedHost{'sched': 'rt'} proc=Host
cfs=CPULimitedHost{'sched': 'cfs'}
--controller=CONTROLLER
default|none|nox|ovsc|ref|remote|ryu[,param=value...]
ovsc=OVSController none=NullController
remote=RemoteController default=DefaultController
nox=NOX ryu=Ryu ref=Controller
--link=LINK default|ovs|tc[,param=value...] default=Link
ovs=OVSLink tc=TCLink
--topo=TOPO linear|minimal|reversed|single|torus|tree[,param=value
...] linear=LinearTopo torus=TorusTopo tree=TreeTopo
single=SingleSwitchTopo
reversed=SingleSwitchReversedTopo minimal=MinimalTopo
-c, --clean clean and exit
--custom=CUSTOM read custom classes or params from .py file(s)
--test=TEST cli|build|pingall|pingpair|iperf|all|iperfudp|none
-x, --xterms spawn xterms for each node
-i IPBASE, --ipbase=IPBASE
base IP address for hosts
--mac automatically set host MACs
--arp set all-pairs ARP entries
-v VERBOSITY, --verbosity=VERBOSITY
info|warning|critical|error|debug|output
--innamespace sw and ctrl in namespace?
--listenport=LISTENPORT
base port for passive switch listening
--nolistenport don't use passive listening port
--pre=PRE CLI script to run before tests
--post=POST CLI script to run after tests
--pin pin hosts to CPU cores (requires --host cfs or --host
rt)
--nat [option=val...] adds a NAT to the topology that
connects Mininet hosts to the physical network.
Warning: This may route any traffic on the machine
that uses Mininet's IP subnet into the Mininet
network. If you need to change Mininet's IP subnet,
see the --ipbase option.
--version prints the version and exits
--cluster=server1,server2...
run on multiple servers (experimental!)
--placement=block|random
node placement for --cluster (experimental!)

使用ctrl+D可以关闭mininet。
## 启动Wireshark

>$ sudo wireshark &
## 与主机，交换机进行交互

开始最小的拓扑并进入指令行接口（CLI Command-Line Interface)。

>$ sudo mn

默认拓扑是最小化的拓扑，包括一个连有两个主机的OpenFlow核交换机，以及OpenFlow参考控制器。这个拓扑也可用--topo=minimal来指定，其他的拓扑结构参考上文--topo部分

四个实体（两个主机，一个交换机，一个基础控制器）都在虚拟机里运行。控制器可以在虚拟机外，指令在最下。

如果没有特殊的测试指令，Mininet CLI将会继续运行。

显示Mininet的CLI指令：

>mininet> help

显示节点：

>mininet> nodes

显示链接：

>mininet> net

倾倒所有节点的信息：

>mininet> dump

可以看到交换机和两个主机。

如果Mininet CLI的以主机，交换机或是控制器名字开头，指令就会在这个节点执行。

>mininet> h1 ifconfig -a

可以看到主机的h1-eth0和环回（lo）接口。注意，在linux主系统运行ifconfig时，看不到接口(h1-eht0)，因为它是在主机进程的网络命名空间中特定的。

相反的，交换机是默认运行在根网络命名空间中的，所以在交换机上运行指令和在普通终端运行结果相同

>mininet> s1 ifconfig -a

这将显示交换机的接口。

在h1 和s1上运行 arp 和route，强调主机有孤立的网络状态。把每个主机，交换机和控制机布置在他们孤立的网络命名空间中是可能的，但是这样做没好处，除非想要复制一个复杂的多控制器网络。 在--innamespace 选项中，Mininet支持这样做。
## 测试主机间的连通性

从主机0 ping 到主机1

>mininet> h1 ping -c 1 h2

在指令中后一个出现的节点名字会被IP地址代替(h2)

可以看到OpenFlow控制交通。 第一个主机ARP(Address Resolution Protocol 地址解析协议，IP->MAC)第二个主机的MAC地址，这将一个packet_in 消息发往控制器。控制器接下来发送一个packet_out消息来把这个包洪泛广播到这个交换机的其他端口（这个例子里，另一个数据端口）。第二个主机看到ARP请求并发送一个回应。这个回应发到控制器，控制器把它发到第一个主机并推送一个流表项。

现在第一个主机知道了第二个主机的MAC地址，并且可以通过ICMP Echo请求发送它的ping。这个请求沿着它的对应回应（来自第二个主机），一同到达控制器并导致一个流表项的推送（沿着实际包被发送的路径）。

重复ping：

>mininet> h1 ping -c 1 h2

可以看到第二次ping的时间大大缩短（<100us)。包含ICMP ping的交通的流表项已被预装在交换机里，所以没有生成控制交通，这个包被直接传给交换机。

pingall指令ping所有的对：

>mininet> pingall
## 运行一个简单的网络服务器/客户端

ping不是唯一能运行在主机上的指令。Mininet主机可以运行任意能在底层的Linux 系统（或是虚拟机）及其文件系统的指令或是应用。还可以输入bash指令，包括作业控制（&，jobs,kill等等）

下一步，在h1上启动一个简单的HTTP服务器，从h2发送一个请求，接下来关闭这个网络服务器：

>mininet> h1 python -m SimpleHTTPServer 80 &

>mininet> h2 wget -O - h1

>...

>mininet> h1 kill %python

退出CLI：

>mininet> exit
## 清除：

>$ sudo mn -c
# 2. 进阶启动选项
## 运行一个回归测试

Mininet也可被用来执行独用的回归测试：

>$ sudo mn --test pingpair

这个指令创建了一个最小的拓扑，启动OpenFlow参考控制器，运行了一个所有对的ping测试，并且拆除拓扑和控制器。

另一个有用的测试是iperf：

>$ sudo mn --test iperf

这个指令创建了相同的mininet，在一个主机上运行了一个iperf服务器，在第二台主机上运行了iperf客户端，然后解析了达到的带宽。
## 改变拓扑大小和类型

默认的拓扑是一个交换机连着两台主机。可以用--topo修改拓扑，并且把参数传入。例如，验证一个交换机连着三台主机的所有对ping测试：

>$ sudo mn --test pingall --topo single,3

另一个例子，一个线型拓扑（每个交换机连着一台主机，所有的交换机连成一条线）：

>$ sudo mn --test pingall --topo linear,4
## 链接变化

Mininet 2.0允许设置链接参数，这些可以在指令行自动设定：

>$ sudo mn --link tc,bw=10,delay=10ms
 
>mininet> iperf
 
>...
 
>mininet> h1 ping -c10 h2

如果每个链接的延迟是10ms，那么RTT（Round-trip time同一个封包来回时间）应当是40ms，因为ICMP请求遍历两条链接（一条去交换机，一条去终点），并且ICMP回应遍历两条链接回来。

也可以用[Mininet’s Python API](https://github.com/mininet/mininet/wiki/Introduction-to-Mininet)自己定制每条链接。
## 定制拓扑

使用简单的Python API可以很容易定制拓扑，在custom/topo-2sw-2host.py里有个简单的例子，这个例子里，两个交换机直接相连，每个交换机上连有一台主机。

当提供一个定制的mininet文件时，就可以添加新的拓扑，交换机类型和测试。例如：
"""Custom topology example

Two directly connected switches plus a host for each switch:

   host --- switch --- switch --- host

Adding the 'topos' dict with a key/value pair to generate our newly defined
topology enables one to pass in '--topo=mytopo' from the command line.
"""

from mininet.topo import Topo

class MyTopo( Topo ):
    "Simple topology example."

    def __init__( self ):
        "Create custom topo."

        # Initialize topology
        Topo.__init__( self )

        # Add hosts and switches
        leftHost = self.addHost( 'h1' )
        rightHost = self.addHost( 'h2' )
        leftSwitch = self.addSwitch( 's3' )
        rightSwitch = self.addSwitch( 's4' )

        # Add links
        self.addLink( leftHost, leftSwitch )
        self.addLink( leftSwitch, rightSwitch )
        self.addLink( rightSwitch, rightHost )


topos = { 'mytopo': ( lambda: MyTopo() ) }

>$ sudo mn --custom ~/mininet/custom/topo-2sw-2host.py --topo mytopo --test pingall
## ID = MAC

默认地，主机以一个随机分配的MAC地址启动，这会让debugging更难，因为每次Mininet被创建时，MAC地址都不一样，因此把控制交通和特定主机关联起来就很难。

--mac指令非常有用，把主机MAC和IP地址设置为小的独一无二的易读的ID。

>$ sudo mn --mac

>...

>mininet> h1 ifconfig

>h1-eth0 Link encap:Ethernet HWaddr 00:00:00:00:00:01

>inet addr:10.0.0.1 Bcast:10.255.255.255 Mask:255.0.0.0

>UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1

>RX packets:0 errors:0 dropped:0 overruns:0 frame:0

>TX packets:0 errors:0 dropped:0 overruns:0 carrier:0

>collisions:0 txqueuelen:1000

>RX bytes:0 (0.0 B) TX bytes:0 (0.0 B)

>mininet> exit
## XTerms显示

为了更复杂的debugging，可以启动Mininet产生一个或多个xterm

>$ sudo mn -x

Xterm在运行可能会取消的交互式指令时也很有用，当你想看到输出结果时。

例如：在标记为“switch: s1 (root)”的xterm中，运行：

>\# dpctl dump-flows tcp:127.0.0.1:6634

什么都不会输出，没有流被加到交换机里，在其他交换机上用dpctl，用详细模式启动mininet，然后当交换机被创建时查看被动监听端口

现在，在标记为 “host: h1”的xterm中，运行：

>\# ping 10.0.0.2

回到s1的xterm并倾倒（dump）流： \# dpctl dump-flows tcp:127.0.0.1:6634

现在可以看到多个流表项。或者（通常也是更方便的），可以用Mininet CLI 内置的dpctl指令而不用任何xterm，或是手动指定交换机的IP和端口。

通过查看ifconfig，可以分辨一个xterm是否是根命名空间的。如果所有的接口都被显示出来（包括eth0），它就在根命名空间里，另外，它的标题应该包括 “(root)”。

xterm会自动关闭。
## 其他交换机类型

可以用其他交换机类型，例如，运行user-space交换机：

>$ sudo mn --switch user --test iperf

注意和之前的核交换机比起来，这个的TCP iperf带宽明显小很多。

如果之前做了ping测试，会注意到一个高得多的延迟，因为现在包必须容忍额外的核到用户空间（kernel-to-user-space）的传输。ping的时间会更加多样，因为表示主机的用户空间进程可以由OS调度进出。

另一方面，用户空间交换机可以作为实现新的功能的一个很好的开端，特别是软件表现不是特别重要的时候。

另一个例子是Open vSwitch（OVS），这在Mininet虚拟机里已经预装了，iperf报告的TCP带宽应当和OpenFlow核模块想死，并且可能更快：

>$ sudo mn --switch ovsk --test iperf
## Mininet基准

要记录建立和关闭一个拓扑的时间，使用测试"none":

>$ sudo mn --test none
所有东西在它们自己的命名空间（仅限用户交换机）

默认的，主机都放在它们自己的命名空间中，但是交换机和控制器在根命名空间。要把交换机放在它们自己的命名空间，传递--innamespace选项：

>$ sudo mn --innamespace --switch user

交换机会和控制器通过一个单独的桥控制连接交流，而不是使用loopback。这个选项并不是特别好用，但是它确实举了一个如何孤立不同的交换机的例子。

注意这个选项在Open vSwitch中不好用。
# 3.Mininet 控制行接口（CLI）
## 显示选项

要看CLI选择的清单，启动一个最小拓扑并让它保持运行：

>$ sudo mn

显示选项：

>mininet> help
## Python解释器

如果Mininet指令行的第一部分是py，那么这个指令将被用Python执行。这在扩展mininet很有用，也可以探索它的内部工作。每个主机，交换机以及控制器都有一个节点对象。

在Mininet指令行，运行：

>mininet> py 'hello ' + 'world'

输出可达的本地变量：

>mininet> py locals()

接下来，使用dir()函数查看某个节点的方法和属性：

>mininet> py dir(s1)

可以使用help()函数读取在线文档查看某个节点可用的函数（按q退出）：

>mininet> py help(h1)

也可以评估变量的函数：

>mininet> py h1.IP()
## 链接上/下

在错误容忍测试中，让链接上或者下很有用。

让虚拟以太网对中的一半失效：

>mininet> link s1 h1 down

可以看到一条OpenFlow端口状态改变通知生成。把链接连回来：

>mininet> link s1 h1 up
## Xterm展示

展示h1和h2的xterm

>mininet> xterm h1 h2
# 4.Python API例子

Mininet目录下的example文件夹里包含了如何使用Mininet的Python API的例子，也有潜在的有用的还没被集成到主代码中的代码。
每个主机的SSH守护进程

## 在每个主机上运行SSH守护进程

>$ sudo ~/mininet/examples/sshd.py

在另一个终端里，可以ssh到任意主机以及运行可交互指令：

>$ ssh 10.0.0.1

>$ ping 10.0.0.2

>...

>$ exit

退出SSH例子mininet：

>$ exit

