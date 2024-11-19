# 接口信息

`请求方式` GET

`响应格式` JSON


# 接口地址

 123.57.211.215/f/detail


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| merchant_id | 商户id | string | 是 | RvdKpzJP|
| mp | 平台 | string | 是 | wx|
| language | 语言 | string | 是 |zh-cn|简体中文zh-cn，繁体中文zh-hk，英文en|
| feed_id | feed id| int | 是 |
| token | 用户token | string | 否 |


# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "id": 5,
        "cover": {
            "url": "https",
            "width": 100,
            "height" : 100
        }, //封面图
        "banner": [
            {
                "url": "http://",
                "type": 0 //0图片，1视频
            }
        ],
        "title": "cn", //标题
        "like_count": 0, //点赞数
        "reply_count": 0, //回复数
        "created_at": "2024-11-13 16:56:52",
        "content": [ //内容
            {
                "type": "img",
                "url": "https",
                "weight": 12,
                "height": 21
            }
        ],
        "author_name": "ccly",
        "is_like": false, //是否点赞
        "is_favorite": false //是否收藏
    }
}
```