1.在根目录的build.gradle中添加jitpack仓库：
```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

LatestVersion=[![](https://jitpack.io/v/yjfnypeu/Router.svg)](https://jitpack.io/#yjfnypeu/Router)

2.在app的build.gradle中添加Router依赖：
```
// add it to your build.gradle on app project
compile "com.github.yjfnypeu.Router:router-api:$LatestVersion"
annotationProcessor "com.github.yjfnypeu.Router:router-compiler:$LatestVersion"
```

3.(可选)添加Parceler依赖。使Router更易用。Parceler用于自动解析转换路由传参。

LastestVersion_parceler=[ ![Download](https://api.bintray.com/packages/yjfnypeu/maven/Parceler/images/download.svg) ](https://bintray.com/yjfnypeu/maven/Parceler/_latestVersion)

```
annotationProcessor "org.lzh.compiler.parceler:parceler-compiler:$LastestVersion_parceler"
compile "org.lzh.compiler.parceler:parceler-api:$LastestVersion_parceler"
```

更多Parceler用法请参考*[Parceler](https://github.com/yjfnypeu/Parceler)*