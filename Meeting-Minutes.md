# 会议链接
https://us06web.zoom.us/j/8316570028?pwd=SVMySHpyRUZCQkY2R3BnY3ZMWDl4dz09 
晓帆个人会议室

# 每周会议

## 7-17-22 白雨萌 黄晓帆
* 白雨萌需要一个账号，了解平台

* 拼读打卡能列出学生打卡了哪些内容，其中哪些没有得到点评。需要找一个比较集中的展示方式，同时按照一个个学校老师下面的学生来分开。因为我们先考虑向老师提供报告。

* 阅读打卡也需要抓取。阅读打卡数据不像拼读打卡那么规则，但也有几个特点：
* * 任务名称为空
* * 标题或成员提交里有书名

* 输入活动分数
* * 有一个前期总分的输入
* * 后续每次活动：
* * 活动用书 1-5本 或其他资源名1-5
* * 活动教师 1-3人
* * 活动日期和时间
* * 活动学生名单和分别得到的分数

* 升级标准
* * 学生级别分为：观望、入门、青铜、白银、黄金

* 升级需要从几个方面去评判
* * 拼读打卡点评到哪一关
* * 朗读课（活动）积分
* * 绘本打卡多少本
* * 绘本课（活动）积分
* * 游戏（活动）积分

* 升级标准可调。
* * 升级报告能看到哪些学生哪些方面达到标准，哪些方面还需要努力多少
* * 学生达到升级标准后，管理员能在系统里确认学生升级，已确认的学生级别不随升级标准改变而改变

7-10-22 浩宇 晓帆
1. 排序和筛选、搜索，链接到具体打卡内容
2. Export
3. 拼读打卡到哪一关，点评到了哪一关
4. 阅读打卡怎么统计数据？
5. 点评师超过一周没有点评？
6. 学生升级要求


6-12-22 浩宇，晓帆
可以从界面加载打卡记录，速度不错
开始做各种 report，从打卡和点评总结开始
打卡条数区分”拼读“（任务名称是”拼读“开头）和其他打卡


## 5-29-22 浩宇，晓帆
* 理顺了学生分组会改变、不同微信号下相同打卡昵称的账号问题
* 能读取打卡数据
* 接下来做几个报告
* * 学生活跃度：打卡频率和打卡时间
* * 学生拼读进展：带任务名的打卡
* * 义工点评情况：是否有学生没人点评，义工的点评次数和时间
* 每周义工来上传打卡数据

## 3-20-22 浩宇 雯婧 晓帆
* 换了后台，功能迅速实现中。已经完成的有建立学校、用户、用户详情，半成品的有图书资料，活动情况，打卡数据读入等等
* 小打卡的输出最近更换，相关功能需要略作调整
* 学生打卡格式不规范，后面考虑或者通过培训，或者通过打卡设置，或者通过自动调整来改进。
* 希望增加的功能：
* * 图书增加系列名后就可以开始把常用书手工录入了
* * 学生名从打卡记录里直接抓取
* * 某些活动老师义工同学有相对固定的关系，减少录入工作量
* 开始录入学校数据和教师数据

## 3-13-22 雯婧，晓帆
雯婧拿到PHP资料，开始学，等浩宇搭好框架就能上手
考虑把会议时间移到周二周三浩宇雯婧更方便的时间

## 3-6-22   浩宇，雯婧，晓帆
雯婧：用户 sign in 不是强制的，怎么办？
浩宇：Firebase 有问题，只能 search 开头的字母，但是不能搜索后面的字母
虽然有第三方，但是有费用，也很麻烦
考虑换 backend，推荐 PHP Laravel，Eco System 有很多工具
浩宇很熟悉，就算从头写，2-3周能把后端写个差不多
雯婧只熟悉AWS
Local setup 比较容易，也可以 Oracle virtual machine
前端继续用 IONIC - React:  Web + Mobile App
浩宇雯婧周二周三找两个小时来看看PHP Laravel

## 2-27-22 浩宇，晓帆
书库用Amazon API，有现成的 Lexile measure。需要开Amazon 账号，放在网站里给大家买东西。
网站-晓帆：用Google Doc 把 content 先收集起来
FireFly 系统可以上传数据文件了。接下来读小打卡数据。晓帆需要再确认学生进展数据的输出。

## 2-20-22  浩宇，晓帆
* 浩宇完成了二月三月时间表，基本上三月底能上线系统
* * 网上抓取 图书数据库
* 晓帆：
* * 确定Students progress report format - 2/27 Confirmed that the format has not changed.
* * 建立数据库：学生、教师、学校
* 雯靖：给前端加了登录和注册的按钮 还在加填账号的popup 然后需要跟后端auth连起来

## 2-13-22  浩宇，Max，晓帆
* 浩宇正在做本地读数据
* * 刘杰锋在广东读页面似乎比美国还快
* System behavior 和 time line
* * 三月底的规划，先做啥后做啥
* Max 这两周事情多一些，三月初放春假会有些时间
* HH：建立书库
* * 借用现有Library书库
* * 浩宇：WorldCat free API
* Google Site 建好，能port 到 fireflyEd.org 吗？Yes. Google supports that.
* * 尝试一下再往下走
* 费用


## 2-6-22  浩宇 雯靖 晓帆
* 雯靖：登录 邮箱登陆，用 makeup 邮箱
* 浩宇购买：Domain name: FireFlyEd.org
* 浩宇：Added /books page.  This menu item is not visible any more on website but only visible in Android App. (edited) Will add the data writing part in a day or two (thats why it’s hidden from the menu) so that users can try to enter book data, which would be then used while managing activities. (edited) 
> *  从手机App进入
> * 批量导入数据
> * 书库事先建立，其他功能引用
* 今天添加部分数据，来做系统，先做 spreadsheet，包括书库和学校库
> * https://docs.google.com/spreadsheets/d/1qdBsvl5WLIrPRlT4KhNefPzQZG5gOT9uLimTsIgmTh8/edit?usp=sharing
* 三月底大部分功能就有了，下周找个时间过一下整个系统。


## 1-30-22 浩宇 晓帆
* 小打卡记录人工下载上传，不考虑自动抓取
* Create read update delete - CRUD process
* 浩宇增加了活动列表，按照时间倒序，筛选功能，很有全局感
* 晓帆修改了一些data models
* 数据输出功能不单独占一个菜单选项
* 活动数据输入
* 小打卡读入
* 下周浩宇加一些 system behavior，就能做出时间估计了。
* 下周雯婧做 authentic 

## 1-23-22 Haoyu, Max, Xiaofan
* 晓帆需要编辑 Data model。
* 浩宇接下来写 System behavior，晓帆再来确认
* 朗读活动和游戏活动界面很接近，合并起来，加一个阅读活动类型的控制
* 技术文档用英语没问题，测试那边黄晓帆负责
* 浩宇下一两周基本上能给出时间表预估。
* 大家用Slack都比较顺手，黄晓帆需要学习使用
* 上周手机测试完成，刘杰锋刘庆媛都能成功安装并点开不同页面。


## 1-16-22 雨萌 浩宇 雯靖 晓帆
* 浩宇：开始加google account 加Firebase, 加file connection
* 今天 check in sample page, 读数据的example page
* 写数据还需要再研究一下
* 需要有form，需要data
* 晓帆找几位老师看android 上安装firefly.apk壳
* 切小块大家零碎时间容易做
* 雯靖：authentication/User login/register，和data 这部分并行开发
* 雨萌：看一下Form，用 UI components 在 Firefly 菜单下面做表单 （Iconicframework.com/docs/components)，


## 1-09-22  雯靖 Max 浩宇 晓帆
* 浩宇：Max migrated menu and placeholder pages. I'll deploy today
* Menu 少了点，先deploy，再做androi build.
* Github 上加 issues，做task管理，大家有空就认领。
* Max：
* 雯靖：先 run branch，可以看到，要把旧版的内容拉过来。

## 1-02-22
* 浩宇开设了入口页面：Firefly-reading-companion-web.web.app 国内各地能打开。
* 设立了 firebase 的账号

## 12-19 郭浩宇、Max、黄雯靖、黄晓帆
* 考虑写 Android app 更好，原因之一是不需要 web hosting。用 cross-platform 的 一个框架 Ionic framework，技术上难易的程度和写 web application 差不多。百分之八九十就是写 React 。后台还是可以连 firebase。Hybrid App
* 先写 bare bone。拉几个pair sessions。再把已经写的搬进来
* 电脑Access 需要加上web hosting。非 Android 的 Access 也可以通过 web.
* Domain name. Web hosting 刚开始先暂时挂到Github
* 手机UI设计对于我们的数据是否好做？

## 12-05 郭浩宇、Max、黄晓帆
* 上周浩宇和雯婧过了一遍Max的代码，雯婧比较了解了，有希望继续推进
* Max和白雨萌期末太忙，暂停两周，等寒假12/19继续。
* 大家都可以参照 Max check  in  的 code 来连接 firebase，但可以用自己的 firebase configuration 改在 code 里，这样大家开发过程中不需要互相依赖别人的帐号。将来 deployment 可以用 github actions 自动改成统一的 firebase config

11-14 雯婧
雯婧下载Max的code，还run 不起来，需要再看看

10-31	
Max 在Codebase 里加了一个Firebase和React的交互部分。
下一步计划：看一下其他人的进展，哪些需要更快完成的。

10-24 浩宇，晓帆，雯靖
雨萌和浩宇周一碰头了，研究了Firebase，接下来雨萌再继续推进。
雯靖看了一下输出，Max前面的code要是checked in，能清晰一些
雯靖需要数据结构，根据本文末尾 8-14-21更新的数据结构写入Firebase。
浩宇需要和Max商量reverse Firebase里部分code. 

10-17 白雨萌、雯靖、郭浩宇、Max、晓帆
大家进入 Slack，陈小薇还没进。
React 熟悉一些了，但是学校project和咱们的还不太一样，需要和浩宇商量
Max和浩宇做了一些，check in 后大家能看到
和rest api联系起来
雯靖接下来研究输出部分。
Max 调试了Firebase的后端，和React能跑通了。
Check-in code
明天东部时间上午十点浩宇和雨萌一起看看 code

10-10 白雨萌、晓帆
浩宇推荐Slack，大家同意，等着浩宇发布邀请
雨萌这周忙，下周应该会有些进展

10-3 白雨萌、晓帆、Max
雨萌：上课的project要用react，更加熟悉react, 和密码登陆，接下去有四天long weekend 正好可以推进一下。
Max：在看 Firebase 后端，database schema 怎么写，前后端的交互，可以reuse以前的project. 
大家有什么疑惑，直接跟浩宇约时间，他会尽力帮助大家减少 learning curve 的辛苦。

9-26 浩宇、雯靖、晓帆
Github 里有简单的 project management 功能，雨萌给大家权限，信息集中在Github 里，
Wiki，documentation.
大家学业忙碌，没有精力学新东西，浩宇建议 pair programming,最近 React用得多一些，比较熟悉一些，可以帮大家上手更快些
雯靖度假从明天开始两周。
网站host 在Github 吗？Code可以封装。前端 generic 一些，后端成了黑盒子。麻烦浩宇写到设计文档里。
Github 账号 郭浩宇 haoyuguo  黄晓帆 FireFlyHH

9-19 Max, 陈小薇，黄晓帆
Max：找到的东西放到共享空间里，开一个设计文档，考虑了前端给后端的内容
小薇：继续小打卡的读入。小打卡里老师不给学生打分。等Max的前端后端数据交互格式出来，小薇也参与确认。
需要黄雯靖的设计文档模板，和coding style.
Alexander开学后无法参与了，谁能来做输出部分？
大家开学后都很忙碌，我们继续坚持每周会议，可能进展小，每次会议也就很短了

9-11 Max, 黄雯靖，Alexander, 黄晓帆
下周会议时间
和黄雯靖
Max：已有的code 跑了一下，button 还不动
看了一下Firebase 后端
Coding style 和 设计文档 还没有找到合适的。
Max会后考虑对前端的数据格式的要求
雯靖：简短版Coding style 和 设计文档。
需要先大概有一个设计文档
雯靖先找模版
Alexander功课已经太忙，可能做不了多少。
小打卡数据输入的变化：老师不给学生打分，而是给出评语。程序只要知道每一课是否有老师看过就好。
今后会议时间：
黄雯靖：周六晚上，下周出门玩，平时周六晚上，周日在家
Max：周六下午和晚上九点以前，周日下午和晚上九点以前，Prefer周日
初步考虑东部周日下午两点。
最后结论：
黄雯靖找设计文档模板和coding style
Max 定前端给后端的数据格式
今后会议时间：初步考虑东部周日下午两点。如果需要变化，周日东部下午到晚上九点之间


9-4 白雨萌、Max、黄晓帆、郭浩宇、Alexander
Firebase: Max 不是很清楚
下一步：Firebase 和 React 连
登陆部分前面写过：先 user name / password，将来再 social login：https://firebase.google.com/docs/auth   -  白雨萌
Data 功能先连起来
小打卡数据读入 - 陈小薇
人工表单录入 - Max
整体输出、个体输出 - Alexander 
每个人先在 GitHub 写一下设计文档、框图，分解成 components，再去code - Max
暂时没有具体格式template
变量基本styling guide - Max
中国 access：
Max：如果在国内无法用 firebase，怎么处理？白雨萌找国内能 access 的类似
Port 需要一到两周
最后结论：中国能上 github, github I/O 有限制，屏蔽断断续续，能用firebase。
前端React 已经写好，需要继续写 firebase 。
Max：能不能 log 一下前端给后端的格式？白雨萌：目前还没有这些。button 还没有动作
前端后端的分割在于给后端package，从 decoupling 来说，前端package data 给后端。
黄晓帆：和黄雯婧沟通，了解她对React 略有了解，先做前端。

8-28 郭浩宇 Max王，陈晓薇，Alexander, 黄晓帆
晓薇：准备开学考试
和浩宇、Max过了一遍需求
现在 React 进展？Database diagram? 表格之间relationship, schema
Mangobase, Firebase 
浩宇和Alexander，Max继续讨论技术问题
下周六东部时间晚上八点会议

8-21  陈小薇 白雨萌 郭浩宇 黄晓帆
白雨萌：找到React和Node Js 的教程
陈小薇：准备开学考试
郭浩宇：看了需求文档，内容还挺多，边学习边动手做，分比较小的块，Agile 管理，Priority，定一个时间
Priority：读入小打卡数据，读入手工录入参与，输出学生进展。
目前困扰：
React 和 Node Js 做不到一起。郭浩宇推荐 Firebase，可以省很多code，先动起来。
Firebase 是谷歌收购，不能port到国内
白雨萌：https://blog.back4app.com/firebase-alternatives-in-china/ 
下次会议考虑东部时间周六晚上8点

8-14  陈小薇 白雨萌 alexander 黄晓帆
黄晓帆：updated the database fields at the end of this document.
Alexander: 在做小薇的Demo，希望能明天做完，做完后之后下载我们的代码，就可以开始。
雨萌：上周忙些。今天下午和明天看React的Node Js部分
小薇：在网上找React 和 Node JS的讨论，没什么效果。再找找资料？
问问周围的人？
React also has some coding. People use React to put code and UI in the same file.
AR:
继续寻找 React 和 Node Js 的结合  陈小薇、白雨萌、黄晓帆
Alexander 完成Demo，开始研究代码
推进拼读点评的打分制度。没有打分的怎么办？-算通过
下次会议周六东部时间2:00，中部1:00，西部11:00


8-7 陈小薇 白雨萌 alexander 黄晓帆
陈小薇：React和后端结合，有一点点进展
雨萌，晓帆 没顾上
Alexander：Github 和 MangoDB 终于理顺了。看了一些 MangoDB tutorial. Try the 1st case compiler error. The 2nd case blocked other files.
小薇: 直接在后端，连接网站，没有下载软件。跟着教授学的。现在教授视频删掉了。需要的话可以自己做个 doc. 怎么用MangoDB without downloading a whole bunch stuff.
雨萌：我可能能找到 Lecture. 没有讲MangoDB。同学有做一个 project 怎么用MangoDB
https://github.com/y-shi/EECS484F16/tree/master/project4
AR:
小薇和雨萌：继续 React + 后端
Alexander：Setup MangoDB。
黄晓帆从用户角度来确定是否缺什么。第二期数据库需要也可以扩展
开学：U-Mich 8-30, 小薇 九月中旬。
下周Meeting 东部11:30，小薇10:30，西部8:30.
