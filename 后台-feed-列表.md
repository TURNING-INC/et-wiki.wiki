# 接口信息

`请求方式` GET

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/f/list


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| keyword |简体中文标题关键词 | string | 否 ||
| author_name |作者名关键词 | string | 否 ||
| del_flag |状态 | int | 否 ||0正常，1已删除，null查全部|
| page |页数 | int | 否 |1|
| count |一页个数 | int | 否 |20|



# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "total": 5, //总数
        "list": [
            {
                "id": 5,
                "cover_url": "", //封面图
                "title": "cn", //简体中文标题
                "like_count": 0, //点赞数
                "reply_count": 0, //回复数
                "del_flag": 0, //状态
                "author_name": "ccly" //作者名
            },
            {
                "id": 4,
                "cover_url": "",
                "title": "cn",
                "like_count": 0,
                "reply_count": 0,
                "del_flag": 0,
                "author_name": "ccly"
            },
            {
                "id": 3,
                "cover_url": "",
                "title": "cn",
                "like_count": 0,
                "reply_count": 0,
                "del_flag": 0,
                "author_name": "ccly"
            },
            {
                "id": 2,
                "cover_url": "",
                "title": "cn",
                "like_count": 0,
                "reply_count": 0,
                "del_flag": 0,
                "author_name": "ccly"
            },
            {
                "id": 1,
                "cover_url": "",
                "title": "大保仔feed",
                "like_count": 0,
                "reply_count": 0,
                "del_flag": 0,
                "author_name": "ccly"
            }
        ]
    }
}
```
