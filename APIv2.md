# Check-in Game API协议 Ver.2

## 签到流程

- 根据`用户名`和`密码`获取签到`Token`
- 提交`用户名`和签到`Token`

---

## 返回数据

- 数据均以`JSON`格式返回

### 返回值例子

```
{
  "errno": 0,
  "error": null,
  "body": {
    "token": "4fa4334cc1a574ca3707208dba497113@username"
  }
}
```

### 返回值解释

- errno：错误编号
- error：错误描述
- body：主体

---

## 获取`Token`

**密码需要经过base64加密**

- 节点：/api/getToken/[username]/[base64_password]

### 参数

- **username**：用户名
- **password**：base64加密后的密码

### 案例

如要获取用户**abcd123**，密码**12345678**的`Token`：

- **提交地址**：https://checkin.tcapps.twocola.com/api/getToken/abcd123/MTIzNDU2Nzg=

### 成功返回值

```
{
  "errno": 0,
  "error": null,
  "body": {
    "token": "4fa4334cc1a574ca3707208dca497113@abcd123"
  }
}
```

### 失败返回值

```
{
  "errno": [errno],
  "error": [error],
  "body": {
    "token": null
  }
}
```

---

## 签到

- **节点**：/api/checkIn/username/token

### 参数

- **username**：用户名
- **token**：签到Token

### 案例

如要获取用户**abcd123**，**Token**为上方获取的`4fa4334cc1a574ca3707208dca497113@abcd123`：

- **提交地址**：https://checkin.tcapps.twocola.com/api/checkIn/abcd123/4fa4334cc1a574ca3707208dca497113@abcd123

### 成功返回值

```
{
  "errno": 0,
  "error": null,
  "body": {
    "msg": "Success!"
  }
}
```

### 失败返回值

```
{
  "errno": [errno],
  "error": [error],
  "body": null
}
```
