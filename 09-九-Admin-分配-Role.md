- [九 Admin 分配 Role](#九-admin-分配-role)
  - [1 目标](#1-目标)
  - [2. 思路](#2-思路)
  - [3 代码](#3-代码)
    - [3.1 给 Admin 分配 Role](#31-给-admin-分配-role)
      - [3.1.1 完整页面](#311-完整页面)
      - [3.1.2 Push](#312-push)
    - [3.2 给 Role 分配 Auth <角色分配权限>](#32-给-role-分配-auth-角色分配权限)
      - [3.2.1 目标](#321-目标)
      - [3.2.2 思路](#322-思路)
      - [3.2.3 代码](#323-代码)
      - [3.1.4 Push](#314-push)
    - [3.2 给 Menu 分配 Auth](#32-给-menu-分配-auth)
  - [4 数据库](#4-数据库)
    - [4.1 用户和角色中间表](#41-用户和角色中间表)
    - [4.2 权限表](#42-权限表)
    - [4.2 角色和权限中间表](#42-角色和权限中间表)

# 九 Admin 分配 Role

git checkout -b 9.0.0_admin_role

## 1 目标

- 保护资源, 设置角色权限
- 给用户设置角色<可以有多个角色>
- 判断当前用户的角色是否有权限

- 通过页面操作把 Admin 和 Role 之间的`关联关系`保存到数据库

  - 中间表 - inner_admin_role



## 2. 思路

![img](https://cdn.nlark.com/yuque/0/2022/jpeg/12811585/1657785409303-c8358173-f362-4114-b416-b086c001d9c5.jpeg)

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1657786480711-3b24cbc9-3706-4f6f-86f7-59ca1ed28f92.png)



## 3 代码

### 3.1 给 Admin 分配 Role

1. **页面**

1. 1. `**Admin-page.jsp中分配按钮**`**修改为**`**超链接**`

```html
<a href="assign/to/assign/role/page.html?adminId=${ admin.id }&pageNum=${ requestScope.pageInfo.pageNum }&keyword=${ param.keyword }"
                                               class="btn btn-success btn-xs"><i class="glyphicon glyphicon-check"></i></a>
```

1. **创建 AssignHandler**

```java
package com.atguigu.crowd.mvc.handler;

import com.atguigu.crowd.entity.Role;
import com.atguigu.crowd.service.api.AdminService;
import com.atguigu.crowd.service.api.RoleService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.ModelMap;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import java.util.List;

@Controller
public class AssignHandler {
    @Autowired
    private AdminService adminService;

    @Autowired
    private RoleService roleService;

    @RequestMapping("/assign/to/assign/role/page.html")
    public String toAssignRolePage(
            @RequestParam("adminId") Integer adminId,
            ModelMap modelMap
    ) {
        // 查询已分配角色
        List<Role> assignedRoleList = roleService.getAssignedRole(adminId);

        // 查询未分配角色
        List<Role> unAssignedRoleList = roleService.getUnAssignedRole(adminId);
        // 存入模型
        modelMap.addAttribute("assignedRoleList", assignedRoleList);
        modelMap.addAttribute("unAssignedRoleList", unAssignedRoleList);

        return "assign-role";
    }
}
```

1. **RoleMapper.xml**

```xml
<select id="selectAssignedRole" resultType="com.atguigu.crowd.entity.Role">
  select id,name from t_tole where id in (select role_id from inner_admin_role where admin_id=#{adminId})
</select>
<select id="selectUnAssignedRole" resultType="com.atguigu.crowd.entity.Role">
  select id,name from t_tole where id not in (select role_id from inner_admin_role where admin_id=#{adminId})
</select>
```

1. **创建页面** `assign-role.jsp`

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<!DOCTYPE html>
<html lang="zn-CN">
<%@include file="/WEB-INF/include-head.jsp" %>

<body>

<%@include file="/WEB-INF/include-nav.jsp" %>
<div class="container-fluid">
    <div class="row">
        <%@include file="/WEB-INF/include-sidebar.jsp" %>

        <div class="col-sm-9 col-sm-offset-3 col-md-10 col-md-offset-2 main">
            <ol class="breadcrumb">
                <li><a href="#">首页</a></li>
                <li><a href="#">数据列表</a></li>
                <li class="active">分配角色</li>
            </ol>
            <div class="panel panel-default">
                <div class="panel-body">
                    <form role="form" class="form-inline">
                        <div class="form-group">
                            <label for="exampleInputPassword1">未分配角色列表</label><br>
                            <select class="form-control" multiple size="10" style="width:100px;overflow-y:auto;">
                                <option value="pm">PM</option>
                                <option value="sa">SA</option>
                                <option value="se">SE</option>
                                <option value="tl">TL</option>
                                <option value="gl">GL</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <ul>
                                <li class="btn btn-default glyphicon glyphicon-chevron-right"></li>
                                <br>
                                <li class="btn btn-default glyphicon glyphicon-chevron-left" style="margin-top:20px;"></li>
                            </ul>
                        </div>
                        <div class="form-group" style="margin-left:40px;">
                            <label for="exampleInputPassword1">已分配角色列表</label><br>
1
                          1
                          1
                          1
                          <select class="form-control" multiple size="10" style="width:100px;overflow-y:auto;">
                                <option value="qa">QA</option>
                                <option value="qc">QC</option>
                                <option value="pg">PG</option>
                            </select>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>

</body>
</html>
```

1. **在页面上显示角色数据**

```html
<select  class="form-control" multiple size="10" style="width:100px;overflow-y:auto;">
    <c:forEach items="${requestScope.unAssignedRoleList}" 
               var="role">
      <option value="${role.id}">${role.name}</option>    
    </c:forEach>  
</select>

<select name="roleIdList" class="form-control" multiple size="10" style="width:100px;overflow-y:auto;">
    <c:forEach items="${requestScope.assignedRoleList}" 
               var="role">
      <option value="${role.id}">${role.name}</option>    
    </c:forEach>  
</select>
```

1. **表单**

```html
<form action="assign/do/role/assign.html" role="form" class="form-inline">
   <input type="hidden" name="adminId" value="${param.adminId}" />
   <input type="hidden" name="pageNum" value="${param.pageNum}" />
   <input type="hidden" name="keyword" value="${param.keyword}" />
</form>
```

1. **提交按钮**

```html
<button type="submit" style="width: 150px;" class="btn btn-success btn-block">保存</button>
```



1. **左右按钮: 指定 id 属性, 移动角色功能**

```html
<div class="form-group">
    <ul>
        <li id="toRightBtn" class="btn btn-default glyphicon glyphicon-chevron-right"></li>
        <br>
        <li id="toLeftBtn" class="btn btn-default glyphicon glyphicon-chevron-left"
            style="margin-top:20px;"></li>
    </ul>
</div>
$("#toRightBtn").click(function () {
    // select 是标签选择器
    // :eq(0) 表示选择页面上的第一个
    // > 表示选择子元素
    // option:selected 表示选择被选中的 option
    // appendTo() 能够将 JQuery 对象追加到指定位置
    $("select:eq(0)>option:selected").appendTo("select:eq(1)");
});

$("#toLeftBtn").click(function () {
    $("select:eq(1)>option:selected").appendTo("select:eq(0)");
});
```

1. **提交表单的请求接口**

```java
@RequestMapping("/assign/do/role/assign.html")
public String saveAdminRoleRelationship(
        @RequestParam("adminId") Integer adminId,
        @RequestParam("pageNum") Integer pageNum,
        @RequestParam("keyword") String keyword,
        // 我们允许用户在页面上取消所有已分配角色再提交表单, 所以可以不提供 roleIdList 请求参数
        // 设置 required = false 表示这个请求参数表示必须的
        @RequestParam(value = "roleIdList", required = false) List<Integer> roleIdList
){
    adminService.saveAdminRoleRelationship(adminId, roleIdList);

    return "redirect:/admin/get/page.html?pageNum=" + pageNum + "&keyword=" + keyword;
}
```

1. **Service 方法**

```java
@Override
public void saveAdminRoleRelationship(Integer adminId, List<Integer> roleIdList) {
    // 旧数据如下
    // adminId roleId
    // 1       1(要删除)
    // 1       2(要删除)
    // 1       3
    // 1       4
    // 1       5
    // 新数据如下
    // adminId roleId
    // 1       3(本来就有)
    // 1       4(本来就有)
    // 1       5(本来就有)
    // 1       6(新增)
    // 1       7(新增)
    // 方案一: 根据 adminId 删除有旧数据, 再保存全部新数据

    // 1. 根据 AdminId 删除所有旧的关联关系数据
    adminMapper.deleteOldRelationship(adminId);

    // 2. 根据 roleIdList 和 adminId 保存新的关联关系数据
    if (roleIdList != null && roleIdList.size() > 0) {
        adminMapper.insertNewRelationship(adminId, roleIdList);
    }
}
```

1. **AdminMapper**

```java
void deleteOldRelationship(Integer adminId);
void insertNewRelationship(@Param("adminId") Integer adminId,@Param("roleIdList") List<Integer> roleIdList);
<delete id="deleteOldRelationship">
    delete
    from inner_admin_role
    where admin_id = #{adminId}
</delete>

<insert id="insertNewRelationship">
    insert into inner_admin_role(admin_id, role_id) values
    <foreach collection="roleIdList" item="roleId" separator=",">
        (#{adminId}, #{roleId})
    </foreach>
</insert>
```

1. **Bug1**

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1657869785663-8aa27308-0d9c-499d-b9af-271af2947a82.png)

1. **解决 Bug1: 把已分配的 option 全部选中**

```html
<button id="submitBtn" type="submit" style="width: 150px;" class="btn btn-success btn-block">保存</button>
$("#submitBtn").click(function () {
    // 在提交表单前把 “已分配” 部分的 option 全部选中
    $("select:eq(1)>option").prop("selected", "selected");
    // 为了看到上面代码的效果, 暂时不让表单提交
    // return false;
});
```



#### 3.1.1 完整页面

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<!DOCTYPE html>
<html lang="zn-CN">
<%@include file="/WEB-INF/include-head.jsp" %>
<script type="text/javascript">
    $(function () {
        $("#toRightBtn").click(function () {
            // select 是标签选择器
            // :eq(0) 表示选择页面上的第一个
            // > 表示选择子元素
            // option:selected 表示选择被选中的 option
            // appendTo() 能够将 JQuery 对象追加到指定位置
            $("select:eq(0)>option:selected").appendTo("select:eq(1)");
        });

        $("#toLeftBtn").click(function () {
            $("select:eq(1)>option:selected").appendTo("select:eq(0)");
        });

        $("#submitBtn").click(function () {
            // 在提交表单前把 “已分配” 部分的 option 全部选中
            $("select:eq(1)>option").prop("selected", "selected");
            // 为了看到上面代码的效果, 暂时不让表单提交
            // return false;
        });
    })
</script>
<body>

<%@include file="/WEB-INF/include-nav.jsp" %>
<div class="container-fluid">
    <div class="row">
        <%@include file="/WEB-INF/include-sidebar.jsp" %>

        <div class="col-sm-9 col-sm-offset-3 col-md-10 col-md-offset-2 main">
            <ol class="breadcrumb">
                <li><a href="#">首页</a></li>
                <li><a href="#">数据列表</a></li>
                <li class="active">分配角色</li>
            </ol>
            <div class="panel panel-default">
                <div class="panel-body">
                    <form action="assign/do/role/assign.html" role="form" class="form-inline">
                        <input type="hidden" name="adminId" value="${param.adminId}"/>
                        <input type="hidden" name="pageNum" value="${param.pageNum}"/>
                        <input type="hidden" name="keyword" value="${param.keyword}"/>
                        <div class="form-group">
                            <label>未分配角色列表</label><br>
                            <select class="form-control" multiple size="10" style="width:100px;overflow-y:auto;">
                                <c:forEach items="${requestScope.unAssignedRoleList}"
                                           var="role">
                                    <option value="${role.id}">${role.name}</option>
                                </c:forEach>
                            </select>
                        </div>
                        <div class="form-group">
                            <ul>
                                <li id="toRightBtn" class="btn btn-default glyphicon glyphicon-chevron-right"></li>
                                <br>
                                <li id="toLeftBtn" class="btn btn-default glyphicon glyphicon-chevron-left"
                                    style="margin-top:20px;"></li>
                            </ul>
                        </div>
                        <div class="form-group" style="margin-left:40px;">
                            <label>已分配角色列表</label><br>
                            <select name="roleIdList" class="form-control" multiple size="10" style="width:100px;overflow-y:auto;">
                                <c:forEach items="${requestScope.assignedRoleList}"
                                           var="role">
                                    <option value="${role.id}">${role.name}</option>
                                </c:forEach>
                            </select>
                        </div>
                        <button id="submitBtn" type="submit" style="width: 150px;" class="btn btn-success btn-block">
                            保存
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>

</body>
</html>
```

#### 3.1.2 Push

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1657878284677-ebf90847-065e-460d-97ef-cb4cfe6ae4d3.png)

### 3.2 给 Role 分配 Auth <角色分配权限>

#### 3.2.1 目标

- 把角色和权限的关联关系保存到数据库	

#### 3.2.2 思路

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1657871391446-e5017aaa-5d37-47b2-8484-8f8479715551.png)



#### 3.2.3 代码

1. **打开模态框, 给按钮绑定点击响应函数,** `**my-role.js**`

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1657956302847-e9cab19d-a758-417c-9235-01886a648afe.png)

- fillTableBody 函数中

  - 加一个 id
  - 一个 class: checkBtn

```html
<button id="${roleId}" type="button" class="checkBtn btn btn-success btn-xs"><i
                 class=" glyphicon glyphicon-check"></i></button>
```

1. `**modal-role-assign-auth.jsp**`**授权模态框**

```html
<%--
  分配权限模态框
--%>
<%@ page language="java" contentType="text/html;charset=UTF-8"
         pageEncoding="UTF-8"%>
<div id="assignModal" class="modal fade" tabindex="-1" role="dialog">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <button type="button" class="close" data-dismiss="modal"
                        aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
                <h4 class="modal-title">尚筹网系统弹框</h4>
            </div>
            <div class="modal-body">
                <ul id="authTreeDemo" class="ztree"></ul>
            </div>
            <div class="modal-footer">
                <button id="assignBtn" type="button" class="btn btn-primary">好的, 我设置好了! 执行分配!</button>
            </div>
        </div>
    </div>
</div>
```

1. `**role-page.jsp**`**引入授权模态框**

```html
<%@include file="/WEB-INF/modal-role-assign-auth.jsp" %>
```

1. **绑定点击响应函数**

```javascript
$(function(){
  // 给分配权限按钮绑定点击响应函数
  $("#rolePageBody").on("click",".checkBtn",function(){
    // 打开模态框
    $("#assignModal").modal("show");
    // 在模态框中装载树型结构数据
    fillAuthTree();
  });
});

// 声明专门的函数用于在分配 Auth 的模态框中显示 Auth 的树形结构数据
functoin fillAuthTree() {
  $("#authTreeDemo")
  
  // 1. 发送 Ajax 请求查询 Auth 数据
  // 发送 ajax 请求
        $.ajax({
            url: 'assign/get/all/auth.json',
            type: 'post',
            data: {
            },
            dateType: 'json',
            success: function (response) {
                if (response.result === 'SUCCESS') {
                    layer.msg('操作成功!');
                    // 关闭模态框
                    $('#addModal').modal('hide');
                    // 清理模态框
                    $('#addModal [name=roleName]').val('');
                    // 重新加载分页
                    window.pageNum = 99999999;
                    generatePage();
                } else if (response.result === 'FAILED') {
                    layer.msg('操作失败! ' + response.message);
                }
            },
            error: function (response) {
                layer.msg(response.status + ' ' + response.statusText)
            }
        })
}
```

1. **加入** `**zTree**`**的环境**

```html
<link rel="stylesheet" href="ztree/zTreeStyle.css"/>
<script type="text/javascript" src="jquery/jquery.pagination.js"></script>
<script type="text/javascript" src="ztree/jquery.ztree.all-3.5.min.js"></script>
```

1. `**AssignHandler.java**`

```java
@RequestMapping("/assign/get/all/auth.json")
@ResponseBody
public ResultEntity<List<Auth>> getAllAuth(){
    List<Auth> authList = authService.getAll();
    return ResultEntity.successWithData(authList);
}
```

1. service

```java
package com.atguigu.crowd.service.impl;

import com.atguigu.crowd.entity.Auth;
import com.atguigu.crowd.entity.AuthExample;
import com.atguigu.crowd.mapper.AuthMapper;
import com.atguigu.crowd.service.api.AuthService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class AuthServiceImpl implements AuthService {
    
    @Autowired
    AuthMapper authMapper;
    
    @Override
    public List<Auth> getAll() {
        return authMapper.selectByExample(new AuthExample());
    }
}
```

1. **适配树形结构数据**

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1657959660561-b9adb685-0f09-4a27-aacf-a6fe2f6a9f35.png)

```javascript
var setting = {
     data: {
         simpleData: {
             // zTree 使用简单 JSON {id,pId,name} 数据自动组装成 zTree 的数据
             enable: true,
             // 父节点
             pIdKey: "categoryId"
         },
         key: {
             // 节点名称
             name: "title"
         }
     },
     check: {
         // 复选框
         enable: true
     }
 }
```



1. **AssignHandler.java:** 根据角色 ID 获取拥有的权限

```java
@RequestMapping("/assign/get/assigned/auth/id/by/role/id.json")
@ResponseBody
public ResultEntity<List<Integer>> getAssignedAuthIdByRoleId(
        @RequestParam("roleId") Integer roleId
){
    List<Integer> authIdList = authService.getAssignedAuthIdByRoleId(roleId);
    return ResultEntity.successWithData(authIdList);
}
```

1. **Mapper**

```xml
<select id="getAssignedAuthIdByRoleId" resultType="java.lang.Integer">
  select auth_id
  from inner_role_auth
  where role_id = #{roleId}
 </select>
```

1. **勾选已拥有的权限**

```javascript
$(function(){
    // 给分配权限按钮绑定点击响应函数
    $("#rolePageBody").on("click", ".checkBtn", function () {
        // 把当前角色 id 存入全局变量
        window.roleId = this.id;
        // 打开模态框
        $("#assignModal").modal("show");
        // 在模态框中装载树形结构
        fillAuthTree();
    });
})

// 声明专门的函数用于在分配 Auth 的模态框中显示 Auth 的树形结构数据
function fillAuthTree() {
    // 发送 Ajax 请求查询 Auth 数据
    var ajaxReturn = $.ajax({
        url: 'assign/get/all/auth.json',
        type: 'get',
        dataType: 'json',
        async: false,
        success: function (response) {
            if (response.result === 'SUCCESS') {
            } else if (response.result === 'FAILED') {
                layer.msg('操作失败! ' + response.message);
            }
        },
        error: function (response) {
            layer.msg(response.status + ' ' + response.statusText)
        }
    })

    // 判断响应状态码
    if (ajaxReturn.status !== 200) {
        layer.msg("请求处理出错!响应状态码是: " + ajaxReturn.status + "声明是: " + ajaxReturn.statusText);
        return false;
    }

    // 从响应结果中获取 Auth 的 JSON 数据
    var authList = ajaxReturn.responseJSON.data;
    var setting = {
        data: {
            simpleData: {
                // zTree 使用简单 JSON {id,pId,name} 数据自动组装成 zTree 的数据
                enable: true,
                // 父节点
                pIdKey: "categoryId"
            },
            key: {
                // 节点名称
                name: "title"
            }
        },
        check: {
            // 复选框
            enable: true
        }
    }

    // 生成树形结构
    // <ul id="authTreeDemo" class="ztree"></ul>
    $.fn.zTree.init($("#authTreeDemo"), setting, authList);

    // 展开节点
    var zTreeObj = $.fn.zTree.getZTreeObj("authTreeDemo");
    zTreeObj.expandAll(true);

    // 查询已分配的 Auth 的 id 组成的数组
    var ajaxReturn2 = $.ajax({
        url: 'assign/get/assigned/auth/id/by/role/id.json',
        type: 'get',
        data: {
            roleId: window.roleId
        },
        dataType: 'json',
        async: false,
    })

    // 判断响应状态码
    if (ajaxReturn2.status !== 200) {
        layer.msg("请求处理出错!响应状态码是: " + ajaxReturn.status + "声明是: " + ajaxReturn.statusText);
        return false;
    }

    // 获取响应数据
    var authIdArray = ajaxReturn2.responseJSON.data;
    alert(authIdArray)

    // 根据 authIdArray 把树形结构中对应的节点勾选择上
    authIdArray.forEach(authId => {
      // 根据 ID 查询树形结构中对应的节点
      var treeNode = zTreeObj.getNodeByParam("id", authId);
      // 将 treeNode 设置为被勾选

      // 表示节点勾选
      var checked = true;
      // 表示不联动，避免勾选其他节点
      var checkTypeFlag = false;
      zTreeObj.checkNode(treeNode, checked, checkTypeFlag);
    })
}
```

1. **执行分配, 关闭模态框**

```javascript
// 给分配权限模态框中的 "分配" 按钮绑定点击响应函数
$("#assignBtn").click(function () {
    // 存储被勾选的节点
    var authIdArray = [];

    // 获取 zTressObj 对象
    var zTreeObj = $.fn.zTree.getZTreeObj("authTreeDemo");

    // 获取被勾选的节点
    var checkedNodes = zTreeObj.getCheckedNodes();
    checkedNodes.forEach(checkNode => {
        var authId = checkNode.id;
        authIdArray.push(authId);
    })

    var data = {
        authIdArray: authIdArray,
        roleId: [window.roleId]
    }

    // 发送请求执行分配
    $.ajax({
        url: 'assign/do/role/assign/auth.json',
        data: JSON.stringify(data),
        type: 'post',
        contentType: 'application/json;charset=UTF-8',
        dataType: 'json',
        success: function (response) {
            if (response.result === 'SUCCESS') {
                layer.msg('操作成功!');
            } else if (response.result === 'FAILED') {
                layer.msg('操作失败! ' + response.message);
            }
        },
        error: function (response) {
            layer.msg(response.status + ' ' + response.statusText)
        }
    });

    $("#assignModal").modal("hide");
 });
```



1. **handler**

```java
@RequestMapping("/assign/do/role/assign/auth.json")
@ResponseBody
public ResultEntity<String> saveRoleAuthRelationship (
    @RequestBody Map<String, List<Integer>> map
    ){
    authService.saveRoleAuthRelationship(map);
    return ResultEntity.successWithoutData();
}
```

1. **service**

```java
@Override
public void saveRoleAuthRelationship(Map<String, List<Integer>> map) {
    // 1. 获取 roleId
    List<Integer> roleIdList = map.get("roleId");
    Integer roleId = roleIdList.get(0);

    // 删除旧关联关系根据
    authMapper.deleteOldRelationship(roleId);

    // 获取 authIdList
    List<Integer> authIdList = map.get("authIdArray");
    if (authIdList != null && authIdList.size() > 0) {
        authMapper.insertNewRelationship(roleId, authIdList);
    }
}
```

1. **mapper**

```xml
 <delete id="deleteOldRelationship">
    delete
    from inner_role_auth
    where role_id = #{role_id}
</delete>

<insert id="insertNewRelationship">
    insert into inner_role_auth(role_id, auth_id) values
    <foreach collection="authIdList" item="authId" separator=",">
        (#{roleId}, #{authId})
    </foreach>
</insert>
```



#### 3.1.4 Push

![img](https://cdn.nlark.com/yuque/0/2022/png/12811585/1657979783597-c04a0887-76ba-478f-85ba-77ac696a2cca.png)

### 3.2 给 Menu 分配 Auth



## 4 数据库

### 4.1 用户和角色中间表

```plsql
create table inner_admin_role
(
    id       int auto_increment primary key,
    admin_id int null,
    role_id  int null
)
comment '用户和角色中间表';
```

- 这个表没有实体类, 不通过逆向工程做逆向生成



### 4.2 权限表

```plsql
create table t_auth
(
    id	int auto_increment primary key,
    name varchar(200) null,
    title  varchar(200) null,
    category_id  int null
)
    comment '权限表';

INSERT INTO t_auth(id, name, title, category_id) VALUES (1,'','用户模块', null);
INSERT INTO t_auth(id, name, title, category_id) VALUES (2,'user:delete','删除', 1);
INSERT INTO t_auth(id, name, title, category_id) VALUES (3,'','查询', 1);
INSERT INTO t_auth(id, name, title, category_id) VALUES (4,'','角色模块', null);
INSERT INTO t_auth(id, name, title, category_id) VALUES (5,'','删除', 4);
INSERT INTO t_auth(id, name, title, category_id) VALUES (6,'','查询', 4);
INSERT INTO t_auth(id, name, title, category_id) VALUES (7,'','新增', 4);
```

- 逆向工程生成文件



### 4.2 角色和权限中间表

```sql
create table inner_role_auth
(
    id	int auto_increment primary key,
    role_id int null,
    auth_id  int null
)
    comment '角色和权限中间表';

INSERT INTO inner_role_auth(role_id, auth_id) VALUES (1, 1);
INSERT INTO inner_role_auth(role_id, auth_id) VALUES (1, 2);
```