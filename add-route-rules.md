路由规则的添加方式为：

```java
// 使用add方式添加规则.可以多次添加规则.适用于多组协作开发中
Router.addRouteCreator(new RouteCreator {

       @Override
       public Map<String, RouteMap> createRouteRules() {
           Map<String,RouteMap> routes = new HashMap<>();
           // map-> key     : 用作route rule设定,用作与url进行匹配;
           // map-> value   : RouteMap类用作Route目标指定.包括与此rule适配到的需要跳转的Activity类名.需要传的参数类型
           routes.put("jumei://main",
                   new RouteMap(ParamsActivity.class)
                   // 设置传参类型。指定在url中若有此key的参数需要传递。是否需要先进行转义为对应类型数据再使用Bundle传递。
                   // 若参数未在此设定，则默认为String
                   .addParam("price",RouteMap.FLOAT)
                   .addParam("bookName",RouteMap.STRING)
           );
           routes.put("jumeimail://main",
                   new RouteMap("com.lzh.nonview.demo.RegisterActivity")
                   );
           return routes;
       }
   });
```

