# 接口信息

`请求方式` POST

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/p/saveSpuDetail


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 |
| spu_id | spu id| int | 是 ||
| zh_cn_detail | 简体中文详情 | string | 是 |[{"type": "image", "url": "https", "height": 100, "width": 50},"type": "text", "value": "哈哈哈"}] |json字符串|
| zh_hk_detail | 繁体中文详情 | string | 是 |[{"type": "image", "url": "https", "height": 100, "width": 50},"type": "text", "value": "哈哈哈"}]|json字符串|
| en_detail | 英文详情 | string | 是 |[{"type": "image", "url": "https", "height": 100, "width": 50},"type": "text", "value": "hhh"}]|json字符串|
| zh_cn_notice | 简体中文注意事项 | string | 否 ||这项只要填了一项，所有语言的理应都要填，示例参考detail|
| zh_hk_notice | 繁体中文注意事项 | string | 否 |||
| en_notice | 英文注意事项 | string | 否 ||
| zh_cn_price_schedule | 简体中文价格制定 | string | 否 | |这项只要填了一项，所有语言的理应都要填，示例参考detail|
| zh_hk_price_schedule | 繁体中间价格制定 | string | 否 |||
| en_price_schedule | 英文价格制定 | string | 否 ||
| zh_cn_limit | 简体中文使用限制 | string | 否 | |这项只要填了一项，所有语言的理应都要填，示例参考detail|
| zh_hk_limit | 繁体中文使用限制 | string | 否 |||
| en_limit | 英文使用限制 | string | 否 ||

# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": true
}
```
