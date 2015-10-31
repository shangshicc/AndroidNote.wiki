###Service 
####Service的三个功能   
1. Service是在后台/前台长时间运行，不需要界面的组件。 ------ Background Service   
2. Service是与其他app组件交互或者进行进程间通信的工具。 -----Bound Service   
3. 功能1与2同时使用

####Service的几个重要方法：
创建Service需要继承Service类（或者Service子类，比如IntentService）并实现相关的回调方法。这些方法处理Service的生命周期和Service与其他组件的绑定操作。   
onCreate():在第一次创建Service时系统调用该方法进行一次性的安装程序（在onStartCommand()与onBind()之前调用），如果Service一直运行，则不需要调用该方法。   
onStartCommand():其他组件调用startService时Android系统调用该方法并且将intent传递给该方法，方法内部调用了onStart()方法。 然后返回一个整型值。如果仅需要实现功能1的话，不需要重写该方法。  
整型值表示当Service调用onStartCommand()后被系统杀死，Service是否重新启动。  
START_NOT_STICKY：不重新启动Service。  
START_STICKY：重新启动Service并调用onStartCommand()，但是不传递最后一个intent，onStartCommand()中的Intent对象为空。  
START_REDELIVER_INTENT：重新启动Service并调用onStartCommand()，并且传递最后一个intent。  
onBind():其他组件调用bindService()时android系统调用该方法。返回iBinder对象，如果仅需要实现功能2的话，返回null。 
onDestroy():当不再使用service时，系统调用该方法来清理线程、已注册的监听器、接收器等资源。

####在manifest文件中声明
<service>元素内的android:name属性必须声明。
<service>元素内process,permission，exported等属性。

####结束Service生命周期的特殊情况： 
当内存过低时，系统会释放资源。    
当Service与其他组件绑定时，它不太可能被释放。    
当Service在前台运行时，它几乎不可能被释放。   
如果Service不与其他组件绑定，并且在后台执行时，系统会逐渐降低它在后台所有任务中的优先级，自然更容易被释放。  
如果被释放，当资源充足时，Service可能会重启(取决于onStartCommand()返回值)。所以你要设计好重启后的操作。

####注意：
如果在AndroidMainfest.xml文件的Service声明中不额外指定进程的话（android:process），Service执行时只会在当前线程中执行。
所以，为了避免ANR错误，在需要的时候要创建新的线程来执行Service类中的任务。建议采用HandlerThread或者AsyncTask工具类来实现后台操作。  

---

###Background Service 
后台服务，需要自己开启线程执行耗时操作。
它的生命周期不依赖于启动它的组件。要么发生内存不够而回收，然后根据onStartCommand()返回值决定是否重启、要么调用stopstopSelf()/stopService()停止、要么一直在后台运行。

####Background Service 类型
1. 同时执行多个请求。 ------- Thread + Service
2. 不同时执行多个请求。 --------- Handler + Service
3. 执行一个请求后stop service。 --------- IntentService

####创建Background Service：
1. 继承Service类
Service类是Service的基础类，继承这个类的话需要自己创建新的线程执行Service操作。可执行多个请求。    
2. 继承IntentService类
IntentService类继承了Service类，使用工作线程处理Service启动请求(1次只能处理一个请求)。如果不需要同时处理多个请求的话最好继承该类，实现onHandleIntent()方法执行后台操作。 同时，也要实现构造方法给IntentService传递一个字符串作为线程名。

####启动Background Service
startService(Intent intent);
intent对象中可以保存数据给Service使用，系统将intent对象传递给Service中的onStartCommand()方法作为参数。
通过组件调用startService()，系统调用onCreate()或者onStartCommand()方法。

####停止Background Service
stopSelf()或stopService()方法

---

###Bound Service  
client-server接口，允许组件间进行交互，或者进程间通信(IPC)

####启动Bound Service
client调用bindService(),server与client创建连接，系统将onBind()的返回值iBinder对象传递给client实现的ServiceConnection接口的onServiceConnected()方法,客户端就可以通过iBinder对象与server交互。

只有当第一个客户端绑定Service，第一次调用service的onBind()方法时，才会创建iBinder对象，其他时候只是把第一次创建的iBinder对象直接交付。不在调用onBind()。

###停止Bound Service
在client没有创建Background Service时，在client 的onStop()中通过调用unBindService()来停止Bound Service.

####类型:
1. 同一个进程下与其他组件交互     ---------------Binder + Service
2. 不同进程下与其他组件交互       ---------------Messenger + Service
3. 给其他app提供一些接口供app使用一些功能  --------------AIDL




  