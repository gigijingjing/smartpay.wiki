# Smartpay接口开发通用文档
## API reference
## 代收接口
### 下单
**URL** http://www.smartpay.in/aggregate/submit

**Type**: POST

**Content-Type**: application/json; charset=utf-8

**Description**: 测试merchantId 999 secret abc#123!

**Request-parameters**:

| **Parameters** | **Type** | **Describtion** | **Required**|
| :-----:| :----: | :----: |:----:|
| merchantId | int32 | 商户ID | True
| merchantOrderId | string | 商户订单id | True
| amount | number | 金额卢比（精确到后两位小数）| True
| timestamp|int64| 请求时间戳（精确到毫秒）| True
| sign|string|请求签名,固定字符串格式'merchantId=1001&merchantOrderId=1000&amount=100.00&secretKey'进行MD5加密,注意金额带两位小数| True



