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

### img-collect-item

可传递`props`为：

* imgUrl - 图片地址
* itemName - collect-item文字部分
* intemIntro - collect-item次级文字
* itemType - `img-collect-item`样式类型。目前仅实现传递`fans`样式部分

#### 例子

![fans-img-collect-item](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/fansimgcollectitem.png)

```HTML
<img-collect-item
      img-url="https://raw.githubusercontent.com/CheckLee/simple-music/dev/src/assets/img/default_avatar.png"
      item-name="姜维"
      item-intro="昨天成为你的粉丝"
      item-type="fans">
      <i class="material-icons md-56">tailIconName </i>
</img-collect-item>
```

#### TODO

* [ ] - 更多样式选择
* [ ] - 点击`tailicon`弹出菜单

### share-item

在分享、转发动态的时候的动态样式。

可传递`props`: 

* avatarUrl - `share-item`背景
* itemType - 转发动态类型，对应不同icon。包括歌单，评论，视频等。
* itemTitle - 动态大标题
* itemSubTitle - 转发动态次级标签

#### 例子

![share-item](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/shareitem.png)

```HTML
<share-item
    item-type="video"
    :item-title="breif"
    :item-sub-title="author">
</share-item>
```

#### TODO

* [ ] - 例如音乐类型`share-item`播放歌曲功能。


### tweets-card

动态卡片。估计只有在朋友页面才会用得到。所以就不多说明。

### main-button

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
* [ ] - 返回是否的点击状态

### flat-button

和`main-button`最大不同在于，点击仅有文字

可传递`props`为
* toggle - 是否开启多次点击样式切换，设为`false`只能点击一次，只有一次样式切换。设置为`true`有多次样式切换
* buttonNameList - 点击前点击后的按钮文字切换列表
* buttonSize - 目前可选制定为`medium`
* buttonStatus - 设置按钮初始状态，`false`为未点击，`true`为已经点击
* buttonColor - 默认按钮背景颜色
* @getClickStatus  - 绑定该函数，可返回是否点击

#### 例子

```HTML
<flat-button
        class="more-or-less"
        button-color="white"
        button-size="medium"
        @getClickStatus="_moreOrLess"
        :button-name-list="['全文', '收起']"
        :toggle="true"></flat-button>
```

### float-button

目前可传递`props`:

* `buttonIconName`

#### 例子

![base-float-button](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/floatButton.png)

```HTML
<float-button button-icon-name="create"></float-button>
```

#### TODO

* [ ] - 未指定按钮大小
* [ ] - 添加点击动画

### inf-preloader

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


### img-pre-viewer

图片预览组件，点击方法，滑动切换。双击放大，单击消失。

可传递`props`:

* imgArr: 图片数组，除了图片地址之外，还需要图片类型，是否为长类型图片。
* show: 切换动画flag
* scale: 被点击图片的相等于屏幕宽度比例
* offsetX/offsetY/width/height: 被点击图片距离左边，上边距离。以及宽度，高度。
* index: 被点击图片在图片数组的index, 如果是单个图片就是，单个图片数组，永远就是`index`
* @clickit - 

#### 例子

![img-pre-viwer](https://raw.githubusercontent.com/JiangWeixian/simple-music/dev/protoPicture/components/imgpreviewer.gif)

```HTML
<img-pre-viewer
      :show="show"
      :index="currentIndex"
      :img-arr="currentImageList"
      :scale="currentImgScale"
      :width="currentWidth"
      :offset-x="currentOffsetX"
      :height="currentHeight"
      :offset-y="currentOffsetY">
    </img-pre-viewer>
```

#### TODO

* [ ] - `props`定义更严格一些

### video-viewer

视频播放简单例子，还要添加的功能比较多。预览暂见`/friends/tweets`

#### TODO

* [ ] - 双击暂停
* [ ] - 测试在手机端旋转情况


***

***


***
