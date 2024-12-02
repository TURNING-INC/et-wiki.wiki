# 接口信息

`请求方式` GET

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/f/replyList


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| feed_id | feed id| int | 否 |||
| thread_id | 主回复id| int | 否 ||查二级回复是要传，不传的话查出来都是一级回复|


# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": [
        {
            "id": 27, //查二级评论是thread_id传这个值
            "content": "hhhh", //回复内容
            "like_count": 0, //点赞数
            "reply_count": 0, //回复数
            "created_at": "2024-11-13 17:37:56", //回复时间
            "username": "ccly", //回复人
            "to_username": "ccly", //被回复人
            "avatar_url": "" //回复人头像
        }
    ]
}
```
