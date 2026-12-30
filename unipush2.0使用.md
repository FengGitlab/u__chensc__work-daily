# 流程

1、申请开通unipush2.0 功能

![image-20221029144458653](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20221029144458653.png)

注意需要添加云服务空间，可以新建个使用

2、在HBuiler中添加uni-cloud-push云函数

![image-20221029144711192](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20221029144711192.png)

![image-20221029144729509](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20221029144729509.png)

3、在uni-push的index.js中添加使用发送推送接口

```js
// 简单的使用示例
'use strict';
const uniPush = uniCloud.getPushManager({
	appId: "__UNI__F5E8B05"
}) //注意这里需要传入你的应用appId
exports.main = async (event, context) => {
	const data = JSON.parse(event.body)
	const res = await uniPush.sendMessage(data)
	return res;

};
```

4、接口URL化

参考https://uniapp.dcloud.net.cn/uniCloud/http.html#request-url

5、调用测试

![image-20221029153835442](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20221029153835442.png)

# 参考文档

1、[服务端API](https://uniapp.dcloud.net.cn/uniCloud/uni-cloud-push/api.html#uni-cloud-push)

2、[uniapp 使用 uni push 2.0 推送消息](https://www.cnblogs.com/cn-zjb/p/16563297.html)

3、[uniPush2.0 消息推送](https://blog.csdn.net/qq_45556336/article/details/126521510)
