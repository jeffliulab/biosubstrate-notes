# 诱导多能干细胞 (iPSC) — 把成体细胞"重编程"回干细胞

> *2006 年 Takahashi 与 Yamanaka 只用四个转录因子，就把成体成纤维细胞逆转回多能干细胞。这项工作（Nobel 2012）让"从一小块皮肤造出神经元"成为现实，也成了类脑智能生物基质的起点。*
>
> **难度**：Intermediate　·　**阅读时间**：约 12 分钟
> **前置知识**：[干细胞生物学导论](index.md)、[导论](../00_Foundations/index.md)
> **后续阅读**：[神经分化与定向诱导](../03_Differentiation/index.md)、[脑类器官的生成](../04_Organoids/index.md)

---

要"用活体神经组织来计算"，第一个绕不开的问题是：**神经元从哪来？** 直接从人脑取活检既不现实也不道德。iPSC 给出的答案近乎魔法——从你手臂上取一点皮肤，就能"倒带"成干细胞，再"播放"成神经元。这篇讲清楚这件事为什么可能、怎么做到、以及它为什么是 [干细胞与细胞培养](../00_Foundations/index.md) 整个板块的支点。

## 1. 直觉：把"已经定型"的细胞倒带回出厂设置

先建立一个画面。把细胞的发育想象成一个小球，滚下一片叫 **Waddington 表观遗传地形**的山坡：受精卵在山顶，是"全能"的；随着分化，小球滚进越来越深的山谷——成了皮肤细胞、神经元、肝细胞……一旦落入某个山谷，看上去就再也回不去了。几十年里，生物学家都默认分化是一条单行道。

**iPSC 的震撼正在于此：只要强行扳动几个"主控开关"基因，就能把小球从山谷里推回山顶。** 于是一块普普通通的皮肤细胞，被"倒带"成多能干细胞，再重新分化成几乎任何细胞类型。这不只是技术突破，更改写了人们对"细胞身份是否可逆"的根本认识。

## 2. 形式化定义

把直觉收紧。**诱导多能干细胞 (induced Pluripotent Stem Cell, iPSC)**，是通过**强制表达一组重编程转录因子**，从成体体细胞人工诱导出来的、具有**多能性 (pluripotency)** 的干细胞。"多能"有两层含义：能**自我更新**（无限增殖而不老化），又能分化为三个胚层（外、中、内胚层）的所有细胞类型。

最经典的配方是 **Yamanaka 四因子 (OSKM)**：

$$
\text{OSKM} = \{\,\textbf{O}ct3/4,\;\textbf{S}ox2,\;\textbf{K}lf4,\;\textbf{c-M}yc\,\}
$$

其中 Oct3/4 与 Sox2 是多能性核心网络的"总开关"，Klf4 与 c-Myc 则辅助提高效率。要强调的是：重编程是一个**低概率的随机事件**——经典逆转录病毒法里，真正完成重编程的细胞通常不到 $0.1\%$。这个"低良品率"会一路影响下游所有实验设计，后面会再提到。

## 3. 历史与动机

这套方法的诞生，背后是一条跨越半个世纪的线索。

- **1962**：John Gurdon 用蛙的体细胞核移植证明，分化细胞的细胞核**仍保有全套基因组**——也就是说，分化并没有丢掉信息，只是把某些基因"关掉"了。这为"逆转分化"埋下了理论可能。
- **2006**：Kazutoshi Takahashi 与 Shinya Yamanaka 在《Cell》(126:663–676) 报告：他们从 24 个候选基因里大胆筛选，最终只用 4 个，靠逆转录病毒导入**小鼠**成纤维细胞，就诱导出了 iPSC。
- **2007**：人源 iPSC 紧接着问世（Takahashi et al., *Cell* 131:861–872；以及 Yu et al. 用 OCT4/SOX2/NANOG/LIN28 的另一套组合）。
- **2012**：Yamanaka 与 Gurdon 因此共获诺贝尔生理学或医学奖。

动机为什么如此迫切？因为它一举绕开了胚胎干细胞 (ESC) 的两大死结：**伦理争议**（ESC 取自胚胎）和**无法病人特异**（ESC 基因型不属于患者）。iPSC 可以从任何人的皮肤或血液取得，基因型与供体完全一致——这对疾病建模、药物筛选，以及本站最关心的"造活体神经组织"，都是决定性的。

## 4. 重编程的机制与流程

知道了"是什么、为什么"，我们来看"怎么做"，以及这件事在分子层究竟发生了什么。

### 4.1 从体细胞到 iPSC 的路径

<div class="diagram">
<svg viewBox="0 0 760 220" xmlns="http://www.w3.org/2000/svg" font-family="Georgia, serif">
  <circle cx="90" cy="110" r="40" fill="var(--dia-bg-card, #fff)" stroke="var(--dia-stroke, #1a1612)" stroke-width="1.5"/>
  <text x="90" y="106" text-anchor="middle" font-size="13" fill="var(--dia-stroke, #1a1612)">成体细胞</text>
  <text x="90" y="124" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">皮肤/血液</text>
  <line x1="138" y1="110" x2="300" y2="110" stroke="var(--dia-accent, #c4673a)" stroke-width="1.5" marker-end="url(#b)"/>
  <text x="219" y="96" text-anchor="middle" font-size="13" fill="var(--dia-accent, #c4673a)" font-weight="bold">导入 OSKM</text>
  <text x="219" y="130" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">~2–3 周, 随机, 低效率</text>
  <circle cx="360" cy="110" r="42" fill="var(--dia-accent-soft, rgba(196,103,58,.10))" stroke="var(--dia-accent, #c4673a)" stroke-width="1.5"/>
  <text x="360" y="106" text-anchor="middle" font-size="13" fill="var(--dia-accent, #c4673a)" font-weight="bold">iPSC</text>
  <text x="360" y="124" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">多能 + 自更新</text>
  <line x1="404" y1="92" x2="560" y2="50" stroke="var(--dia-green, #4a6741)" stroke-width="1.3" marker-end="url(#c)"/>
  <line x1="406" y1="110" x2="560" y2="110" stroke="var(--dia-green, #4a6741)" stroke-width="1.3" marker-end="url(#c)"/>
  <line x1="404" y1="128" x2="560" y2="170" stroke="var(--dia-green, #4a6741)" stroke-width="1.3" marker-end="url(#c)"/>
  <text x="630" y="54" text-anchor="middle" font-size="12" fill="var(--dia-green, #4a6741)">神经元 / 类器官</text>
  <text x="630" y="114" text-anchor="middle" font-size="12" fill="var(--dia-stroke-soft, #6b5f4e)">心肌细胞</text>
  <text x="630" y="174" text-anchor="middle" font-size="12" fill="var(--dia-stroke-soft, #6b5f4e)">肝细胞 …</text>
  <defs>
    <marker id="b" markerWidth="9" markerHeight="9" refX="5" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 z" fill="var(--dia-accent, #c4673a)"/></marker>
    <marker id="c" markerWidth="9" markerHeight="9" refX="5" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 z" fill="var(--dia-green, #4a6741)"/></marker>
  </defs>
</svg>
</div>
<p class="figure-caption">Figure 1 — iPSC 重编程：四因子把成体细胞倒带为多能态，再定向分化为任意细胞类型（含本站关心的神经元）。</p>

整条路线可以读成三步：**取一个已分化的细胞 → 导入四因子、等它随机重编程 → 得到 iPSC，再按需分化。** 真正精妙的，是中间那一步在分子层做了什么。

### 4.2 重编程在分子层做了什么

OSKM 作为转录因子，做了两件事：一是**重新点亮**内源的多能性核心网络（Oct4–Sox2–Nanog 这个互相强化的环路），二是**擦除**体细胞原有的表观遗传记忆——把它身上的 DNA 甲基化、组蛋白修饰逐步重排回干细胞的状态。

这个过程**随机、分阶段、且低效**：大多数细胞会卡在"部分重编程"的半路上，外表看着像、内里没到位；只有少数幸运儿一路走到稳定的多能态。理解这一点，就能理解为什么 iPSC 实验里"挑克隆"和"质控"如此关键。

### 4.3 递送方式的演进（越来越安全）

最初用病毒把四因子塞进基因组，效率不错，却会留下"插入疤痕"和致瘤隐患。这条安全性的改良线索，几乎就是 iPSC 走向临床的历史：

| 方式 | 是否整合基因组 | 备注 |
|---|---|---|
| 逆转录病毒 / 慢病毒（经典） | 是 | 效率尚可，但有插入突变与致瘤风险 |
| 仙台病毒 (Sendai) | 否 | RNA 病毒，不进核，现今主流之一 |
| 游离型质粒 (episomal) | 否 | 无病毒，临床友好 |
| 合成 mRNA / 蛋白 | 否 | 不留痕迹，但需反复转染 |
| 小分子化合物 | 否 | 纯化学重编程，前沿方向 |

趋势很清楚：从"整合进基因组"走向"不留痕迹"，安全性和可控性一路提升。

## 5. Worked Example：一条典型的"皮肤 → 神经元"路线

把上面的原理串成一次真实的实验流程，你会更有"手感"：

1. **取材**：从供体取皮肤成纤维细胞（或更方便的外周血单核细胞）。
2. **重编程**：用仙台病毒导入 OSKM，铺在饲养层或基质胶上；约 2–3 周后，挑出形态像胚胎干细胞的克隆。
3. **鉴定多能性**：检测 NANOG / OCT4 / SSEA4 等标志物，再用畸胎瘤或三胚层分化实验确认它"真的多能"——这一步正是为了排除 §4.2 说的"部分重编程"假货。
4. **定向分化**：用 dual-SMAD 抑制等方案，把 iPSC 一步步推向神经外胚层 → 神经前体 → 成熟神经元（详见 [神经分化与定向诱导](../03_Differentiation/index.md)）。
5. **用途**：这些病人特异的神经元，可以建疾病模型、筛药，也可以进一步培养成 [脑类器官](../04_Organoids/index.md)，乃至接到电极上成为 [体外神经元网络](/notes/wetware/01_Neuron_Networks_InVitro/Overview)，用于湿件计算。

走到第 5 步，你会发现 iPSC 不是一个孤立的技术点，而是**把"干细胞—分化—类器官—湿件"整条链条接通的第一环。**

## 6. Common Pitfalls

下面几个坑，几乎每个做 iPSC 的实验室都踩过：

> **易错点 1：c-Myc 的致瘤性。** c-Myc 是原癌基因，早期 iPSC 的致瘤率偏高。后来用无 Myc 配方或非整合递送来降低风险。
>
> **易错点 2：把"部分重编程"当成真 iPSC。** 形态像，不等于多能。必须做标志物 + 功能（三胚层分化）的双重验证。
>
> **易错点 3：忽视"表观遗传记忆"与细胞系差异。** 早期 iPSC 常残留供体细胞的表观痕迹，而且不同细胞系的分化倾向并不一样——做下游实验前要选系、控批次，否则结果难复现。
>
> **易错点 4：把 iPSC 和 ESC 完全等同。** 二者高度相似，但并非全等：基因组稳定性、表观状态、分化偏好上都存在差异。

## 8. Related Concepts

- **前置**：[干细胞生物学导论](index.md) — iPSC 是"诱导得到"的多能干细胞，与 ESC、NSC 并列。
- **后续**：[神经分化与定向诱导](../03_Differentiation/index.md) — 拿到 iPSC 之后，如何把它精准地变成神经元。
- **横向**：[细胞培养技术与无菌操作](../02_Cell_Culture/index.md) — 重编程与维持 iPSC，都高度依赖严格的培养与无菌。
- **跨板块（湿件计算）**：[体外神经元网络](/notes/wetware/01_Neuron_Networks_InVitro/Overview) — iPSC 衍生神经元，正是 DishBrain 这类系统的细胞来源之一。
- **跨板块（神经科学）**：[神经元](/notes/neuroscience/02_Cellular_Molecular/Neuron) — 重编程的终点之一，就是一个功能完整的神经元。

## References

1. Takahashi, K., & Yamanaka, S. (2006). *Induction of Pluripotent Stem Cells from Mouse Embryonic and Adult Fibroblast Cultures by Defined Factors*. Cell, 126(4), 663–676.
2. Takahashi, K., et al. (2007). *Induction of Pluripotent Stem Cells from Adult Human Fibroblasts by Defined Factors*. Cell, 131(5), 861–872.
3. Yu, J., et al. (2007). *Induced Pluripotent Stem Cell Lines Derived from Human Somatic Cells*. Science, 318(5858), 1917–1920.
4. The Nobel Assembly at Karolinska Institutet (2012). *The Nobel Prize in Physiology or Medicine 2012* — Gurdon & Yamanaka.
