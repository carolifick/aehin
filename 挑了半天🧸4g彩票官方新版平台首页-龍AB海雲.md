4g彩票官方新版平台首页 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

4g彩票官方新版平台首页 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 鳳KM天華 【与阳光同行，与好运相伴】

![4G彩票娱乐](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![4G彩票welcome彩票中心](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：我国推动重复使用火箭标准化建设 商业航天产业链迎来新发展机遇

2：中国航展集中展示国产航空装备发展成果 商用飞机产业链合作进一步深化

3：我国加快建设现代化产业体系 新质生产力成为明年经济工作重要方向

4：我国中东部大范围雨雪冰冻天气持续 多地发布气象预警

5：我国纺织行业科技成果评价规范正式发布 推动产业技术创新

6：我国中东部大范围雨雪冰冻天气持续 多地发布气象预警

7：11月份我国工业机器人产量同比增长17.2% 智能制造产业持续发展

8：中国记协发布十项举措 推动主流媒体优质IP建设

9：中国记协发布十项举措 推动主流媒体优质IP建设

10：甘肃多地酒店针对地震影响推出订单退改保障措施

11：2026年国际乒联混合团体世界杯落幕 中国队实现四连冠

12：人工智能生成内容版权问题受到关注 AI二次创作引发知识产权讨论

13：甘肃多地酒店针对地震影响推出订单退改保障措施

14：习近平致电祝贺巴罗当选连任冈比亚总统

15：2026年即将进入收官阶段 年末消费、就业与民生保障受到关注

16：央行发布最新金融统计数据 货币供应与社会融资规模保持增长

17：多地迎来大范围雨雪和明显降温 冬季取暖与道路交通安全受到关注

18：17日起我国新一轮大范围低温雨雪冰冻天气将来袭

19：全球投资者关注美联储利率政策 美国国债与全球汇率走势受到影响

20：国际社会关注G20峰会成果 全球贸易保护主义问题引发讨论

小知——📰更新时间：2026-12-17  20:20:56