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

以上为手动创建路由规则，下方示例通过注解配置规则。使更易维护。

给应用的Application设置基本Schema以及生成类的包名(可不设置使用默认)。
```
@RouteConfig(schema = "haoge",pack = "com.haoge.studio")
public class App extends Application {
}
```

```
// 配置此页面所使用的规则.
@RouterRule("book.infos")
public class BookInfosActivity extends BaseActivity {
    @Arg
    float price;
    @Arg
    String bookName;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ButterKnife.bind(this);
        // 使用Parceler将传递过来的数据注入到带@Arg注解的字段中去。
        Parceler.injectToEntity(this,getIntent());
    }
}
```

通过上方配置。在编译时会生成com.haoge.studio.RouterRuleCreator类:
```
public class RouterRuleCreator implements RouteCreator {
  @Override
  public Map<String, RouteMap> createRouteRules() {
    ...
    routes.put("haoge://book.infos", new RouteMap(BookInfosActivity.class)
                                        .addParam("price",RouteMap.FLOAT)
                                        .addParam("bookName",RouteMap.STRING));
    return routes;
  }
}
```

直接使用上方的方法将此类配置进入即可：
```
Router.addRouteCreator(new RouterRuleCreator());
```




