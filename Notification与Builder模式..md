##Notification,Notification.Builder,NotificationCompat.Builder
####初始化Notification  
`public Notification(int icon, CharSequence tickerText, long when)`     
`public Notification(Context context, int icon, CharSequence tickerText, long when, CharSequence contentTitle, CharSequence contentText, Intent contentIntent)`  
`public Notification()`  
第一个构造器已经被废弃。由于要初始化的成员变量太多,所以由Notification.Builder与NotificationCompat.Builder代替，通过Builer模式实现。   
第二个构造器中初始化了Notification.Builder对象，并将返回值copy到了当前对象。   
第三个构造器  

####Notification.Builder中创建者模式的实现


####Notification的使用  


