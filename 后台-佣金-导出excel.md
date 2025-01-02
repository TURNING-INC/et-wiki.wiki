# 接口信息

`请求方式` GET

`响应格式` JSON


# 接口地址

 123.57.211.215/backend/comm/excel


# 请求参数

| 参数名 | 参数标题 | 参数类型 | 必填 | 示例值 | 备注说明 |
| --- | ---| ---| ---| ---| ---| 
| token | 管理员token | string | 是 ||
| order_no| 订单号关键词 | string | 否 | || 
| dealer_id| 分销员用户id | int | 否 |
| status| 佣金状态 | int | 否 |0 | 0待订单完成，1订单已完成，2已发放，3发放失败，4失效，null查全部|
| page| 页数 | int | 否 | 1 ||
| count|一页个数 | int | 否 | 30 ||


# 响应参数
浏览器发起下载excel操作