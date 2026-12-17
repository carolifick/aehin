4G彩票app官方下载 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

4G彩票app官方下载 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 bamboobenbu 【与阳光同行，与好运相伴】

![佰赢彩票注册平台](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![凤凰彩票welcome登录入口](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：全球科技企业加快人工智能商业化布局 新应用场景持续拓展

2：多地住房消费支持政策持续完善 公积金提取便利化受到关注

3：我国纺织行业科技成果评价规范正式发布 推动产业技术创新

4：国际社会关注人工智能生成内容的版权归属与法律责任

5：中国商飞与多家航空公司及租赁企业签约 C919高原型飞机获得新订单

6：中国商飞与多家航空公司及租赁企业签约 C919高原型飞机获得新订单

7：全球广告市场增长预期上调 人工智能应用成为行业增长新动力

8：我国加强医疗保障跨区域服务能力建设 医保钱包跨省结算覆盖范围持续扩大

9：11月份装备制造业增加值同比增长10.2% 制造业转型升级持续推进

10：习近平在美国迈阿密会见法国总统马克龙 中法关系受到关注

11：中国体育代表队国际赛事表现受到关注 多项体育交流活动持续开展

12：中国航展吸引近50个国家和地区参展 全球航空航天产业合作持续深化

13：中国航展集中展示国产航空装备发展成果 商用飞机产业链合作进一步深化

14：全球芯片市场出现分化 人工智能基础设施投资持续改变行业融资格局

15：我国推动重复使用火箭标准化建设 商业航天产业链迎来新发展机遇

16：全球广告市场增长预期上调 人工智能应用成为行业增长新动力

17：11月份国民经济运行总体平稳 工业生产与服务业保持增长

18：美国与越南推进经贸合作 农产品采购与航空装备交易成为议题

19：我国矿业权出让登记等制度全面落地 矿产资源管理进一步规范

20：我国推动电力系统公平开放 新能源并网与电力市场建设受到关注

小知——📰更新时间：2026-12-18  07:36:23