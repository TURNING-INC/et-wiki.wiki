# 接口信息

`请求方式` POST

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/p/opSku


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| sku_id |sku id|int | 是 |
| is_promotion |是否promotion的sku|int |否 |0|=1时是/promotionDetail中sku_list[0].id
| op |操作值|int | 否 |1|0隐藏sku，1展示sku|

# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": true
}
```
