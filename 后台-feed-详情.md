# 接口信息

`请求方式` GET

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/f/detail


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| feed_id |feed id | int | 是 ||

# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "id": 5,
        "uid": 1, //作者
        "merchant_id": 1,
        "product_id": 0,
        "cover": {
            "url": "https",
            "width": 100,
            "height" : 100
        },
        "banner": [
            {
                "url": "http://",
                "type": 0 //0图片，1视频
            }
        ],
        "zh_cn_title": "cn",
        "zh_hk_title": "hk",
        "en_title": "en",
        "like_count": 0,
        "reply_count": 0,
        "type": 1,
        "weight": 0, //权重
        "del_flag": 0,
        "created_at": "2024-11-13 16:56:52",
        "updated_at": "2024-11-13 16:56:52",
        "content": { //内容
            "zh_cn_content": [
                {
                    "type": "img",
                    "url": "https",
                    "weight": 12,
                    "height": 21
                }
            ],
            "zh_hk_content": [
                {
                    "type": "img",
                    "url": "https",
                    "weight": 12,
                    "height": 21
                }
            ],
            "en_content": [
                {
                    "type": "img",
                    "url": "https",
                    "weight": 12,
                    "height": 21
                }
            ]
        },
        "user": { //作者信息
           "id": 1,
           "username": "ccly"
       },
        "can_edit": true //是否有权编辑，true是false否
}
```
