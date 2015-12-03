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

_要点提示：
1. 理解Angular对Html的扩展属性和功用；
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
* controller/root_controller.js（body的控制器）
* controller/login_controller.js（登录控制器）
* service/auth.js （登录模块）


### 侧栏中增加新栏目步骤
每个栏目会对应正确的路由页面，通过在div容器中插入ng-view实现页面切换。下面以增加【新增用户】栏目为例说明。  

在widget/router.js中增加正确的路由配置

    .when('/addAuth', {
                templateUrl: 'views/addAuth.html',
                controller: 'addAuthCtrl'
            })`  

在controller中增加控制器addAuthCtrl  

            angular.module('logApp').controller('addAuthCtrl', ['$scope', '$http', function ($scope, $http) {
            ...
        $scope.updateStaticData();
        $scope.title = "添加用户";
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

在view目录中增加addAuth.html
在nav_controller.js中增加新的标签

    var treeData = [
           ...
                {	label: '用户添加',
                able: false,
                data: {
                description: 'addAuth'
                		}
                }
        ];
这样就可增加一个新的栏目及其功能页面
![此处输入图片的描述][1]
### 常用功能实现步骤
经常需要增加的功能栏目有：

 - 用户管理系统
 新增用户 删除用户 修改用户
 - 监控系统
 数据监控 进程监控     

任何一个新增功能都需要重复新增栏目的步骤，从服务端进行数据传输时，需要获得对应的功能接口。

## 此框架中前端使用到的第三方插件

    {
        "name": "log",
        "version": "0.0.0",
        "dependencies": {
        "angular": "1.4.5",
        "json3": "^3.3.0",
        "es5-shim": "^4.0.0",
        "bootstrap": "^3.2.0",
        "angular-animate": "1.4.5",
        "angular-cookies": "1.4.5",
        "angular-resource": "1.4.5",
        "angular-route": "1.4.5",
        "angular-sanitize": "1.4.5",
        "angular-touch": "1.4.5",
        "angular.treeview": "",
        underscore": "~1.7.0",
        "angular-datepicker": "1.0.12",
        "bootbox": "*",
        "angular-ueditor": "*",
        "checklist-model": "~0.1.3",
        "ng-file-upload": "~2.2.2",
        "angular-bootstrap": "0.13.4"
          },
        "devDependencies": {
            "angular-mocks": "1.4.5",
            "angular-scenario": "1.4.5"
          },
         "appPath": "app"
        }

## 开发中遇到的问题解答

 - html中双向绑定数据的方式

比如在Ctrl中声明了一个变量

   

     $scope.helloWorld='Hello World!';

若直接写入html标签内

    <span>{{helloWorld}}</span>
    
若绑定到标签属性中，使用ng-model

    <span ng-model="helloWorld"></span>
    

 - $scope的应用

在控制模块中可通过$scope声明任意的变量、方法，然后在对应的html中使用。

 - 发送服务端请求

$http

$cmsHttp
两种方法的区别在于对服务端响应code的判断。
 - 第三方插件无法双向绑定问题

  [1]: http://ww3.sinaimg.cn/mw690/7403256fgw1eym7tbmf1aj20rv0ehmyg.jpg