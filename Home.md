# 设备服务接口协议

## 批量新建设备

请求内容

```http
POST /v2/resource/devices HTTP/2.0
Set-Cookie:accessToken=550E8400-E29B-11D4-A716-446655440000;path=/;httpOnly=true;
```

```json
[
    {
    "name":"研发部大门",
    "org_uuid":"550E8400-E29B-11D4-A716-446655440000",
    "sn":"9876543210",
    "interval":3,		
    "lock_status":1,
    "network_mode":1,
    "url":"https://gc-key.com",
    "hint":"杭州干城科技有限公司",
    "input":[{
      "func":4,
      "user_func_des":"温度告警输入",
      "ctrl_elec_level":1,
      "work_time":[
          "00:00,10:26",
          "10:26,23:59"
      ]
    }],
    "output":[{
      "func":3,
      "user_func_des":"温度告警输出",
      "action_time":3,
      "work_time":[
          "00:00,10:26",
          "10:26,23:59"
      ]
    }]
  }
]
```

校验规则

```json
{
  "type":"array",
  "items":{
    "type":"object",
    "properties": {
      "name": {"description":"设备名称","type": "string","pattern": "^(\\p{L}|[0-9_-]){2,10}$"},
      "org_uuid": {"description":"机构编号","type": "string", "pattern": "[0-9A-Z]{8}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{12}"},
      "sn":{"description":"设备序列号","type":"string","minLength":10,"maxiLength":10},
      "interval":{"description":"开锁间隔时间","type":"integer", "minimum":1, "maximum":10},
      "lock_status":{"description":"锁状态 0：自控，1：常开","type":"number", "enum":[0,1]},
      "network_mode":{"description":"联网方式 0：无线，1：有线，2：GPRS","type":"number", "enum":[0,1,2]},
      "url":{"description":"显示器控制器可以设置的访客远程服务地址","type":"string","minLength":1,"maxiLength":50},
      "hint":{"description":"显示器控制器可以设置的屏幕显示内容","type":"string","minLength":1,"maxiLength":20},
      "input":{"$ref": "#/definitions/input"},
      "output":{"$ref": "#/definitions/output"}
    },
    "required": ["name","org_uuid","sn"]
  },
  "definitions": {
    "input": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "func": {"description":"功能0:门状态输入，1：开门按钮输入，2：火警输入，3：防盗输入，4：自定义输入","type":"number","enum":[0,1,2,3,4]},
          "user_func_des":{"description":"输入点自定义描述","type":"string","minLength":1,"maxiLength":20},
          "ctrl_elec_level": {"description":"控制电平 0：低电平触发有效，1：高电平触发有效","type":"number", "enum":[0,1]},
          "work_time": {
            "description":"有效工作时间段",
            "type": "array",
            "items": {"type": "string",  "pattern": "^([0-1][0-9]|[2][0-3]):([0-5][0-9]),([0-1][0-9]|[2][0-3]):([0-5][0-9])$"},
        	"minItems": 1,
        	"maxItems": 6,
     		"uniqueItems": true
          }
        }
        }
      },
    "output": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "func": {"description":"功能0:开门按钮输出，1：火警输出，2：防盗输出，3：自定义输出","type":"number","enum":[0,1,2,3]},
           "user_func_des":{"description":"输入点自定义描述","type":"string","minLength":1,"maxiLength":20},
          "electricalLevel": {"description":"控制电平 0：低电平触发有效，1：高电平触发有效","type":"number", "enum":[0,1]},
          "work_time": {
            "description":"有效工作时间段",
            "type": "array",
            "items": {"type": "string",  "pattern": "^([0-1][0-9]|[2][0-3]):([0-5][0-9]),([0-1][0-9]|[2][0-3]):([0-5][0-9])$"},
        	"minItems": 1,
        	"maxItems": 6,
     		"uniqueItems": true
          }
        }
      }
    }
  }
}
```

响应内容

```http
HTTP/2.0 201 Created
```

失败响应

```json
HTTP/2.0 401 Unauthorized
```

```http
HTTP/2.0 500 Internal Server Error
```

## 修改设备参数

请求内容

```http
PATCH /v2/resource/devices/{uuid} HTTP/2.0
Set-Cookie:accessToken=550E8400-E29B-11D4-A716-446655440000;path=/;httpOnly=true;
```

校验规则

```json
{
     "properties": {
      "name": {"description":"设备名称","type": "string","pattern": "^(\\p{L}|[0-9_-]){2,10}$"},
      "org_uuid": {"description":"机构编号","type": "string", "pattern": "[0-9A-Z]{8}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{12}"},
      "sn":{"description":"设备序列号","type":"string","minLength":10,"maxiLength":10},
      "interval":{"description":"开锁间隔时间","type":"integer", "minimum":1, "maximum":10},
      "lock_status":{"description":"锁状态 0：自控，1：常开","type":"number", "enum":[0,1]},
      "network_mode":{"description":"联网方式 0：无线，1：有线，2：GPRS","type":"number", "enum":[0,1,2]},
      "url":{"description":"显示器控制器可以设置的访客远程服务地址","type":"string","minLength":1,"maxiLength":50},
      "hint":{"description":"显示器控制器可以设置的屏幕显示内容","type":"string","minLength":1,"maxiLength":20},
      "input":{"$ref": "#/definitions/input"},
      "output":{"$ref": "#/definitions/output"}
  },
    "required": ["name","org_uuid","sn"],
  "definitions": {
    "input": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "function": {"type": "string", "minLength":1, "maxiLength":10},
          "electricalLevel": {"type": "string", "minLength":1, "maxiLength":10},
          "workTime": {
            "type": "array",
            "items": {"type": "string",  "pattern": "^([0-1][0-9]|[2][0-3]):([0-5][0-9]),([0-1][0-9]|[2][0-3]):([0-5][0-9])$"}}}
      }
    },
  "output": {
    "type": "array",
    "items": {
      "type": "object",
      "properties": {
        "function": {"type": "string", "minLength":1, "maxiLength":10},
        "electricalLevel": {"type": "string", "minLength":1, "maxiLength":10},
        "workTime": {
          "type": "array",
          "items": {"type": "string",  "pattern": "^([0-1][0-9]|[2][0-3]):([0-5][0-9]),([0-1][0-9]|[2][0-3]):([0-5][0-9])$"}}}
    }
  }
  }
}
```

响应内容

```http
HTTP/2.0 200 OK
```

失败响应

```json
HTTP/2.0 401 Unauthorized
```

```http
HTTP/2.0 500 Internal Server Error
```

## 获取设备列表

请求内容

```http
GET	/v2/resource/devices?{&org_uuid} HTTP/2.0
Set-Cookie:accessToken=550E8400-E29B-11D4-A716-446655440000;path=/;httpOnly=true;
```

响应内容

```http
HTTP/2.0 200 OK
Content-Type:application/json
```

```json
{
    "devs":[
        {
            "lock_status":1,
            "create_time":1521098422335,
            "network_mode":1,
            "time_zone_version":1,
            "org_uuid":"550E8400-E29B-11D4-A716-446655440000",
            "uuid":"1E01E6CF-9CFD-4B32-A49B-40AA1C391DCF",
            "version":1,
            "url":"https://gc-key.com",
            "black_list_version":1,
            "output":[
                {
                    "user_func_des":"温度告警输出",
                    "action_time":3,
                    "func":3,
                    "create_time":1521098422335,
                    "work_time":"["00:00,10:26","10:26,23:59"]",
                    "uuid":"EC572668-0521-4C57-9B7A-1FF5ECC4CFB5"
                }
            ],
            "input":[
                {
                    "user_func_des":"温度告警输入",
                    "func":4,
                    "create_time":1521098422335,
                    "ctrl_elec_level":1,
                    "work_time":"["00:00,10:26","10:26,23:59"]",
                    "uuid":"31D2A605-66B6-44FC-ADE2-5B8330592838"
                }
            ],
            "hint":"杭州干城科技有限公司",
            "name":"研发部大门",
            "interval":3,
            "sn":"9876543210",
            "white_list_version":1
        }
    ]
}
```

失败响应

```http
HTTP/2.0 401 Unauthorized
```

## 批量删除设备

请求内容

```http
DELETE /v2/resource/devices?{&uuids} HTTP/2.0
Content-Type:application/json; charset=UTF-8
Set-Cookie:accessToken=550E8400-E29B-11D4-A716-446655440000;path=/;httpOnly=true;
```

uuids=["xx..x","xx..x"]

响应内容

```http
HTTP/2.0 200 OK
```

失败响应

```http
HTTP/2.0 401 Unauthorized
```

```http
HTTP/2.0 400 Bad Request
```

```http
HTTP/2.0 500 Internal Server Error
```

##批量创建/删除钥匙

请求内容

```http
POST /keys HTTP/2.0
Content-Type:application/json; charset=UTF-8
Set-Cookie:accessToken=550E8400-E29B-11D4-A716-446655440000;path=/;httpOnly=true;
```

```json
{
　　"action":"MAKE",
　　"keys":[
　　　　{
　　　　　　"id":"AE104C4D-B953-4AC4-9C90-1302E931E6C4",
　　　　　　"sn":"9876543210",
　　　　　　"ownerId":"550E8400-E29B-11D4-A716-446655440000",
　　　　　　"effectiveTime":"2018-03-19 12:00:00",
　　　　　　"expireTime":"2018-12-19 12:00:00"
　　　　}
　　]
}
```

响应内容

```http
HTTP/2.0 200 OK
```

失败响应

```http
HTTP/2.0 400 Bad Request
```

```http
HTTP/2.0 500 Internal Server Error
```

## 获取钥匙列表

请求内容

```http
GET	/keys/{?start_time,end_time,ownerId} HTTP/2.0
Set-Cookie:accessToken=550E8400-E29B-11D4-A716-446655440000;path=/;httpOnly=true;
```

响应内容

```http
HTTP/2.0 200 OK
Content-Type:application/json
```

```json
[
　　{
　　　　"hexForm":"a645b39e3cdc38474364ee0bb1a45a563e863c89ec41ff12e6a206e98ada6ded7e84365417f9de958d0ef433bdbf1890ffff00000000000039383736353433323131323031383033313931323030323031383132313931323030000000000056513645414f4b62456451ae104c4db9534ac49c901302e931e6c600000000000000000000000000000000",
　　　　"expireTime":"2018-12-19 12:00:00",
　　　　"created":1521526867335,
　　　　"effectiveTime":"2018-03-19 12:00:00",
　　　　"id":"AE104C4D-B953-4AC4-9C90-1302E931E6C6",
　　　　"sn":"9876543211",
　　　　"ownerId":"550E8400-E29B-11D4-A716-446655440000",
　　　　"availableTimes":-1
　　}
]
```

失败响应

```http
HTTP/2.0 401 Unauthorized
```

## 获取历史信息

```yaml
method: GET
hrefTemplate: '/events/{?type,start_time,end_time,sn,actorId}'
hrefSchema:
  properties:
    type:
      enum: ["UNLOCK"] # 暂时只支持解锁记录
    start_time:
      format: datetime
    end_time:
      format: datetime
    sn:
      $ref: "#/definitions/deviceSn"
    actorId:
      format: uuid
  requiredProperties:
      - type
      - start_time
      # end_time默认为当前时间
      # 如未传sn参数和actorId参数，返回当前组织门下所有控制器上所有人的相关记录
responses:
  - status: 202 # 如操作成功
    contentType: application/json
    content:
      items:
        datetime:
          format: datetime
        actorId:
          format: uuid
        deviceSn:
          format:
            $ref: "#/definitions/deviceSn"
        result: {} # TODO: 具体结构待完善
  # 如果start_time和end_time之间的记录数过多，会返回一个400错误，提示end_time与start_time间隔过大
```

## 向控制器发送请求

### 解锁

```yaml
method: POST
hrefTemplate: '/controllers/{deviceSn}/actions/'
hrefSchema: {"$ref": "#/definitions/controllerHref"}
request:
  - contentType: application/json
    content:
      properties:
        name:
          enum: ["unlock"]
        randomToken: # 控制器端生成的一个随机字符串，可从显示的二维码里提取
          type: string
        actorId: # 本次解锁行为的负责人的唯一编号
          type: uuid
        # 下述参数支持尚未上线
        # visitId: # 本次访问的唯一编号
        #   type: uuid
        # availableTimes: # 本次访问中可开门次数上限
        #   type: uuid
      requiredProperties:
        - name
        - randomToken
        - actorId
responses:
  - status: 202 # 如操作成功
```

### 进入读卡模式

## 查询控制器状态

```yaml
method: GET
hrefTemplate: '/controllers/{deviceSn}/properties'
hrefSchema: {"$ref": "#/definitions/controllerHref"}
responses:
  - status: 200
    contentType: application/json
    content:
      properties:
        online: # 是否在线
          type: boolean
        closed: # 门状态
          type: boolean
        locked: # 锁状态
          type: boolean
        clock: # 控制器时钟当前值
          type: datetime
        url: # 显示屏控制器上显示的二维码所关联的URL
          format: url
        hint: # 显示屏控制器上显示的提示信息
          type: string
```
