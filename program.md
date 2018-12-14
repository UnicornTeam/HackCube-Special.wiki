### `ATmega32u4`烧写

工具->开发板 `LilyPadArduino USB`

端口-> 插上USB Micro 设备管理器会识别出硬件,如果插上后没有发现设备请检查硬件,该接口不仅作为ATmega32u4程序也是Badusb工作端口,从后台写入的键值通过该端口传出 

![](https://file-temp.oss-cn-beijing.aliyuncs.com/20181101120104.png)

然后编译上传就可以

### `esp8266`烧写

![1544512030525](/home/nu11/.config/Typora/typora-user-images/1544512030525.png)

#### 文件->首选项->附加开发板管理器网址->添加地址-> `http://arduino.esp8266.com/stable/package_esp8266com_index.json` 建议在`网络`设置中添加代理比较快.

#### 重启arduino ide

![1544512279515](/home/nu11/.config/Typora/typora-user-images/1544512279515.png)

#### 工具->开发板->开发板管理->搜索`esp8266`->点击安装

#### 项目->加载库->管理库->搜索`FastLED`->安装

#### 打开 `https://github.com/UnicornTeam/HackCube-Special/blob/master/Software/ESP8266/ESP8266.ino

![1544512997886](/home/nu11/.config/Typora/typora-user-images/1544512997886.png)

#### 工具->开发板->选择 `NodeMCU 1.0`

#### 串口->选择esp8266串口 

#### 编译烧写

