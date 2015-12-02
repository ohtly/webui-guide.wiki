# WebUI开发指南1.0

## 版本

我们开发Web前端，使用了Angular，目前使用版本为V1.4.5

## AngularJS简介

在Web前端开发中，通常会提到经典的MVC框架：

* M（model）指的是开发中的业务模型，通常是与项目实际需求的相关数据和功能相关；
* V(view)即页面渲染，通常是我们网站中的HTML+CSS实现的部分（不过也有针对view层的类库存在，比如ReactJS）；
* C(controller)即网站开发中的控制模块，通常由Javascript编写，用于实现用户的动态交互。

而AngualrJS就是前端开发中一个典型的MVC框架。更多[关于AngularJS](http://www.apjs.net/)。

***

_要点提示：1. 理解Angular对Html的扩展属性和功用；
         2.理解双向数据绑定和如何实现；_

## 网站后台管理系统常备功能
* 文件更新和发布：
新闻发布、图片及其他文件上传、消息推送；
* 用户（会员）管理：
用户的信息、密码修改，删除用户及新增用户；
* 监控系统

## 如何在现有框架模板上进行新的开发（下面以药信后台作例）
### 有权限的用户登录逻辑实现
任何一个后台管理系统，打开index时，首先进入的应该是登录页面，通过输入正确的用户及密码可登录。
项目中涉及到
* controller/root_controller.js
* controller/login_controller.js
* service/auth.js  

### 侧栏中增加新栏目步骤
每个栏目会对应正确的路由页面，通过在div容器中插入ng-view实现页面切换。下面以增加【新增用户】栏目为例说明。  

在widget/router.js中增加正确的路由配置  

`   .when('/addAuth', {
                templateUrl: 'views/addAuth.html',
                controller: 'addAuthCtrl'
            })`  

在controller中增加控制器   
angular.module('logApp').controller('addAuthCtrl', ['$scope', '$http', function ($scope, $http) {
        $scope.updateStaticData();
        $scope.title = "添加用户";	
	...	
			if ($scope.new_username=='') {
				alert('请输入用户名');
			} else if($scope.new_password==''){
				alert('请输入密码');
			}else if($scope.re_password==''){
				alert('请确认密码');
			}else if($scope.new_password==$scope.re_password){			
            $http.post(url+'/madical-backend/user/addUser', {
            	    username:$scope.new_username,
            	    password:$scope.new_password,
            	    role:$scope.role
            })
            .success(function (data) {
			    if (data.code === 0) {
                    alertln(data.message);
                } else {
                    alertln("添加失败");
                }

            });
			}else{
				alert('输入密码不一致，请重新输入');
			}
		
		
        }
    }]);       

### 常用功能实现步骤

## 开发中遇到的问题解答
