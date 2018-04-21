定制RestController中Date类型转换为JSON时的格式有两种方法：

* 通过application.yml配置修改全局设置，对所有Date型都生效
* 给需要指定的属性增加注解，仅对被注解的属性生效

两个方法都有，注解优先级高。

 