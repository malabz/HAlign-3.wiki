stmsa的核心为星比对策略，主要步骤如下：

1. 选择一条[中心序列](https://github.com/malabz/stmsa/wiki/%E6%98%9F%E6%AF%94%E5%AF%B9#%E4%B8%AD%E5%BF%83%E5%BA%8F%E5%88%97%E9%80%89%E6%8B%A9)，构建后缀树。

2. 通过[后缀树](https://github.com/malabz/stmsa/wiki/%E5%90%8C%E6%BA%90%E5%8C%BA%E6%AE%B5%E5%8C%B9%E9%85%8D#%E5%90%8E%E7%BC%80%E6%A0%91)得到中心序列和其它序列中的同源子序列对，刨除这些子序列后得到差异子序列对。

3. 之后完成这些差异子序列对的[比对](https://github.com/malabz/stmsa/wiki/%E5%8F%8C%E5%BA%8F%E5%88%97%E6%AF%94%E5%AF%B9)，和同源子序列对进行拼接，得到中心序列和当前序列的完整比对结果。

4. 最后以中心序列为媒介，融合前一步中所有序列的比对结果。

在新版本中，stmsa加入了[聚类](https://github.com/malabz/stmsa/wiki/%E8%81%9A%E7%B1%BB)的特性，以使比对更加精确。

在[双序列比对](https://github.com/malabz/stmsa/wiki/%E5%8F%8C%E5%BA%8F%E5%88%97%E6%AF%94%E5%AF%B9)中，stmsa使用了needleman-wunsch算法。

[星比对](https://github.com/malabz/stmsa/wiki/%E6%98%9F%E6%AF%94%E5%AF%B9)基于这样一个假设：当模式串和文本串包含大于一定长度的相同子串时，该子串即为模式串和主串的同源子序列。[同源区段匹配](https://github.com/malabz/stmsa/wiki/%E5%90%8C%E6%BA%90%E5%8C%BA%E6%AE%B5%E5%8C%B9%E9%85%8D)中会更详细地讨论该问题。

此外，stmsa也对软件进行了一些[优化](https://github.com/malabz/stmsa/wiki/%E6%9D%82%E9%A1%B9)。

目前，[实验室](http://123.57.240.48/forum.php?mod=viewthread&tid=8672)正在撰写关于多序列比对的[资料](http://lab.malab.cn/~cjt/MSA/)，目前由[另一名同学](https://github.com/orgs/malabz/people/Guuhua)维护。