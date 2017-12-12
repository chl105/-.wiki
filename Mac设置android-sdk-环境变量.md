java_home 直接下载sdk安装即可，不用设置

android_home
1. 打开命令窗，cd到根目录下；
2. 改写.bash_profile，如果文件不存在，则重新创建一个；
     vim .bash_profile
     export ANDROID_HOME=/xxxxx/xxxx/sdk
     export PATH=$PATH:$ANDROID_HOME/tools:$platform-tools


模拟器无法识别，在device manager里面，模拟器的actions里面选wipe data