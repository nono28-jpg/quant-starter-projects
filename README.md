# 美本大一大二的 Quant 入门项目

想做 Quant，已经学过一点 Python 或 C++，但还没做过量化项目？可以从下面挑一个。每个项目都附了官方仓库和一个能独立完成的小练习。

## Man Group · D-Tale

**能练什么**　用 pandas 看金融数据，检查缺失值、重复日期和异常波动。

**怎么上手**　用 pandas 读一份带日期和收盘价的 CSV，算出每日收益率，再用 `dtale.show(df)` 打开数据表。找出涨跌幅最大的三天，回到原始数据核对价格和日期。

[官方 GitHub 仓库](https://github.com/man-group/dtale)

## Hudson River Trading · Inside@HRT

**能练什么**　理解订单簿怎么记录买卖订单，以及新增、撤单后最优买价和卖价怎么变化。学过字典或映射就可以先试。

**怎么上手**　从仓库的 Order Book 一节开始。用你熟悉的语言写一个小订单簿，手动输入几笔买单和卖单。每次新增或撤单后打印最优买卖价，再加一条测试，验证撤掉当前最优报价后，下一档报价会补上。做完再看 Matching Engine 扩展。

[官方 GitHub 仓库](https://github.com/hudson-trading/inside-at-hrt)

## Man Group · ArcticDB

**能练什么**　存取带时间索引的 DataFrame，按时间范围读取数据。适合已经写过 pandas 的同学。

**怎么上手**　跟着 Quickstart 用 LMDB 在本地建库，写入一份以日期为索引的日线数据。取回某一个月的数据，和用 pandas 按同一日期范围切出来的结果做比对。

[官方 GitHub 仓库](https://github.com/man-group/ArcticDB)

## Point72 · CSP

**能练什么**　理解实时数据怎么一条条流进程序，以及每来一条数据，程序怎么更新计算结果。建议已经会写 Python 函数再做。

**怎么上手**　先跑仓库里的一个 Python 示例。再模拟依次到来的五笔价格，用一个节点计算最近三笔价格的均值。把每次输出的时间和均值打印出来，手算核对前几条。

[官方 GitHub 仓库](https://github.com/Point72/csp)


## Jane Street · Figgie

**能练什么**　通过交易卡牌，练习根据成交和手里的信息调整出价，理解同一张牌为什么对不同玩家价值不同。可以先从学习模式开始。

**怎么上手**　玩一局后，记下三次交易：买卖的牌、成交价、当时掌握的信息。再玩一局，试着在出价前先写下自己愿意付的最高价，对比两局的决定。

[官方游戏和规则](https://www.figgie.com/)

## Jane Street · Market Prediction

**能练什么**　用匿名金融数据做一个基础预测练习，练习划分训练集和验证集。适合已经会用 pandas、想试试机器学习的同学。

**怎么上手**　从 Kaggle 的历史赛题取一小段训练数据，按日期把前一段留作训练、后一段留作验证。先画出 `resp` 的分布，再用简单的逻辑回归预测 `resp` 是否大于零，和「总猜训练集中更常见的类别」比较验证准确率。这是自行设计的入门练习。

[官方 Kaggle 赛题](https://www.kaggle.com/competitions/jane-street-market-prediction/overview)

## Citadel Securities · Terminal

**能练什么**　用 Python 给回合制策略游戏写一个机器人，练习把规则写成代码，并通过对战结果迭代。

**怎么上手**　先按合作方 Correlation One 的 Starter Kit 说明跑一场示例对战。复制示例机器人，只改一条规则，比如防御单位的摆放位置，再让两个版本各和同一个对手打几局，记录结果。

[Citadel Securities 官方介绍](https://www.citadelsecurities.com/careers/programs-and-events/terminal/) · [Correlation One GitHub Starter Kit](https://github.com/correlation-one/C1GamesStarterKit)

## Optiver · Trading at the Close

**能练什么**　认识收盘集合竞价数据，练习用平均绝对误差（MAE）评价短期价格变动预测。

**怎么上手**　从 Kaggle 的历史赛题选几只股票，先画出某个交易日临近收盘时最高买价与最低卖价的差。再用较早日期的数据做一个简单预测，在较晚日期上比较它和「始终预测目标值为 0」的 MAE。

[官方 Kaggle 赛题](https://www.kaggle.com/competitions/optiver-trading-at-the-close/overview)
