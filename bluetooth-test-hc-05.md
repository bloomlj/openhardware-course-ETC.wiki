# 一、电路  
| hc-05         | arduino uno  |
| ------------- |-------------:|
| 5v            | 5v           |
| GND           | GND          |
| rx            | tx(digital 1)|
| tx            | rx(digital 0)|

# 二、程序  
无  
注意，课程用的Hc - 05 默认是9600，波特率，所以，需要将之前dht11test程序的波特率设置为9600：  
Serial.setup(**115200**)  ->  Serial.setup(**9600**)  

# 三、查看效果  
用手机下载APP： [蓝牙串口助手](http://android.myapp.com/myapp/detail.htm?apkName=com.example.bluetoothassist) 
然后手机搜索蓝牙:HC05/或者已经修改得OSHP-xx,连接密码：1234或者1111.  
然后打开蓝牙串口，就接收到数据了。  

上传程序时，需要将蓝牙的连接电路先断开。（思考下，为什么呢？）  

