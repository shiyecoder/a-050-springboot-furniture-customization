# 基于SpringBoot+Vue家具定制平台的设计与实现

**项目编号** `A-050`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-050，基于SpringBoot+Vue家具定制平台的设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供订单、用户、Announcement、轮播图、Furniture、评价等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　家具分类与检索、多维参数定制、Three.js 3D 实时预览、定制价格自动估算、定制方案保存、购物车与订单。

后端由 AdminController、DesignerController、FactoryController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

- **数据可视化**　管理员可通过ECharts统计图表直观了解订单趋势、分类销售、热门商品等运营数据。

- **待支付订单**　立即支付（弹出支付方式选择对话框，支持微信支付/支付宝，带loading效果）、取消订单。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**）家具浏览与定制模块**

- **分类与列表展示**　按空间（客厅、卧室等）与品类（沙发、衣柜等）两级分类浏览。列表分页展示封面、名称、基础价格等。
- **参数化定制**　进入定制页可设置宽/高/深、材质、颜色、门板样式、内部格局与备注。可保存方案、编辑已有方案。

- **在线支付（模拟）**　前台可选择支付方式（如微信、支付宝），带加载过程后调用支付接口，更新订单为已支付状态（非真实第三方支付 SDK）。

- **订单状态跟踪**　覆盖待支付、已支付/待发货、已发货、已完成、已取消等状态（与数据库 orders.status 定义一致）。

**）管理员与权限**

- **管理员登录**　独立后台入口，使用 JWT。与普通用户 Token 分区存储，请求头按前台/后台自动携带（与 request.js 逻辑一致）。
- **角色区分**　用户表 role 字段区分 user、admin、super_admin 等（以 init.sql 与实体为准）。后台菜单对管理员开放。

- **订单状态操作**　发货、完成、取消等与 OrderService.updateStatus 等业务一致的状态维护。

**待实现**

- **现状**　列表页已支持关键词、分类树、风格、价格区间。未提供「按材质」作为列表筛选条件（材质仅在定制页等场景选用）。
- **现状**　列表卡片以名称、风格标签、价格、销量为主，未单独展示「材质简介」（如默认材质名称、材质说明等）。
- **现状**　订单状态以数据库字段更新为主（支付、发货、完成、取消等），无独立的「下发工厂」业务节点与专用界面/接口命名，与文档中的环节拆分未一一对应。
- **待办**　增加工厂/生产环节的状态或操作项，或修订文档与实现统一口径（二选一需在验收时明确）。

用户侧“浏览—定制—购物车—下单—模拟支付—订单—评价—收藏”与管理员侧“看板—用户/商品/订单/内容/评价”等主干功能已贯通，并与当前仓库前后端代码、数据库脚本一致。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/02.jpg)

[![演示视频 00:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/03.jpg)
[![演示视频 00:36](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/04.jpg)

[![演示视频 00:39](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/05.jpg)
[![用户登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-050/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-050」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
