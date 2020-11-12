## 产品说明
[TPNS SDK](https://cloud.tencent.com/document/product/548/36645) iOS端当前支持通过如下方式进行集成：
1. [一键集成工具快速集成](https://cloud.tencent.com/document/product/548/43210)
2. [CocoaPods集成](https://cloud.tencent.com/document/product/548/36663)
3. [手动集成](https://cloud.tencent.com/document/product/548/36663)
4. HomeBrew方式集成 - 只支持通知扩展插件的集成，不支持基础推送能力的集成

## 下面我们就第4中集成方式进行说明
### 首次安装`new_tpns_svc_ext`
请在终端执行下面的命令
1. 关联`TPNS homebrew`仓库
```
brew tap tpns/serviceExtension https://github.com/TencentCloud/homebrew-tpnsServiceExtension.git
```
2. 安装`new_tpns_svc_ext`命令行
``` 
brew install new_tpns_svc_ext
```
3. 安装TPNS通知扩展插件
``` 
new_tpns_svc_ext  "AccessID" "AccessKey" "xxx.xcodeproj"
```
	* `new_tpns_svc_ext`命令参数说明：
        1. 参数1：腾讯云-腾讯移动推送-您产品的`AccessID`
        2. 参数2：腾讯云-腾讯移动推送-您产品的`AccessKey`
        3. 参数3：`.xcodeproj`的完整路径
    
	* 使用示例：
```
new_tpns_svc_ext "1600013400" "IWRNAHX6VGK6" "/Users/yanbiaomu/Developer/tencent/demo2/SDKToolObjcDemo2/SDKToolObjcDemo2.xcodeproj"
```
	* 参数1、2的获取方式：
请在[TPNS控制台 - 产品管理 - 选中您要配置推送能力的产品 - 配置管理](https://console.cloud.tencent.com/tpns)中，粘贴复制`AccessID`和`AccessKey`到命令行`new_tpns_svc_ext`的参数1、2中。
![enter image description here](/download/attachments/432942578/image-1605064959434.png?version=1&modificationDate=1605064961628&api=v2)
4. `new_tpns_svc_ext`命令执行结果验证
在终端执行`new_tpns_svc_ext`命令之后，如果输出如下结果，恭喜您，集成通知扩展插件成功了。
``` 
TPNS service auto coding done!
New TPNSService Extension Success
```
	* 如果集成通知扩展插件失败，请企业微信联系开发者yanbiaomu，我们第一时间为您解决问题。

### 升级`new_tpns_svc_ext`
* 如果您已经安装了`new_tpns_svc_ext`，需要升级，请在终端执行如下命令进行升级
``` 
brew update && brew reinstall new_tpns_svc_ext
```

#### 特别说明
当前`homebrew`命令`new_tpns_svc_ext`只支持集成通知扩展插件`TPNSService`，还不支持基础推送能力的集成。更多功能，我们正在抓紧开发中，敬请期待哈。