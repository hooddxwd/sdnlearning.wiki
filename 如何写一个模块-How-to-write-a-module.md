# 基本术语：

1、Byte：表示一个8位（bit）字节。

2、Packet：表示一个以太网帧，包括头和数据载体两部分。

3、Port：Packet流入或者流出OpenFlow Switch的通道口，其或是一个物理port，或是一个OpenFlow Switch定义的逻辑port，或是OpenFlow Switch用于OpenFlow Protocol的Reserved port。

4、Pipeline：由一系列链接起来的Flow Tables组成，控制着Packet的流转。

5、Flow Table：包含多个Flow Entry记录，控制Packet的流向。

6、Flow Entry：Flow Table中的一条记录，包含Match Fields，Priority，Counters，Actions Set 四部分。

7、Match Field：Packet 匹配域，可以匹配Packet Header里的某些值域、ingress port、metadata value等，也可以使用匹配通配符。

8、Metadata：在Flow Table之间传递消息的载体。

9、Instructions：每个Flow Entry都包含一组Instructions Set，它们控制着Packet的行为，比如直接将该Packet流转到其他的Flow Table，或者包含一系列Action加入到Action Set里，或者可以立即作用于该Packet的一系列Action

10、Action Set：一系列Action的集合，这里所有的Action控制着Packet如何流转出Pipeline processing。

11、Group Table：一组Action Bucket的组合，每个Action Bucket控制着Packet的一些高级行为。

12、Action Bucket：一个Action及其参数的组合，是构成Group Table的元素。

13、Tag：可以插入或者删除数据的一个头域。

14、Outermost Tag：Packet最开始位置的Tag。

15、Meter：OpenFlow Switch内部衡量和控制Packet速率的元素，当Packet速率超过了预定义的阀值，会被丢掉。
# 目标：

创建一个bundle来观察新的MAC地址，记录这个MAC并将其转换为已被发现。
# 创建Listener：
## 在eclipse里加入class：
在src/main/java里新建class：

package: net.floodlightcontroller.mactracker

name: MACTracker

Interfaces: IOFMessageListener and FloodlightModule

代码应当如下：

    package net.floodlightcontroller.mactracker;
     
    import java.util.Collection;
    import java.util.Map;
     
    import org.projectfloodlight.openflow.protocol.OFMessage;
    import org.projectfloodlight.openflow.protocol.OFType;
    import org.projectfloodlight.openflow.types.MacAddress;
     
    import net.floodlightcontroller.core.FloodlightContext;
    import net.floodlightcontroller.core.IOFMessageListener;
    import net.floodlightcontroller.core.IOFSwitch;
    import net.floodlightcontroller.core.module.FloodlightModuleContext;
    import net.floodlightcontroller.core.module.FloodlightModuleException;
    import net.floodlightcontroller.core.module.IFloodlightModule;
    import net.floodlightcontroller.core.module.IFloodlightService;
     
    public class MACTracker implements IOFMessageListener, IFloodlightModule {
     
        @Override
        public String getName() {
            // TODO Auto-generated method stub
            return null;
        }
 
        @Override
        public boolean isCallbackOrderingPrereq(OFType type, String name) {
            // TODO Auto-generated method stub
            return false;
        }
 
        @Override
        public boolean isCallbackOrderingPostreq(OFType type, String name) {
            // TODO Auto-generated method stub
            return false;
        }
 
        @Override
        public Collection<Class<? extends IFloodlightService>> getModuleServices() {
            // TODO Auto-generated method stub
            return null;
        }
 
        @Override
        public Map<Class<? extends IFloodlightService>, IFloodlightService> getServiceImpls() {
            // TODO Auto-generated method stub
            return null;
        }
 
        @Override
        public Collection<Class<? extends IFloodlightService>> getModuleDependencies() {
            // TODO Auto-generated method stub
            return null;
        }
 
        @Override
        public void init(FloodlightModuleContext context)
                throws FloodlightModuleException {
            // TODO Auto-generated method stub
     
        }
     
        @Override
        public void startUp(FloodlightModuleContext context) {
            // TODO Auto-generated method stub
     
        }
     
        @Override
        public Command receive(IOFSwitch sw, OFMessage msg, FloodlightContext cntx) {
            // TODO Auto-generated method stub
            return null;
        }
     
    }
##设立模块依赖以及初始化：

在开始之前需要加入一些依赖：

    import net.floodlightcontroller.core.IFloodlightProviderService;
    import java.util.ArrayList;
    import java.util.concurrent.ConcurrentSkipListSet;
    import java.util.Set;
    import net.floodlightcontroller.packet.Ethernet;
    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;
 
首先加入一些成员变量。因为监听OpenFlow信息，我们需要用FloodlightProvider（IFloodlightProviderService类）注册，需要一个Set来储存看到的MAC地址，最后，需要一个Logger来输出我们看到的

    protected IFloodlightProviderService floodlightProvider;
    protected Set<Long> macAddresses;
    protected static Logger logger;

现在我们需要连接到模块加载系统，修改getModuleDependencies()来告诉模块加载器：

    @Override
    public Collection<Class<? extends IFloodlightService>> getModuleDependencies() {
        Collection<Class<? extends IFloodlightService>> l =
            new ArrayList<Class<? extends IFloodlightService>>();
        l.add(IFloodlightProviderService.class);
        return l;
    }
现在创建初始化方法，它被用来加载依赖以及初始化数据结构：

    @Override
    public void init(FloodlightModuleContext context) throws FloodlightModuleException {
        floodlightProvider = context.getServiceImpl(IFloodlightProviderService.class);
        macAddresses = new ConcurrentSkipListSet<Long>();
        logger = LoggerFactory.getLogger(MACTracker.class);
    }

## 处理Packet-In消息：

在StartUp方法里注册Packet_In消息：

    @Override
    public void startUp(FloodlightModuleContext context) {
        floodlightProvider.addOFMessageListener(OFType.PACKET_IN, this);
    }

使用getName()来给OFMessage监听器提供ID：

    @Override    
    public String getName() {
        return MACTracker.class.getSimpleName();
    }
现在定义我们需要Packet_In消息的行为，返回Command.CONTINUE使得这个消息可以继续被其他Packet_In处理器处理：

    @Override
    public net.floodlightcontroller.core.IListener.Command receive(IOFSwitch sw, OFMessage msg, 
            FloodlightContext cntx) {
        Ethernet eth =IFloodlightProviderService.bcStore.get(cntx,IFloodlightProviderService.CONTEXT_PI_PAYLOAD);
        Long sourceMACHash = eth.getSourceMACAddress().getLong();
        if (!macAddresses.contains(sourceMACHash)) {
            macAddresses.add(sourceMACHash);
            logger.info("MAC Address: {} seen on switch:
                             {}",eth.getSourceMACAddress().toString(),sw.getId().toString());
        }
        return Command.CONTINUE;
    }

## 在处理OpenFlow消息时给模块排序：

通常，需要制定IOFMessageListeners处理OpenFlow消息的顺序，isCallbackOrderingPrereq(OFType type, String name) 以及isCallbackOrderingPostreq(OFType type, String name)两个函数定义了处理包的模块顺序。每个OpenFlow的消息，每次都只由一个模块进行处理，因此确保元数据的传递。

isCallbackOrderingPrereq()定义了那些在我们模块之前处理消息的模块。

isCallbackOrderingPostreq() 定义了那些在我们模块之后处理消息的模块。

# 注册模块：

首先，告知loader这个模块的存在。在src/main/resources/META-INF/services/net.floodlightcontroller.core.module.IFloodlightModule中加入如下：

    net.floodlightcontroller.mactracker.MACTracker

接下来，修改Floodlight模块配置文件src/main/resources/floodlightdefault.properties

    floodlight.modules = <leave the defaultlist of modules in place>, net.floodlightcontroller.mactracker.MACTracker

最后，运行controller。

    $ sudo mn --controller=remote --switch=ovsk,protocols=OpenFlow13