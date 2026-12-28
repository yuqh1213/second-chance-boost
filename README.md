# PetFinder.my - AI Fur Good 参赛初版

选定赛事：Kaggle「PetFinder.my - AI Fur Good」
官方页：https://www.kaggle.com/competitions/petfinder-ai-fur-good
规则：https://www.kaggle.com/competitions/petfinder-ai-fur-good/rules
报名/组队截止：2027-02-21 23:59 UTC（北京时间 2027-02-22 07:59）
最终提交：2027-02-28 23:59 UTC（北京时间 2027-03-01 07:59）
奖金：总计 $50,000；主赛道 $20,000/$10,000/$5,000，另三个类别奖各 $5,000
费用：免费。零成本方案：静态站免费托管 + 浏览器端推理/规则模型 + 沙盒支付模拟，不花钱。

## 作品概念：Second Chance Boost

问题：收容所里年长、残疾、毛色普通、等待时间长的动物最难被领养，也最缺医疗与曝光资金；捐款人不知道钱具体帮了谁。

方案：AI 估算每只动物的「滞留风险分」，把高风险动物推到筹款页前列；捐款人按具体需求小额赞助（疫苗、绝育、医疗、曝光推广），页面实时显示每笔钱的去向与动物状态变化。真实支付可用沙盒/模拟（规则允许）。

差异化：不是又一个领养列表，而是「AI 分诊 + 需求拆分 + 透明账本」的筹款引擎；同时冲低成本部署类别奖（静态站、零推理成本）。

## 交付清单（规则要求）

- [ ] 可实际测试的线上网站/App（初版已做：app/index.html，待部署）
- [ ] 公开 Kaggle Notebook：端到端数据分析或模型（真实 starter 数据版已做：notebook/analysis.py，待发布到 Kaggle）
- [ ] Kaggle Writeup ≤1,500 词（草稿：docs/writeup-draft.md）
- [ ] ≤3 分钟演示视频（脚本：docs/video-script.md，待录制）
- [ ] 每 1,000 用户托管与推理成本 vs 预期筹款估算（docs/cost-estimate.md）
- [ ] 演示链接评审期保持在线
- [ ] 获奖作品开源授权（提交前确认许可证）

## 红线

- 禁止抓取 PetFinder.my 线上网站/生产接口；只用官方 starter datasets 与历史 Kaggle 数据。
- 纯线上筹款，不做实物商品/仓储物流。
- 不用 Yu 身份注册/提交/签条款，等 Yu 确认。

## 2026-12-25 推进状态

- 已核对官方比赛页、规则与数据页：需可测试系统、公开 Notebook、≤1,500 词 Writeup、≤3 分钟 YouTube 视频、每 1,000 用户成本估算。
- 官方 starter CSV 已下载并整理到 data/：Adoption Prediction（train 14,993 条、test 3,972 条及标签表）与 Pawpularity（train 9,912 条、test 8 条）；原始下载保留不动。
- 网站已升级：风险分逐项解释、物种筛选、三种排序、fresh-input 新增宠物、模拟捐赠、透明账本、本地持久化与重置。
- Notebook 已换真实 Adoption Prediction 数据：5 折交叉验证、EDA、校准、分组指标与局限说明；指标只报真实 out-of-fold 结果。
- 新增提交清单与时间表：docs/submission-checklist.md。
- 未注册账号、未部署、未公开仓库、未上传视频、未对外提交、未付费。

## 真实数据结果（2026-12-25）

- 数据：官方 Adoption Prediction `train.csv`，14,993 条历史马来西亚宠物档案。
- 标签：`AdoptionSpeed` 0=当天、1=1–7天、2=8–30天、3=31–90天、4=约100天后仍未领养；建模目标为 `long_wait = AdoptionSpeed >= 3`（等待超过30天），占比 49.73%。
- EDA：狗的长等待率 53.65%，猫 45.08%；0–2月龄 38.94%，7–12月龄 62.64%；无照片档案长等待率 72.43%（n=341），1张照片 52.10%，5张以上 48.40%。
- 模型：L2 逻辑回归，确定性分层5折交叉验证。Out-of-fold ROC-AUC **0.6889**、PR-AUC **0.6703**、log loss **0.6522**、Brier **0.2250**、0.5阈值准确率 **64.14%**；最高风险十分位中 **78.79%** 确实等待超过30天。
- 透明启发式规则同数据 ROC-AUC 0.6350，弱于学习模型；网站卡片仍是明确标注的合成演示宠物，真实聚合统计已写入页面提示区。
- 局限：历史数据不等于当前需求；标签是观察结果而非推广/捐赠的因果效果；无已等待天数、收容所容量、本地需求、图片质量与推广记录。绝育/疫苗等关联受年龄与救助者习惯混杂，不能作因果解释。分数只用于增加支持，不用于拒绝照护或隐藏动物。
- 详细报告：`notebook/model_report.json`；复现：`python3 notebook/analysis.py`。
