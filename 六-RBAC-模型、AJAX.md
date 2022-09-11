- [六 RBAC 模型、AJAX](#六-rbac-模型ajax)
  - [1. RBAC](#1-rbac)
    - [1.1 RBAC 简介](#11-rbac-简介)
      - [1.1.1 Why? 为什么要进行权限控制](#111-why-为什么要进行权限控制)
      - [1.1.2 Waht? 什么是权限控制](#112-waht-什么是权限控制)
      - [1.1.3 How? 如何进行权限控制](#113-how-如何进行权限控制)
        - [1.1.3.1 定义资源](#1131-定义资源)
        - [1.1.3.2 创建权限](#1132-创建权限)
        - [1.1.3.3 创建角色](#1133-创建角色)
        - [1.1.3.4 管理用户](#1134-管理用户)
        - [1.1.3.5 建立关联关系](#1135-建立关联关系)
    - [1.2. RBAC 权限模型](#12-rbac-权限模型)
      - [1.2.1 概念](#121-概念)
      - [1.2.2 RBAC0~RBAC3](#122-rbac0rbac3)
        - [1.2.2.1 RBAC0](#1221-rbac0)
        - [1.2.2.2 RBAC1](#1222-rbac1)
        - [1.2.2.3 RBAC2](#1223-rbac2)
        - [1.2.2.4 RBAC3](#1224-rbac3)
      - [1.2.3 基本 RBAC 模型](#123-基本-rbac-模型)
      - [1.2.4 扩展 RBAC 模型](#124-扩展-rbac-模型)
  - [2. AJAX](#2-ajax)
    - [2.1 Ajax 的异步的工作方式](#21-ajax-的异步的工作方式)
      - [2.1.1 图解](#211-图解)
      - [2.1.2 代码](#212-代码)
      - [2.1.2.1 test.jsp](#2121-testjsp)
        - [2.1.2.2 TestHandler.java](#2122-testhandlerjava)
    - [2.2 Ajax 的同步的工作方式](#22-ajax-的同步的工作方式)
      - [2.2.1 图解](#221-图解)
      - [2.2.2 代码](#222-代码)

# 六 RBAC 模型、AJAX

分支: git checkout -b 6.0.0_rbac_ajax

## 1. RBAC

### 1.1 RBAC 简介

#### 1.1.1 Why? 为什么要进行权限控制

- 如果没有权限控制, 系统的功能完全不设防, 全部暴露在所有用户面前, 用户登录以后可以使用系统中所有功能, 这是实际运行中不能接收的
- 所以权限控制系统的目标就是管理一航局行为, 保护系统功能



#### 1.1.2 Waht? 什么是权限控制

- "权限" = "权利" + "限制"



#### 1.1.3 How? 如何进行权限控制

##### 1.1.3.1 定义资源

- 资源就是系统中需要保护起来的功能, 具体形式很多: URL 地址、handler 方法、service 方法, 页面元素等等都可以定义为资源使用权限控制保护起来



##### 1.1.3.2 创建权限

- 一个功能复杂的项目会包含很多具体资源, 成千上万都有可能, 这么多资源逐个进行操作太麻烦了, 为了简化操作, 可以将相关的几个资源封装到一起, 打包成一个 "权限“同时分配给有需要的人

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1649244966672-de4f5e04-7c65-48c0-b92e-e588416b67d2.jpeg)





![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1649244968267-1c842ba3-ed33-4b9d-99e1-ef0fb1741259.jpeg)



##### 1.1.3.3 创建角色

- 对于一个庞大的系统来说, 一方面需要保护的资源非常多, 另一方面操作系统的人也非常多, 把资源打包为权限是对操作的简化, 同样把用户划分为不同角色也是对操作的简化, 否则直接对一个个用户进行管理就会很繁琐
- 所以角色就是用户的分组、父类。先把角色分配权限, 然后再把角色分配给用户, 用户以这个角色的身份操作系统就享有角色对应的权限了



##### 1.1.3.4 管理用户

- 系统中的用户其实是人操作系统时来登录系统的账户、密码



##### 1.1.3.5 建立关联关系

- 权限 -> 资源: 单向多对多
- 角色 -> 权限: 单向多对多
- 用户 -> 角色: 双向多对多



### 1.2. RBAC 权限模型

#### 1.2.1 概念

- 鉴定权限控制的核心是**用户**通过**角色**与**权限**进行关联, 所以前面描述的权限控制系统可以提炼为一个模型: **RBAC(Role-Base Access Control, 基于角色的访问控制)**
- 在 RBAC 模型中, 一个用户可以对应多个角色, 一个角色拥有多个权限, 权限具体定义用户可以做哪些事情



#### 1.2.2 RBAC0~RBAC3

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1649246697717-dd74624b-ebc1-408d-a4da-515f8d14e288.jpeg)

##### 1.2.2.1 RBAC0

- 最基本的 RBAC 模型, RBAC 模型的核心部分, 后面是那种升级版 RBAC 模型也都是建立在 RBAC 的基础上



##### 1.2.2.2 RBAC1 

- 在 RBAC0 的基础上增加了角色之间的继承关系, 角色 A 继承角色 B 之后将具备 B 的权限在增加自己独有的其他权限, 比如: 付费会员角色基础普通会员角色, 那么付费会员除了普通会员的权限外还具备浏览付费内容的其他权限



##### 1.2.2.3 RBAC2

- 在 RBAC0 的基础上进一步增加了角色责任分离关系, 责任分离关系包含静态责任分离和动态责任分离两部分

  - 静态责任分离: 给用户**分配**角色是生效

    - 互斥角色: 权限上和互相制约的两个或多个角色就是互斥角色, 用户只能被分配到一组互斥角色中的一个角色。

      - 例如: 一个用户不能既有会计师角色又有审计师角色

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1649339395129-a1d8a813-5207-4300-9506-f8f4940b6d21.jpeg)

    - 基数约束:

    - - 一个角色对应的访问权限数量应该是受限的
      - 一个角色中用户的数量应该是受限的
      - 一个用户拥有的角色数量应该是受限的

    - 先决条件角色: 用户想拥有 A 角色就必须拥有 B 角色, 从而保证用户拥有 X 权限的前提是拥有 Y 权限

    - - 例如: "金牌会员" 角色只能授予拥有"银牌会员"角色的用户, 不能直接授予普通用户

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1649339209377-afe44b37-a68b-43db-8bb7-b44870b37ae0.jpeg)

  - 动态责任分离: 用户登录系统时生效

    - 一个用户身兼数职, 在特定场景下激活特定角色

    - - 马云在阿里巴巴内部激活创始人角色
      - 马云在某企业级论坛上激活演讲嘉宾角色



##### 1.2.2.4 RBAC3

- RBAC3 是在 RABC0 的基础上同时添加 RBAC2 和 RBAC3 的约束.最全面、最复杂



#### 1.2.3 基本 RBAC 模型



![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1649340239072-1634c546-a9b8-4ba7-a358-87bb5bfddbec.jpeg)





#### 1.2.4 扩展 RBAC 模型

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1650056406471-659afc58-d0dd-4911-aa18-32c9cd21aea9.jpeg)



## 2. AJAX

异步: 多个线程同时并行执行

同步: 同一个线程内部按顺序执行

### 2.1 Ajax 的异步的工作方式

#### 2.1.1 图解

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1650060278795-5424ba2c-8f57-4532-80b1-1ceaaec32e50.jpeg)



#### 2.1.2 代码

#### 2.1.2.1 test.jsp

```html
<script type="text/javascript">
    $(function () {
        $("#asyncBtn").click(function () {
            console.log('ajax 函数之前')
            $.ajax({
                'url': 'test/ajax/async.html',
                'type': 'post',
                'dataType': 'text',
                'success': function (response) {
                    // success 是接收到服务器端响应后执行
                    console.log('ajax 函数内部的 success 是函数 ' + response);
                }
            });

            // 在 $.ajax() 执行完成后执行, 不等待 success() 函数
            console.log('ajax 函数之后');
        });
    });
</script>

<button id="asyncBtn">发送 Ajax 请求</button>
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<!DOCTYPE html>
<html lang="zn-CN">
<%@include file="/WEB-INF/include-head.jsp" %>
<script type="text/javascript">
    $(function () {
        $("#asyncBtn").click(function () {
            console.log('ajax 函数之前')
            $.ajax({
                'url': 'test/ajax/async.html',
                'type': 'post',
                'dataType': 'text',
                'success': function (response) {
                    // success 是接收到服务器端响应后执行
                    console.log('ajax 函数内部的 success 是函数 ' + response);
                }
            });

            // 在 $.ajax() 执行完成后执行, 不等待 success() 函数
            console.log('ajax 函数之后');
        });
    });
</script>
<body>

<%@include file="/WEB-INF/include-nav.jsp" %>
<div class="container-fluid">
    <div class="row">
        <%@include file="/WEB-INF/include-sidebar.jsp" %>

        <div class="col-sm-9 col-sm-offset-3 col-md-10 col-md-offset-2 main">
            <button id="asyncBtn">发送 Ajax 请求</button>
        </div>
    </div>
</div>

</body>
</html>
```





##### 2.1.2.2 TestHandler.java

```java
/**
 * 跳转到测试页面
 * @return
 */
@RequestMapping("/test/to/index.html")
public String toTest() {

    return "test";
}

/**
 * 测试 Ajax 的工作模式
 */
@ResponseBody
@RequestMapping("/test/ajax/async.html")
public String testAsync() throws InterruptedException {
    Thread.sleep(2000);
    
    return "success";
}
```

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1650166981758-53d36ca2-fadc-47ee-94cd-b39b513950d5.png)



### 2.2 Ajax 的同步的工作方式

#### 2.2.1 图解

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1650060281393-a532e8d0-d544-410d-b81f-6e022801d63b.jpeg)



#### 2.2.2 代码

```java
// 关闭异步工作模式, 使用同步方式工作
// 此时: 所有操作在同一个线程内按顺序完成
'async': false
<script type="text/javascript">
    $(function () {
        $("#asyncBtn").click(function () {
            console.log('ajax 函数之前')
            $.ajax({
                'url': 'test/ajax/async.html',
                'type': 'post',
                'dataType': 'text',
                // 关闭异步工作模式, 使用同步方式工作
                // 此时: 所有操作在同一个线程内按顺序完成
                'async': false,
                'success': function (response) {
                    // success 是接收到服务器端响应后执行
                    console.log('ajax 函数内部的 success 是函数 ' + response);
                }
            });

            // 在 $.ajax() 执行完成后执行, 不等待 success() 函数
            console.log('ajax 函数之后');
        });
    });
</script>

<button id="asyncBtn">发送 Ajax 请求</button>
```

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1650166904868-5ef045b4-45da-40a7-a73c-a0c48a56bc22.png)

