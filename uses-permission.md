## Android 6.0 Marshmallow SDK v23 或以上系统说明
### Android Marshmallow 及以上系统要求的权限
本应用支持运行时授权，所有权限将在必须使用时向您申请权限。<br \>
我们申请的权限有4种，详细作用请看下文 [应用权限说明](https://github.com/Qixingchen/quanzi_public/wiki/uses-permission#uses-permission-%E5%BA%94%E7%94%A8%E6%9D%83%E9%99%90%E8%AF%B4%E6%98%8E)<br \>
如您不赋予权限，部分功能可能收到限制，但不妨碍您继续使用应用：
#### 通讯录权限：
您不赋予通讯录权限后，依旧可以手动输入对方手机号来邀请。但无法获得输入提示。
#### 位置权限：
您不赋予位置权限后，我们将使用百度IP定位来确认您所在的城市，具体参看[读取近似位置](https://github.com/Qixingchen/quanzi_public/wiki/uses-permission#androidpermissionaccess_coarse_location-%E8%AF%BB%E5%8F%96%E8%BF%91%E4%BC%BC%E4%BD%8D%E7%BD%AE)
#### 录音权限
您不赋予录音权限后，将无法发送语音聊天
#### 储存权限
您不赋予储存权限后<br \>
将无法储存图片。<br \>
拍摄照片功能将继续可用，不过您系统的相机必须支持[内容提供器](http://developer.android.com/reference/android/content/ContentProvider.html)，否则无法拍摄并可能导致相机应用闪退。<br \>
图片分享功能将继续可用，但部分早期应用可能不支持内容提供器，这些应用可能会不响应您的操作甚至闪退。
### Android Marshmallow 及以上系统不要求的权限
#### 相机权限
由于 Android Marshmallow 权限系统更改，使用相机权限将导致无法从系统相机获取图像。<br \>
如果您需要使用扫码加群等功能，您需要安装[条码扫描器](https://play.google.com/store/apps/details?id=com.google.zxing.client.android)

## Android 4.2~4.3 Jelly_Bean SDK v17~18 系统说明
### Android Jelly_Bean 系统要求的权限
#### 外置储存区读写权限
用于向cache文件夹写入应用的缓存,例如录音文件,分享的图片等

## uses-permission 应用权限说明

### android.permission.INTERNET 网络权限
用于访问网路（例如登陆，拉取动态，聊天等）

### android.permission.WRITE_EXTERNAL_STORAGE 写入外置储存卡
写入的文件都将放置在应用的缓存目录,**不会污染您的外置储存空间**<br \>
（所有系统）储存您选中的图片<br \>
（Android 4.2~4.3） 储存拍照时的临时文件,储存图片分享时的临时文件,储存录音的临时文件等

### android.permission.READ_EXTERNAL_STORAGE 读取外置储存卡
读取选择拍照后的结果<br \>
**我们不会读取您的其他文件。**

### android.permission.STORAGE 储存
管理以上文件

### android.permission.ACCESS_NETWORK_STATE 读取网络状态
判断您的网络状态

### android.permission.ACCESS_WIFI_STATE 读取 Wi-Fi 状态
判断您是否链接了 Wi-Fi ，以便控制流量

### android.permission.READ_LOGS 读取应用日志
向我们回报应用的崩溃信息,此信息不会包涵您的敏感内容

### android.permission.RECORD_AUDIO 录音
发送语音聊天时进行录音

### android.permission.ACCESS_COARSE_LOCATION 读取近似位置
仅在个人设置->获取位置中使用，获取您所在的城市<br \>
如果定位器长时间没有响应操作返回您所在的城市，我们将使用百度IP定位的方法确认您的位置。<br \>
百度仅能收集您的IP信息，无法接触到您的浏览器指纹、MAC地址等信息

### android.permission.READ_CONTACTS 读取联系人
在圈子空间->邀请好友 及 新建圈子->邀请好友时使用<br \>
用于邀请您通讯录内的好友，通讯录即传即用，我们不会储存您的通讯录

### android.permission.VIBRATE 控制震动
用于发送语音聊天时，按下录音按钮的提示

### android.permission.CAMERA 访问相机
（仅限 Android Lollipop 及以下系统）
用于在您未安装[条码扫描器](https://play.google.com/store/apps/details?id=com.google.zxing.client.android)时，使用扫码加群等功能。