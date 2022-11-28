# Integrating many third party login interfaces, including qq-login、wx-login、sina-login、github-login、alipay-login、douyin-login and so on

#### 通用第三方登录说明文档


| Gateways |   登录名称  |      登录方式       |
|:--------:|:------:|:---------------:|
|    qq    |  腾讯QQ  |    PC扫码、App     |
|  wechat  | 微信  | PC、 公众号、小程序、App |
|   sina   | 新浪微博  |     PC、APP      |
|  alipay  |  支付宝  |     PC、APP      |
|  github  |  GitHub  |       PC        |
|  google  | 谷歌google |       PC        |
| facebook |  脸书  |       PC        |
|  naver   |  Naver  |       PC        |
| twitter  |  twitter  |       PC        |
|   line   |  line  |       PC        |
|  douyin  |  抖音 Douyin 、 头条 toutiao 、西瓜 xigua  |     PC、APP      |


### 安装

```
composer require tinymeng/oauth:^2.0.0 -vvv
```

> 类库使用的命名空间为`\\tinymeng\\oauth`

### 目录结构

```
.
├── example                          代码源文件目录
│   └── wx_proxy.php                微信多域名代理php代码版
│   └── weixin-authorize-proxy.html 微信多域名代理html代码版,推荐使用html版
├── src                              代码源文件目录
│   ├── Connector
│   │   ├── Gateway.php            必须继承的抽象类
│   │   └── GatewayInterface.php   必须实现的接口
│   ├── Gateways
│   │   ├── Alipay.php
│   │   ├── Douyin.php
│   │   ├── Facebook.php
│   │   ├── Github.php
│   │   ├── Google.php
│   │   ├── Line.php
│   │   ├── Naver.php
│   │   ├── Qq.php
│   │   ├── Twitter.php
│   │   ├── Sina.php
│   │   └── Wechat.php
│   ├── Helper
│   │   ├── ConstCode.php          公共常量
│   │   └── Str.php                字符串辅助类
│   └── OAuth.php                   抽象实例类
├── composer.json                    composer文件
├── LICENSE                          MIT License
└── README.md                        说明文件
```


### 公共方法

在接口文件中，定义了4个方法，是每个第三方基类都必须实现的，用于相关的第三方登录操作和获取数据。方法名如下：

```php

    /**
     * Description:  得到跳转地址
     * @author: JiaMeng <666@majiameng.com>
     * Updater:
     * @return mixed
     */
    public function getRedirectUrl();

    /**
     * Description:  获取当前授权用户的openid标识
     * @author: JiaMeng <666@majiameng.com>
     * Updater:
     * @return mixed
     */
    public function openid();

    /**
     * Description:  获取格式化后的用户信息
     * @author: JiaMeng <666@majiameng.com>
     * Updater:
     * @return mixed
     */
    public function userInfo();

    /**
     * Description:  获取原始接口返回的用户信息
     * @author: JiaMeng <666@majiameng.com>
     * Updater:
     * @return mixed
     */
    public function getUserInfo();
    
```