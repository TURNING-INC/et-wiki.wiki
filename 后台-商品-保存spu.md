# 接口信息

`请求方式` POST

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/p/saveSpu


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| spu_id | spu id| int | 否 |新建时传0，新建后会默认下架（因为detail和sku都没内容）|
| cover | spu封面| string | 是 |{"url":"https://","width":100,"height":100}|json字符串|
| zh_cn_name | spu简体中文名 | string | 是 | |
| zh_hk_name | spu繁体中文名 | string | 是 |||
| en_name | spu英文名 | string | 是 ||
| category_ids | 所属类别id | string | 否 | 1,2|,链接|
| weight | 权重 | int | 否 |0|
| discount_type | 折扣类型 | int | 否 |null|null无折扣，0普通折扣，1早鸟，2秒杀|
| discount_start | 折扣开始时间 | string | 否 |discount_type>=0时必传|
| discount_end | 折扣结束时间 | string | 否 |discount_type>=0时必传|
| valid_days | 订单有效天数 | int | 否 |20|与valid_period二选一填写|
| valid_period | 订单有效范围 | string | 否 |["2024-12-10 00:00:00", "2024-12-23 00:00:00"]|与valid_days二选一填写|
| type | 类型 | int | 是 |0|0package,1voucher|
| can_mc | 可否多个sku同时下单 | int | 否 |0|0否1可|
| del_flag | 状态 | int | 是 |0|0上架，1下架；若是新建的商品，会默认下架|

# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": 2 //spu id
}
```
