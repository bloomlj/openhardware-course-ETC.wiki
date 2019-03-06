参考：https://www.arduino.cc/en/Tutorial/Sweep   
SG90舵机原理：http://blog.sina.com.cn/s/blog_adfd22480101nw83.html  

# 一、电路  
| SG90舵机      | arduino uno|
| ------------- |-----------:|
| Vcc（红色）    | 5v         |
| GND（棕色）    | GND        |
| pulse(橙色）   | 9 （PWM）  |

# 二、程序    
1. 文件——示例——Servo——Sweep
1. Servo例程
参考:帮助文档中的 Reference/ServoWrite.html
`#include <Servo.h> `

`Servo myservo;`

`void setup() `
`{ `
  `myservo.attach(9);`
  `myservo.write(90);  // set servo to mid-point`
`} `

`void loop() {} `

# 三、查看效果  
舵机180度摆动

# 四、问题：
舵机的脉冲接口除了端口9，还可以使用哪些端口？  

