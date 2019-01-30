### OpenID 如何获取？

OpenID 可以通过长按小程序首页的「**管理入口**」按钮，来获取到 OpenID

### 提交审核时，如何设置路径？

小程序的首页路径为 `pages/map/map`，所以你提交审核时，应填写该路径。

### envId 是什么？

美食地图的后端使用的是小程序云开发，这里的 envId 就是云开发的环境的 ID。可以在云开发后台中获取到。

![](https://postimg.aliavv.com/201810/cwat9.jpg)

### mtaAppId 这些需要改么？

`config.js` 中的所有内容都需要修改

### 为什么我的 MTA 找不到 eventID？

在 MTA 创建了小程序后，你会拿到 AppID，你还需要开通**高级功能**，**自定义事件**，**应用分享**，**页面触底**，**下拉刷新**

![](https://postimg.aliavv.com/201810/guy3n.jpg)

记得点击最后的对勾保存你的更改

![](https://postimg.aliavv.com/201810/set4u.jpg)

### 为什么点击地图选址没有反应？

这是因为你的小程序没有授权「位置信息的获取」

### 如何获取中心点的坐标？

你可以在 http://api.map.baidu.com/lbsapi/getpoint/index.html 这里获取到特定地点的坐标。