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
| zh_cn_detail | 简体中文详情 | string | 是 |<p>哈哈</p>|
| zh_hk_detail | 繁体中文详情 | string | 是 |<p>哈哈</p>|
| en_detail | 英文详情 | string | 是 |<p>hh</p>|
| zh_cn_remark | 简体中文备注 | string | 否 ||这项只要填了一项，所有语言的理应都要填，示例参考detail|
| zh_hk_remark | 繁体中文备注 | string | 否 |||
| en_remark | 英文备注 | string | 否 ||
| zh_cn_usage_time | 简体中文可用时间 | string | 否 | |这项只要填了一项，所有语言的理应都要填，示例参考detail|
| zh_hk_usage_time | 繁体中文可用时间 | string | 否 |||
| en_usage_time | 英文可用时间 | string | 否 ||
| zh_cn_unavailable_dates | 简体中文不可用时间 | string | 否 | |这项只要填了一项，所有语言的理应都要填，示例参考detail|
| zh_hk_unavailable_dates | 繁体中文不可用时间 | string | 否 |||
| en_unavailable_dates | 英文不可用时间 | string | 否 ||

# 响应参数
```json
{
    "code": 0,
    "msg": "操作成功",
    "data": true
}
```
