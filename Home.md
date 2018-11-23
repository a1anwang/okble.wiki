Welcome to the okble wiki!

##  BLE 相关的问题总结
##### 1.收不到设备发来的数据
排查步骤:
  
（1）是否连接成功并发现服务 。 OKBLE 里的回调onConnected 表示成功  
（2）通知/指示是否打开成功 。 OKBLE 里的回调onNotifyOrIndicateComplete 表示成功  
（3）设备到底有没有发送数据过来 。此步骤要跟硬件驱动确认：什么情况下才会发送数据过来；连接成功就一直发？还是需要APP发送一个指令才开始发。 

