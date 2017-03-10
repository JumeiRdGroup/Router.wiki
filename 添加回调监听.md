监听器RouteCallback含有三个回调方法。分别是：
```
public interface RouteCallback {
    // 跳转失败。未找到对应规则或者对应页面class。Manifest中未定义的错误不在此列。
    void notFound(Uri uri, NotFoundException e);
    // 路由跳转成功。
    void onOpenSuccess(Uri uri,String clzName);
    // 跳转失败。除notFound外的所有异常错误均会被通知到此。
    void onOpenFailed(Uri uri,Exception e);
}
```
可设置两种监听器：

1.设置全局使用的监听回调：
```
Router.setGlobalRouteCallback(routeCallback);
```
2.设置一次性的监听器：
```
Router.create(url).setCallback(routeCallback).open(activity)
```

*当有设置一次性的监听器时。不会通知到全局监听器中*





