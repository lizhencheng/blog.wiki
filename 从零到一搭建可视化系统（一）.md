> 前言：公司主营外贸业务，有上百个站点。不同部门负责不同站点，不同站点又运营各种各样的产品，如何去满足各种各样的需求呢

## 目前方案

目前公司使用[shopify](https://www.shopify.com/)、[店匠](https://shoplazza.com/)和一个自研系统。

## shopfiy


### 主题架构组成

![图片](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/4426399e475c46e6b4f6ac0a169aa0e7~tplv-k3u1fbpfcp-zoom-1.image)

-  1、layout
-  2、pages
-  3、sections(相当于复合组件)
-  4、component

shopify主题目录
- layout （主要页面框架）
- templates --> pages 记录每个页面所需要sections
- sections -> componets（组件组合：由snippets组合）
- - schema数据，记录每个sections有哪些配置
- snippets -> componets 
- assets -> assets （静态文件）
- config -> config 
- - settings_data.json（记录整个应用配置）
- - settings_schema.json（记录整个应用可以有哪些配置）
- locales -> locales（多语言配置）

### liquid

Shopify提供的Sass服务，为了尽可能得满足开发者进行二次开发，所以创建[Liquid](https://shopify.github.io/liquid/)模板语言并用 Ruby 实现。它是Shopify 主题的骨骼，并且被用于加载店铺系统的动态内容。（类似于我们常见的jsp和jsp）。

<img src="https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/95b8be05d42543bc8094bf51f90ad2b6~tplv-k3u1fbpfcp-zoom-1.image" width="100px"/>

例如：页面的某个地方需要显示店铺的url，只需要在具体的页面加入下面代码就可以显示
```javascipt
{{ shop.url }}
```

### why
> 模版在服务器解析的时候注入shop的对象，笔者之前写过php，使用smart模板，服务端的具体处理
```php
<?php 
    // 定义参数
    $shop = ['url' => 'https://www.baidu.com'];
    $smarty -> assign('shop',(Object)$shop);
    // 渲染的模版文件
    $smarty -> display('products.liquid');
?>
```

### shopfiy网站主题是如何渲染

![图片](http://orderplus-cloud.oss-cn-hongkong.aliyuncs.com/orderPlus/110c806b708a4462b0547a7650306899.png)

#### 优点：
    每个站点对应一套对应的源文件代码，可自定义性强
#### 缺点
    太过于灵活、站点过多的时候，每个站点需要效果不一致，导致维护成本比较高
