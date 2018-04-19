
# 页面说明文档

> 主要是对所有页面的介绍，这样沟通起来比较方便，说明页面完成度，以及页面后续改进
>
> 以及页面中自有组件（非公共组件）介绍，如果有想通的组件思路，可以快速找到

# 页面目录

主页面 （App）
* 发现 （FoundMusic）
  * 个性推荐 （Recommend）
    * 顺序调整 （JustifyOrder）
    * 私人FM （PersonalFM）
  * 歌单 （SongList）
  * 主播电台 （Radio）
  * 排行榜 （Rank）
* 我的 （Mine）
* 朋友 （Friends）
* 帐号 （Account）

## 发现 （FoundMusic）

里面共有四个页面 —— 个性推荐、歌单、主播电台、排行榜

公共功能 —— 搜索

#### TODO

* [ ] - 搜索功能
* [ ] - 四个页面切换动画


### 个性推荐 （Recommend）

> 里面自组件对应关系
> * 推荐歌单 —— RecommendList
> * 独家放送 —— Broadcast
> * 主播电台 —— Radio
> * 最新音乐 —— LatestMusic
> * 精选专栏 —— SelectedColumn


![Recommend](https://raw.githubusercontent.com/CheckLee/simple-music/dev/protoPicture/pages/FoundMusic/Recommend.png)

#### TODO

* [ ] - 后台接口
* [ ] - 缺每日歌曲推荐
* [ ] - 缺云音乐热歌榜

* ### 顺序调整 （JustifyOrder）

![JustifyOrder](https://raw.githubusercontent.com/CheckLee/simple-music/dev/protoPicture/pages/FoundMusic/JustifyOrder.png)

* [✔] - 已完成

* ### 私人FM （FM-PersonalFM）

![PersonalFM](https://raw.githubusercontent.com/CheckLee/simple-music/dev/protoPicture/pages/FoundMusic/PersonalFM.png)

#### TODO

* [ ] - 歌词
* [ ] - 评论
* [ ] - 歌曲信息
* [ ] - 歌手链接
* [ ] - 添加到喜欢
* [ ] - 放入垃圾桶 （不知道这个后续有啥效果）
* [ ] - 跑步FM （后续扩展）


***

### 歌单 (SongList)

> 单歌单的框架 —— SongListFrame

![SongList](https://raw.githubusercontent.com/CheckLee/simple-music/dev/protoPicture/pages/FoundMusic/SongList.png)

#### TODO

* [ ] - 后台接口
* [ ] - 过滤歌单

***

### 主播电台 （Radio）

> 里面自组件对应关系
> * 付费精品    —— Pay
> * 电台个性推荐 —— Personal
> * 分类电台框架 —— RadioFrame

![Radio](https://raw.githubusercontent.com/CheckLee/simple-music/dev/protoPicture/pages/FoundMusic/Radio.png)

#### TODO

* [ ] - 后台接口

***

### 排行榜 （Rank）

> 里面自组件对应关系
> * 全球榜 —— GlobalRank
> * 官方榜 —— OfficialRank
> * 用户榜 —— UserFrame

![Rank](https://raw.githubusercontent.com/CheckLee/simple-music/dev/protoPicture/pages/FoundMusic/Rank.png)

#### TODO

* [ ] - 后台接口