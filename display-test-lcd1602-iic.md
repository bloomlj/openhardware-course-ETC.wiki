# 一、电路  
| lcd1602-iic | arduino uno|
| ------------- |-----------:|
| Vcc           | 5v         |
| GND           | GND        |
| SDA           | SDA        |
| SCL           | SCL        |

# 二、程序  
1. 打开Arduino
1. 打开程序： 文件/示例/LiquidCrystal_I2C/HelloWorld
1. 下载程序  
1. 尝试修改显示  
1. 如果显示有问题，尝试修改：1. LiquidCrystal_I2C lcd(0x27,20,4); 这里的0x27 为 0x3f   


### 思考：  
sda、scl是啥，这种接口都是一样的连接吗？可以连接多个吗？  
