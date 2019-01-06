# 接口名：
createActivity
# 请求方式：
POST
# 接口入参：
1. `String title 活动名`
2. `List<String> introducePicture 活动介绍图片`
3. `String createUserId 创建人用户id`
4. `String createNikeName 创建人昵称`
5. [AddressInfo](https://github.com/Jarven89/Udriving_Server/wiki/%E5%AE%9E%E4%BD%93%E7%B1%BB%EF%BC%9AAddressInfo-%E5%9C%B0%E5%9D%80%E4%BF%A1%E6%81%AF) departAddressInfo 出发地信息
6. [AddressInfo](https://github.com/Jarven89/Udriving_Server/wiki/%E5%AE%9E%E4%BD%93%E7%B1%BB%EF%BC%9AAddressInfo-%E5%9C%B0%E5%9D%80%E4%BF%A1%E6%81%AF)  destinationAddressInfo 目的地信息
7. `long departTimestamp 出发时间`
8. `long backTimestamp 返回时间`
9. `float estimateCost 预估费用`
10. `String introduce 活动介绍`
11. `String notes 注意事项`
12. List<[AddressInfo](https://github.com/Jarven89/Udriving_Server/wiki/%E5%AE%9E%E4%BD%93%E7%B1%BB%EF%BC%9AAddressInfo-%E5%9C%B0%E5%9D%80%E4%BF%A1%E6%81%AF)> approachCoordinate 途径地坐标
# 入参示例：
`{
	"title": "大同之行",
	"introducePicture": ["https://liuhao.space/11111.png", "https://liuhao.space/22222.png", "https://liuhao.space/33333.png"],
	"createUserId": 1,
	"createNikeName": "龙少浪",
	"departAddressInfo": {
		"longitude": 40.096171,
		"latitude": 116.298131
	},
	"destinationAddressInfo": {
		"longitude": 40.110601,
		"latitude": 113.145651
	},
	"approachCoordinate": [{
		"longitude": 40.110601,
		"latitude": 113.145651
	}, {
		"longitude": 40.110601,
		"latitude": 113.145651
	}, {
		"longitude": 40.110601,
		"latitude": 113.145651
	}, {
		"longitude": 40.110601,
		"latitude": 113.145651
	}],
	"departTimestamp": 1546343302000,
	"backTimestamp": 1549021702000,
	"estimateCost": 1000.50,
	"introduce": "这是一次疯癫的旅行",
	"notes": "1、注意带钱。\n2、注意带脑子。\n3、注意带身份证"
}`
# 接口返回：
1. `short code 接口响应状态`
2. `String message 接口响应状态描述`
3. [CreateActivityResponse](https://github.com/Jarven89/Udriving_Server/wiki/%E5%AE%9E%E4%BD%93%E7%B1%BB%EF%BC%9ACreateActivityResponse%E2%80%94%E6%B4%BB%E5%8A%A8%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BB%93%E6%9E%9C) data 接口响应附带数据
# 返回示例：
`{
    "code": 0,
    "message": null,
    "data": {
        "id": 2019010615270001
    }
}`
