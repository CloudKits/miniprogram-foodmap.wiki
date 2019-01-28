```bash
.
├── LICENSE    # 开源协议
├── README.md  # 项目说明
├── cloudfunctions  # 小程序·云开发，云函数目录
│   |── checkUserAuth # 检测管理员身份的小程序
│   |   ├── index.js
│   |   └── package.json
|    —— getUserOpenId # 获取用户的 openID
├── miniprogram # 小程序代码
│   ├── app.js # 小程序 app.js
│   ├── app.json # 小程序配置文件 app.json 
│   ├── app.wxss
│   ├── config.js # 小程序基础配置文件
│   ├── images
│   │   ├── food.png # 地图 marker 图标
│   │   └── share.jpg # 小程序分享图
│   ├── pages
│   │   ├── add # 新增店铺的页面
│   │   ├── info # 查看店铺信息的页面
│   │   ├── list # 店铺信息列表页面
│   │   └── map # 小程序首页
│   └── vendor
│       ├── fontawesome.wxss # Fontawesome 文件
│       └── mta_analysis.js # mta 的依赖库文件
└── project.config.json # 项目配置文件

10 directories, 13 files
```