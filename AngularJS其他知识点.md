# AngularJs1 知识点
# form表单
## 表单验证className
* .ng-valid{}
* .ng-invalid{}
* .ng-pristine{}
* .ng-dirty{}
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



