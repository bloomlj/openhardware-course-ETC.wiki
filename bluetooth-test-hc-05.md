# 一、电路  
hc-05  -  arduino uno  
5v - 5v  
gnd -gnd  
rx - tx(digital 1)  
tx - rx(digital 0)  

# 二、程序  
无  
注意，课程用的Hc - 05 默认是9600，波特率，所以，需要将之前dht11test程序的波特率设置为9600：  
Serial.setup(**115200**)  ->  Serial.setup(**9600**)  

上传程序时，需要将蓝牙的连接电路先断开。（思考下，为什么呢？）  

