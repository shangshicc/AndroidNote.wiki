###Service 
Service是在后台长时间运行，不需要界面的组件。 

Service有3个功能： 
1. 其他组件通过调用startService()启动Service在后台执行某一个长时间的任务。
  当启动Service的组件生命周期结束后，Service依然可能在后台执行，它的生命周期不依赖于启动它的组件。
  当Service的任务结束时，Service结束生命周期。
2. 其他组件通过调用bindService()与Service绑定，绑定Service的组件可以与Service通信，也可以进行IPC通信。
 当绑定它的组件生命周期结束时，Service的生命周期也结束。  
3. 调用onStartCommand()启动，调用onBind()绑定。 

注意：
如果在AndroidMainfest.xml文件的Service声明中不额外指定进程的话（android:process），Service执行时只会在当前线程中执行。
所以，为了避免ANR错误，在需要的时候要创建新的线程来执行Service类中的任务。

Service类中重要的方法