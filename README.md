# 基于SpringBoot+Vue的口腔诊所诊疗与复诊提醒系统

**项目编号** `NEW-005`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-005，基于SpringBoot+Vue的口腔诊所诊疗与复诊提醒系统」。具体材料以回复为准。

## 项目简介

以「患者—治疗方案—分次执行」为主线管理诊疗过程：首诊建档并出具方案与报价，每次治疗上传影像与病历，系统按方案自动生成复诊计划并提前推送，患者可在线改约。

口腔治疗多为分次进行（根管、种植、正畸），患者常忘记下次复诊时间，诊所靠电话逐个通知，效率低且容易漏。治疗过程、影像资料分散在各自电脑里，换医生就断档。

#### 适用角色

- **患者**　查看治疗方案与报价、预约与改约、查看影像与医嘱。
- **医生**　建档、制定方案、执行治疗、上传影像、开医嘱。
- **护士/助理**　安排椅位、协助四手操作、回访。
- **诊所管理员**　收费、耗材、医生排班与经营统计。

#### 核心功能

**建档与方案**

- 首诊环节，决定后续所有执行。
- **患者建档**　录入基本信息、既往史，拍摄并上传全景片。
- **方案制定**　按牙位选择项目，自动带出参考价，支持分次拆解。
- **方案确认**　患者在小程序确认，可查看明细与总价。
- **方案变更**　执行中可增删分次，变更留痕。

**诊疗执行**

- **今日预约**　按椅位和时间展示，支持一键叫号。
- **治疗记录**　填写过程、上传影像、开医嘱，自动扣减分次。
- **影像对比**　同一牙位历次影像并排查看。
- **收费**　按分次结清或整单结算，支持挂账。

**复诊提醒**

- **自动排期**　按方案分次间隔自动生成下次复诊日期。
- **提前推送**　提前 3 天与 1 天各推送一次。
- **在线改约**　患者自助改约，释放原时段。
- **失约跟踪**　爽约 2 次进入重点回访名单。

**经营统计**

- **医生工作量**　按接诊人次、产值统计。
- **项目结构**　种植、正畸、修复的占比与客单价。

#### 业务流程与规则

**核心业务流程**

首诊建档，拍摄全景片与口内照，记录主诉与既往史。医生制定治疗方案（牙位、项目、分次、报价），患者确认。按方案生成复诊计划，每次治疗前推送提醒。到诊执行治疗，上传本次影像、填写治疗记录、扣减方案次数。治疗结束后收费，未结清的费用挂账提醒。全部完成后进入回访期，按项目类型设置回访节点。

**关键业务规则**

方案未确认前不可执行分次治疗。同一医生同一时段不可重复预约，椅位冲突需提示。分次完成后自动生成下次复诊计划，间隔按项目类型默认值。收费单未结清前，方案不可标记完成。影像资料只允许本人与主治医生查看，管理员查看需留痕。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **患者档案**　相关记录包括关联账号、姓名、手机号、性别、出生日期、既往史与过敏史、首诊日期。
- **治疗方案**　相关记录包括方案编号、患者、主治医生、诊断、方案总价、待确认、已确认、已拒绝、进行中、已完成、已终止。
- **方案分次**　相关记录包括所属方案、第几次、牙位、治疗项目、本项费用、计划日期、待执行、已完成、已取消。
- **治疗记录**　相关记录包括对应分次、患者、执行医生、治疗日期、治疗过程记录、影像文件 ID 列表、医嘱。
- **预约**　相关记录包括患者、医生、椅位号、日期、开始、结束、患者自助、前台代约、系统复诊。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-005/10.jpg)

### 功能要点

- 建档与方案

- 诊疗执行

- 复诊提醒

- 经营统计

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-005」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
