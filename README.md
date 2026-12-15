# 公共机构能耗抄表与节能分析系统

**项目编号** `012`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 012，公共机构能耗抄表与节能分析系统」。具体材料以回复为准。

## 项目简介

系统面向学校、医院、政务大楼等公共机构，以人工抄表数据为基础，管理建筑、用能单元、计量表、抄表任务、费用、异常、能耗定额和节能措施。不接入真实智能电表，保持毕设可实现性。

#### 适用角色

- **抄表员**　执行水、电、燃气和冷热量抄表任务，上传表盘照片。
- **用能部门联络员**　查看本部门能耗、填写异常说明和提交节能措施。
- **能源管理员**　维护台账、校验数据、设定定额、处理异常和查看报表。
- **系统管理员**　用户、组织、角色、计费规则和日志。

#### 核心功能

- **空间与计量台账**　管理院区、建筑、楼层、用能单元、表计类型、倍率、级联关系和状态。
- **抄表录入**　记录本期读数、日期、照片、表计状态和备注，自动计算用量。
- **数据校验**　本期读数不得小于上期，超出历史均值预设比例时要求复核。
- **费用核算**　按能源类型、阶梯或固定单价生成月度费用台账，支持手工调整审批。
- **能耗定额**　按建筑、部门、面积或人数设定年度/月度定额，计算达标率。
- **异常处置**　对突增、突降、长期不变、表计损坏建立异常单，记录原因和纠正。
- **节能措施**　登记措施、投入、计划期、节能目标和实际效果，对比实施前后数据。

抄表记录列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统按建筑和能源类型建立近六期移动平均基线，比较本期单位面积能耗与历史波动范围，标记突增、突降和长期偏高，并展示触发原因和计算过程。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **异常复核中心**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **建筑能耗档案**　单独呈现“能耗基线偏差识别”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**业务规则**

- **抄表任务**　待执行→待复核→已确认，异常数据驳回后重新录入。
- 月度账单生成后锁定已引用的抄表记录，调整必须走审批。
- 部门用户只能查看本单元，能源管理员可查看全局。

- **主流程**　任务生成→现场抄表→数据复核→异常处理→周期归档。

#### 系统设计

**技术要求**

支持表盘照片上传和 Excel 抄表数据导入，导入失败返回行号与原因。所有用量、单价和费用由后端统一计算，保留计算规则版本。

#### 可演示的业务场景

**统计、数据表与验收**

图表包含月度趋势、能源类型占比、建筑排名、单位面积能耗、定额达标率和异常数量。验收覆盖读数倒退、异常复核、Excel 导入、费用计算、级联校验、账单锁定和同比环比。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/012/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 012」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
