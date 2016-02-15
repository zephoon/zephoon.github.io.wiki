@(objc)[证书]
iOS证书调试笔记
---


---

####1. 苹果更新系统证书
苹果更新系统证书导致`key chain access`出现`此证书的签发者无效`的问题，无法使用`xcode`打包。

>*官方通知概要*：
*开发者如果不及时更新，不仅会影响到自己的开发工作，还有可能对用户造成困扰。安全证书的下一个失效期为2023年2月。*



>**解决方法**: 

>(1).安装下载苹果官方提供的**[新系统证书](https://developer.apple.com/certificationauthority/AppleWWDRCA.cer)**

>(2).进入**钥匙串**，选择菜单栏的**显示**---**显示已过期证书**

>(3).在**钥匙串**---（登录和系统选项中查看），**删除**已过期的**Apple WorldWide Developer Relations CertXXXXXXX**
(*不一定（登录和系统）都有此证书*)

---