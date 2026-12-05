---
theme: default
title: 高雄律師關於AI的實務觀察 / 高雄の弁護士によるAIの実務観察
colorSchema: light
transition: crisp-fade
mdc: true
layout: split
hero: true
---

<span class="eyebrow">Legal Practice × Artificial Intelligence</span>

# <Bi zh="高雄律師關於 AI 的實務觀察" ja="高雄の弁護士による AI の実務観察" />

::right::

<SvgArt name="scales" framed />

---
eyebrowZh: AI 浪潮的起點
eyebrowJa: AIブームの幕開け
meta: Andrej Karpathy · OpenAI / ChatGPT
---

<KarpathyPhoto />

---
eyebrow: Market Landscape
---

## <Bi zh="法律科技業者競爭白熱化" ja="リーガルテック企業の競争が激化" />

<div class="split-2">
  <div class="flex flex-col gap-3.5">
    <InfoCard
      num="01" color="primary"
      zh="工具百花齊放" ja="ツールの百花繚乱"
      desc-zh="從檢索、摘要、契約審閱到自動化書狀生成，海內外 LegalTech 與通用型 AI 平台正面交鋒。"
      desc-ja="リサーチ、要約、契約書レビューから書面の自動生成まで、国内外のリーガルテックと汎用AIプラットフォームが正面から競合している。"
    />
    <InfoCard
      num="02" color="teal"
      zh="門檻降低、迭代加速" ja="参入障壁の低下と高速なアップデート"
      desc-zh="底層大模型能力快速外溢，產品差異化從「有沒有 AI」轉向「是否真正貼合實務工作流」。"
      desc-ja="基盤モデルの性能が急速に波及し、製品の差別化は「AIの有無」から「実務のワークフローに真に適合しているか」へと移行している。"
    />
  </div>
  <SvgArt name="chart" framed tone="amber" />
</div>

---
eyebrow: Client Behavior
---

## <Bi zh="客戶如何用 AI" ja="依頼者は AI をどう使っているか" />

<div class="split-equal">
  <div class="card" style="background: linear-gradient(180deg, #F5F7FF 0%, #FFFFFF 100%);">
    <div class="flex justify-between items-center">
      <div class="card-title" style="color:var(--primary);">
        <Bi zh="個人客戶的用法" ja="個人依頼者の活用法" />
      </div>
      <SvgArt name="user" />
    </div>
    <ul class="step-list">
      <li><span class="step-num">1</span><Bi zh="先讓 AI 為自己分析案情。" ja="まず AI に自分の事案を分析させる。" /></li>
      <li><span class="step-num">2</span><Bi zh="拿著 AI 分析的法律見解，詢問律師。" ja="AI が分析した法的見解を持って、弁護士に相談する。" /></li>
      <li><span class="step-num">3</span><Bi zh="拿著 AI 生成的資料，給律師看。" ja="AI が生成した資料を弁護士に見せる。" /></li>
      <li><span class="step-num">4</span><Bi zh="用 AI 生成狀紙，自己打訴訟。" ja="AI で訴状や書面を作成し、本人訴訟を行う。" /></li>
    </ul>
  </div>

  <div class="card" style="background: linear-gradient(180deg, #F0FDFA 0%, #FFFFFF 100%);">
    <div class="flex justify-between items-center mb-2">
      <div class="card-title" style="color:var(--teal);">
        <Bi zh="公司客戶的用法" ja="法人クライアントの活用法" />
      </div>
      <SvgArt name="building" />
    </div>
    <p class="card-desc" style="font-size:1rem; color:var(--text-main); line-height:1.8;">
      <Bi
        zh="公司常常會有自己的法務，法務的邏輯和律師比較像，<strong>多半用作輔助工具</strong>。"
        ja="企業には自社の法務部門があることが多く、法務の思考ロジックは弁護士に近いため、<strong>主に補助ツールとして活用している</strong>。"
      />
    </p>
  </div>
</div>

---
eyebrow: Lawyer Workflow
---

## <Bi zh="高雄律師如何用 AI" ja="高雄の弁護士は AI をどう使っているか" />

<div class="grid-3">
  <WorkflowCard icon="search" tone="primary" zh="分析資料" ja="資料の分析" />
  <WorkflowCard icon="doc" tone="teal" zh="生成資料" ja="資料・書面の生成" />
  <WorkflowCard icon="agent" tone="amber" zh="AI Agents 處理事務" ja="AIエージェントによる業務処理" />
</div>

---
eyebrow: Risks & Ethics
eyebrowTone: rose
---

## <Bi zh="使用 AI 時，律師最大的疑慮" ja="AI 利用における弁護士の最大の懸念" />

<div class="split-2" style="grid-template-columns: 0.78fr 1.22fr;">
  <SvgArt name="shield" framed tone="rose" />
  <div class="concern-stack">
    <div class="concern-item"><h4><Bi zh="保密義務" ja="守秘義務" /></h4></div>
    <div class="concern-item amber"><h4><Bi zh="AI 幻覺" ja="AI のハルシネーション（幻覚）" /></h4></div>
    <div class="concern-item indigo"><h4><Bi zh="當事人期待用 AI 生成狀紙嗎？" ja="依頼者は AI による書面作成を望んでいるのか？" /></h4></div>
  </div>
</div>

---
eyebrow: Paradigm Shift
---

## <Bi zh="AI 典範轉移飛快" ja="AI のパラダイムシフトは極めて速い" />

<div class="grid-4">
  <StageCard stage="Stage 01" icon="prompt" zh="提示詞工程" ja="プロンプト<br />エンジニアリング" en="Prompt Engineering" />
  <StageCard stage="Stage 02" icon="rag" zh="檢索增強生成" ja="検索拡張生成" en="RAG" />
  <StageCard stage="Stage 03" icon="context" tone="teal" zh="上下文工程" ja="コンテキスト<br />エンジニアリング" en="Context Engineering" />
  <StageCard stage="Stage 04" icon="harness" tone="highlight" zh="駕馭工程" ja="ハーネス<br />エンジニアリング" en="Agent Harness Engineering" />
</div>

---
layout: split
---

<span class="eyebrow eyebrow-teal">Conclusion</span>

## 結論

<div class="flex flex-col gap-3.5">
  <InfoCard accent="primary" zh="AI 全面進入司法實務" ja="AI の司法実務への全面的な浸透" />
  <InfoCard accent="teal" zh="快速適應、熟練運用 AI 的能力" ja="AI に素早く適応し、使いこなす力" />
</div>

::right::

<SvgArt name="compass" framed tone="teal" />
