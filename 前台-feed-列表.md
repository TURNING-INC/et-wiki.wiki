# 接口信息

`请求方式` GET

`响应格式` JSON


# 接口地址

 123.57.211.215/f/list


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| merchant_id | 商户id | string | 是 | RvdKpzJP|
| mp | 平台 | string | 是 | wx|
| language | 语言 | string | 是 |zh-cn|简体中文zh-cn，繁体中文zh-hk，英文en|
| token | 用户token | string | 否 |
| page | 用户token | string | 否 |
| count | 用户token | string | 否 |


# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": [
        {
            "id": 5,
            "cover_url": "",
            "title": "cn",
            "like_count": 0,
            "reply_count": 0,
            "del_flag": 0,
            "author": "ccly"
        },
        {
            "id": 4,
            "cover_url": "",
            "title": "cn",
            "like_count": 0,
            "reply_count": 0,
            "del_flag": 0,
            "author": "ccly"
        },
        {
            "id": 3,
            "cover_url": "",
            "title": "cn",
            "like_count": 0,
            "reply_count": 0,
            "del_flag": 0,
            "author": "ccly"
        },
        {
            "id": 2,
            "cover_url": "",
            "title": "cn",
            "like_count": 0,
            "reply_count": 0,
            "del_flag": 0,
            "author": "ccly"
        },
        {
            "id": 1,
            "cover_url": "",
            "title": "大保仔feed",
            "like_count": 0,
            "reply_count": 0,
            "del_flag": 0,
            "author": "ccly"
        }
    ]
}
```