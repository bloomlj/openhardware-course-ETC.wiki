# 一、电路  
保持上一步实验的温湿度电路不变.然后按照下表连接蓝牙模块.

| Bluetooth模块 | arduino uno  |
| ------------- |-------------:|
| 5v            | 5v           |
| GND           | GND          |
| rx            | tx(digital 1)|
| tx            | rx(digital 0)|

# 二、程序  
无  
注意，课程用的蓝牙模块默认是9600，波特率，所以，需要将之前dht22test程序的波特率设置为9600：  
Serial.setup(**115200**)  ->  Serial.setup(**9600**)  
如果修改程序并上传时，需要将蓝牙的连接电路先断开。（思考下，为什么呢？）  

# 三、查看效果  
用手机下载APP： [FeasyBlue蓝牙串口助手](https://android.myapp.com/myapp/detail.htm?apkName=com.feasycom.s_port) 
蓝牙4.0模块:
打开FeasyBlue蓝牙串口助手,然后选择BLE选项(右上角),连接OSHP-xx,查看数据.

蓝牙2.0模块: 
然后手机搜索蓝牙:OSHP-xx,连接密码：1234或者1111.  
然后打开蓝牙串口，就接收到数据了。  



