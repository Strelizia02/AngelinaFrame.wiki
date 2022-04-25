# 0 开发准则
## 0.0 责任声明
AngelinaFrame（以下简称为**本项目**）为基于SpringBoot，简化Java开发QQBot的框架，**本项目**并不提供任何QQ协议。本质上可以集成任何一款QQBot框架，通过QQBot框架提供的QQ协议，进行自动化的接受、回复消息功能。

***

**再次强调，使用本项目请务必遵守当地法律法规，禁止使用本项目进行任何违法违规活动，包括但不限于：**
* [传播垃圾广告](https://www.baidu.com/s?ie=UTF-8&wd=%E4%BC%A0%E6%92%AD%E5%9E%83%E5%9C%BE%E4%BF%A1%E6%81%AF%E5%88%A4%E5%87%A0%E5%B9%B4)
* [传播违禁资源](https://www.baidu.com/s?ie=UTF-8&wd=%E4%BC%A0%E6%92%AD%E6%B7%AB%E7%A7%BD%E4%BF%A1%E6%81%AF%E5%88%A4%E5%87%A0%E5%B9%B4)
* [运营非法活动](https://www.baidu.com/s?ie=UTF-8&wd=%E4%BC%A0%E9%94%80%E6%9C%80%E9%AB%98%E5%88%A4%E5%87%A0%E5%B9%B4)
* [电信诈骗](https://www.baidu.com/s?ie=UTF-8&wd=%E7%94%B5%E4%BF%A1%E8%AF%88%E9%AA%97%E6%9C%80%E9%AB%98%E5%88%A4%E5%87%A0%E5%B9%B4)


***

**本项目**中需要明文配置QQ账号密码，有极高的密码泄露风险，请勿使用高价值QQ账号进行开发、调试、运营。

***

QQ账号存在调用发送消息接口成功，但是实际发送失败的情况。这种情况我们一般称为"风控"。
"**风控**"原因分为几种：

* 新注册账号 新注册账号有可能会被长时间"**风控**"，建议注册账号后，经常使用账号聊天提高活跃度，再进行开发、测试。

* 第一次使用某QQ协议 例如**本项目**中默认使用的MiraiQQ框架，第一次登录时必定会出现"**风控**"。请使用该协议保持在线状态一段时间，约1~3天自动解除。

* 账号被封禁 账号因违反用户协议被封禁/冻结等，解封后会有1-3天的"**风控**"期。

* 切换设备登录 Mirai框架本质上会根据你的物理设备信息生成一个模拟的登录设备信息，当你切换运行环境，极大可能会经历滑块验证码/常用设备验证/"**风控**"等。

* 其他框架的"**风控**"原因与上述原因类似，多数情况均可通过"使用该框架保持登录状态1-3天"的方式解决。


***

**本项目**原则上不会保存**聊天记录**，但**聊天记录**会打印成日志，一般日志保存**7天**。因此有可能出现**用户隐私泄露**的情况（闪照依然会被记录在日志中），请各位开发者务必通知用户有关**隐私保护**的内容。

## 0.1 开源协议

**本项目**使用AGPLv3.0协议开源，原则上引用或间接引用**本项目**的代码都应开源。

**本项目**开发目的为学习、讨论，请各位开发者尽可能避免商业用途。

## 0.2 开发规范

以下开发规范仅为**个人建议**，希望各位开发者在使用**本项目**开发QQBot的过程中，能够遵循以下开发规范：

### 0.2.1 Bot与账号

Bot为一个服务主体，一个Bot有可能由多个QQ账号组合而成。而用户无需关心具体的QQ账号，仅需在QQ群聊/私聊，输入Bot的命令，即可收到1条来自Bot的回复。

### 0.2.2 Bot的唤起

每个Bot都应该拥有一个属于自己的名字，并且在实际的唤起Bot的方法中，必须使用该名称进行唤起。

我认为，作为一个合格的Bot开发者，首要考虑的并不是你的Bot功能应该做到多么丰富，而是需要保证在用户不想使用的情况下，不要让Bot打扰用户的正常聊天。
同时Bot命名也可以降低多个Bot包含同样触发条件时，循环触发导致死循环的风险。

因此将你的Bot进行命名，并且用户使用的时候必须键入Bot的名称，否则一切业务逻辑(除定时任务)都不会触发。

例如：

* 【洁哥天气】——触发名为洁哥Bot的查看天气功能 √

* 【天气】——触发查看天气功能 **×**

原因：用户正常聊天中，某些词属于高频触发，例如当用户在发送

***

玩亚索又是0-7，今天气死我了

***

本质上没有主观唤起bot，却因为包含某些字样触发了Bot。

* 【早安】——触发早安回复功能 **×**

用户输入早安后，因为群内包含多个Bot，导致连续触发

***

用户：早安

Bot1：早安，用户

Bot2：早安，用户

Bot2：早安，Bot1

Bot1：早安，Bot2

...

***

**本项目中强制要求开发者配置botNames信息**

### 0.2.3 Bot定时任务

部分Bot业务中可能会包含定时任务的功能，例如"早安问候"，"生日提醒"等。

在安排定时任务时，应遵循"低频率"的原则，不要让Bot的定时任务不断的刷屏影响用户正常使用。

### 0.2.4 Bot速率限制

鉴于多个Bot之间循环发送的情况较多，Bot的开发者最好在Bot代码中限制单人的回复速率，防止多个Bot之间死循环。

**本项目**中已包含速率限制，单人10s内超过3条消息，会提示效率过快，超过5条消息会停止回复该用户，直到最近10s内消息总数小于3条恢复正常。（正常单人连续聊天速率约为1条/3秒）

### 0.2.5 用户输入

应让用户去学习你的Bot使用方式，而不是让你的Bot很轻易就可以被用户输入唤起。一定要对用户的输入做校验。

作为一个专业的开发者，永远不要相信你的用户输入，尽可能减少直接输出用户的输入内容。用户的输入具有多样化的特性，经典"用户点了一碗炒饭"的问题，尤其是部分恶意用户会利用你的系统漏洞作出攻击，简单的攻击比如有一个复读机功能，用户让你的Bot复读一个违禁语句，然后举报，这会导致你的Bot封号。

网络安全中，多数的系统漏洞都是因为相信用户输入而造成"用户点了一碗炒饭，酒吧炸了"的情况，无论是从你的账号安全角度，还是从Bot的运行稳定性角度，都尽可能的不去相信用户输入，减少各种意外风险。

***

漏洞案例：相信用户输入导致的漏洞，java史上最大漏洞，log4j的jndi注入。

***

# 1 启动配置

## 1.1 配置文件

***

SpringBoot配置文件的优先级：**jar同目录下的配置文件 > jar内部的配置文件**，因此可以将源码中配置文件拷出，放置在jar同目录下，根据实际情况灵活配置，重启jar即可重新加载配置文件。

***

### 1.1.0 yml

配置文件采用yml格式，yml配置文件严格要求缩进：

* 子分类必须要比父分类缩进2个半角空格

* 字段名和字段值必须使用一个半角冒号和一个半角空格分割

* 复杂字符串最好使用单引号引用，存在特殊字符的转义情况

* 请熟知yml格式，参考源码中[application.yml](https://github.com/Strelizia02/AngelinaFrame/blob/master/src/main/resources/application.yml)

### 1.1.1 Spring配置

* server.port: 8086 项目启动端口，用于web接口的提供，和对接其他QQBot的Http接口。

* spring.main.allow-bean-definition-overriding: true 允许Bean配置重复，后加载的Bean会覆盖新加载的，开启后用来覆盖一些配置Bean

### 1.1.2 AngelinaFrame配置

* userConfig.botNames Bot的名称，考虑到Bot可能存在多个昵称的情况，请使用空格进行分割

* userConfig.qqList Bot的账号池，多个账号用空格分割

* userConfig.pwList 明文存储账号密码

* scheduled.xxxJob xxxjob定时任务的[Cron表达式](https://cron.qqe2.com/)

## 1.2 Mirai登录处理

### 1.2.1 滑块验证码

下载[滑块助手APP](https://github.com/mzdluo123/TxCaptchaHelper/releases)输入Mirai日志输出的验证码URL，获得到反馈的token后，通过控制台输入token。

注：如果你是配置成服务后台启动，需要先从前台启动一次，验证滑块后，后续启动就不用再验证滑块了。可以通过将设备信息硬编码到代码中，保证登录设备唯一。

### 1.2.2 常用设备验证

日志会提示常用设备验证的URL，复制URL到现代浏览器，选择扫码验证，使用手机QQ扫码进行验证。

验证成功后，控制台输入回车检查验证结果。

### 1.2.3 登录环境异常

通过打开/关闭设备锁有可能解决，需要具体问题具体分析，目前没有完美的解决方法。

# 2 全部API

***

_**一句话使用(以群聊的回复方法为例)：依赖AngelinaFrame的Maven -> 在service目录下新建一个你自己的业务XxxService.java -> Class加上@Service注解 -> 创建一个xxx方法实现你的业务逻辑 -> xxx方法返回类型为ReplayInfo，参数是MessageInfo -> xxx方法前加上@AngelinaGroup注解 -> 补充KeyWords触发关键字 -> 为你的项目添加启动类 -> start -> Over。**_

启动类示例

```java
//"com.example.xxx"是你的项目包名，scanBasePackages 必须包含AngelinaFrame的包名和你的包名。
@SpringBootApplication(scanBasePackages = {"top.angelinaBot.dao", "com.example.xxx"})
@EnableSwagger2
@EnableScheduling
@EnableAsync
public class AngelinaApplication {
    public static void main(String[] args) {
        SpringApplication.run(AngelinaApplication.class, args);
    }
}
```

***

**注：所有的@Angelina相关方法，不要使用任何的切面AOP，否则会导致@Angelina注解失效，KeyWords无法注册，此Bug正在思考修复方式中**

***

API使用要求：

* 因为本项目不是严格的SpringBoot项目，接口的多样性较少，因此对@Service层，不进行接口的抽象，直接写实现类。
* 必须是@Service层的方法，所属Class必须被@Service修饰。
* 主要参数为keyWords、EventEnum和dHash，keyWords和dHash两个参数类型均为字符串数组，keyWords和EventEnum为必填。dHash为非必填。
* @Service类内部不可包含任何AOP切面，否则会导致@AngelinaGroup注入失败。

业务方法要求：

* 参数必须是MessageInfo

* 返回类型必须是ReplayInfo

***

## 2.1 群聊注解

```java
@Service
public class HelloWorldService {

    @AngelinaGroup(keyWords = {"哈啰", "hello"}, dHash = {"****"})
    public ReplayInfo helloWorld(MessageInfo messageInfo) {
        ReplayInfo replayInfo = new ReplayInfo();
        replayInfo.setReplayMessage("Hello World！");
        return replayInfo;
    }
}
```

**keyWords**触发关键词

* KeyWords在群聊方法中全局唯一不可重复。

* 比如示例中，Bot名为洁哥，在群聊中发送【洁哥哈啰】或【洁哥hello】即可触发该方法。

***

**dHash**触发图片特征值

* dHash全局唯一不可重复

* 无需携带Bot名，消息中有且仅有一张图片无任何其他内容时，会对图片进行Dhash计算，会循环对比计算结果，触发第一个计算结果与Dhash的海明距离小于6的被注解的方法。

* Dhash为特殊触发，因为他需要循环KeySet,时间复杂度为O(n)，效率相比HashMap低，尽可能减少Dhash的使用。

***

DHash如何生成：源码中提供了DHashUtil工具类的main函数可以用于生成网络图片的DHash值。

***

[图片特征值算法DHash](https://blog.csdn.net/zhaoidong/article/details/101194265)


## 2.2 私聊注解

```java
@Service
public class HelloWorldService {

    @AngelinaFriend(keyWords = {"哈啰", "hello"})
    public ReplayInfo helloWorld(MessageInfo messageInfo) {
        ReplayInfo replayInfo = new ReplayInfo();
        replayInfo.setReplayMessage("Hello World！");
        return replayInfo;
    }
}
```

**keyWords**触发关键词

* KeyWords在私聊方法中全局唯一不可重复。

* 例如示例中，当接收到私聊消息【hello】或【哈啰】时，触发该方法。

***

## 2.3 事件注解

```java
@Service
public class HelloWorldService {

    @AngelinaEvent (event= EventEnum.GroupRecall)
    public ReplayInfo helloWorld(MessageInfo messageInfo) {
        ReplayInfo replayInfo = new ReplayInfo();
        replayInfo.setReplayMessage("Hello World！");
        return replayInfo;
    }
}
```

**event**触发事件

* 目前仅支持四种事件，其余事件不可通过框架自动化注入，请自行编写Listener逻辑

* 例如示例中，当接收到消息撤回事件时，会触发该方法。

***

| 枚举值  |  事件描述 |
| :------------: | :------------: |
|  NudgeEvent | 戳一戳  |
|  MemberJoinEvent | 某人进群  |
| MemberLeaveEvent  | 某人退群  |
| GroupRecall  | 某人撤回  |

***

## 2.5 消息封装Modle

### 2.5.1 接受消息封装

```java
    //登录qq
    private Long loginQq;
    //原文字消息
    private String text;
    //文字消息的第一节
    private String keyword;
    //文字消息的参数
    private List<String> args = new ArrayList<>();
    //发送人qq
    private Long qq;
    //发送人昵称
    private String name;
    //群号
    private Long groupId;
    //图片url集合
    private List<String> imgUrlList = new ArrayList<>();
    //图片类型集合
    private List<ImageType> imgTypeList = new ArrayList<>();
    //是否被呼叫
    private Boolean isCallMe = false;
    //艾特了哪些人
    private List<Long> atQQList = new ArrayList<>();
    //发送时间戳
    private Integer time;
    //消息缩略字符串
    private String eventString;
    //接收到的事件
    private EventEnum event;
    //是否要发送消息
    private Boolean isReplay = true;
    //用户权限
    private MemberPermission userAdmin;
```

### 2.5.2 发送消息封装

```java
    //登录QQ
    private Long loginQQ;
    //qq
    private Long qq;
    //昵称
    private String name;
    //群号
    private Long groupId;
    //文字内容
    private String replayMessage;
    //图片内容
    private List<InputStream> replayImg = new ArrayList<>();
    //踢出群
    private String kick;
    //禁言
    private Integer muted;
    //戳一戳
    private Boolean isNudged = false;

    /**
     * 以BufferImage格式插入图片
     * @param bufferedImage 图片BufferedImage
     */
    public void setReplayImg(BufferedImage bufferedImage) {
        ByteArrayOutputStream os = new ByteArrayOutputStream();
        try {
            ImageIO.write(bufferedImage, "jpg", os);
            replayImg.add(new ByteArrayInputStream(os.toByteArray()));
        } catch (IOException e) {
            log.error("BufferImage读取IO流失败");
        }
    }

    /**
     * 以文件格式插入图片
     * @param file 文件File
     */
    public void setReplayImg(File file) {
        try {
            replayImg.add(new FileInputStream(file));
        } catch (IOException e) {
            log.error("File读取IO流失败");
        }
    }
```

### 2.5.3 接受事件消息封装

```java
    //自动接收事件只支持这四个，其余事件请自行编写
    GroupRecall("群撤回消息"),
    NudgeEvent("戳一戳"),
    MemberJoinEvent("有新成员入群"),
    MemberLeaveEvent("有成员退群");

    private final String eventName;

    EventEnum(String eventName) {
        this.eventName = eventName;
    }

    @Override
    public String toString() {
        return eventName;
    }
```