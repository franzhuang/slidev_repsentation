---
theme: default
title: 高雄律師關於AI的實務觀察 / 高雄の弁護士によるAIの実務観察
colorSchema: light
transition: crisp-fade
mdc: true
---

<div class="slide-card">
  <div class="split-2">
    <div>
      <span class="eyebrow">Legal Practice × Artificial Intelligence</span>
      <h1 class="hero-title">
        <span class="zh">高雄律師關於 AI 的實務觀察</span>
        <span class="ja">高雄の弁護士による AI の実務観察</span>
      </h1>
    </div>
    <div class="illus-box">
      <svg viewBox="0 0 360 320" fill="none" xmlns="http://www.w3.org/2000/svg">
        <circle cx="180" cy="160" r="125" fill="#EEF2FF"/>
        <circle cx="180" cy="160" r="95" stroke="#C7D2FE" stroke-width="2" stroke-dasharray="6 6"/>
        <rect x="172" y="88" width="16" height="156" rx="8" fill="#4F46E5"/>
        <rect x="128" y="236" width="104" height="18" rx="9" fill="#312E81"/>
        <rect x="82" y="100" width="196" height="10" rx="5" fill="#4F46E5"/>
        <circle cx="180" cy="105" r="12" fill="#FFFFFF" stroke="#4F46E5" stroke-width="5"/>
        <path d="M104 110 L82 178 H126 L104 110Z" stroke="#6366F1" stroke-width="3" fill="#FFFFFF" fill-opacity="0.7"/>
        <path d="M74 178 C74 196 134 196 134 178 Z" fill="#4F46E5"/>
        <path d="M256 110 L234 178 H278 L256 110Z" stroke="#0D9488" stroke-width="3" fill="#FFFFFF" fill-opacity="0.7"/>
        <path d="M226 178 C226 196 286 196 286 178 Z" fill="#0D9488"/>
        <circle cx="256" cy="152" r="10" fill="#14B8A6"/>
        <circle cx="90" cy="70" r="8" fill="#F59E0B"/>
        <circle cx="275" cy="72" r="11" fill="#818CF8"/>
        <path d="M98 70 L172 95 M264 74 L188 95" stroke="#94A3B8" stroke-width="2" stroke-dasharray="4 4"/>
      </svg>
    </div>
  </div>
</div>

---

<div class="slide-card">
  <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
    <span class="eyebrow" style="margin-bottom:0;">
      <span class="zh">AI 浪潮的起點</span>
      <span class="ja">AIブームの幕開け</span>
    </span>
    <span style="font-size:0.85rem; color:var(--text-light); font-weight:600;">Andrej Karpathy · OpenAI / ChatGPT</span>
  </div>
  <KarpathyPhoto />
</div>

---

<div class="slide-card">
  <span class="eyebrow">Market Landscape</span>
  <h2 class="slide-title">
    <span class="zh">法律科技業者競爭白熱化</span>
    <span class="ja">リーガルテック企業の競争が激化</span>
  </h2>
  <div class="split-2">
    <div style="display:flex; flex-direction:column; gap:14px;">
      <div class="card-white">
        <div class="card-title">
          <span style="color:var(--primary);">01</span>
          <span class="zh">工具百花齊放</span>
          <span class="ja">ツールの百花繚乱</span>
        </div>
        <p class="card-desc">
          <span class="zh">從檢索、摘要、契約審閱到自動化書狀生成，海內外 LegalTech 與通用型 AI 平台正面交鋒。</span>
          <span class="ja">リサーチ、要約、契約書レビューから書面の自動生成まで、国内外のリーガルテックと汎用AIプラットフォームが正面から競合している。</span>
        </p>
      </div>
      <div class="card-white">
        <div class="card-title">
          <span style="color:var(--teal);">02</span>
          <span class="zh">門檻降低、迭代加速</span>
          <span class="ja">参入障壁の低下と高速なアップデート</span>
        </div>
        <p class="card-desc">
          <span class="zh">底層大模型能力快速外溢，產品差異化從「有沒有 AI」轉向「是否真正貼合實務工作流」。</span>
          <span class="ja">基盤モデルの性能が急速に波及し、製品の差別化は「AIの有無」から「実務のワークフローに真に適合しているか」へと移行している。</span>
        </p>
      </div>
    </div>
    <div class="illus-box" style="background: linear-gradient(135deg, #FFFBEB 0%, #EEF2FF 100%);">
      <svg viewBox="0 0 340 280" fill="none" xmlns="http://www.w3.org/2000/svg">
        <rect x="28" y="34" width="284" height="212" rx="18" fill="#FFFFFF" stroke="#E2E8F0" stroke-width="2"/>
        <line x1="56" y1="205" x2="284" y2="205" stroke="#CBD5E1" stroke-width="2"/>
        <line x1="56" y1="160" x2="284" y2="160" stroke="#F1F5F9" stroke-width="2"/>
        <line x1="56" y1="115" x2="284" y2="115" stroke="#F1F5F9" stroke-width="2"/>
        <line x1="56" y1="70" x2="284" y2="70" stroke="#F1F5F9" stroke-width="2"/>
        <rect x="74" y="155" width="28" height="50" rx="6" fill="#C7D2FE"/>
        <rect x="122" y="130" width="28" height="75" rx="6" fill="#818CF8"/>
        <rect x="170" y="102" width="28" height="103" rx="6" fill="#4F46E5"/>
        <rect x="218" y="68" width="28" height="137" rx="6" fill="#0D9488"/>
        <path d="M72 150 L136 122 L184 94 L256 54" stroke="#F59E0B" stroke-width="4" stroke-linecap="round"/>
        <path d="M242 52 L258 53 L253 68" stroke="#F59E0B" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
        <circle cx="256" cy="54" r="7" fill="#F59E0B"/>
      </svg>
    </div>
  </div>
</div>

---

<div class="slide-card">
  <span class="eyebrow">Client Behavior</span>
  <h2 class="slide-title">
    <span class="zh">客戶如何用 AI</span>
    <span class="ja">依頼者は AI をどう使っているか</span>
  </h2>
  <div class="split-equal">
    <div class="card" style="background: linear-gradient(180deg, #F5F7FF 0%, #FFFFFF 100%);">
      <div style="display:flex; justify-content:space-between; align-items:center;">
        <div class="card-title" style="color:var(--primary);">
          <span class="zh">個人客戶的用法</span>
          <span class="ja">個人依頼者の活用法</span>
        </div>
        <svg width="36" height="36" viewBox="0 0 48 48" fill="none">
          <circle cx="24" cy="24" r="24" fill="#EEF2FF"/>
          <circle cx="24" cy="18" r="6" fill="#4F46E5"/>
          <path d="M13 35C13 29.5 17.5 26 24 26C30.5 26 35 29.5 35 35" stroke="#4F46E5" stroke-width="3.5" stroke-linecap="round"/>
        </svg>
      </div>
      <ul class="step-list">
        <li><span class="step-num">1</span><span class="zh">先讓 AI 為自己分析案情。</span><span class="ja">まず AI に自分の事案を分析させる。</span></li>
        <li><span class="step-num">2</span><span class="zh">拿著 AI 分析的法律見解，詢問律師。</span><span class="ja">AI が分析した法的見解を持って、弁護士に相談する。</span></li>
        <li><span class="step-num">3</span><span class="zh">拿著 AI 生成的資料，給律師看。</span><span class="ja">AI が生成した資料を弁護士に見せる。</span></li>
        <li><span class="step-num">4</span><span class="zh">用 AI 生成狀紙，自己打訴訟。</span><span class="ja">AI で訴状や書面を作成し、本人訴訟を行う。</span></li>
      </ul>
    </div>
    <div class="card" style="background: linear-gradient(180deg, #F0FDFA 0%, #FFFFFF 100%); justify-content:space-between;">
      <div>
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
          <div class="card-title" style="color:var(--teal);">
            <span class="zh">公司客戶的用法</span>
            <span class="ja">法人クライアントの活用法</span>
          </div>
          <svg width="36" height="36" viewBox="0 0 48 48" fill="none">
            <circle cx="24" cy="24" r="24" fill="#CCFBF1"/>
            <rect x="14" y="14" width="20" height="22" rx="3" stroke="#0D9488" stroke-width="3"/>
            <path d="M20 20H28M20 26H28M20 32H24" stroke="#0D9488" stroke-width="2.5" stroke-linecap="round"/>
          </svg>
        </div>
        <p class="card-desc" style="font-size:1rem; color:var(--text-main); line-height:1.8;">
          <span class="zh">公司常常會有自己的法務，法務的邏輯和律師比較像，<strong>多半用作輔助工具</strong>。</span>
          <span class="ja">企業には自社の法務部門があることが多く、法務の思考ロジックは弁護士に近いため、<strong>主に補助ツールとして活用している</strong>。</span>
        </p>
      </div>
    </div>
  </div>
</div>

---

<div class="slide-card">
  <span class="eyebrow">Lawyer Workflow</span>
  <h2 class="slide-title">
    <span class="zh">高雄律師如何用 AI</span>
    <span class="ja">高雄の弁護士は AI をどう使っているか</span>
  </h2>
  <div class="grid-3">
    <div class="card">
      <div style="background:#EEF2FF; border-radius:14px; padding:16px; width:fit-content;">
        <svg width="40" height="40" viewBox="0 0 48 48" fill="none">
          <circle cx="21" cy="21" r="11" stroke="#4F46E5" stroke-width="3.5"/>
          <path d="M30 30L39 39" stroke="#4F46E5" stroke-width="4" stroke-linecap="round"/>
          <path d="M17 21H25M21 17V25" stroke="#818CF8" stroke-width="2.5" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="card-title">
        <span class="zh">分析資料</span>
        <span class="ja">資料の分析</span>
      </div>
    </div>
    <div class="card">
      <div style="background:#F0FDFA; border-radius:14px; padding:16px; width:fit-content;">
        <svg width="40" height="40" viewBox="0 0 48 48" fill="none">
          <rect x="11" y="8" width="26" height="32" rx="4" stroke="#0D9488" stroke-width="3.5"/>
          <path d="M17 17H31M17 24H31M17 31H24" stroke="#14B8A6" stroke-width="3" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="card-title">
        <span class="zh">生成資料</span>
        <span class="ja">資料・書面の生成</span>
      </div>
    </div>
    <div class="card" style="background: linear-gradient(180deg, #FFFBEB 0%, #FFFFFF 100%); border-color: rgba(217, 119, 6, 0.35);">
      <div style="background:#FEF3C7; border-radius:14px; padding:16px; width:fit-content;">
        <svg width="40" height="40" viewBox="0 0 48 48" fill="none">
          <rect x="12" y="14" width="24" height="20" rx="6" stroke="#D97706" stroke-width="3.5"/>
          <circle cx="19" cy="24" r="2.5" fill="#D97706"/>
          <circle cx="29" cy="24" r="2.5" fill="#D97706"/>
          <path d="M24 8V14M8 24H12M36 24H40" stroke="#F59E0B" stroke-width="3" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="card-title">
        <span class="zh">AI Agents 處理事務</span>
        <span class="ja">AIエージェントによる業務処理</span>
      </div>
    </div>
  </div>
</div>

---

<div class="slide-card">
  <span class="eyebrow" style="color:var(--rose); background:var(--rose-soft);">Risks & Ethics</span>
  <h2 class="slide-title">
    <span class="zh">使用 AI 時，律師最大的疑慮</span>
    <span class="ja">AI 利用における弁護士の最大の懸念</span>
  </h2>
  <div class="split-2" style="grid-template-columns: 0.78fr 1.22fr;">
    <div class="illus-box" style="background: linear-gradient(135deg, #FFF1F2 0%, #FFFBEB 100%); border-color: rgba(251, 113, 133, 0.3);">
      <svg viewBox="0 0 300 280" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M150 36L242 74V142C242 200 202 240 150 258C98 240 58 200 58 142V74L150 36Z" fill="#FFFFFF" stroke="#E11D48" stroke-width="6"/>
        <path d="M150 56L224 87V141C224 188 192 221 150 236C108 221 76 188 76 141V87L150 56Z" fill="#FFF1F2"/>
        <rect x="122" y="136" width="56" height="44" rx="10" fill="#E11D48"/>
        <path d="M134 136V122C134 113 141 106 150 106C159 106 166 113 166 122V136" stroke="#E11D48" stroke-width="7" stroke-linecap="round"/>
        <circle cx="150" cy="155" r="5" fill="#FFFFFF"/>
        <rect x="148" y="158" width="4" height="10" rx="2" fill="#FFFFFF"/>
      </svg>
    </div>
    <div class="concern-stack">
      <div class="concern-item">
        <h4>
          <span class="zh">保密義務</span>
          <span class="ja">守秘義務</span>
        </h4>
      </div>
      <div class="concern-item amber">
        <h4>
          <span class="zh">AI 幻覺</span>
          <span class="ja">AI のハルシネーション（幻覚）</span>
        </h4>
      </div>
      <div class="concern-item indigo">
        <h4>
          <span class="zh">當事人期待用 AI 生成狀紙嗎？</span>
          <span class="ja">依頼者は AI による書面作成を望んでいるのか？</span>
        </h4>
      </div>
    </div>
  </div>
</div>

---

<div class="slide-card">
  <span class="eyebrow">Paradigm Shift</span>
  <h2 class="slide-title">
    <span class="zh">AI 典範轉移飛快</span>
    <span class="ja">AI のパラダイムシフトは極めて速い</span>
  </h2>
  <div class="grid-4">
    <div class="stage-card">
      <div>
        <span class="stage-badge">Stage 01</span>
        <h3 class="stage-title">
          <span class="zh">提示詞工程</span>
          <span class="ja">プロンプト<br />エンジニアリング</span>
        </h3>
        <div class="stage-en">Prompt Engineering</div>
      </div>
      <svg width="42" height="42" viewBox="0 0 48 48" fill="none">
        <rect width="48" height="48" rx="12" fill="#F1F5F9"/>
        <path d="M14 18L20 24L14 30M24 30H34" stroke="#475569" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </div>
    <div class="stage-card">
      <div>
        <span class="stage-badge">Stage 02</span>
        <h3 class="stage-title">
          <span class="zh">檢索增強生成</span>
          <span class="ja">検索拡張生成</span>
        </h3>
        <div class="stage-en">RAG</div>
      </div>
      <svg width="42" height="42" viewBox="0 0 48 48" fill="none">
        <rect width="48" height="48" rx="12" fill="#EEF2FF"/>
        <ellipse cx="24" cy="16" rx="11" ry="5" stroke="#4F46E5" stroke-width="2.5"/>
        <path d="M13 16V32C13 34.8 18 37 24 37C30 37 35 34.8 35 32V16" stroke="#4F46E5" stroke-width="2.5"/>
        <path d="M13 24C13 26.8 18 29 24 29C30 29 35 26.8 35 24" stroke="#818CF8" stroke-width="2.5"/>
      </svg>
    </div>
    <div class="stage-card">
      <div>
        <span class="stage-badge" style="color:var(--teal); background:var(--teal-soft);">Stage 03</span>
        <h3 class="stage-title">
          <span class="zh">上下文工程</span>
          <span class="ja">コンテキスト<br />エンジニアリング</span>
        </h3>
        <div class="stage-en">Context Engineering</div>
      </div>
      <svg width="42" height="42" viewBox="0 0 48 48" fill="none">
        <rect width="48" height="48" rx="12" fill="#F0FDFA"/>
        <rect x="11" y="13" width="26" height="7" rx="2.5" fill="#14B8A6"/>
        <rect x="11" y="23" width="26" height="7" rx="2.5" fill="#0D9488"/>
        <rect x="11" y="33" width="16" height="5" rx="2.5" fill="#99F6E4"/>
      </svg>
    </div>
    <div class="stage-card highlight">
      <div>
        <span class="stage-badge" style="background:var(--primary); color:#FFFFFF;">Stage 04</span>
        <h3 class="stage-title" style="color:var(--primary);">
          <span class="zh">駕馭工程</span>
          <span class="ja">ハーネス<br />エンジニアリング</span>
        </h3>
        <div class="stage-en">Agent Harness Engineering</div>
      </div>
      <svg width="42" height="42" viewBox="0 0 48 48" fill="none">
        <rect width="48" height="48" rx="12" fill="#4F46E5"/>
        <circle cx="24" cy="24" r="9" stroke="#FFFFFF" stroke-width="3"/>
        <path d="M24 10V15M24 33V38M10 24H15M33 24H38" stroke="#C7D2FE" stroke-width="3" stroke-linecap="round"/>
      </svg>
    </div>
  </div>
</div>

---

<div class="slide-card">
  <div class="split-2">
    <div>
      <span class="eyebrow" style="color:var(--teal); background:var(--teal-soft);">Conclusion</span>
      <h2 class="slide-title" style="margin-bottom:20px;">結論</h2>
      <div style="display:flex; flex-direction:column; gap:14px;">
        <div class="card-white" style="border-left:5px solid var(--primary);">
          <div class="card-title">
            <span class="zh">AI 全面進入司法實務</span>
            <span class="ja">AI の司法実務への全面的な浸透</span>
          </div>
        </div>
        <div class="card-white" style="border-left:5px solid var(--teal);">
          <div class="card-title">
            <span class="zh">快速適應、熟練運用 AI 的能力</span>
            <span class="ja">AI に素早く適応し、使いこなす力</span>
          </div>
        </div>
      </div>
    </div>
    <div class="illus-box" style="background: linear-gradient(135deg, #F0FDFA 0%, #EEF2FF 100%);">
      <svg viewBox="0 0 320 300" fill="none" xmlns="http://www.w3.org/2000/svg">
        <circle cx="160" cy="150" r="110" fill="#FFFFFF" stroke="#C7D2FE" stroke-width="3"/>
        <circle cx="160" cy="150" r="88" stroke="#E2E8F0" stroke-width="2" stroke-dasharray="6 6"/>
        <polygon points="160,72 182,150 160,164 138,150" fill="#4F46E5"/>
        <polygon points="160,228 182,150 160,136 138,150" fill="#14B8A6"/>
        <circle cx="160" cy="150" r="10" fill="#FFFFFF" stroke="#0F172A" stroke-width="4"/>
        <circle cx="160" cy="54" r="5" fill="#F59E0B"/>
        <circle cx="256" cy="150" r="5" fill="#94A3B8"/>
        <circle cx="160" cy="246" r="5" fill="#94A3B8"/>
        <circle cx="64" cy="150" r="5" fill="#94A3B8"/>
      </svg>
    </div>
  </div>
</div>
