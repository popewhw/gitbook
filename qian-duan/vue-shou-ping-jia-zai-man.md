# Vue首屏加载慢

1.服务端开启Gzip压缩

```
如Tomcat7开启gizp

compression="on" 
compressionMinSize="2048" 
noCompressionUserAgents="gozilla, traviata" 
compressableMimeType="text/html,text/xml,text/plain,text/css, text/javascript,text/json,application/x-javascript, application/javascript,application/json"
```

2.根据前端打包分析报告，优化前端代码

```
# build for production and view the bundle analyzer report
npm run build --report
```

（1）前端代码开启压缩&#x20;

（2）前端引入第三方组件时，引入min.js&#x20;

（3）删除废弃第三方引入&#x20;

（4）首页白屏时引入过渡动画&#x20;

（5）前端代码gzip压缩
