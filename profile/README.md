![RadLoop 影迹 · 影像随访，让每一次随访都有迹可循](./radloop.png)

影迹帮助放射科医护和患者追踪同一处病灶。AI 从文字报告提取复查建议和原句，系统核对台账、预约与任务，提示**疑似漏登**。主管医生确认计划，复查后核实**报告是否评价了原病灶**。

**[frontend](https://github.com/RadLoop-Team/frontend)** · **[backend](https://github.com/RadLoop-Team/backend)** · **[inference](https://github.com/RadLoop-Team/inference)**

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/sailtflores400-web/RadLoop/93176eaca90788ae7c66d5c6ba8351510996028f/docs/assets/readme/followup-mobile.svg">
    <img src="https://raw.githubusercontent.com/sailtflores400-web/RadLoop/93176eaca90788ae7c66d5c6ba8351510996028f/docs/assets/readme/followup.svg" alt="AI 提取原句，系统核对记录，医生确认计划并分派，护士跟进，患者复查并上传报告，护士核对后送审。依据不足时患者补交、护士重新送审，依据充分时医生确认本轮完成。">
  </picture>
</p>

### 「稳定」说的是哪枚结节？

随访目标是**右肺上叶结节**。报告说左肺结节稳定，右侧却写着「本次未评价」。医生保留任务，要求补证。

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/sailtflores400-web/RadLoop/93176eaca90788ae7c66d5c6ba8351510996028f/docs/assets/readme/case-review-mobile.png">
    <img src="https://raw.githubusercontent.com/sailtflores400-web/RadLoop/93176eaca90788ae7c66d5c6ba8351510996028f/docs/assets/readme/case-review.png" width="100%" alt="医生核查页高亮右肺上叶结节本次未评价，提示完成依据不足">
  </picture>
</p>

患者补交报告，护士核对后重新送审。主管医生核实右侧结节的对照依据，确认本轮完成。

<p align="center">
  <img src="https://raw.githubusercontent.com/sailtflores400-web/RadLoop/93176eaca90788ae7c66d5c6ba8351510996028f/docs/assets/readme/case-request-detail.png" width="330" alt="患者端收到补证要求，可上传报告">
  <img src="https://raw.githubusercontent.com/sailtflores400-web/RadLoop/93176eaca90788ae7c66d5c6ba8351510996028f/docs/assets/readme/case-result-detail.png" width="330" alt="医生审核后，患者端显示已复核右肺上叶结节，本轮已完成">
</p>

[演练来源](https://github.com/sailtflores400-web/RadLoop/blob/93176eaca90788ae7c66d5c6ba8351510996028f/docs/case.md) · [三仓协作与联调](https://github.com/RadLoop-Team/backend/blob/main/docs/team/README.md) · [旧版下载](https://github.com/sailtflores400-web/RadLoop/releases)

截图来自 v4.0.1 虚构病例演练，页面回放了已归档的模型回答。AI 不读片、不诊断，项目仅供演示。
