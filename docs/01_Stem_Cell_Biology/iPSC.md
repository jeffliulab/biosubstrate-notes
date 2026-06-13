# 诱导多能干细胞 (iPSC) — 把成体细胞"重编程"回干细胞

> *2006 年 Takahashi 与 Yamanaka 只用四个转录因子，就把成体成纤维细胞逆转回多能干细胞。这项工作（Nobel 2012）让"从一小块皮肤造出神经元"成为现实，是类脑智能生物基质的起点。*
>
> **难度**：Intermediate
> **前置知识**：[干细胞生物学导论](index.md)、[导论](../00_Foundations/index.md)
> **后续阅读**：[神经分化与定向诱导](../03_Differentiation/index.md)、[脑类器官的生成](../04_Organoids/index.md)

---

## 1. 直觉：把"已经定型"的细胞倒带回出厂设置

把细胞的发育想成一个滚下"Waddington 表观遗传地形"的小球：受精卵在山顶（全能），随着分化滚进越来越深的山谷（皮肤细胞、神经元……），看似一去不返。长期以来，人们以为分化是单向的。

**iPSC 的震撼在于：只要强行打开几个"主控开关"基因，就能把小球推回山顶。** 一块皮肤细胞，因此可以被"倒带"成多能干细胞，再重新分化成神经元、心肌、肝细胞——几乎任何细胞类型。

---

## 2. 形式化定义

**诱导多能干细胞 (induced Pluripotent Stem Cell, iPSC)** 是通过**强制表达一组重编程转录因子**，从成体体细胞人工诱导得到的、具有**多能性 (pluripotency)** 的干细胞——即能自我更新，并能分化为三个胚层（外/中/内胚层）的所有细胞类型。

经典的 **Yamanaka 四因子 (OSKM)** 为：

$$
\text{OSKM} = \{\,\textbf{O}ct3/4,\;\textbf{S}ox2,\;\textbf{K}lf4,\;\textbf{c-M}yc\,\}
$$

其中 Oct3/4 与 Sox2 是多能性核心网络的主控因子，Klf4、c-Myc 辅助提高重编程效率。重编程是个低概率随机事件，经典逆转录病毒法的效率通常 $\lesssim 0.1\%$。

---

## 3. 历史与动机

- **1962**：Gurdon 用蛙的体细胞核移植证明分化细胞核仍保有全套基因组——分化不丢信息。
- **2006**：Kazutoshi Takahashi 与 Shinya Yamanaka 在《Cell》(126:663–676) 报告：从 24 个候选基因里筛出 4 个，用逆转录病毒导入**小鼠**成纤维细胞，即可诱导出 iPSC。
- **2007**：人源 iPSC 问世（Takahashi et al., *Cell* 131:861–872；以及 Yu et al. 用 OCT4/SOX2/NANOG/LIN28）。
- **2012**：Yamanaka 与 Gurdon 共获诺贝尔生理学或医学奖。

动机直接而深远：胚胎干细胞 (ESC) 有伦理争议且无法做到"病人特异"，而 iPSC 可从任何人的皮肤/血液取得，**绕开伦理、且基因型与供体一致**——这对疾病建模、药物筛选与（本站关心的）造活体神经组织都是关键。

---

## 4. 重编程的机制与流程

### 4.1 从体细胞到 iPSC 的路径

<div class="diagram">
<svg viewBox="0 0 760 220" xmlns="http://www.w3.org/2000/svg" font-family="Georgia, serif">
  <!-- somatic cell -->
  <circle cx="90" cy="110" r="40" fill="var(--dia-bg-card, #fff)" stroke="var(--dia-stroke, #1a1612)" stroke-width="1.5"/>
  <text x="90" y="106" text-anchor="middle" font-size="13" fill="var(--dia-stroke, #1a1612)">成体细胞</text>
  <text x="90" y="124" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">皮肤/血液</text>
  <!-- arrow OSKM -->
  <line x1="138" y1="110" x2="300" y2="110" stroke="var(--dia-accent, #c4673a)" stroke-width="1.5" marker-end="url(#b)"/>
  <text x="219" y="96" text-anchor="middle" font-size="13" fill="var(--dia-accent, #c4673a)" font-weight="bold">导入 OSKM</text>
  <text x="219" y="130" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">~2–3 周, 随机, 低效率</text>
  <!-- iPSC -->
  <circle cx="360" cy="110" r="42" fill="var(--dia-accent-soft, rgba(196,103,58,.10))" stroke="var(--dia-accent, #c4673a)" stroke-width="1.5"/>
  <text x="360" y="106" text-anchor="middle" font-size="13" fill="var(--dia-accent, #c4673a)" font-weight="bold">iPSC</text>
  <text x="360" y="124" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">多能 + 自更新</text>
  <!-- fan-out differentiation -->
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

### 4.2 重编程在分子层做了什么

OSKM 作为转录因子，重新激活内源多能性网络（Oct4–Sox2–Nanog 核心环路），同时擦除体细胞的表观遗传记忆（DNA 甲基化、组蛋白修饰重排）。这是一个**随机、分阶段、低效**的过程：多数细胞停在"部分重编程"，只有少数完成到稳定的多能态。

### 4.3 递送方式的演进（越来越安全）

| 方式 | 是否整合基因组 | 备注 |
|---|---|---|
| 逆转录病毒 / 慢病毒（经典） | 是 | 效率尚可，但有插入突变与致瘤风险 |
| 仙台病毒 (Sendai) | 否 | RNA 病毒，不进核，主流之一 |
| 游离型质粒 (episomal) | 否 | 无病毒，临床友好 |
| 合成 mRNA / 蛋白 | 否 | 无痕，但需反复转染 |
| 小分子化合物 | 否 | 化学重编程，前沿方向 |

---

## 5. Worked Example：一条典型的"皮肤 → 神经元"路线

1. **取材**：从供体取皮肤成纤维细胞（或外周血单核细胞）。
2. **重编程**：用仙台病毒导入 OSKM，铺在饲养层/基质胶上，约 2–3 周后挑取形态似 ESC 的克隆。
3. **鉴定多能性**：检测 NANOG/OCT4/SSEA4 标志物，畸胎瘤或三胚层分化实验确认多能。
4. **定向分化**：用 dual-SMAD 抑制把 iPSC 推向神经外胚层 → 神经前体 → 成熟神经元（详见 [神经分化与定向诱导](../03_Differentiation/index.md)）。
5. **用途**：这些病人特异神经元可建疾病模型、筛药，或培养成 [脑类器官](../04_Organoids/index.md) 乃至 [体外神经元网络](/notes/wetware/01_Neuron_Networks_InVitro/Overview) 用于湿件计算。

---

## 6. Common Pitfalls

> **易错点 1：c-Myc 的致瘤性。** c-Myc 是原癌基因，早期 iPSC 致瘤率高。后续用无 Myc 方案或非整合递送降低风险。
>
> **易错点 2：把"部分重编程"当成 iPSC。** 形态像不等于多能，必须做标志物 + 功能（三胚层分化）验证。
>
> **易错点 3：忽视"表观遗传记忆"与系间差异。** 早期 iPSC 常残留供体细胞的表观痕迹，且不同细胞系分化倾向不同——做下游实验要选系、控批次。
>
> **易错点 4：把 iPSC 与 ESC 完全等同。** 二者高度相似但非全等（基因组稳定性、表观状态、分化偏好存在差异）。

---

## 8. Related Concepts

- **前置**：[干细胞生物学导论](index.md) — iPSC 是"诱导得到"的多能干细胞，与 ESC、NSC 并列。
- **后续**：[神经分化与定向诱导](../03_Differentiation/index.md) — 拿到 iPSC 之后如何把它变成神经元。
- **横向**：[细胞培养技术与无菌操作](../02_Cell_Culture/index.md) — 重编程与维持 iPSC 都依赖严格的培养与无菌。
- **跨板块（湿件计算）**：[体外神经元网络](/notes/wetware/01_Neuron_Networks_InVitro/Overview) — iPSC 衍生神经元是 DishBrain 类系统的细胞来源之一。
- **跨板块（神经科学）**：[神经元](/notes/neuroscience/02_Cellular_Molecular/Neuron) — 重编程的终点之一就是功能性神经元。

---

## References

1. Takahashi, K., & Yamanaka, S. (2006). *Induction of Pluripotent Stem Cells from Mouse Embryonic and Adult Fibroblast Cultures by Defined Factors*. Cell, 126(4), 663–676.
2. Takahashi, K., et al. (2007). *Induction of Pluripotent Stem Cells from Adult Human Fibroblasts by Defined Factors*. Cell, 131(5), 861–872.
3. Yu, J., et al. (2007). *Induced Pluripotent Stem Cell Lines Derived from Human Somatic Cells*. Science, 318(5858), 1917–1920.
4. The Nobel Assembly at Karolinska Institutet (2012). *Nobel Prize in Physiology or Medicine 2012* — Gurdon & Yamanaka.
