REST API
======================
Archery现已支持REST API ([#1475](https://github.com/hhyo/Archery/pull/1475))<br/><br/>
目前支持的接口：
* 用户/用户组/资源组CRUD
* 实例CRUD/实例资源
* SQL上线工单清单/SQL检查/提交SQL上线工单/待审核清单/审核工单/执行工单/工单日志

## API文档
访问项目：http://archeryhost:9123/api/swagger/ <br/><br/>
![image](https://user-images.githubusercontent.com/33473924/164159403-880ef89e-19ef-408d-ad6a-bc8c904aaf46.png)<br/><br/>
API调试页面：<br/><br/>
![image](https://user-images.githubusercontent.com/33473924/164163983-ad116a09-f41b-4bc8-8e70-675a3e3d74ae.png)

## 配置
配置API_USER_WHITELIST，将API账号添加至白名单<br/>
![image](https://user-images.githubusercontent.com/33473924/165010370-8737176b-839e-465e-a1a1-aac2b431c035.png)

token有效期：安全起见，不可设置过短
```
# API Authentication
SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(hours=4),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=3),
    ...
}
```

限速：目前所有业务接口均需要鉴权，所以anon为token接口频率，user为业务接口频率
```
# API Framework
REST_FRAMEWORK = {
    ...
    # 限速（anon：未认证用户  user：认证用户）
    ...
    'DEFAULT_THROTTLE_RATES': {
        'anon': '120/min',
        'user': '600/min'
    },
    ...
}
```

## 获取/刷新/校验token
Archery API鉴权使用[JSON Web Token (JWT)](https://jwt.io/introduction)<br/><br/>

使用Archery账号获取access token和refresh token
```
curl \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username": "archery_api_user", "password": "archery_api_user_password"}' \
  http://archeryhost:9123/api/token/

Responses:
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY1MjU5ODA3OCwiaWF0IjoxNjUwMDA2MDc4LCJqdGkiOiIwMjM3MjA5ZTBiY2U0ZThmYjI1MTI3ZTU3NDU3NDZjMSIsInVzZXJfaWQiOjI1fQ.iQZP1-lvtgV84KmwI-eq5WyhMI4Yj9jLiVO1QpyFXWc",
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjUyNTk4MDc4LCJpYXQiOjE2NTAwMDYwNzgsImp0aSI6IjYwMTBjYzNlMmI4NjQxNjA4MWFmMzEyNzdhYjQ0M2RmIiwidXNlcl9pZCI6MjV9.el6V4MbJmJZF_rclDwrOEbi1rpMcCVAmRAPfmPeflwU"
}
```

使用refresh token刷新access token
```
curl \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"refresh":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY1MjU5ODA3OCwiaWF0IjoxNjUwMDA2MDc4LCJqdGkiOiIwMjM3MjA5ZTBiY2U0ZThmYjI1MTI3ZTU3NDU3NDZjMSIsInVzZXJfaWQiOjI1fQ.iQZP1-lvtgV84KmwI-eq5WyhMI4Yj9jLiVO1QpyFXWc"}' \
  http://archeryhost:9123/api/token/refresh/
```

校验token有效性
```
curl \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY1MjU5ODA3OCwiaWF0IjoxNjUwMDA2MDc4LCJqdGkiOiIwMjM3MjA5ZTBiY2U0ZThmYjI1MTI3ZTU3NDU3NDZjMSIsInVzZXJfaWQiOjI1fQ.iQZP1-lvtgV84KmwI-eq5WyhMI4Yj9jLiVO1QpyFXWc"}' \
  http://archeryhost:9123/api/token/verify/

Responses:
valid:
{}

invalid:
{
    "detail": "Token is invalid or expired",
    "code": "token_not_valid"
}
```

## 请求业务接口
使用access token请求业务接口
```
curl \
  -X GET \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjUyNTk4MDc4LCJpYXQiOjE2NTAwMDYwNzgsImp0aSI6IjYwMTBjYzNlMmI4NjQxNjA4MWFmMzEyNzdhYjQ0M2RmIiwidXNlcl9pZCI6MjV9.el6V4MbJmJZF_rclDwrOEbi1rpMcCVAmRAPfmPeflwU" \
  http://archeryhost:9123/api/v1/instance/
```
