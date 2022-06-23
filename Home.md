# Account register

  一个简陋但实用的机器人脚本，并不会对代码逻辑进行解释，看得懂的看，看不懂的直接用。Testing on Emby 4.7.0+，for previous versions, change number 9 in line 107 to 5.

## What this bot can do

we provide following function： 

开始对话
指令帮助
注册账号
重置密码
查询信息



## Bot commend

指令帮助：/help

创建账号：/create 用户名

重置密码：/reset

绑定账号：/bind 用户名 （此功能废弃，代码保留）

查询账号信息：/info



## Installation

1、Clone the project

```
git clone https://github.com/JamesW99/MisakaF_Emby.git && cd MisakaF_Emby/create && pip3 install -r requirements.txt
```

1、找[BOTfather](https://t.me/BotFather)申请一个API，将**bot.py**中第268行的`Telegram BOT API`替换为你刚刚申请到的API

2、进入Emby后台，找到高级-API密钥，生成一个API，将**bot.py**中所有的`请在此处替换你的API`替换为你刚刚生成的EmbyAPI

3、将**bot.py**中所有的`请把此处替换为你的Emby网址`替换为你的Emby网址，例如使用http://127.0.0.1:8096来替换

4、前台启动机器人

```
python3 bot.py
```

后台启动机器人

```
nohup python3 bot.py > runoob.log 2>&1 &
```



## Data stored

所有用户数据都保存在*/home/ubuntu/projects/MisakaF_Emby/create/accounts.txt*文件内，你可以在代码中自行更改文件保存位置。

数据存储格式：chatid UserID firstname_lastname

例：1013957703 1ccad79fed6486a08bcee4ca45124896 Taylo_Swif

all invite code saved in */home/ubuntu/projects/MisakaF_Emby/create/invited.txt*

data format:

xxxxxxx

xxxxxxxx

example:

Npv$Ejyu*v4

DN$HxUC&c







​		

