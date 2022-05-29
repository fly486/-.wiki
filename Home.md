# 如何获取cookie

## 第一种方法
下载Alook 软件（非免费）。
打开 https://login.m.taobao.com/login.htm?redirectURL=https://main.m.taobao.com/mytaobao/index.html   网址,或者点击捷径里的“快速去登录页面”， 登录账号，登录之后，点击下面导航栏的三个横线

点击 工具箱 - 点击开发者工具 - 点击Cookies -点击拷贝

这时候 cookie 就被复制到剪切板了。

## 第二种方法
下载抓包软件 Stream (免费软件)

配置好（不会配置的看下面的图）
抓包放在最后

 Stream 如何配置(只需要一次)
1、 点击”开始抓包“ ->允许Stream添加VPN配置
![image](https://user-images.githubusercontent.com/22411659/170847054-acfca27b-0600-4624-9637-3571325e205d.png)

2、授权之后去安装证书
![image (1)](https://user-images.githubusercontent.com/22411659/170847087-f3cd55cf-761e-4b33-935a-cdfe5be60a4c.png)

3、点击”安装CA证书“，进到网页点击允许，安装

![image (2)](https://user-images.githubusercontent.com/22411659/170847099-0be72a68-a58c-45f2-a53a-a6f31d90614d.png)
4、回到设置，点击已下载描述符 -> 点击安装 ->点击安装
![image (3)](https://user-images.githubusercontent.com/22411659/170847103-ada8389c-793a-4f47-bf42-23b0732d6e8c.png)

![image (4)](https://user-images.githubusercontent.com/22411659/170847106-56704c8f-a0ca-4420-9ccb-8c262c95be12.png)

5.安装之后进入手机的设置->通用->关于手机->证书信任设置，找到Stream证书，打开
![image (5)](https://user-images.githubusercontent.com/22411659/170847118-61a2e5b9-cec2-4cee-9bbf-029b7f2d8278.png)


##  Stream 抓包
1、打开 Stream 点击开始抓包

2、打开浏览器 输入https://login.m.taobao.com/login.htm?redirectURL=https://main.m.taobao.com/mytaobao/index.html   网址,或者点击捷径里的“快速去登录页面”， 登录账号

3、打开 Stream 点击停止抓包，点击抓包历史，找到你刚刚那个时间抓的包。

4、找到带有h5api.m. 那种点进去，然后点击上面的请求

![image (6)](https://user-images.githubusercontent.com/22411659/170847137-9ab18898-074f-4e0c-b188-06a2bb382fbc.png)

5、找到下图的那些复制下来就可以用了
一定要带有 _m_h5_tk 和 _m_h5_tk_enc 的，没有换一个看看，否则会报cookie错误

![image (7)](https://user-images.githubusercontent.com/22411659/170847146-cc140135-f8a4-4cfe-9acb-134ba252a0a7.png)


