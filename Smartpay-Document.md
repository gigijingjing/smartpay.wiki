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
| payType|int32| 支付模式 0 web 1 paymentLink （固定填 1）| True
| notifyUrl|string| 异步通知地址（若不传，已后台设置为准）| True
| callbackUrl|string| 同步回调地址| True
| firstName|string| 用户名字| True
| lastName|string| 用户姓| True
| firstName|string| 用户名字| True
| mobile|string| 用户电话| True
| remark|string| 订单说明| True
| email|string| 用户邮箱| True

**Request-example:**

curl -X POST -H 'Content-Type: application/json; charset=utf-8'  -i http://www.smartpay.in/aggregate/order/submit --data '{
	"merchantId":570,
	"merchantOrderId":"4",
	"amount":979,
	"timestamp":1611226213705,
	"sign":"bd73qv",
	"payType":121,
	"notifyUrl":"www.angie-kassulke.co",
	"callbackUrl":"www.angie-kassulke.co",
	"firstName":"dessie.strosin",
	"lastName":"dessie.strosin",
	"mobile":"1-205-361-9422",
	"remark":"3sto5g",
	"email":"emogene.romaguera@yahoo.com"
}'

