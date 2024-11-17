# 接口信息

`请求方式` POST

`响应格式` JSON


# 接口地址

 123.57.211.215/u/login


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| merchant_id | 商户id | string | 是 | RvdKpzJP|
| mp | 平台 | string | 是 | wx|
| language | 语言 | string | 是 |zh-cn|简体中文zh-cn，繁体中文zh-hk，英文en|
| code | 临时登录凭证 code | string | 是 | 


# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJ0eXBlIjoiZ3IiLCJ1aWQiOjEsIm9wZW5pZCI6IjEyMzQ1NjciLCJleHQiOjE2Njk0MzExODF9.ytA4r9RnTeQW2bV3ZZ9-xPtTHU0JL572w2lVaG0-c45kbiIMCHrorXRidTtzBmKcQ3LIipS9vNcsoPBkiNgMaw", token
        "openid" : "xxxx",   //openid
    }
}
```