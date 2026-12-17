趣购彩app登录 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

趣购彩app登录 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 鶴QW明珠 【与阳光同行，与好运相伴】

![名贯彩票welcome](https://cdn.dbimg.app/MQbKUTXa.jpg)

# Python 批量处理 TXT 文件教程：去重、排序、合并与关键词筛选

在日常办公和数据整理中，经常需要处理大量 TXT 文本文件，例如删除重复内容、清理空白行、合并多个文件、筛选关键词以及统计出现次数。

使用 Python 可以自动完成这些操作，无需安装第三方库，适用于 Windows 10 和 Windows 11 系统。

## 一、TXT 文件批量处理的常见需求

Python 可以实现以下功能：

- 删除重复关键词，保留原始顺序。
- 清理空白行和多余空格。
- 批量合并多个 TXT 文件。
- 按照关键词长度筛选内容。
- 统计关键词出现次数。
- 按照指定规则排列文本。

## 二、Python 实现文本去重

使用字典去重，可以删除重复内容，同时保留原始排列顺序。

```python
from pathlib import Path

lines = Path("input.txt").read_text(
    encoding="utf-8-sig"
).splitlines()

lines = [line.strip() for line in lines if line.strip()]

result = list(dict.fromkeys(lines))

Path("output.txt").write_text(
    "\n".join(result), encoding="utf-8"
)

print("去重完成！")
```

程序运行后会生成 output.txt，原始文件不会被修改。

## 三、批量合并多个 TXT 文件

将需要合并的 TXT 文件放入 data 文件夹，运行以下代码：

```python
from pathlib import Path

folder = Path("data")

with open("merged.txt", "w", encoding="utf-8") as output:
    for file in sorted(folder.glob("*.txt")):
        content = file.read_text(encoding="utf-8-sig")
        if content.strip():
            output.write(content.rstrip("\r\n") + "\n")

print("文件合并完成！")
```

程序会按照文件名称依次读取，并将内容统一保存到 merged.txt。

## 四、按照关键词长度筛选

使用 len() 函数可以快速筛选指定长度的关键词。

```python
result = [line for line in lines if len(line) == 4]
```

常用筛选方式：

- `len(line) == 3`：筛选3个字符。
- `len(line) == 5`：筛选5个字符。
- `len(line) >= 4`：筛选不少于4个字符。
- `len(line) <= 8`：筛选不超过8个字符。

## 五、关键词出现次数统计

利用 Counter 可以快速统计每条内容的出现次数。

```python
from collections import Counter

counts = Counter(lines)

for keyword, count in counts.most_common():
    print(keyword, count)
```

统计结果会按照出现次数从高到低排列。

## 六、常见问题

**1. TXT 文件出现乱码怎么办？**

检查文件编码，UTF-8 文件使用 `utf-8`，GBK 文件可以使用 `gbk`。

**2. 去重后如何保留原始顺序？**

使用 `list(dict.fromkeys(lines))` 即可。

**3. 是否需要安装第三方库？**

不需要，本文使用的功能均来自 Python 标准库。

**4. 如何防止原始文件丢失？**

建议将处理结果保存到新的 TXT 文件，不要直接覆盖原始文件。

![信彩彩票welcome登录入口](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：我国发布《全国社会保障基金境内投资管理办法》 优化基金投资范围

2：我国加强医疗保障跨区域服务能力建设 医保钱包跨省结算覆盖范围持续扩大

3：美国科技企业扩大人工智能基础设施投资 算力需求持续受到关注

4：多地迎来大范围雨雪和明显降温 冬季取暖与道路交通安全受到关注

5：英国劳动力市场招聘活动继续放缓 企业用工需求出现降温迹象

6：AI生成影视续集引发版权争议 网络内容创作边界受到关注

7：我国持续推进新质生产力发展 高端制造业和科技创新持续释放增长动能

8：2027年经济工作政策部署受到资本市场关注 科技创新与产业升级成为重点

9：全球投资者关注美联储利率政策 美国国债与全球汇率走势受到影响

10：俄乌双方宣布岁末年初三次阶段性停火安排 地区和平进程受到关注

11：中国深海钻探装备研制取得新进展 海洋科学研究能力持续增强

12：全球投资者关注美联储利率政策 美国国债与全球汇率走势受到影响

13：国际社会关注G20峰会成果 全球贸易保护主义问题引发讨论

14：海南冬季旅游市场持续升温 冬季旅游消费成为关注话题

15：美联储新一轮利率决议即将公布 全球市场密切关注货币政策走向

16：中国航展吸引近50个国家和地区参展 全球航空航天产业合作持续深化

17：央行发布最新金融统计数据 货币供应与社会融资规模保持增长

18：我国持续完善社会保障基金投资制度 提升基金长期保值增值能力

19：我国加强医疗保障跨区域服务能力建设 医保钱包跨省结算覆盖范围持续扩大

20：多地持续加强雨雪冰冻天气应急保障 道路交通运行受到关注

小知——📰更新时间：2026-12-18  04:00:23