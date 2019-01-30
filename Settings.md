
您在使用美食地图小程序模板时需要修改的配置文件主要包含两个文件：`config.js` 和 `app.json`，配置文件的具体描述如下

## app.json

文件路径: `miniprogram/app.json`

需要将 `navigationBarTitleText` 对应的名称改为你自己小程序的名称

```json
{
    ...
     "window": {
        ...
         "navigationBarTitleText": "深圳美食地图",
        ...
     } 
    ...
}
```

## config.js

文件路径: `miniprogram/config.js`

```javascript
module.exports = {
  "appName":"深圳美食图鉴", // 小程序名称，将会在分享时使用这个名称，建议和 app.json 中的配置保持一致；
  "mtaAppID": "500668228", // mta.qq.com 中创建项目的 appid
  "mtaEventID":"500668246",// mta.qq.com 中创建项目的 eventid
  "envID":"demo-3ee737", // 小程序云开发中的 环境ID
  "mapSubKey":"URTBZ-FLY64-OVLUX-XHH4A-5DOGO-YKFFP", // lbs.qq.com 中地图的 subkey
  "center_longitude": 113.921736, // 地图中心点的经度
  "center_latitude": 22.538017, // 地图中心点的纬度
  "dynamic_title":true, // 是否开启动态标题，开启状态下，会根据店铺名称设置对应页面的标题
  "show_admin":true // 是否默认显示管理入口，如果设置为 false, 则进入时，需要通过长按查看全部来显示管理入口。
}
```

上述数据都需要修改为你自己的，不然可能导致小程序无法正常使用。

