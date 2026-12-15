# 基于SpringBoot+Vue的校园反诈宣传平台的设计与实现

**项目编号** `A-152`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-152，基于SpringBoot+Vue的校园反诈宣传平台的设计与实现」。具体材料以回复为准。

## 项目简介

校园反诈宣传平台是融合反诈教育、案例警示、知识答题、实时预警于一体的Web应用。

基于 SpringBoot + MyBatis + MySQL + Vue3 技术栈实现，旨在通过信息化手段提升。

校园学生防骗意识，构建常态化、精准化的反诈教育机制。

为管理员提供用户、新闻、仪表盘、菜单、考试、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- 注：学生角色只面向前台门户使用。管理员/内容管理员登录后默认进入后台。
- **字段**　角色名 / 角色编码 / 描述 / 状态 / 创建时间。
- "分配菜单"弹框中以树形结构展示全部菜单，已分配项自动勾选。
- 提交时把树形 getCheckedKeys 数组提交给后端，重建关联。

#### 核心功能

**公共功能**

- **登录**　账号密码登录，JWT鉴权。
- **注册**　学生注册（学号/手机号/密码）。
- **个人信息**　查看/修改昵称、性别、邮箱、手机。修改密码。上传头像（上传后右上角同步显示）。

**仪表盘（首页）**

平台用户总数 / 资讯总数 / 案例总数 / 答题次数（数字卡片 4 个）。近 7 日访问/答题趋势（折线图）。

**系统管理**

- **用户管理**　列表/分页/搜索/新增/编辑/删除/重置密码/禁用启用。
- **角色管理**　列表/CRUD/为角色分配菜单。
- **菜单管理（隐藏入口）**　菜单CRUD，支持目录/菜单/按钮三级。
- **个人中心**　信息修改、密码修改、头像上传。

**反诈资讯管理**

- 资讯CRUD、富文本/图片上传、分类、置顶、发布/下架。
- **字段**　标题、封面图、分类、内容、作者、发布时间、浏览量、状态。

**案例警示管理**

- **案例CRUD**　标题、案例图、诈骗类型、地区、损失金额、案例描述、防范建议、发生时间。
- 案例分类管理（电信/网络/兼职/校园贷/冒充客服等）。

- **预警公告CRUD**　标题、级别（紧急/重要/普通）、内容、有效期、是否启用。

- **题目CRUD**　题干、类型（单选/多选/判断）、选项、正确答案、解析、分值、难度。

- **反馈列表**　用户提交的疑似诈骗举报或建议。

资讯浏览量/案例热度/答题统计/用户活跃度图表。

列表（分页+分类筛选+关键字搜索）。

**反诈答题**

- **在线答题**　随机抽题或按分类。
- 自动判分、答题记录、错题解析。

我的收藏、我的答题记录、我的反馈、个人资料、修改密码、头像上传。

- **主色**　#2563eb（商务蓝） / 辅色：#0ea5e9（湖蓝） / 成功 #10b981 / 警告 #f59e0b（仅用于状态徽标，禁用大面积橙色） / 危险 #ef4444 / 中性灰阶。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

采用 JWT（HS256）无状态认证。登录成功由 JwtUtil.createToken(userId, username) 生成 Token。

#### 系统设计

**算法设计**

- **抽题**　从 question 表查询 status=1 的所有题目，使用 Collections.shuffle 随机打乱。前端取 count 题（默认 10 道）。
- **判分**　后端按题逐项比对：将正确答案与用户答案分别按 "," 切分排序后再比较，自动兼容多选乱序。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/02.jpg)

[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/03.jpg)
[![演示视频 00:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/04.jpg)

[![演示视频 00:45](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-152/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-152」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
