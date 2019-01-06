# 接口名：
createActivity
# 接口入参
1. title：活动名
2. introducePicture：活动介绍图片
3. createUserId：创建人用户id
4. createNikeName：创建人昵称
5. departLatitude：出发点纬度
6. departLongitude：出发点经度
7. destinationLatitude：目的地纬度
8. destinationLongitude：目的地经度
9. departTimestamp：出发时间
10. backTimestamp：返回时间
11. estimateCost：预估费用
12. introduce：活动介绍
13. notes：注意事项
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
# 接口返回
1. code：业务执行状态码（type:short）
2. message：业务执行状态说明（type:String）
3. data：返回数据（type:String）
# 返回示例：
`{
    "code": 0,
    "message": null,
    "data": {
        "id": 2019010615270001
    }
}`
