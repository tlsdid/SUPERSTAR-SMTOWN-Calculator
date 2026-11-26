# SUPERSTAR SMTOWN算分器

用于估算SuperStar SMTOWN 卡组的歌曲分数（按照全S.PERFECT估算），支持手机与桌面浏览器。

## 来源与致谢

本网站的核心算分公式通过分析 **Himeko Shiraishi（Reddit：u/himekoshiraishi）** 制作的 **SSRG Card Group Score Calculator v1.33 APK** 提取，并在网页中重新实现，非本项目原创公式。

- [原作者发布帖与 APK 来源](https://www.reddit.com/r/superstarsmtown/comments/kqn8kp/ssrg_card_group_score_calculator/)
- 原作者在发布帖中说明，其计算器基于 **u/TeaTime_01** 的计算，并做了部分调整，在此一并致谢。
- 原 APK 仅针对 Hard、全 S.PERFECT 估算；本网站的 Normal、Easy 系数参考 [Max Score Calculator for SuperStar 表格](https://docs.google.com/spreadsheets/d/1IS2sw_Xd4P5fFN-iUiFFjg6V2DsvCQZ0Xm_jcA1Cm50/edit)。难度扩展、网页界面和奖励分数输入为本项目增加的功能，不代表原作者已验证或认可。

**本项目为非官方工具，与 Dalcomsoft 及原作者无隶属关系。分数为估算值，混卡、缺卡、卡牌轮换和实际判定等情况可能产生偏差。**

后续不会加入按不同判定模拟真实分数的功能。

## 使用说明

### 已装备卡数（卡组总人数-缺卡数）

请按照总人数-缺卡数的格式填，如8人卡组缺1人就填 `8-1`。不缺人就直接填该卡组的人数。

修改此项会清空已填写的卡牌强度；缺卡自动按强度0计入，仍占总卡位。

### Group Bonus

填写卡组页面左下角 Group Grade 旁边的加分数字，例图中应填 **515,000。**

![Group Bonus 示例](assets/group.jpg)

### 主题等级与难度

选择卡组当前的主题等级：无主题、Lv1、Lv2或Lv3；难度选择 Hard、Normal 或 Easy。

### 卡牌强度

填写卡牌详情第一条 S 数值，例图中应填 **199**。

![卡牌强度示例](assets/strength.jpg)

### 两种强度填写方式

①整套卡同星级：确认已装备卡牌的R星级都相同，只需要填一次S强度

②等级不同：逐张填写已装备卡牌的S强度（R等级以下的卡片即使同星也可能S强度不同，故手动填写各张卡的S强度效果最佳）

卡牌强度总和由系统自动计算。

### 奖励分数

填写结算页的 Bonus Score（即动态卡加成，注意限定当周的卡组无分数加成）例图中为 **10,000**，留空按零计算，奖励直接加到基础预计分数上。

![奖励分数示例](assets/bonus.jpg)
