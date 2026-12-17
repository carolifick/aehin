大众彩票入口welcome 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

大众彩票入口welcome 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 鶴QW明珠 【与阳光同行，与好运相伴】

![4G彩票平台入口](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![网信彩票彩票welcome购彩大厅](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：中国记协发布十项举措 推动主流媒体优质IP建设

2：我国加强石油天然气开采行业标准建设 四项强制性国家标准发布

3：多地住房消费支持政策持续完善 公积金提取便利化受到关注

4：中国经济11月份运行总体平稳 经济发展向新向优态势明显

5：人工智能技术与传统制造业加快融合 智能化生产成为产业升级方向

6：我国持续推进农业普查工作 为农业现代化发展提供数据支持

7：商业航天重复使用技术受到关注 星舰回收与再利用成为行业焦点

8：国际社会讨论人工智能对就业市场的影响 数字经济发展受到关注

9：美国与越南在二十国集团峰会期间签署贸易文件 双边经贸合作迎来新进展

10：中国航展吸引近50个国家和地区参展 全球航空航天产业合作持续深化

11：英国劳动力市场招聘活动继续放缓 企业用工需求出现降温迹象

12：中国航展集中展示国产航空装备发展成果 商用飞机产业链合作进一步深化

13：商业航天重复使用技术受到关注 星舰回收与再利用成为行业焦点

14：11月份一线城市商品住宅销售价格同比由降转涨 房地产市场变化受到关注

15：中国经济11月份运行总体平稳 经济发展向新向优态势明显

16：美国与越南推进经贸合作 农产品采购与航空装备交易成为议题

17：中俄第二十一轮战略安全磋商即将举行 双方加强战略沟通与协调

18：我国完善社会保障基金直接投资范围 基础设施REITs等产品纳入投资布局

19：人工智能产业竞争延伸至基础设施领域 全球科技企业加快资本布局

20：多地迎来大范围雨雪和明显降温 冬季取暖与道路交通安全受到关注

小知——📰更新时间：2026-12-17  21:47:38