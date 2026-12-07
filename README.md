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
