# 接口信息

`请求方式` POST

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/f/save


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| feed_id | feed id| int | 否 ||新建时传0|
| cover_url | 封面url| string | 是 ||
| zh_cn_title | 简体中文标题 | string | 是 | |
| zh_hk_title | 繁体中文标题 | string | 是 |||
| en_title | 英文标题 | string | 是 ||
| zh_cn_content | 简体中文内容 | string | 是 | [{"type":"img","url":"https","weight":12,"height":21}]|json字符串|
| zh_hk_content | 繁体中文内容 | string | 是 | [{"type":"img","url":"https","weight":12,"height":21}]|json字符串|
| en_content | 英文内容 | string | 是 | [{"type":"img","url":"https","weight":12,"height":21}]|json字符串|
|uid | 所属用户id | int | 是 | 1|
| weight | 权重 | int | 否 |0|
| del_flag | 状态 | int | 否 |0|0正常，1删除|

# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": true
}
```
