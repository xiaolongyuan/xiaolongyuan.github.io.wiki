### 用户端 页面路由

- scheam : ifitting
- host : ifitting.me

#### H5路由

|路由页面名称|URI|参数|备注|
|--:|--:|--:|--:|--:|
|用户Rexxar Demo|ifitting://ifitting.me/rexxar/demo|-|-|
|用户Rexxar Test|ifitting://ifitting.me/rexxar/test|-|-|
|用户趣美钱包|ifitting://ifitting.me/cashbox/index|-|-|
|用户钱包余额|ifitting://ifitting.me/cashbox/balance|-|-|
|用户交易记录|ifitting://ifitting.me/cashbox/record|-|-|
|用户交易详情|ifitting://ifitting.me/cashbox/detail|id：77992017031600000003（必填交易id）|-|
|用户设置支付密码|ifitting://ifitting.me/secret/tradepasswd-update|-|-|
|用户智能控制|ifitting://ifitting.me/device/ctrl|-|-|
|用户试装照买卖|ifitting://ifitting.me/fitting/list|-|-|
|用户交易详情|ifitting://ifitting.me/fitting/detail|id|-|
|我的优惠券|ifitting://ifitting.me/my/coupon|-|-|
|奖品列表（奖品兑换）|ifitting://ifitting.me/my/prize|-|-|
|推荐码|ifitting://ifitting.me/my/recommendation|-|-|
|试衣间|ifitting://ifitting.me/fitting/room|-|-|
|试衣间（第一步）|ifitting://ifitting.me/room/one|-|-|
|试衣间（第二步）|ifitting://ifitting.me/room/two|-|-|
|试衣间（第三步）|ifitting://ifitting.me/room/three|-|-|

#### Native 路由

|路由页面名称|URI|参数|备注|
|--:|--:|--:|--:|
|登录页|ifitting://ifitting.me/auth/login|back: true 登陆成功后返回到调用页 false 不返回  ***默认false***|-|
|商品详情页|ifitting://ifitting.me/goods/detail|id: 111 id必填，不能为空|-|
|设置支付密码页|ifitting://ifitting.me/paypassword/set|-|-|
|修改支付密码页|ifitting://ifitting.me/paypassword/update|-|-|
|店铺主页|ifitting://ifitting.me/shop/index|id: 111 id必填，不能为空|-|
|App主页|ifitting://ifitting.me/app/main|page= home:主页，footprint：足迹 ， message:消息，me:我 |-|
|用户主页|ifitting://ifitting.me/profile/user|uid 用户id|-|
|我的主页|ifitting://ifitting.me/profile/me|-|-|
|附近店铺|ifitting://ifitting.me/nearby/shop||android > 1134 ios > 1|
|话题详情页|ifitting://ifitting.me/topic/detail|id|-|
|动态详情页|ifitting://ifitting.me/shard/detail|id|-|
|通知提醒页|ifitting://ifitting.me/message/remind||-|
|消息公告页|ifitting://ifitting.me/message/announce||-|
|私信聊天页|ifitting://ifitting.me/private/chat|uid 对方uid title 聊天标题|-|

> [用户端Rexxar完整路由展示](http://git.oschina.net/QuMeiSmart/qm-hybrid/wikis/%E7%94%A8%E6%88%B7%E7%AB%AFRexxar%E5%AE%8C%E6%95%B4%E8%B7%AF%E7%94%B1%E5%B1%95%E7%A4%BA)
