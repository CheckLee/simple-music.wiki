# 组件说明文档
> 主要是在建的都可以加入，指明完成度

## 设定

* 说明传递参数
* 说明样式
* 说明未实现部分
* 不要和vuex耦合太严重，导致无法重复使用

## 组件

### collect-item

传递`props`:`['headerIconName', 'itemName', 'tailIconName', 'badgeNum', 'itemClass']`

#### 例子
* `itemClass`可选选项为`icon`和`text`，其中`icon`以及默认样式如下：
![icon-collect-item](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/iconcollectItem.png)

```HTML
<collect-item 
header-icon-name="email" 
item-name="邮件" 
tail-icon-name="keyboard_arrow_right" 
item-class="icon" 
:badge-num="5">
</collect-item>
```
* `text`样式如下：

![text-collect-item](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/textcolloectitem.png)

```HTML
<collect-item 
header-icon-name="email" 
item-name="邮件" 
tail-icon-name="keyboard_arrow_right" 
item-class="text" 
:badge-num="5">
</collect-item>
```

### [30%]img-collect-item

样式预览暂见`account/fans`

### [70%]main-button

可传递`props`为
* toggle - 是否开启多次点击样式切换，设为`false`只能点击一次，只有一次样式切换。设置为`true`有多次样式切换
* buttonNameList - 点击前点击后的按钮文字切换列表
* buttonSize - 目前可选制定为`medium, large`
  * `medium` - 高度`35px`，字体大小为`14px`
  * `large` - 高度为`46px`，字体大小为`16px`
* buttonStatus - 设置按钮初始状态，`false`为未点击，`true`为已经点击

#### 例子

* 只能切换一次，默认状态为未点击，`medium`按钮

![medium-main-button](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/mediummainbutton.png)

```HTML
<main-button 
:toggle="false" 
:button-name-list="['签到', '已签到']" 
button-size="medium" 
:button-status="false">
</main-button>
```

#### TODO
* [ ] - 添加`small`和`smaller`按钮样式

### [40%] float-button

目前可传递`props`:

* `buttonIconName`

#### 例子

![base-float-button](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/floatButton.png)

```HTML
<float-button button-icon-name="create"></float-button>
```

#### TODO

* [ ] - 未指定按钮大小

### [80%]inf-preloader

目前可传递`props`:

* `color` - 目前只支持`blue, black, white, yellow, green`
* `size` - 默认中号，支持`large, small`

#### 例子

![inf-cirle-preloader](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/infcirclepreloader.gif)

```HTML
<inf-circle-loader size="large" color="blue"></inf-circle-loader>
```

#### TODO

* [ ] 修复彩色版本bugs