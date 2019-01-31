# 美食地图小程序

在使用本小程序模板时，你需要自行注册一个小程序账号,并在小程序后台“开发-开发者工具-腾讯位置服务”，此外，还需要前往[腾讯移动分析](https://mta.qq.com/)注册一个账号。

## 说明

腾讯位置服务使用说明：https://lbs.qq.com/product/miniapp/guide/
腾讯移动分析注册说明：https://mta.qq.com/docs/wechat_mini_program_preparation.html

## 下载源码

想要使用**美食地图**小程序模板，首先，你需要下载项目源码。你可以选择使用 Git 地址 Clone 项目到本地，或者点击 **Download Zip**

![](https://postimg.aliavv.com/mweb/2019/01/28/15486660041136.jpg)

下载到本地后，解压压缩包。

## 配置请求域名
下载完成后，为了能够使用 MTA 的统计，你需要在 **开发**-**开发设置**中添加服务器域名，需要添加 `https://pingtas.qq.com`  为 request 域名。

![](https://postimg.aliavv.com/201810/nwhig.jpg)


## 开通云开发

使用小程序开发者工具创建一个新的项目，将项目目录指向你刚刚下载好的源码。并将 AppID 修改为你自己的小程序的 AppID 。

![创建项目](https://postimg.aliavv.com/mweb/2019/01/28/15486669899619.jpg)


然后点击开发者工具中的**云开发**按钮，进入云开发控制台

![云开发](https://postimg.aliavv.com/mweb/2019/01/28/15486671470367.jpg)

在弹出的控制台中创建一个新的环境，并在创建成功后，切换到数据库选项卡，点击添加集合。添加一个名为**store**的集合和一个名为**userInfo**的集合。

![数据库](https://postimg.aliavv.com/mweb/2019/01/28/15486672073362.jpg)

其中，**store**的权限设置需要设置为**所有用户可读，仅创建者及管理员可写**

![](https://ws2.sinaimg.cn/large/006tNc79ly1fzq1ts4u2cj30yw0mwab4.jpg)

而 **userInfo** 设置为 **仅创建者及管理员可读写**

![](https://ws1.sinaimg.cn/large/006tNc79ly1fzq1u1r2clj30z80l2dgp.jpg)

## 部署云函数

创建完成集合后，关闭云开发控制台，进入小程序开发者工具，找到 **checkUserAuth** 和 **getUserOpenID**，在目录上右击，点击「上传并部署」（**也可能是创建并部署**），部署云函数。

![code](https://postimg.aliavv.com/mweb/2019/01/28/15486673176470.jpg)


## 修改配置文件

然后修改配置文件,配置文件的说明请参考[美食地图配置文件说明](https://github.com/CloudKits/miniprogram-foodmap/wiki/Settings)

![配置文件2](https://postimg.aliavv.com/mweb/2019/01/28/15486674947257.jpg)


![配置文件1](https://postimg.aliavv.com/mweb/2019/01/28/15486674766688.jpg)



## 添加管理员

你可以通过长按小程序的管理入口来获取到你的 openID ，然后将你的 openid 添加到 `checkUserAuth` 云函数的环境变量 `ADMIN` 中。

添加管理员的相关信息请参见：https://github.com/CloudKits/miniprogram-foodmap/wiki/Administrator

## 部署完成后，提交审核

当你部署完成后，点击**上传**按钮，就可以将当前版本上传到云端，再提交审核即可。

![上传按钮](https://postimg.aliavv.com/mweb/2019/01/28/15486676421404.jpg)
