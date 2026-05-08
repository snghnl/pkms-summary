---
# try also 'default' to start simple
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
# some information about your slides (markdown enabled)
title: Summary Engine For PKMS
info: For Pything Seminar
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 20min
hideInToc: true
---

# Summary Engine For PKMS


---

<Toc columns="2"/>

---

# PKMS (Personal Knowledge Management System)


<div class="grid grid-cols-4 gap-4 mt-40">
    <div class="flex flex-col items-center">
        <img src="/images/notes.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Notes</p>
    </div>
    <div class="flex flex-col items-center">
        <img src="/images/obsidian.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Obsidian</p>
    </div>
    <div class="flex flex-col items-center">
    <img src="/images/notion.png" class="h-30 object-contain rounded shadow" />
    <p class="mt-2 text-sm opacity-80">Notion</p>
    </div>
    <div class="flex flex-col items-center">
        <img src="/images/google-docs.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Google docs</p>
    </div>
</div>

---

# Summary?

<img src="/images/abstract.png" class="w-150 mx-auto" />



---


# 기존 PKMS의 특징과 한계

| PKMS | 특징 (Pros) | 단점 (Cons) |
| :--- | :--- | :--- |
| **Apple Notes** | 생태계 연동, 빠른 메모 | 단순한 조직화, 파편화된 정보 |
| **Google Docs** | 실시간 협업, 범용성 | 개인 지식 관리용으로는 부적합 |
| **Notion** | DB 기반, 협업/공유 | 온라인 의존, 느린 속도, 무거움 |
| **Obsidian** | 로컬/보안, 자유로운 연결 | 높은 진입장벽, 복잡한 설정 |

---

# 나의 PKMS 여정

notion → obsidian → zed


1. notion → obsidian: 
2. obsidian → zed


---

# True PKMS


1. Input
2. Vault
3. Output


<div>
    <img src="/diagrams/true-pkms.png" class="w-100 mx-auto">
</div>





---

## 기존 PKMS의 움직임: Notion

<div class="grid grid-cols-2 gap-4 mt-40">
    <div class="flex flex-col items-center">
        <img src="/images/notion-web-clipper.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Notion Web Clipper</p>
    </div>
    <div class="flex flex-col items-center">
        <img src="/images/notion-ai.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Notion AI</p>
    </div>
</div>



---


## 기존 PKMS의 움직임: Obsidian

<div class="grid grid-cols-2 gap-4 mt-40">
    <div class="flex flex-col items-center">
        <img src="/images/obsidian-web-clipper.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Obsidian Web Clipper</p>
    </div>
    <div class="flex flex-col items-center">
        <img src="/images/llm-wiki.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Karpathy Wiki</p>
    </div>
</div>



---






# ADR

- 느린 속도 → GPUI 기반 빠른 속도
- 기존의 Vault Architecture → Input, Vault, Output Architecture
- Web Clipper → Summary Engine
- 무의미한 Graph → RAG 기반 Output 생성 Architecture 
- AI Native


---



# Phase 1. Summary



---

## 좋은 요약

1. Coverage (범위)
2. Representative (대표성, 퀄리티)
3. Reliability (신뢰 가능성)



---


### Coverage

![](/diagrams/coverage.png)

---


### Representative

![](/diagrams/reprentativeness.png)


---


### Reliability

![](/diagrams/reliability.png)


---



# 기존의 요약 SaaS

<div class="grid grid-cols-4 gap-4 mt-40">
    <div class="flex flex-col items-center">
        <img src="/images/notebooklm.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Notebooklm</p>
    </div>
    <div class="flex flex-col items-center">
        <img src="/images/lilys.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Lilys AI</p>
    </div>
    <div class="flex flex-col items-center">
    <img src="/images/livewiki.png" class="h-30 object-contain rounded shadow" />
    <p class="mt-2 text-sm opacity-80">LiveWiki</p>
    </div>
    <div class="flex flex-col items-center">
        <img src="/images/moonlight.png" class="h-30 object-contain rounded shadow" />
        <p class="mt-2 text-sm opacity-80">Moonlight</p>
    </div>
</div>


---

# AgenticSum
<div class="flex flex-col items-center">
    <img src="/diagrams/agenticsum.png" class="w-150 mx-auto" />
    <a class="mt-2 text-sm opacity-80" href="https://arxiv.org/abs/2602.20040" target="_blank">AgenticSum: An Agentic Inference-Time Framework for Faithful Clinical Text Summarization</a>
 </div>


---

# Epitome (ɪˈpɪt̬·ə·mi)


<img src="/diagrams/epitome.png" class="w-150 mx-auto" />



---

## Metric

- Automatic Metrics
- LLM-as-a-Judge




<div class="text-[12px] leading-relaxed">

| 품질 지표 | 측정 목표 | 자동 측정 모델 | 개선 방향 |
|:---|:---|:---|:---|
| **커버리지**<br>(Coverage) | 원본 핵심 내용의 포함 여부<br>(재현율 중심) | BERTScore Recall<br>ROUGE-1/2 Recall | 높을수록 좋음 |
| **대표성**<br>(Representative) | 원본 전체 구간의 균형적 반영<br>(분포 중심) | 청크별 BERTScore Recall | 높을수록 좋음 |
| **신뢰성**<br>(Reliability) | 모든 주장의 원본 근거 유무<br>(정밀도 / 환각 중심) | NLI 수반율 (Entailment) | 수반율↑ 모순율↓ |

</div>





---

## Epitome v1

 Pure AgenticSum with LLM, not attention 

---

## Epitome v2

with Structure Agent

---

## Epitome v3

Visible Reliability

---

## Epitome v4

Summary for Large Documents

how?



---
layout: center
---


# E.O.D
