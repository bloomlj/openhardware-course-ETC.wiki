#功能
使用电位器控制舵机
#程序
参考:帮助文档中的 Reference/ServoWrite.html

`#include <Servo.h> ` 
`Servo myservo;`  
`int sensorPin = A0;    // select the input pin for the potentiometer`  
`int sensorValue = 0;  // variable to store the value coming from the sensor`  
 
`void setup() {`  
  `// declare the ledPin as an OUTPUT:`  
  `pinMode(ledPin, OUTPUT);`  
  `myservo.attach(9);`  
`}`  

`void loop() {`  
  `// read the value from the sensor:`  
  `sensorValue = analogRead(sensorPin); //获取电位器的电平数据`  
  `degrees= map(sensorValue, 0, 1023, 0, 180); //将电位器的电平数据范围对应到旋转角度的范围`  
  `myservo.write(degrees);  //写入转换后的旋转角度`  
`}`   