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