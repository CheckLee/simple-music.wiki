# 组件说明文档
> 主要是在建的都可以加入，指明完成度

## 设定

* 说明传递参数
* 说明样式
* 说明未实现部分
* 不要和vuex耦合太严重，导致无法重复使用

## 组件

### [95%]collectitem

传递`props`:`['headerIconName', 'itemName', 'tailIconName', 'badgeNum', 'itemClass']`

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

**注意：props都不为`required`，可不传递**

#### TODO
* [ ] - 点击样式
* [ ] - 触发事件

### [30%]button

完成度50%以上再补充。
