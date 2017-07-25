PacketIn消息：当switch没有匹配某Packet的流表规则时，从switch发送到Controller的OpenFlow消息。Controller被期望来处理这个消息并安装必要的流表项

在这个文章里，添加一个新的PacketIn listener来储存PacketIn消息，之后使这些信息通过REST API可读。
# 1.创建class
## 1.1.在Eclipse里添加class

在scr/main/java 文件夹里创建class

Package：net.floodlightcontroller.pktinhistory

name：PktInHistory

Interfaces: IFloodlightModule  IOFMessageListener
添加依赖：

    import java.util.ArrayList;
    
    import net.floodlightcontroller.core.module.IFloodlightService;
    
    import net.floodlightcontroller.core.types.SwitchMessagePair;
    
    import net.floodlightcontroller.util.ConcurrentCircularBuffer;
## 1.2.设置Module Dependencies

因为要监听OpenFlow消息，需要用FloodlightProvider (IFloodlightProviderService类)注册，在class里加入成员变量

protected IFloodlightProviderService floodlightProvider;

与module loading系统连线，修改getModuleDependencies()

    @Override
    public Collection<Class<? extends IFloodlightService>> getModuleDependencies() {
        Collection<Class<? extends IFloodlightService>> l = new ArrayList<Class<? extends IFloodlightService>>();
        l.add(IFloodlightProviderService.class);
        return l;
    }

接下来初始化，并创建内部数据结构（Circular Buffer）来储存PacketIn消息，定义一个成员变量

    protected ConcurrentCircularBuffer<SwitchMessagePair> buffer;
    @Override
    public void init(FloodlightModuleContext context) throws FloodlightModuleException {
        floodlightProvider = context.getServiceImpl(IFloodlightProviderService.class);
        buffer = new ConcurrentCircularBuffer<SwitchMessagePair>(SwitchMessagePair.class, 100);
    }
## 1.3.处理OpenFlow消息

在StartUp()里处理OpenFlow的PacketIn消息
    @Override
    public void startUp(FloodlightModuleContext context) {
        floodlightProvider.addOFMessageListener(OFType.PACKET_IN, this);
    }
 

用getName()放入ID
    @Override
    public String getName() {
        return "PktInHistory";
    }

isCallbackOrderingPrereq()和isCallbackOrderingPostreq()保持return false，因为我们不在乎PacketIn processing chain里的顺序

接下来在receive()里定义当模块收到PacketIn消息时的行为
    @Override
    public Command receive(IOFSwitch sw, OFMessage msg, FloodlightContext cntx) {
        switch(msg.getType()) {
             case PACKET_IN:
                 buffer.add(new SwitchMessagePair(sw, msg));
                 break;
            default:
                break;
         }
         return Command.CONTINUE;
    }

对于每一个PacketIn消息，把它加入buffer中
返回值为Command.CONTINUE，告知IFloodlightProvider把PacketIn传给下一个模块
返回值为Command.STOP表示在这停止
# 2.添加REST API

现在有了一个完整的模块实现，但是没法从中得到信息。接下来，让模块输出一个service并把它绑定到REST API模块上
添加一个Restlet的步骤为：
1. 在net.floodlightcontroller.controller.internal.Controller里注册一个Restlet
2. 实现一个*WebRoutable类，这个类实现了RestletRoutable并且提供getRestlet()和basePath()
3. 实现一个继承了ServerResource的*Resource类，并且实现了@Get和@Put函数
接下来在net.floodlightcontroller.pktinhistory中创建一个继承自IFloodlightService的接口IPktinHistoryService, 这个service有一个方法：getBuffer()，用以检索Circular Buffer。

    package net.floodlightcontroller.pktinhistory;
    
    import net.floodlightcontroller.core.module.IFloodlightService;
    import net.floodlightcontroller.core.types.SwitchMessagePair;
    import net.floodlightcontroller.util.ConcurrentCircularBuffer;
    
    public interface IPktinHistoryService extends IFloodlightService {
    public ConcurrentCircularBuffer<SwitchMessagePair> getBuffer();
    }

接下来在PktInHistory模块里，让它能够实现IPktInHistoryService接口
    public class PktInHistory implements IFloodlightModule, IPktinHistoryService, IOFMessageListener {

然后就要实现getBuffer()这一方法
    @Override
    public ConcurrentCircularBuffer<SwitchMessagePair> getBuffer() {
        return buffer;
    }

告知模块系统，提供IPktInHistoryService。在getModuleServices()和getServiceImpls()中进行修改
    @Override
    public Collection<Class<? extends IFloodlightService>> getModuleServices() {
        Collection<Class<? extends IFloodlightService>> l = new ArrayList<Class<? extends IFloodlightService>>();
        l.add(IPktinHistoryService.class);
        return l;
    }
    
    @Override
    public Map<Class<? extends IFloodlightService>, IFloodlightService> getServiceImpls() {
        Map<Class<? extends IFloodlightService>, IFloodlightService> m = new HashMap<Class<? extends 
                  IFloodlightService>, IFloodlightService>();
        m.put(IPktinHistoryService.class, this);
        return m;
    }

(需要import java.util.HashMap;)
getServiceImpls()告知模块系统，我们是提供service的类

添加一个变量给REST API服务提供一个引用:
    protected IRestApiService restApi;
需要import net.floodlightcontroller.restserver.IRestApiService;来将IRestApiService添加为依赖并像IFloodlightProviderService那样将它连入，修改init()和getModuleDependencies():
    @Override
    public Collection<Class<? extends IFloodlightService>> getModuleDependencies() {
        Collection<Class<? extends IFloodlightService>> l = new ArrayList<Class<? extends IFloodlightService>>();
        l.add(IFloodlightProviderService.class);
        l.add(IRestApiService.class);
        return l;
    }
     
    @Override
    public void init(FloodlightModuleContext context) throws FloodlightModuleException {
        floodlightProvider = context.getServiceImpl(IFloodlightProviderService.class);
        restApi = context.getServiceImpl(IRestApiService.class);
        buffer = new ConcurrentCircularBuffer<SwitchMessagePair>(SwitchMessagePair.class, 100);
    }

现在，我们创建了用在REST API里的类，它有两部分，首先是处理一个特定URL的类，另一个是用REST API注册它的类。

我们首先创建处理REST API请求的类。当请求到达时，它返回一个循环缓冲的快照(snapshot)。

在pktinhistory包里创建类PktInHistoryResource，interface为ServerResource
    package net.floodlightcontroller.pktinhistory;
     
    import java.util.ArrayList;
    import java.util.List;
     
    import net.floodlightcontroller.core.types.SwitchMessagePair;
     
    import org.restlet.resource.Get;
    import org.restlet.resource.ServerResource;
     
    public class PktInHistoryResource extends ServerResource {
        @Get("json")
        public List<SwitchMessagePair> retrieve() {
            IPktinHistoryService pihr = (IPktinHistoryService)getContext().getAttributes().get(IPktinHistoryService.class.getCanonicalName());
            List<SwitchMessagePair> l = new ArrayList<SwitchMessagePair>();
            l.addAll(java.util.Arrays.asList(pihr.getBuffer().snapshot()));
            return l;
        }
    }
现在创建RestletRoutable，它告知REST API，我们注册这个API并把它的URL连接到特定的源
在pktinhistory包里创建类PktInHistoryWebRoutable，interface为RestletRoutable。
 
    package net.floodlightcontroller.pktinhistory;
     
    import org.restlet.Context;
    import org.restlet.Restlet;
    import org.restlet.routing.Router;
     
    import net.floodlightcontroller.restserver.RestletRoutable;
     
    public class PktInHistoryWebRoutable implements RestletRoutable {
        @Override
        public Restlet getRestlet(Context context) {
            Router router = new Router(context);
            router.attach("/history/json", PktInHistoryResource.class);
            return router;
        }
     
        @Override
        public String basePath() {
            return "/wm/pktinhistory";
        }
    }
现在我们需要用REST API服务来注册Restlet Routable。修改startUp()：
    @Override
    public void startUp(FloodlightModuleContext context) {
        floodlightProvider.addOFMessageListener(OFType.PACKET_IN, this);
        restApi.addRestletRoutable(new PktInHistoryWebRoutable());
    }
通过Jackson，数据被序列化为REST格式。Jackson将会查看一个类并序列化每一个有getter的区域。在当前情况下，我们并不想把所有都序列化为IOFSwitch或是OFMessage，所以我们需要一个定制的序列化器。在net.floodlightcontroller.web.serialzers package中创建SwitchMessagePairSerializer类，interface为JsonSerializer:
    package net.floodlightcontroller.core.web.serializers;
     
    import java.io.IOException;
     
    import org.projectfloodlight.openflow.protocol.OFPacketIn;
    import org.projectfloodlight.openflow.protocol.OFPacketInReason;
    import org.projectfloodlight.openflow.protocol.OFType;
     
    import com.fasterxml.jackson.core.JsonGenerator;
    import com.fasterxml.jackson.core.JsonProcessingException;
    import com.fasterxml.jackson.databind.JsonSerializer;
    import com.fasterxml.jackson.databind.SerializerProvider;
     
    import net.floodlightcontroller.core.types.SwitchMessagePair;
    import net.floodlightcontroller.util.OFMessageUtils;
     
    public class SwitchMessagePairSerializer extends JsonSerializer<SwitchMessagePair> {
     
        @Override
        public void serialize(SwitchMessagePair m, JsonGenerator jGen, SerializerProvider arg2)
                throws IOException, JsonProcessingException {
            jGen.writeStartObject();
     
            jGen.writeFieldName("message");
            jGen.writeStartObject();
            if (m.getMessage().getType() == OFType.PACKET_IN) {
                jGen.writeNumberField("bufferId", ((OFPacketIn)m.getMessage()).getBufferId().getInt());
                jGen.writeNumberField("inPort", OFMessageUtils.getInPort((OFPacketIn)m.getMessage()).getPortNumber());
                jGen.writeNumberField("packetDataLength", ((OFPacketIn)m.getMessage()).getData().length);
                jGen.writeBinaryField("packetData", ((OFPacketIn)m.getMessage()).getData());
                jGen.writeStringField("reason", ((OFPacketIn)m.getMessage()).getReason().toString());
                jGen.writeNumberField("totalLength", ((OFPacketIn)m.getMessage()).getTotalLen());
            }
            jGen.writeStringField("type", m.getMessage().getType().toString());
            jGen.writeStringField("version", m.getMessage().getVersion().toString());
            jGen.writeNumberField("xid", m.getMessage().getXid());
            jGen.writeEndObject();
     
            jGen.writeFieldName("switch");
            jGen.writeStartObject();
            jGen.writeStringField("dpid", m.getSwitch().getId().toString());
            jGen.writeEndObject();
     
            jGen.writeEndObject();
        }
    }
现在告知Jackson使用此序列器。打开SwitchMessagePair（在包net.floodlightcontroller.core.types内）并注释类如下：
    @JsonSerialize(using=SwitchMessagePairSerializer.class)
    public class SwitchMessagePair {
（需要import com.fasterxml.jackson.databind.annotation.JsonSerialize;
import net.floodlightcontroller.core.web.serializers.SwitchMessagePairSerializer;）
# 3.读模块：

告知Floodlight在启动时读取模块。首先告知loader模块的存在，在src/main/resources/META-INF/services/net.floodlight.core.module.IFloodlightModule中添加一行：

    net.floodlightcontroller.pktinhistory.PktInHistory

接下来修改Floodlight模块配置文件src/main/resources/floodlightdefault.properties，添加如下：
    floodlight.modules = *****************,\
    net.floodlightcontroller.pktinhistory.PktInHistory
# 4.使用mininet测试
    $ sudo mn --controller=remote --ip=[Your IP Address] --mac --topo=tree,2
    *** Adding controller
    *** Creating network
    *** Adding hosts:
    h1 h2 h3 h4
    *** Adding switches:
    s5 s6 s7
    *** Adding links:
    (h1, s6) (h2, s6) (h3, s7) (h4, s7) (s5, s6) (s5, s7)
    *** Configuring hosts
    h1 h2 h3 h4
    *** Starting controller
    *** Starting 3 switches
    s5 s6 s7
    *** Starting CLI:
    mininet> pingall
    *** Ping: testing ping reachability
    h1 -> h2 h3 h4
    h2 -> h1 h3 h4
    h3 -> h1 h2 h4
    h4 -> h1 h2 h3
    *** Results: 0% dropped (0/12 lost)
打开REST URL得到结果：

    $ curl -s http://localhost:8080/wm/pktinhistory/history/json | python -mjson.tool
    [
        {
            "message": {
                "bufferId": 256,
                "inPort": 2,
                "packetDataLength": 96,
                "packetData": "MzP/Uk+PLoqIUk+Pht1gAAAAABg6/wAAAAAAAAAAAAAAAAAAAAD
                                   /AgAAAAAAAAAAAAH/Uk+PhwAo2gAAAAD+gAAAAAAAACyKiP/+Uk+P",
                "reason": "NO_MATCH",
                "totalLength": 78,
                "type": "PACKET_IN",
                "version": 1,
                "xid": 0
            },
            "switch": {
                "dpid": "00:00:00:00:00:00:00:06"
            }
        },
        {
            "message": {
                "bufferId": 260,
                "inPort": 1,
                "packetDataLength": 96,
                "packetData": "MzP/Uk+PLoqIUk+Pht1gAAAAABg6/wAAAAAAAAAAAAAAAAAAAAD/
                                     AgAAAAAAAAAAAAH/Uk+PhwAo2gAAAAD+gAAAAAAAACyKiP/+Uk+P",
                "reason": "NO_MATCH",
                "totalLength": 78,
                "type": "PACKET_IN",
                "version": 1,
                "xid": 0
            },
            "switch": {
                "dpid": "00:00:00:00:00:00:00:05"
            }
        },
 
etc....etc....