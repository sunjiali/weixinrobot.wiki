Welcome to the weixinrobot wiki!

欢迎大家下载试用。

sunjiali@sunjiali-pc:~/github$ tree weixinrobot/
weixinrobot/
├── app.conf
├── build
│   └── classes
│       └── org
│           └── liufeng
│               └── course
│                   ├── kuaidi
│                   │   ├── ExpressImp.class
│                   │   └── Search.class
│                   ├── message
│                   │   ├── event
│                   │   │   ├── BaseEvent.class
│                   │   │   ├── LocationEvent.class
│                   │   │   ├── MenuEvent.class
│                   │   │   ├── QRCodeEvent.class
│                   │   │   └── SubscribeEvent.class
│                   │   ├── req
│                   │   │   ├── BaseMessage.class
│                   │   │   ├── ImageMessage.class
│                   │   │   ├── LinkMessage.class
│                   │   │   ├── LocationMessage.class
│                   │   │   ├── TextMessage.class
│                   │   │   ├── VideoMessage.class
│                   │   │   └── VoiceMessage.class
│                   │   └── resp
│                   │       ├── Article.class
│                   │       ├── BaseMessage.class
│                   │       ├── Image.class
│                   │       ├── ImageMessage.class
│                   │       ├── Music.class
│                   │       ├── MusicMessage.class
│                   │       ├── NewsMessage.class
│                   │       ├── TextMessage.class
│                   │       ├── Video.class
│                   │       ├── VideoMessage.class
│                   │       ├── Voice.class
│                   │       └── VoiceMessage.class
│                   ├── pojo
│                   │   ├── Chat.class
│                   │   ├── Express.class
│                   │   ├── Face.class
│                   │   ├── Knowledge.class
│                   │   ├── Location.class
│                   │   ├── Order.class
│                   │   └── OrderSearch.class
│                   ├── service
│                   │   ├── ChatService.class
│                   │   ├── CoreService.class
│                   │   ├── ExpressList.class
│                   │   ├── FaceService.class
│                   │   ├── LBSService.class
│                   │   └── SearchOrderService.class
│                   ├── servlet
│                   │   ├── CoreServlet.class
│                   │   └── ExpInitServlet.class
│                   ├── test
│                   │   ├── AnalyzerTest.class
│                   │   └── LuceneTest.class
│                   └── util
│                       ├── MessageUtil$1$1.class
│                       ├── MessageUtil$1.class
│                       ├── MessageUtil.class
│                       ├── MySQLUtil.class
│                       ├── ServicesUtil.class
│                       └── SignUtil.class
├── hs_err_pid5376.log
├── README
├── ROOT.war
├── src
│   └── org
│       └── liufeng
│           └── course
│               ├── kuaidi
│               │   ├── ExpressImp.java
│               │   └── Search.java
│               ├── message
│               │   ├── event
│               │   │   ├── BaseEvent.java
│               │   │   ├── LocationEvent.java
│               │   │   ├── MenuEvent.java
│               │   │   ├── QRCodeEvent.java
│               │   │   └── SubscribeEvent.java
│               │   ├── req
│               │   │   ├── BaseMessage.java
│               │   │   ├── ImageMessage.java
│               │   │   ├── LinkMessage.java
│               │   │   ├── LocationMessage.java
│               │   │   ├── TextMessage.java
│               │   │   ├── VideoMessage.java
│               │   │   └── VoiceMessage.java
│               │   └── resp
│               │       ├── Article.java
│               │       ├── BaseMessage.java
│               │       ├── Image.java
│               │       ├── ImageMessage.java
│               │       ├── Music.java
│               │       ├── MusicMessage.java
│               │       ├── NewsMessage.java
│               │       ├── TextMessage.java
│               │       ├── Video.java
│               │       ├── VideoMessage.java
│               │       ├── Voice.java
│               │       └── VoiceMessage.java
│               ├── pojo
│               │   ├── Chat.java
│               │   ├── Express.java
│               │   ├── Face.java
│               │   ├── Knowledge.java
│               │   ├── Location.java
│               │   ├── Order.java
│               │   └── OrderSearch.java
│               ├── service
│               │   ├── ChatService.java
│               │   ├── CoreService.java
│               │   ├── ExpressList.java
│               │   ├── FaceService.java
│               │   ├── LBSService.java
│               │   └── SearchOrderService.java
│               ├── servlet
│               │   ├── CoreServlet.java
│               │   └── ExpInitServlet.java
│               ├── test
│               │   ├── AnalyzerTest.java
│               │   └── LuceneTest.java
│               └── util
│                   ├── MessageUtil.java
│                   ├── MySQLUtil.java
│                   ├── ServicesUtil.java
│                   └── SignUtil.java
└── WebContent
    ├── ChatList.jsp
    ├── css
    │   └── jscrollpane1.css
    ├── files
    │   ├── default.css
    │   ├── functions.js
    │   ├── garden.js
    │   └── jquery.js
    ├── images
    │   ├── add_emoticons.png
    │   ├── graybg.jpg
    │   ├── talk_recordtextme.png
    │   ├── talk_recordtext.png
    │   ├── talk_send_btn.png
    │   └── thumbs
    │       ├── 11.jpg
    │       ├── 12.jpg
    │       └── 15.jpg
    ├── imgs
    │   └── 11.jpg
    ├── index.htm
    ├── index.jsp
    ├── js
    │   ├── jquery-1.4.2.min.js
    │   ├── jquery.jscrollpane.min.js
    │   ├── jquery.mousewheel.js
    │   └── scroll-startstop.events.jquery.js
    ├── Manager.jsp
    ├── META-INF
    │   └── MANIFEST.MF
    ├── SearchExpress.jsp
    ├── Test.html
    └── WEB-INF
        ├── lib
        │   ├── commons-beanutils-1.7.jar
        │   ├── commons-collections.jar
        │   ├── commons-lang.jar
        │   ├── commons-logging-1.1.1.jar
        │   ├── dom4j-1.6.1.jar
        │   ├── ezmorph.jar
        │   ├── IKAnalyzer2012FF_u1.jar
        │   ├── json-lib-2.2.3-jdk13.jar
        │   ├── lucene-core-4.6.0.jar
        │   ├── lucene-queryparser-4.6.0.jar
        │   ├── mysql-connector-java-5.1.6-bin.jar
        │   ├── org.json.jar
        │   └── xstream-1.3.1.jar
        └── web.xml
