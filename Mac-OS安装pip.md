# pip安装失败
Mac OS自带的Python2.7不带pip，但是执行sudo easy_install pip会报错，因为url发生改变，可以改Python中pip的地址，也可以采用下面的方法处理，并且安装的是最新版本，无需在升级pip。

# pip安装
在Mac termite终端输入如下命令：
`curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py`
然后再执行如下命令：
`sudo python get-pip.py`

# 完成pip安装
执行`pip --version`命令查看版本，即完成了安装。