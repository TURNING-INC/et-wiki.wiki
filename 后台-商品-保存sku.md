# 接口信息

`请求方式` POST

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/p/saveSku


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| spu_id | spu id| int | 是 ||
| sku_list | sku数据 | string | 是 | |json字符串|

示例：
[{"sku_id":1,"zh_cn_name":"简体","zh_hk_name":"繁体","en_name":"英文","par_value":null,"origin_price":40,"discount_price":30,"inventory":10, "commission_rate": 0.1},
{"zh_cn_name":"简体2","zh_hk_name":"繁体2","en_name":"英文2","par_value":null,"origin_price":50,"discount_price":40,"inventory":10}]

注意：
1.多语言name必填
2.更新sku时要有sku_id，新增时就不需要
3.面值par_value,spu.type=1时必填
4.spu.discount_type!=null时，discount_price必填
5.库存inventory必填，>=0
6.commission_rate,佣金，10% => 0.1

# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": true
}
```
