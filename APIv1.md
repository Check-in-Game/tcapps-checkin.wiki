# Check-in Game API协议 Ver.1

## 签到流程

- 根据`用户名`和`密码`获取签到`Token`
- 提交`用户名`和签到`Token`

---

## 返回数据

- 数据均以`JSON`格式返回

### 返回值例子

```
{ "body": "example", "code": 200, "msg": "success" }
```

### 返回值解释

- body：返回值主体
- code：情况编号，200为正常，404为找不到相关信息
- msg：错误情况的大致描述

---

## 获取`Token`

- 节点：/getToken.php

### 参数

- **username**：用户名
- **password**：密码

### 案例

如要获取用户**abcd123**，密码**12345678**的`Token`：

- **提交地址**：https://checkin.tcapps.twocola.com/getToken.php?username=abcd123&password=12345678

### 成功返回值

```
{body: "4f7dbfa46c0e0ff25db95d0d68f45584@abcd123", code: 200, msg: "success"}
```

### 失败返回值

```
{body: false, code: 404, msg: "Failed to generate token."}
```

---

## 签到

- **节点**：/checkIn.php

### 参数

- **username**：用户名
- **token**：签到Token

### 案例

如要获取用户**abcd123**，**Token**为上方获取的`4f7dbfa46c0e0ff25db95d0d68f45584`：

- **提交地址**：https://checkin.tcapps.twocola.com/checkIn.php?username=abcd123&token=4f7dbfa46c0e0ff25db95d0d68f45584

### 成功返回值

```
{body: true, code: 200, msg: "success"}
```

### 失败返回值

```
{body: false, code: 404, msg: "Failed to check in."}
```
