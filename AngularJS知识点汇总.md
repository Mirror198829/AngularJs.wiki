# AngularJs1 知识点
# 路由
## 基本配置代码
html
``` html
<li  ui-sref-active="active"><a ui-sref="uiView.vue">路由</a></li>
<li  ui-sref-active="active"><a ui-sref="directive">组件篇</a></li>
<li  ui-sref-active="active"><a ui-sref="relation">控制器指令通信</a></li>

<div ui-view></div>
```
javascript
``` javascript
app.config(function($urlRouterProvider, $stateProvider) {
  $urlRouterProvider.otherwise("/relation");
  $stateProvider
    .state("uiView", {
      url: "/uiView",
      templateUrl: "src/template/uiView.html"
    })
    .state("ngForm",{
      url:'/ngFormDemo',
      templateUrl:"src/template/ngForm.html"})
    .state("bootstrap",{
      url:'/bootstrap',
      templateUrl:'src/template/bootstrap.html'})
    .state("404",{
      url:"/404",
      template:"<h1 style='text-align:center;margin-top:100px'>I am sorry,找不到页面,404了哟</h1>"
    })
});
```
## active样式
`<li  ui-sref-active="active"><a ui-sref="relation">控制器指令通信</a></li>`
## 页面跳转
html跳转
``` html
<a href="#/angularJs”>AngularJs详情</a> 
<a ui-sref="angularjs">AngularJs详情</a>
```
js跳转
``` javascript
app.controller('viewController',['$scope','$state',function($scope,$state){
  $scope.goToNg=function(){
    $state.go('uiView.ng');
  }
}]);
```
## 路由嵌套
``` javascript
$stateProvider
   .state("uiView", {
      url: "/uiView",
      templateUrl: "src/template/uiView.html",
      controller:'viewController'
    })
    .state("uiView.ng",{         //嵌套路由：在父路由状态下后“.子路由名称”
      url:"/vue",
      template:"<div>我是ng</div>",
    })
```
## 传参
### 通过config传参
route.js
``` javascript
.state("uiView.ng",{
      url:"/ng",
      template:"<div>我是AngularJs,我获取到的参数 Id为:{{Id}}</div>",
      controller:'ngController',
      params:{
        id:{value:'"通过路由配置传递的参数Id"'}
      }
})
```
``` javascript
app.controller('ngController',['$scope','$stateParams',function($scope,$stateParams){
  $scope.Id=$stateParams.id;
}])
```
### ui-sref传参
``` html
<li ui-sref-active="active"><a ui-sref=".ng({id:'我是通过ui-sref传递的参数'})">AngularJs</a></li>
```
### $state.go传参
`$state.go('uiView.ng',{id:'我是通过$state.go()传递的参数'})`
### href传参
``` html
<li ui-sref-active="active"><a href="#/uiView/ng/'我是通过href来传参的'">AngularJs</a></li>
```
route.js
``` javascript
.state("uiView.ng",{
      url:"/ng/:id",
      template:"<div>我是AngularJs,我获取到的参数 Id为:{{Id}}</div>",
      controller:'ngController'
})
```
# 指令
## 指令示例
``` html
<nl-tabs tabs-data="tabsData" show-name="showName()" title="tabsDemo"></nl-tabs>
```
``` javascript
app.directive("nlTabs",function(){
  return{
    restrict:"AE",
    templateUrl:'src/directive/nl-tab/nl-tabs.html',
    replace:true,
    scope:{
      title:"@",       //绑定普通字符串
      tabsData:"=",    //绑定外部控制器相应变量值
      showName:"&"     //绑定外部控制器的函数
    },
    controller::['$scope',function($scope){
       $scope.title="我是指令内部控制器数据"
    }],
    link:function(scope,ele,attrs){
    	ele.delegate(".nl-tabs_item","click",function(){
    		var num=0;
    		$(this).addClass("active").siblings('.nl-tabs_item').removeClass("active");
    		num=ele.find('.nl-tabs_item').index($(this));
    		ele.find(".nl-tabs_content").removeClass("active").eq(num).addClass("active");
    	})   	
    }
  }
})
```
## 指令的命名约定
* js中指令的名称是驼峰式，如：blgMenu
* HTML中模板使用blg-meun形式（规则：html和css采用连字符分隔命名，不区分大小写，在js中命名变量使用驼峰是正确的规范，ng的html编译器遇到左侧形式，会转成对应驼峰式。）
* 指令名称唯一
* 不能使用ng开头前缀，因ng内置指令已经占用
## restrict 约束选项
restrict共有4个选项，为了指明ng在HTML模板中如何触发指令
* A: 只匹配属性名 `<div blg-menu></div>`
* E: 只匹配元素名 `<blg-menu></blg-menu>`
* C: 只匹配类名 `<div class="blg-menu"></div>`
* M: 只匹配注释 `<!--directive:blg-menu-->`
通常设置为 restrict:'AE'
## replace
* true：替换匹配html
* false: 在匹配html之内创建替换template
## template | templateUrl
* 若模板中包含多个dom元素，必须放在一个根dom元素上
* templateUrl通过ajax请求html模板，因此本地开发需启动服务，否则造成CORS错误
## scope (重点)
### 默认值 false
false:所有指令共享作用域，带来的问题是：一个指令作用域值发生变化，其他会一起发生变化
### 独立作用域 true
true:指令之间不再共享作用域；指令兄弟间进行独立；父子之间并未隔离
### 隔离作用域 {}
隔离作用域有3个绑定策略：@  =  &
* @ :绑定普通字符串
* = ：绑定的是外层controller里的数据，变成了变量
* & :绑定父级函数，（重点：如何传参）

作用域优先级:directive中scope的设置 > directive中controller > directive外部controller
## controller
针对自定义指令内部的控制器，自定义指令里面共享的数据可放在controller里面
## link（重点）
放置dom操作的地方
* $apply(),$apply(function(){}):$apply()方法可以在angular框架之外执行angular JS的表达式，例如：DOM事件、setTimeout、XHR或其他第三方的库
* link中使用jquery写dom操作时不要写成`$(".nl-tabs_item").removeClass('active')` （忌），非常容易造成一个页面多个相同指令引入后，获取dom数不符合预期
## 指令执行过程
``` html
<div ng-controller="testCtrl">
   <h1>用于测试执行顺序</h1>
   <nl-test></nl-test>
</div>
```
``` javascript
function logTest(text){
  console.log(text);
  debugger;
}
app.controller('testCtrl',function($scope){
   logTest('外部testCtrl');
});

app.directive('nlTest',function(){
  logTest('指令初始化');
  return{
    restrict:"AE",
    template:'<div>{{name}}</div>',
    controller:['$scope',function($scope){
      $scope.name="指令模板";
      logTest("指令内controller")
    }],
    link:function(scope,ele,attrs){
       logTest("指令内link")
    }  
  }
})
```
执行结果顺序为： 
* template内含ng指令：指令初始化 => template dom展示 => 外部testCtrl => 指令内controller => 指令内link => template ng指令调用
* template不含ng指令：指令初始化 => template dom展示 => 外部testCtrl => 指令内controller => 指令内link 
## 内置指令
### ng-repeat
* $first :循环第一个
### 事件指令
* ng-click/dbclick ng-mousedown/up ng-mouseenter/leave ng-mousemove/over/out ng-keydown/up/press ng-focus/blur ng-submit
* ng-selected
* ng-change
* ng-copy
* ng-cut
* ng-paste
# form表单
## 表单验证className
* .ng-valid{}
* .ng-invalid{}
* .ng-pristine{}
* .ng-dirty{}
# 指令、控制器通信
通信方式共有以下几种方式：
1. 基于scope继承的方式
2. 基于event传播的方式
3. service的方式
## 控制器与控制器通信
1. 基于scope继承的方式（父子）
* 基本类型：<br/>
（1）初始子继承父，父变子变 <br/>
（2）子变**父不变**，而后父变**子不变**
* 引用类型：<br/>
（1）初始子继承父，父变子变 <br/>
（2）子变**父变**，而后父变**子变**
2. 基于event传播方式 （父子，兄弟） <br/>
$on,$emit,$broadcast
* **子 ——> 父** $emit  <br/>
(1) 子scope中的控制器通过$scope.$emit注册一个向上传播事件 <br/>
(2) 该事件会经过每一层父scope,但是每一层父scope不会处理 <br/>
(3) 父要处理，需要在父scope上使用$scope.$on监听
* **父 ——> 子** $broadcast<br/>
从父到子，跟子集到父级一样，使用同样用$broadcast注册时间，用 $on 监听着
* **兄弟间** <br/>
拥有同个父scope的子级scope之间，也就是兄弟/相邻scope之间的通信，其实是借助共同父级传递消息的
## 指令与指令通信
**父子级指令间通信**
指令相当一个模块，require告诉指令运行需要引用的其他指令，定义在 controller 上就能把方法和属性暴露出去
## 控制器与指令通信
指令内通过scope的参数值不同进行不同的数据和方法的共享
# 自定义服务
注意点：
1. 服务名称不要以$开头，避免ng内部服务命名形式 <br/>
2. 建议将自定义服务注入在内置服务之后
# 脏检查工作过程
参考文档： http://www.angularjs.cn/A0a6
### $watch
* 每1个绑定到了dom上的数据都会向`$watch 队列`插入1个`$watch`
* 监听变化
* `$watch(watchExpression, listener, objectEquality)` 第3个参数：true，深度监听，监听对象（数组，对象）中每1个属性
### $apply
将调用事件放入`angular context执行环境`，从而触发$digest,这也是为什么对第三方库需要手动 $apply，ng内置事件指令已经将$apply封装其中
### $digest
作用：遍历 `$watch 队列`，进行`dirty-checking`,如有变化，DOM发生变化
> 最佳实践
* 将控制器命名为[Name]Controller而不是[Name]Ctrl是一个最佳实践
* 控制器应尽可能短小精悍，在控制器中建议不要操作dom，复杂的逻辑放入指令和服务中



