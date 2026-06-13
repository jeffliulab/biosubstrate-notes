# Induced Pluripotent Stem Cells (iPSC) — "Reprogramming" Adult Cells Back into Stem Cells

> *In 2006 Takahashi and Yamanaka used just four transcription factors to revert adult fibroblasts into pluripotent stem cells. This work (Nobel 2012) made "growing neurons from a scrap of skin" real — the starting point for the biological substrate of brain-like intelligence.*
>
> **Difficulty**: Intermediate
> **Prerequisites**: [Stem Cell Biology (index)](index.md), [Introduction](../00_Foundations/index.md)
> **Further reading**: [Neural Differentiation](../03_Differentiation/index.md), [Generating Brain Organoids](../04_Organoids/index.md)

---

## 1. Intuition: Rewinding an "Already Committed" Cell Back to Factory Settings

Picture development as a ball rolling down "Waddington's epigenetic landscape": the zygote sits at the summit (totipotent), and as it differentiates it rolls into ever-deeper valleys (skin cells, neurons…), seemingly never to return. For decades, differentiation was assumed to be one-way.

**The shock of iPSC: forcing open just a few "master switch" genes pushes the ball back up the hill.** A skin cell can thus be "rewound" into a pluripotent stem cell, then re-differentiated into neurons, cardiomyocytes, hepatocytes — almost any cell type.

---

## 2. Formal Definition

An **induced Pluripotent Stem Cell (iPSC)** is a **pluripotent** stem cell artificially induced from an adult somatic cell by **forced expression of a set of reprogramming transcription factors** — i.e., it self-renews and can differentiate into all cell types of the three germ layers (ecto-, meso-, endoderm).

The classic **Yamanaka four factors (OSKM)** are:

$$
\text{OSKM} = \{\,\textbf{O}ct3/4,\;\textbf{S}ox2,\;\textbf{K}lf4,\;\textbf{c-M}yc\,\}
$$

Oct3/4 and Sox2 are master regulators of the core pluripotency network; Klf4 and c-Myc assist in raising reprogramming efficiency. Reprogramming is a low-probability stochastic event — classic retroviral methods typically achieve $\lesssim 0.1\%$ efficiency.

---

## 3. History & Motivation

- **1962**: Gurdon's somatic-cell nuclear transfer in frogs showed that the nucleus of a differentiated cell retains the full genome — differentiation loses no information.
- **2006**: Kazutoshi Takahashi and Shinya Yamanaka reported in *Cell* (126:663–676) that, screening 4 out of 24 candidate genes and delivering them by retrovirus into **mouse** fibroblasts, they could induce iPSCs.
- **2007**: Human iPSCs arrived (Takahashi et al., *Cell* 131:861–872; and Yu et al. using OCT4/SOX2/NANOG/LIN28).
- **2012**: Yamanaka shared the Nobel Prize in Physiology or Medicine with Gurdon.

The motivation is direct and far-reaching: embryonic stem cells (ESCs) are ethically contested and cannot be patient-specific, whereas iPSCs can be obtained from anyone's skin/blood, **sidestepping ethical concerns while matching the donor's genotype** — crucial for disease modeling, drug screening, and (the focus of this site) growing living neural tissue.

---

## 4. Mechanism & Workflow of Reprogramming

### 4.1 The Path from Somatic Cell to iPSC

<div class="diagram">
<svg viewBox="0 0 760 220" xmlns="http://www.w3.org/2000/svg" font-family="Georgia, serif">
  <circle cx="90" cy="110" r="40" fill="var(--dia-bg-card, #fff)" stroke="var(--dia-stroke, #1a1612)" stroke-width="1.5"/>
  <text x="90" y="106" text-anchor="middle" font-size="12" fill="var(--dia-stroke, #1a1612)">somatic</text>
  <text x="90" y="124" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">skin/blood</text>
  <line x1="138" y1="110" x2="300" y2="110" stroke="var(--dia-accent, #c4673a)" stroke-width="1.5" marker-end="url(#b)"/>
  <text x="219" y="96" text-anchor="middle" font-size="13" fill="var(--dia-accent, #c4673a)" font-weight="bold">deliver OSKM</text>
  <text x="219" y="130" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">~2–3 wk, stochastic, low yield</text>
  <circle cx="360" cy="110" r="42" fill="var(--dia-accent-soft, rgba(196,103,58,.10))" stroke="var(--dia-accent, #c4673a)" stroke-width="1.5"/>
  <text x="360" y="106" text-anchor="middle" font-size="13" fill="var(--dia-accent, #c4673a)" font-weight="bold">iPSC</text>
  <text x="360" y="124" text-anchor="middle" font-size="11" fill="var(--dia-stroke-soft, #6b5f4e)">pluripotent</text>
  <line x1="404" y1="92" x2="560" y2="50" stroke="var(--dia-green, #4a6741)" stroke-width="1.3" marker-end="url(#c)"/>
  <line x1="406" y1="110" x2="560" y2="110" stroke="var(--dia-green, #4a6741)" stroke-width="1.3" marker-end="url(#c)"/>
  <line x1="404" y1="128" x2="560" y2="170" stroke="var(--dia-green, #4a6741)" stroke-width="1.3" marker-end="url(#c)"/>
  <text x="640" y="54" text-anchor="middle" font-size="12" fill="var(--dia-green, #4a6741)">neurons / organoids</text>
  <text x="638" y="114" text-anchor="middle" font-size="12" fill="var(--dia-stroke-soft, #6b5f4e)">cardiomyocytes</text>
  <text x="632" y="174" text-anchor="middle" font-size="12" fill="var(--dia-stroke-soft, #6b5f4e)">hepatocytes …</text>
  <defs>
    <marker id="b" markerWidth="9" markerHeight="9" refX="5" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 z" fill="var(--dia-accent, #c4673a)"/></marker>
    <marker id="c" markerWidth="9" markerHeight="9" refX="5" refY="4.5" orient="auto"><path d="M0,0 L9,4.5 L0,9 z" fill="var(--dia-green, #4a6741)"/></marker>
  </defs>
</svg>
</div>
<p class="figure-caption">Figure 1 — iPSC reprogramming: four factors rewind an adult cell to a pluripotent state, which then differentiates into any cell type (including the neurons this site cares about).</p>

### 4.2 What Reprogramming Does at the Molecular Level

As transcription factors, OSKM reactivate the endogenous pluripotency network (the Oct4–Sox2–Nanog core circuit) while erasing somatic epigenetic memory (DNA methylation and histone-mark rearrangement). It is a **stochastic, staged, low-efficiency** process: most cells stall at "partial reprogramming," and only a few reach a stable pluripotent state.

### 4.3 Evolution of Delivery Methods (Increasingly Safe)

| Method | Genome-integrating? | Notes |
|---|---|---|
| Retrovirus / lentivirus (classic) | Yes | Decent yield, but insertional mutagenesis and tumor risk |
| Sendai virus | No | RNA virus, does not enter the nucleus; a mainstream choice |
| Episomal plasmids | No | Virus-free, clinic-friendly |
| Synthetic mRNA / protein | No | Footprint-free, but needs repeated transfection |
| Small molecules | No | Chemical reprogramming, a frontier direction |

---

## 5. Worked Example: A Typical "Skin → Neuron" Route

1. **Source**: take fibroblasts (or peripheral blood mononuclear cells) from a donor.
2. **Reprogram**: deliver OSKM via Sendai virus, plate on feeders/Matrigel, and pick ESC-like colonies after ~2–3 weeks.
3. **Verify pluripotency**: assay NANOG/OCT4/SSEA4 markers; confirm with teratoma or tri-lineage differentiation.
4. **Directed differentiation**: push iPSCs toward neuroectoderm with dual-SMAD inhibition → neural progenitors → mature neurons (see [Neural Differentiation](../03_Differentiation/index.md)).
5. **Use**: these patient-specific neurons enable disease models and drug screens, or can be grown into [brain organoids](../04_Organoids/index.md) and even [in-vitro neuronal networks](/notes/wetware/01_Neuron_Networks_InVitro/Overview) for wetware computing.

---

## 6. Common Pitfalls

> **Pitfall 1: c-Myc's tumorigenicity.** c-Myc is a proto-oncogene; early iPSCs had high tumor rates. Later Myc-free protocols and non-integrating delivery reduce the risk.
>
> **Pitfall 2: mistaking "partial reprogramming" for iPSC.** Looking like an ESC is not enough — markers plus functional (tri-lineage) validation are required.
>
> **Pitfall 3: ignoring "epigenetic memory" and line-to-line variation.** Early iPSCs often retain donor epigenetic traces, and different lines have different differentiation propensities — choose lines and control batches.
>
> **Pitfall 4: equating iPSCs and ESCs.** They are highly similar but not identical (differences in genomic stability, epigenetic state, differentiation bias).

---

## 8. Related Concepts

- **Prerequisite**: [Stem Cell Biology (index)](index.md) — iPSCs are "induced" pluripotent cells, alongside ESCs and NSCs.
- **Next**: [Neural Differentiation](../03_Differentiation/index.md) — how to turn an iPSC into a neuron.
- **Lateral**: [Cell Culture Techniques](../02_Cell_Culture/index.md) — reprogramming and maintaining iPSCs depend on rigorous, sterile culture.
- **Cross-pillar (wetware)**: [In-Vitro Neuronal Networks](/notes/wetware/01_Neuron_Networks_InVitro/Overview) — iPSC-derived neurons are one cell source for DishBrain-like systems.
- **Cross-pillar (neuroscience)**: [The Neuron](/notes/neuroscience/02_Cellular_Molecular/Neuron) — a functional neuron is one endpoint of reprogramming.

---

## References

1. Takahashi, K., & Yamanaka, S. (2006). *Induction of Pluripotent Stem Cells from Mouse Embryonic and Adult Fibroblast Cultures by Defined Factors*. Cell, 126(4), 663–676.
2. Takahashi, K., et al. (2007). *Induction of Pluripotent Stem Cells from Adult Human Fibroblasts by Defined Factors*. Cell, 131(5), 861–872.
3. Yu, J., et al. (2007). *Induced Pluripotent Stem Cell Lines Derived from Human Somatic Cells*. Science, 318(5858), 1917–1920.
4. The Nobel Assembly at Karolinska Institutet (2012). *Nobel Prize in Physiology or Medicine 2012* — Gurdon & Yamanaka.
