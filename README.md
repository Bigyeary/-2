```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>跨次元大戰爭：開放式動漫塔防</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Tone.js 合成音效庫（免外部音檔 URL） -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
  <!-- 字型：Inter + 繁體中文 Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@600;700&family=Inter:wght@500;700;900&family=Noto+Sans+TC:wght@500;700;900&display=swap" rel="stylesheet" />

  <style>
    :root {
      color-scheme: dark;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-height: 100dvh;
      overflow-x: hidden;
      font-family: 'Inter', 'Noto Sans TC', system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at 20% 10%, #1e293b 0%, #0f172a 55%, #060913 100%);
      color: #f8fafc;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }
    .font-game {
      font-family: 'Fredoka', 'Inter', 'Noto Sans TC', sans-serif;
      letter-spacing: 0.02em;
    }

    /* 玻璃擬態卡片與遊戲圓角邊框 */
    .glass-card {
      background: linear-gradient(160deg, rgba(30, 41, 59, 0.88), rgba(15, 23, 42, 0.92));
      border: 1.5px solid rgba(148, 163, 184, 0.25);
      border-radius: 18px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.38), inset 0 1px 0 rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(8px);
    }

    /* Roblox 風積木凸點材質背景 */
    .roblox-studs {
      background-image:
        radial-gradient(circle at 50% 42%, rgba(255, 255, 255, 0.14) 0 2.5px, transparent 3px),
        radial-gradient(circle at 50% 56%, rgba(0, 0, 0, 0.24) 0 2.5px, transparent 3.4px);
      background-size: 22px 22px;
    }

    /* 3D 氣泡立體遊戲按鈕 */
    .game-btn {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.35rem;
      font-weight: 900;
      border-radius: 14px;
      border-width: 2px;
      border-style: solid;
      border-bottom-width: 5px;
      color: #ffffff;
      text-shadow: 0 1.5px 2px rgba(0, 0, 0, 0.45);
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.32), inset 0 2px 0 rgba(255, 255, 255, 0.28);
      transition: transform 0.08s ease, filter 0.15s ease, box-shadow 0.15s ease;
      cursor: pointer;
    }
    .game-btn:hover:not(:disabled) { filter: brightness(1.08); }
    .game-btn:active:not(:disabled) {
      transform: translateY(3px);
      border-bottom-width: 2px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.35);
    }
    .game-btn:disabled {
      opacity: 0.48;
      filter: grayscale(0.45);
      cursor: not-allowed;
    }

    .btn-cyan    { background: linear-gradient(180deg, #38bdf8, #0284c7); border-color: #7dd3fc; border-bottom-color: #075985; }
    .btn-red     { background: linear-gradient(180deg, #f87171, #dc2626); border-color: #fca5a5; border-bottom-color: #7f1d1d; }
    .btn-amber   { background: linear-gradient(180deg, #fbbf24, #d97706); border-color: #fde68a; border-bottom-color: #78350f; }
    .btn-emerald { background: linear-gradient(180deg, #34d399, #059669); border-color: #6ee7b7; border-bottom-color: #064e3b; }
    .btn-violet  { background: linear-gradient(180deg, #a78bfa, #6d28d9); border-color: #ddd6fe; border-bottom-color: #4c1d95; }
    .btn-slate   { background: linear-gradient(180deg, #64748b, #334155); border-color: #94a3b8; border-bottom-color: #0f172a; }
    .btn-teal    { background: linear-gradient(180deg, #2dd4bf, #0f766e); border-color: #99f6e4; border-bottom-color: #134e4a; }
    .btn-fuchsia { background: linear-gradient(180deg, #e879f9, #86198f); border-color: #f5d0fe; border-bottom-color: #581c87; }
    .btn-gold    { background: linear-gradient(180deg, #fef08a, #eab308 55%, #ca8a04); border-color: #fef9c3; border-bottom-color: #713f12; color: #1c1302; text-shadow: 0 1px 0 rgba(255,255,255,0.45); }

    /* 特效關鍵影格 */
    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.75) translateY(10px); }
      70% { opacity: 1; transform: scale(1.04) translateY(-2px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    .pop-in { animation: popIn 0.28s cubic-bezier(.22, 1.35, .5, 1) both; }

    @keyframes cannonPulse {
      0%, 100% { box-shadow: 0 0 14px rgba(56, 189, 248, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.4); }
      50% { box-shadow: 0 0 30px rgba(250, 204, 21, 0.95), inset 0 1px 0 rgba(255, 255, 255, 0.7); }
    }
    .cannon-ready { animation: cannonPulse 1.1s ease-in-out infinite; }

    @keyframes skillPulse {
      0%, 100% { box-shadow: 0 0 8px rgba(168, 85, 247, 0.5); transform: translateY(0); }
      50% { box-shadow: 0 0 18px rgba(56, 189, 248, 0.9); transform: translateY(-1px); }
    }
    .skill-ready { animation: skillPulse 1.4s ease-in-out infinite; }

    @keyframes gachaGlow {
      0%, 100% { box-shadow: 0 0 12px rgba(168, 85, 247, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.2); }
      50% { box-shadow: 0 0 28px rgba(56, 189, 248, 0.78), inset 0 1px 0 rgba(255, 255, 255, 0.35); }
    }
    .gacha-glow { animation: gachaGlow 2s ease-in-out infinite; }

    /* Roblox VIP 金色流光特效與徽章 */
    @keyframes vipShimmer {
      0% { background-position: -200% 0; }
      100% { background-position: 200% 0; }
    }
    @keyframes vipGlow {
      0%, 100% { box-shadow: 0 0 14px rgba(250, 204, 21, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.35); }
      50% { box-shadow: 0 0 30px rgba(250, 204, 21, 0.85), inset 0 1px 0 rgba(255, 255, 255, 0.55); }
    }
    .vip-card-glow { animation: vipGlow 2.2s ease-in-out infinite; border-color: #fde047 !important; }
    .vip-badge {
      background: linear-gradient(110deg, #ca8a04 10%, #fef08a 42%, #eab308 58%, #f59e0b 90%);
      background-size: 200% 100%;
      animation: vipShimmer 2.8s linear infinite;
      color: #1c1302;
      border: 1px solid #fef9c3;
      text-shadow: 0 1px 0 rgba(255, 255, 255, 0.5);
    }

    /* 領域展開電影上下黑邊演出 */
    @keyframes cutinSlide {
      0% { opacity: 0; transform: scale(1.06); }
      15% { opacity: 1; transform: scale(1); }
      82% { opacity: 1; transform: scale(1); }
      100% { opacity: 0; transform: scale(0.96); }
    }
    .domain-cutin-anim { animation: cutinSlide 1.85s ease-out both; }

    /* 美化捲軸 */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: rgba(15, 23, 42, 0.45); border-radius: 99px; }
    ::-webkit-scrollbar-thumb { background: rgba(100, 116, 139, 0.65); border-radius: 99px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(56, 189, 248, 0.8); }
  </style>
</head>
<body class="flex flex-col">

  <!-- 共用頂部資源 HUD（標題頁與戰鬥頁隱藏） -->
  <header id="topHud" class="hidden sticky top-0 z-30 w-full px-3 py-2 bg-slate-950/90 border-b border-slate-700/70 backdrop-blur-md">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-1.5 sm:gap-2">
        <button id="hudHomeBtn" class="game-btn btn-slate px-2.5 sm:px-3 py-1.5 text-xs sm:text-sm whitespace-nowrap">🏠 大廳</button>
        <button id="hudDbBtn" class="game-btn btn-teal px-2.5 sm:px-3 py-1.5 text-xs sm:text-sm whitespace-nowrap">📦 資料庫/新增</button>
        <button id="hudPassBtn" class="game-btn btn-gold px-2.5 sm:px-3 py-1.5 text-xs sm:text-sm whitespace-nowrap">👑 VIP / 通行證</button>
      </div>
      <div id="hudStats" class="flex flex-wrap items-center justify-center gap-1.5 text-[11px] sm:text-sm font-bold"></div>
      <button id="hudAudioBtn" class="game-btn btn-slate px-2.5 py-1.5 text-xs sm:text-sm">🔊</button>
    </div>
  </header>

  <!-- 主要介面容器（標題 / 大廳 / 地圖 / 編成 / 圖鑑 / 轉蛋 / 商店 / 任務 / 通行證 / 資料庫） -->
  <main id="appContainer" class="flex-1 w-full max-w-7xl mx-auto p-3 sm:p-5 flex flex-col"></main>

  <!-- 全螢幕滿版戰鬥畫面（100dvh 防止手機底部被工具列遮住） -->
  <section id="battleSection" class="hidden fixed inset-0 z-40 flex-col w-full bg-slate-950 overflow-hidden" style="height: 100dvh;">
    <!-- 戰鬥頂部資訊列 -->
    <div class="shrink-0 flex flex-wrap items-center justify-between gap-1.5 px-2 sm:px-3 py-1.5 bg-slate-950/95 border-b border-slate-700/80 roblox-studs">
      <div class="flex items-center gap-2 min-w-0">
        <button id="battleRetreatBtn" class="game-btn btn-slate px-2.5 py-1 text-xs sm:text-sm shrink-0">↩ 撤退</button>
        <span id="battleStageTitle" class="text-xs sm:text-sm font-black text-sky-300 truncate">關卡名稱</span>
      </div>
      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <div id="battleMoneyBadge" class="px-2.5 py-1 rounded-xl bg-amber-950/80 border border-amber-400/60 text-amber-200 font-game text-xs sm:text-sm">$260 / 800</div>
        <button id="battleAutoBtn" class="game-btn btn-slate px-2 sm:px-2.5 py-1 text-[11px] sm:text-xs whitespace-nowrap">🔒 自動</button>
        <button id="battleSpeedBtn" class="game-btn btn-cyan px-2.5 py-1 text-xs sm:text-sm">1x</button>
        <button id="battlePauseBtn" class="game-btn btn-amber px-2.5 py-1 text-xs sm:text-sm">暫停</button>
        <button id="battleAudioBtn" class="game-btn btn-slate px-2 py-1 text-xs sm:text-sm">🔊</button>
      </div>
    </div>

    <!-- 戰鬥主畫布區塊（完全滿版，無上下空白與右側裁切） -->
    <div id="battleCanvasWrap" class="relative flex-1 min-h-0 w-full overflow-hidden bg-slate-900">
      <canvas id="battleCanvas" class="w-full h-full block touch-none"></canvas>

      <!-- 手機直向友好：左右據點血量固定角標 -->
      <div class="pointer-events-none absolute top-2 left-2 px-2.5 py-1 rounded-full bg-rose-950/85 border border-rose-400/70 text-rose-100 text-[11px] sm:text-xs font-black shadow-lg">
        敵 <span id="enemyBaseHpText">1800</span>
      </div>
      <div class="pointer-events-none absolute top-2 right-2 px-2.5 py-1 rounded-full bg-sky-950/85 border border-sky-400/70 text-sky-100 text-[11px] sm:text-xs font-black shadow-lg">
        我 <span id="playerBaseHpText">2000</span>
      </div>

      <!-- BOSS 降臨橫幅 -->
      <div id="bossBanner" class="hidden pointer-events-none absolute top-11 left-1/2 -translate-x-1/2 px-5 py-2 rounded-2xl bg-gradient-to-r from-red-900 via-rose-700 to-red-900 border-2 border-amber-300 shadow-2xl text-center">
        <div class="text-[10px] font-black tracking-widest text-amber-200 uppercase">Warning · Boss Approaching</div>
        <div id="bossBannerText" class="text-sm sm:text-lg font-black text-white"></div>
      </div>

      <!-- 領域展開進行中狀態條 -->
      <div id="domainStatusPill" class="hidden pointer-events-none absolute top-10 left-1/2 -translate-x-1/2 px-4 py-1 rounded-full bg-slate-950/85 border border-fuchsia-400/80 text-[11px] sm:text-xs font-black text-fuchsia-200 shadow-xl"></div>

      <!-- 領域展開電影上下黑邊過場層 -->
      <div id="domainCutin" class="hidden pointer-events-none absolute inset-0 z-20 flex flex-col justify-between overflow-hidden">
        <div class="w-full h-[14%] bg-black border-b border-white/15"></div>
        <div id="domainCutinMid" class="flex-1 flex flex-col items-center justify-center px-4 text-center">
          <div id="domainCutinSub" class="text-xs sm:text-sm font-black tracking-[0.28em] text-sky-200 drop-shadow uppercase">DOMAIN EXPANSION</div>
          <div id="domainCutinTitle" class="text-3xl sm:text-5xl font-black text-white drop-shadow-[0_4px_18px_rgba(0,0,0,0.95)] mt-1">領域展開</div>
          <div id="domainCutinCaster" class="mt-2 px-4 py-1 rounded-full bg-black/65 border border-white/30 text-xs sm:text-sm font-bold text-amber-200"></div>
        </div>
        <div class="w-full h-[14%] bg-black border-t border-white/15"></div>
      </div>

      <!-- 戰線縮放控制膠囊與小地圖（浮動於畫布底側，支援雙指捏合 / 滑動平移） -->
      <div class="absolute bottom-2 left-1/2 -translate-x-1/2 z-10 flex flex-col items-center gap-1.5 max-w-[96%]">
        <div id="battleMinimapWrap" class="hidden w-[220px] sm:w-[290px] h-5 rounded-full bg-slate-950/80 border border-slate-500/70 relative overflow-hidden cursor-pointer touch-none shadow-lg">
          <canvas id="battleMinimap" class="w-full h-full block"></canvas>
        </div>
        <div class="flex items-center gap-1 px-2 py-1 rounded-full bg-slate-950/82 border border-slate-600/80 backdrop-blur-md shadow-xl">
          <button id="zoomOutBtn" class="game-btn btn-slate w-7 h-7 p-0 text-sm rounded-full" title="縮小">−</button>
          <button id="zoomLabelBtn" class="px-2 py-0.5 rounded-full text-[11px] font-game font-bold text-sky-200 hover:bg-slate-800 whitespace-nowrap" title="點擊切換倍率">1.0x</button>
          <button id="zoomInBtn" class="game-btn btn-cyan w-7 h-7 p-0 text-sm rounded-full" title="放大">＋</button>
          <button id="zoomFitBtn" class="game-btn btn-slate px-2 h-7 text-[10px] rounded-full whitespace-nowrap">全景</button>
          <button id="zoomFollowBtn" class="game-btn btn-emerald px-2 h-7 text-[10px] rounded-full whitespace-nowrap">🎯 跟隨</button>
        </div>
      </div>

      <!-- 戰鬥勝負結算覆蓋層 -->
      <div id="battleResultOverlay" class="hidden absolute inset-0 z-30 flex items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4">
        <div id="battleResultCard" class="glass-card roblox-studs w-full max-w-md p-6 text-center space-y-4"></div>
      </div>
    </div>

    <!-- 角色必殺技 / 領域展開快捷列 -->
    <div id="battleSkillBar" class="shrink-0 flex items-center gap-1.5 px-2 py-1.5 bg-slate-950/92 border-t border-fuchsia-500/35 overflow-x-auto"></div>

    <!-- 底部操作列：產速升級 | 動態召喚列表 | 咒力砲 -->
    <div class="shrink-0 flex items-stretch gap-1.5 sm:gap-2 p-2 bg-slate-950/95 border-t border-slate-700/80 roblox-studs">
      <!-- 錢包產速升級 -->
      <button id="battleWalletBtn" class="game-btn btn-amber shrink-0 w-[86px] sm:w-[116px] flex-col p-1.5 text-center leading-tight">
        <span id="walletLvText" class="text-[11px] sm:text-xs">產速 Lv.1</span>
        <span id="walletCostText" class="text-xs sm:text-sm font-game text-yellow-100">$140</span>
        <span id="walletRateText" class="text-[10px] text-amber-100/90">+48/s</span>
      </button>

      <!-- 動態隊伍角色召喚區（支援橫向捲動） -->
      <div id="battleSummonBar" class="flex-1 min-w-0 flex items-stretch gap-1.5 overflow-x-auto pb-0.5"></div>

      <!-- 咒力砲 -->
      <button id="battleCannonBtn" class="game-btn btn-cyan shrink-0 w-[84px] sm:w-[112px] flex-col p-1.5 overflow-hidden relative" disabled>
        <div id="cannonFillBar" class="absolute bottom-0 left-0 right-0 bg-amber-300/35 transition-all duration-150 pointer-events-none" style="height:0%"></div>
        <span class="relative text-[11px] sm:text-xs font-black">⚡ 咒力砲</span>
        <span id="cannonPctText" class="relative text-xs sm:text-sm font-game">0%</span>
      </button>
    </div>
  </section>

  <!-- 通用 Modal 彈窗（取代 alert / confirm） -->
  <div id="modalBackdrop" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div id="modalContent" class="glass-card roblox-studs w-full max-w-lg max-h-[88dvh] overflow-y-auto p-5 border-sky-400/60 shadow-2xl pop-in"></div>
  </div>

  <!-- 輕量 Toast 通知 -->
  <div id="toastContainer" class="pointer-events-none fixed bottom-20 left-1/2 -translate-x-1/2 z-[60] flex flex-col items-center gap-2 w-[92%] max-w-md"></div>

  <script>
    'use strict';

    /* =========================================================================
     * 1. 核心常數、初始開放式 JSON 資料表 & Game Pass 通行證定義
     * ========================================================================= */
    const ROLE_DEFAULT_SPEED = {
      "炮灰": 92, "肉盾坦": 48, "近戰輸出": 78,
      "遠程輸出": 56, "範圍法師": 50, "控制型": 60, "輔助治療": 58
    };
    const ROLE_ICONS = {
      "炮灰": "⚪", "肉盾坦": "🛡️", "近戰輸出": "⚔️",
      "遠程輸出": "🏹", "範圍法師": "🔮", "控制型": "🌀", "輔助治療": "💚"
    };

    /* Roblox 風格 Game Pass 通行證（全部僅使用遊戲內免費獲得的「咒玉」解鎖） */
    const VIP_KIT_COOLDOWN_MS = 180 * 1000;
    const GAME_PASS_DEFS = [
      {
        id: 'vip',
        name: 'VIP 尊榮通行證',
        shortName: 'VIP',
        icon: '👑',
        price: 600,
        badge: '熱賣 NO.1',
        accent: '#facc15',
        bannerBg: 'linear-gradient(135deg, #713f12, #ca8a04, #facc15)',
        perks: [
          '頂部 HUD 與大廳專屬閃耀 [VIP] 金色稱號',
          '戰鬥中我方所有角色頭頂配戴金色小皇冠（可開關）',
          '通關 XP / 咒玉 / 金幣收益永久 +50%（可疊加）',
          '解鎖 VIP 貴賓室：定期免費領取咒玉・金幣・XP 禮包'
        ]
      },
      {
        id: 'auto_summon',
        name: '自動出兵 Auto Summon',
        shortName: '自動',
        icon: '🤖',
        price: 500,
        badge: '掛機必備',
        accent: '#10b981',
        bannerBg: 'linear-gradient(135deg, #064e3b, #059669, #34d399)',
        perks: [
          '解鎖戰鬥頂部「🤖 自動」出兵開關',
          '資金足夠且冷卻完畢時，自動輪流召喚隊伍角色',
          '輕鬆刷關不卡手，可隨時手動切換開關'
        ]
      },
      {
        id: 'fast_mode',
        name: '3x 極速戰鬥',
        shortName: '3x速',
        icon: '⏩',
        price: 400,
        badge: '推關神器',
        accent: '#38bdf8',
        bannerBg: 'linear-gradient(135deg, #0c4a6e, #0284c7, #38bdf8)',
        perks: [
          '解鎖戰鬥「3x 極速」檔位（1x → 2x → 3x）',
          '大幅縮短刷關與重複挑戰時間'
        ]
      },
      {
        id: 'double_money',
        name: '黃金資金大亨',
        shortName: '資金+',
        icon: '💰',
        price: 450,
        badge: '超值推薦',
        accent: '#f59e0b',
        bannerBg: 'linear-gradient(135deg, #78350f, #d97706, #fbbf24)',
        perks: [
          '每場戰鬥初始資金由 $260 翻倍為 $520',
          '錢包自然增長產速永久 ×1.5',
          '擊殺敵人掉落資金永久 ×2'
        ]
      },
      {
        id: 'double_xp',
        name: '2x 雙倍 XP',
        shortName: '2xXP',
        icon: '✨',
        price: 380,
        badge: '快速強化',
        accent: '#c084fc',
        bannerBg: 'linear-gradient(135deg, #3b0764, #7e22ce, #c084fc)',
        perks: [
          '關卡結算 XP 永久 ×2（可與 VIP +50% 疊加至 ×3！）',
          '轉蛋重複角色轉換 XP 由 300 提升為 600'
        ]
      },
      {
        id: 'overcharge_cannon',
        name: '黃金超充能咒力砲',
        shortName: '金砲',
        icon: '⚡',
        price: 420,
        badge: '炫耀特效',
        accent: '#fde047',
        bannerBg: 'linear-gradient(135deg, #1e293b, #b45309, #fde047)',
        perks: [
          '咒力砲充能速度 ×1.6（約 11 秒即可發射）',
          '咒力砲破壞傷害 +40%',
          '專屬「黃金炫彩」光束與雷電特效'
        ]
      },
      {
        id: 'max_stamina',
        name: '體力上限擴充 +100',
        shortName: '體力+',
        icon: '🔋',
        price: 350,
        badge: '暢玩無阻',
        accent: '#2dd4bf',
        bannerBg: 'linear-gradient(135deg, #134e4a, #0d9488, #5eead4)',
        perks: [
          '體力上限由 100 永久提升至 200',
          '購買當下立即額外贈送 +100 點體力'
        ]
      }
    ];

    /* 12 位《咒術迴戰》示範角色（完全遵守 16 欄位統一 JSON 規格，並含可選 active_skill） */
    const INITIAL_CHARACTERS = [
      {
        id: "jjk_ijichi", name: "伊地知潔高", anime_source: "咒術迴戰", role_type: "炮灰",
        summon_cost: 75, summon_cooldown: 2.0, hp: 180, attack: 22, attack_interval: 1.2,
        attack_range: 75, kb_count: 3, special_effect: "",
        description: "東京都立咒術高等專門學校的補助監督。擅長佈下帳與支援前線，低消費高產能的可靠肉墊。",
        unlock_condition: "初始解鎖", level_max: 30, base_upgrade_gain: 0.10, color_hex: "#64748b",
        active_skill: { name: "佈下帳·支援", type: "gold_boost", cooldown: 16, icon: "📜", description: "立即獲得 +$280 戰鬥資金。" }
      },
      {
        id: "jjk_yuji", name: "虎杖悠仁", anime_source: "咒術迴戰", role_type: "近戰輸出",
        summon_cost: 250, summon_cooldown: 4.5, hp: 720, attack: 135, attack_interval: 1.15,
        attack_range: 95, kb_count: 3, special_effect: "擊退",
        description: "擁有驚人身體素質的宿儺容器。以纏繞咒力的拳頭「徑庭拳」與「黑閃」強襲敵陣，機率擊退敵人。",
        unlock_condition: "初始解鎖", level_max: 30, base_upgrade_gain: 0.12, color_hex: "#ef4444",
        active_skill: { name: "黑閃·徑庭拳", type: "black_flash", cooldown: 14, icon: "⚡", description: "紅黑雷電重擊前方敵軍並強勢擊退！" }
      },
      {
        id: "jjk_megumi", name: "伏黑惠", anime_source: "咒術迴戰", role_type: "控制型",
        summon_cost: 350, summon_cooldown: 6.0, hp: 520, attack: 95, attack_interval: 1.75,
        attack_range: 230, kb_count: 3, special_effect: "減速",
        description: "十種影法術傳人。召喚式神「玉犬」與「鵺」干擾敵人移動，攻擊附帶影子減速效果。",
        unlock_condition: "初始解鎖", level_max: 30, base_upgrade_gain: 0.11, color_hex: "#1e3a8a",
        active_skill: { name: "嵌合暗翳庭", type: "domain_shadow", cooldown: 28, icon: "🌑", description: "領域展開！影海結界覆蓋全場，使所有敵人減速、侵蝕並受到持續傷害。" }
      },
      {
        id: "jjk_nobara", name: "釘崎野薔薇", anime_source: "咒術迴戰", role_type: "遠程輸出",
        summon_cost: 400, summon_cooldown: 6.5, hp: 430, attack: 150, attack_interval: 1.65,
        attack_range: 310, kb_count: 2, special_effect: "毒",
        description: "使用芻靈咒法的果敢術師。遠距離投射鐵釘發動「共鳴」，對敵人造成持續傷害（毒）。",
        unlock_condition: "關卡通關", level_max: 30, base_upgrade_gain: 0.12, color_hex: "#f97316",
        active_skill: { name: "芻靈·共鳴", type: "aoe_poison", cooldown: 18, icon: "🔨", description: "對場上所有敵人打入咒釘，造成傷害與持續侵蝕。" }
      },
      {
        id: "jjk_maki", name: "禪院真希", anime_source: "咒術迴戰", role_type: "近戰輸出",
        summon_cost: 320, summon_cooldown: 5.0, hp: 680, attack: 165, attack_interval: 0.95,
        attack_range: 120, kb_count: 2, special_effect: "",
        description: "天與咒縛的咒具大師。憑藉極致體術與長柄咒具「游雲」進行高攻速近戰連斬。",
        unlock_condition: "關卡通關", level_max: 30, base_upgrade_gain: 0.13, color_hex: "#10b981",
        active_skill: { name: "游雲連舞", type: "slash_wave", cooldown: 15, icon: "🗡️", description: "高速揮舞游雲劈出連環刀光，掃蕩前線敵軍。" }
      },
      {
        id: "jjk_panda", name: "熊貓", anime_source: "咒術迴戰", role_type: "肉盾坦",
        summon_cost: 450, summon_cooldown: 7.5, hp: 1850, attack: 110, attack_interval: 1.5,
        attack_range: 85, kb_count: 0, special_effect: "擊退",
        description: "擁有三個核心的突變咒骸。切換「猩猩核心」時具備擊退免疫的堅韌防線與重拳擊退。",
        unlock_condition: "商店購買", level_max: 30, base_upgrade_gain: 0.13, color_hex: "#e2e8f0",
        active_skill: { name: "猩猩激震", type: "push_all", cooldown: 19, icon: "🐼", description: "強化震拳將前線敵人震飛並回復我方前排些許生命。" }
      },
      {
        id: "jjk_shoko", name: "家入硝子", anime_source: "咒術迴戰", role_type: "輔助治療",
        summon_cost: 420, summon_cooldown: 8.0, hp: 460, attack: 125, attack_interval: 2.4,
        attack_range: 290, kb_count: 2, special_effect: "治療",
        description: "高專極少數能對他人輸出「反轉術式」的醫師。會自動鎖定受傷的友軍進行治療。",
        unlock_condition: "商店購買", level_max: 30, base_upgrade_gain: 0.11, color_hex: "#ec4899",
        active_skill: { name: "反轉術式·全癒", type: "global_heal", cooldown: 22, icon: "💚", description: "全體友軍與我方基地立即回復生命值！" }
      },
      {
        id: "jjk_inumaki", name: "狗卷棘", anime_source: "咒術迴戰", role_type: "控制型",
        summon_cost: 520, summon_cooldown: 9.0, hp: 500, attack: 85, attack_interval: 2.5,
        attack_range: 280, kb_count: 2, special_effect: "暈眩、減速",
        description: "「鮭魚！」「別動！」繼承咒言師血脈。以範圍聲波令前方敵人短暫暈眩並陷入減速。",
        unlock_condition: "轉蛋", level_max: 30, base_upgrade_gain: 0.12, color_hex: "#a855f7",
        active_skill: { name: "咒言·別動", type: "global_stun", cooldown: 24, icon: "🗣️", description: "強大聲波定身全場敵軍並附加減速！" }
      },
      {
        id: "jjk_nanami", name: "七海建人", anime_source: "咒術迴戰", role_type: "肉盾坦",
        summon_cost: 650, summon_cooldown: 10.0, hp: 2200, attack: 240, attack_interval: 1.6,
        attack_range: 105, kb_count: 1, special_effect: "擊退",
        description: "嚴謹冷靜的一級術師。發動「十劃咒法」強制製造弱點，兼顧前排坦度與穩定擊退爆發。",
        unlock_condition: "轉蛋", level_max: 30, base_upgrade_gain: 0.13, color_hex: "#eab308",
        active_skill: { name: "十劃·瓦落瓦落", type: "black_flash", cooldown: 18, icon: "📏", description: "精準七三弱點斬擊，造成高額暴擊傷害。" }
      },
      {
        id: "jjk_todo", name: "東堂葵", anime_source: "咒術迴戰", role_type: "近戰輸出",
        summon_cost: 720, summon_cooldown: 11.0, hp: 1950, attack: 310, attack_interval: 1.45,
        attack_range: 110, kb_count: 2, special_effect: "強擊退",
        description: "京都校一級術師。「不義遊戲」配合壓倒性怪力，能將眼前咒靈強勢震飛。",
        unlock_condition: "轉蛋", level_max: 30, base_upgrade_gain: 0.13, color_hex: "#f59e0b",
        active_skill: { name: "不義遊戲·擊掌", type: "push_all", cooldown: 17, icon: "👏", description: "擊掌擾亂戰場，大幅擊退全場所有敵人！" }
      },
      {
        id: "jjk_gojo", name: "五條悟", anime_source: "咒術迴戰", role_type: "範圍法師",
        summon_cost: 1500, summon_cooldown: 22.0, hp: 2600, attack: 620, attack_interval: 3.0,
        attack_range: 380, kb_count: 2, special_effect: "減速、擊退",
        description: "現代最強特級術師。以「赫」與「茈」進行超廣域轟炸，附帶強大減速與擊退效果。",
        unlock_condition: "轉蛋", level_max: 40, base_upgrade_gain: 0.15, color_hex: "#38bdf8",
        active_skill: { name: "無量空處", type: "domain_void", cooldown: 32, icon: "🌌", description: "領域展開！宇宙星空星雲覆蓋戰場，全敵白框暈眩並承受海量資訊轟炸！" }
      },
      {
        id: "jjk_yuta", name: "乙骨憂太", anime_source: "咒術迴戰", role_type: "範圍法師",
        summon_cost: 1350, summon_cooldown: 19.0, hp: 2350, attack: 510, attack_interval: 2.6,
        attack_range: 320, kb_count: 3, special_effect: "擊退、治療",
        description: "特級術師，與特級過咒怨靈里香並肩作戰。兼具範圍咒力砲擊與戰場續航能力。",
        unlock_condition: "轉蛋", level_max: 40, base_upgrade_gain: 0.14, color_hex: "#f8fafc",
        active_skill: { name: "純愛砲·里香", type: "slash_wave", cooldown: 25, icon: "💍", description: "釋放高能咒力光束橫掃全敵並回復我方單位。" }
      }
    ];

    /* 6 種示範敵人（含花御、漏瑚、兩面宿儺殘影 BOSS） */
    const INITIAL_ENEMIES = [
      { id: "enemy_flyhead", name: "蠅頭", anime_source: "咒術迴戰", role_type: "炮灰", hp: 140, attack: 28, attack_interval: 1.3, attack_range: 65, move_speed: 68, kb_count: 2, reward_gold: 45, is_boss: false, special_effect: "", description: "最常見的微小咒靈，數量眾多。", color_hex: "#4b5563" },
      { id: "enemy_curse_dog", name: "低級咒靈犬", anime_source: "咒術迴戰", role_type: "近戰輸出", hp: 420, attack: 65, attack_interval: 1.15, attack_range: 80, move_speed: 88, kb_count: 3, reward_gold: 90, is_boss: false, special_effect: "", description: "移動迅速的野獸型咒靈，擅長突襲後排。", color_hex: "#7f1d1d" },
      { id: "enemy_transfigured", name: "改造人", anime_source: "咒術迴戰", role_type: "肉盾坦", hp: 950, attack: 95, attack_interval: 1.55, attack_range: 90, move_speed: 50, kb_count: 2, reward_gold: 150, is_boss: false, special_effect: "毒", description: "無為轉變製造出的怪物，攻擊帶有侵蝕毒性。", color_hex: "#581c87" },
      { id: "enemy_hanami", name: "花御", anime_source: "咒術迴戰", role_type: "肉盾坦", hp: 4200, attack: 180, attack_interval: 2.2, attack_range: 140, move_speed: 42, kb_count: 0, reward_gold: 600, is_boss: true, special_effect: "減速", description: "從森林恐懼誕生的特級咒靈，擊退免疫且會釋放減速藤蔓。", color_hex: "#166534" },
      { id: "enemy_jogo", name: "漏瑚", anime_source: "咒術迴戰", role_type: "範圍法師", hp: 3600, attack: 310, attack_interval: 2.7, attack_range: 290, move_speed: 58, kb_count: 3, reward_gold: 750, is_boss: true, special_effect: "持續傷害", description: "火山炎系特級咒靈，遠距範圍火球附帶灼燒持續傷害。", color_hex: "#b45309" },
      { id: "enemy_sukuna", name: "兩面宿儺（殘影）", anime_source: "咒術迴戰", role_type: "範圍法師", hp: 9200, attack: 460, attack_interval: 2.4, attack_range: 330, move_speed: 64, kb_count: 2, reward_gold: 1500, is_boss: true, special_effect: "擊退、持續傷害", description: "詛咒之王的強大殘影。登場時展開伏魔御廚子！", color_hex: "#991b1b" }
    ];

    /* 3 個關卡與波次 */
    const INITIAL_STAGES = [
      {
        stage_id: "stage_01_school", name: "第 1 關：杉澤第三高校", chapter: "咒術篇", theme: "school",
        energy_cost: 15, enemy_base_hp: 1800, background_color: "#1e293b",
        reward_xp: 600, reward_currency: 150, reward_gold: 250, unlock_char_id: "jjk_nobara",
        description: "大量蠅頭正在校舍外徘徊，擊敗牠們並摧毀咒靈巢穴！",
        waves: [
          { enemy_id: "enemy_flyhead", trigger: "time", trigger_value: 1.5, repeat_interval: 4.0, count: 12 },
          { enemy_id: "enemy_curse_dog", trigger: "time", trigger_value: 11.0, repeat_interval: 7.2, count: 5 },
          { enemy_id: "enemy_transfigured", trigger: "base_hp_ratio", trigger_value: 0.72, repeat_interval: 0, count: 2 }
        ]
      },
      {
        stage_id: "stage_02_kyoto", name: "第 2 關：姐妹校交流森", chapter: "咒術篇", theme: "forest",
        energy_cost: 25, enemy_base_hp: 4500, background_color: "#14532d",
        reward_xp: 1200, reward_currency: 250, reward_gold: 450, unlock_char_id: "jjk_maki",
        description: "特級咒靈花御現身於森林深處，擊退免疫的前排非常棘手！",
        waves: [
          { enemy_id: "enemy_flyhead", trigger: "time", trigger_value: 1.2, repeat_interval: 3.4, count: 18 },
          { enemy_id: "enemy_curse_dog", trigger: "time", trigger_value: 9.0, repeat_interval: 6.2, count: 8 },
          { enemy_id: "enemy_hanami", trigger: "base_hp_ratio", trigger_value: 0.85, repeat_interval: 0, count: 1 },
          { enemy_id: "enemy_transfigured", trigger: "base_hp_ratio", trigger_value: 0.5, repeat_interval: 9.0, count: 3 }
        ]
      },
      {
        stage_id: "stage_03_shibuya", name: "第 3 關：澀谷地下鐵", chapter: "咒術篇", theme: "shibuya",
        energy_cost: 35, enemy_base_hp: 9000, background_color: "#2e1065",
        reward_xp: 2800, reward_currency: 500, reward_gold: 900, unlock_char_id: "",
        description: "漏瑚與宿儺殘影降臨澀谷！組建跨作品聯隊迎戰伏魔御廚子！",
        waves: [
          { enemy_id: "enemy_curse_dog", trigger: "time", trigger_value: 1.8, repeat_interval: 5.2, count: 14 },
          { enemy_id: "enemy_transfigured", trigger: "time", trigger_value: 7.5, repeat_interval: 8.2, count: 8 },
          { enemy_id: "enemy_jogo", trigger: "base_hp_ratio", trigger_value: 0.9, repeat_interval: 0, count: 1 },
          { enemy_id: "enemy_sukuna", trigger: "base_hp_ratio", trigger_value: 0.6, repeat_interval: 0, count: 1 }
        ]
      }
    ];

    const INITIAL_GACHA_POOLS = [
      {
        pool_id: "pool_jjk", name: "咒術迴戰 精選池", anime_filter: "咒術迴戰",
        cost_single: 150, cost_ten: 1350, banner_color: "#0ea5e9",
        description: "收錄所有《咒術迴戰》轉蛋角色。之後新增咒術角色將自動進入此池！"
      },
      {
        pool_id: "pool_all_anime", name: "全次元聯動常駐池", anime_filter: "ALL",
        cost_single: 180, cost_ten: 1600, banner_color: "#a855f7",
        description: "囊括資料庫內所有動漫作品的轉蛋角色。新增任意作品無需改程式即可開抽！"
      }
    ];

    /* 資料庫頁面的一鍵測試匯入範本（馬上體驗「伏魔御廚子」與跨作品角色！） */
    const PRESET_TEMPLATES = {
      sukuna: {
        id: "jjk_sukuna_ally", name: "兩面宿儺", anime_source: "咒術迴戰", role_type: "範圍法師",
        summon_cost: 1600, summon_cooldown: 24.0, hp: 3200, attack: 720, attack_interval: 2.5,
        attack_range: 360, kb_count: 1, special_effect: "擊退、持續傷害",
        description: "史上最強的詛咒之王。可隨時展開無邊界領域「伏魔御廚子」降下斬擊雨！",
        unlock_condition: "初始解鎖", level_max: 40, base_upgrade_gain: 0.15, color_hex: "#b91c1c",
        active_skill: { name: "伏魔御廚子", type: "domain_shrine", cooldown: 30, icon: "⛩️", description: "領域展開！血紅神社與骸骨降臨，持續降下無盡斬擊撕裂全敵！" }
      },
      naruto: {
        id: "naruto_uzumaki", name: "漩渦鳴人", anime_source: "火影忍者", role_type: "近戰輸出",
        summon_cost: 380, summon_cooldown: 5.5, hp: 960, attack: 185, attack_interval: 1.2,
        attack_range: 115, kb_count: 3, special_effect: "擊退",
        description: "木葉忍村的熱血忍者，以螺旋丸與多重影分身衝破敵陣！",
        unlock_condition: "初始解鎖", level_max: 35, base_upgrade_gain: 0.13, color_hex: "#f97316",
        active_skill: { name: "大玉螺旋丸", type: "black_flash", cooldown: 15, icon: "🌀", description: "凝聚巨大查克拉螺旋球震飛前方敵軍！" }
      },
      luffy: {
        id: "op_luffy", name: "蒙其·D·魯夫", anime_source: "海賊王", role_type: "肉盾坦",
        summon_cost: 520, summon_cooldown: 7.5, hp: 2100, attack: 220, attack_interval: 1.4,
        attack_range: 165, kb_count: 1, special_effect: "強擊退",
        description: "戴著草帽的橡膠果實能力者，以橡膠猿王槍擊飛所有阻擋者！",
        unlock_condition: "轉蛋", level_max: 35, base_upgrade_gain: 0.13, color_hex: "#ef4444",
        active_skill: { name: "橡膠猿王槍", type: "push_all", cooldown: 20, icon: "👒", description: "四檔重拳將場上所有敵人強勢擊退！" }
      }
    };

    const TASK_DEFS = [
      { id: "task_clear_1", title: "初次祓除：通關 1 個關卡", type: "cleared_stages", target: 1, reward_currency: 300, reward_xp: 500 },
      { id: "task_collect_5", title: "跨界集結：擁有 5 位角色", type: "unlocked_count", target: 5, reward_currency: 400, reward_xp: 600 },
      { id: "task_upgrade_3", title: "戰力強化：累計角色升級 3 次", type: "upgrade_count", target: 3, reward_currency: 250, reward_xp: 800 },
      { id: "task_gacha_1", title: "召喚儀式：進行 1 次轉蛋", type: "gacha_pulls", target: 1, reward_currency: 200, reward_xp: 400 }
    ];

    /* =========================================================================
     * 2. 安全合成音效模組（Tone.js，零外部音檔依賴）
     * ========================================================================= */
    const SoundFX = {
      enabled: true, ready: false, synth: null,
      unlock() {
        try {
          if (typeof Tone === 'undefined') return;
          if (!this.ready) {
            Tone.start().catch(() => {});
            this.synth = new Tone.PolySynth(Tone.Synth, {
              oscillator: { type: 'triangle' },
              envelope: { attack: 0.01, decay: 0.12, sustain: 0.08, release: 0.2 }
            }).toDestination();
            this.synth.volume.value = -10;
            this.ready = true;
          }
        } catch (err) {}
      },
      toggle() { this.enabled = !this.enabled; return this.enabled; },
      play(type) {
        if (!this.enabled) return;
        this.unlock();
        if (!this.synth) return;
        try {
          const now = Tone.now();
          switch (type) {
            case 'click': this.synth.triggerAttackRelease('C5', '32n', now, 0.25); break;
            case 'summon': this.synth.triggerAttackRelease(['E4', 'B4'], '16n', now, 0.35); break;
            case 'hit': this.synth.triggerAttackRelease('G2', '32n', now, 0.22); break;
            case 'kill': this.synth.triggerAttackRelease('A4', '16n', now, 0.3); break;
            case 'heal': this.synth.triggerAttackRelease(['F5', 'A5'], '16n', now, 0.25); break;
            case 'upgrade': this.synth.triggerAttackRelease(['C5', 'E5', 'G5'], '16n', now, 0.4); break;
            case 'cannon': this.synth.triggerAttackRelease(['C2', 'G2', 'C3', 'E4'], '4n', now, 0.65); break;
            case 'boss': this.synth.triggerAttackRelease(['A1', 'D#2', 'A2'], '2n', now, 0.7); break;
            case 'domain':
              this.synth.triggerAttackRelease(['C2', 'G2'], '2n', now, 0.7);
              this.synth.triggerAttackRelease(['D#4', 'B4'], '4n', now + 0.18, 0.45);
              break;
            case 'blackflash': this.synth.triggerAttackRelease(['F1', 'C2', 'F2', 'A#2'], '8n', now, 0.7); break;
            case 'gacha': ['C5', 'E5', 'G5', 'C6'].forEach((n, i) => this.synth.triggerAttackRelease(n, '16n', now + i * 0.06, 0.35)); break;
            case 'victory': ['C5', 'E5', 'G5', 'C6'].forEach((n, i) => this.synth.triggerAttackRelease(n, '8n', now + i * 0.1, 0.45)); break;
            case 'defeat': ['E4', 'D#4', 'D4', 'C4'].forEach((n, i) => this.synth.triggerAttackRelease(n, '8n', now + i * 0.12, 0.4)); break;
            case 'vip': ['C5', 'E5', 'G5', 'B5', 'C6'].forEach((n, i) => this.synth.triggerAttackRelease(n, '8n', now + i * 0.065, 0.42)); break;
          }
        } catch (err) {}
      }
    };

    /* =========================================================================
     * 3. 工具函式（防 XSS、提示 Toast、Modal 彈窗）
     * ========================================================================= */
    function escapeHtml(str) {
      return String(str ?? '').replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    function shadeHex(hex, percent) {
      try {
        let h = String(hex || '#38bdf8').replace('#', '');
        if (h.length === 3) h = h.split('').map(x => x + x).join('');
        const num = parseInt(h, 16);
        let r = (num >> 16) + Math.round(255 * percent);
        let g = ((num >> 8) & 0xff) + Math.round(255 * percent);
        let b = (num & 0xff) + Math.round(255 * percent);
        r = Math.max(0, Math.min(255, r));
        g = Math.max(0, Math.min(255, g));
        b = Math.max(0, Math.min(255, b));
        return '#' + ((1 << 24) + (r << 16) + (g << 8) + b).toString(16).slice(1);
      } catch (e) { return '#38bdf8'; }
    }

    function showToast(msg) {
      const box = document.getElementById('toastContainer');
      if (!box) return;
      const div = document.createElement('div');
      div.className = 'pop-in px-4 py-2 rounded-2xl bg-slate-900/95 border border-sky-400/70 text-sky-100 text-xs sm:text-sm font-black shadow-2xl text-center';
      div.textContent = msg;
      box.appendChild(div);
      setTimeout(() => {
        div.style.transition = 'opacity 0.25s';
        div.style.opacity = '0';
        setTimeout(() => div.remove(), 260);
      }, 2500);
    }

    function openModal(htmlStr) {
      const bg = document.getElementById('modalBackdrop');
      const content = document.getElementById('modalContent');
      if (!bg || !content) return;
      content.innerHTML = htmlStr;
      bg.classList.remove('hidden');
    }

    /* =========================================================================
     * 4. DataManager（開放式 JSON 資料庫、可插拔效果解析、動態轉蛋池）
     * ========================================================================= */
    const DataManager = {
      characters: new Map(),
      characterOrder: [],
      enemies: new Map(),
      stages: [],
      gachaPools: [],
      customImages: new Map(), // 儲存玩家測試上傳的本機圖片 Object URL

      init() {
        this.characters.clear();
        this.characterOrder = [];
        this.enemies.clear();
        this.stages = INITIAL_STAGES.map(s => JSON.parse(JSON.stringify(s)));
        this.gachaPools = INITIAL_GACHA_POOLS.map(p => JSON.parse(JSON.stringify(p)));

        INITIAL_CHARACTERS.forEach(c => this.registerCharacter(c));
        INITIAL_ENEMIES.forEach(e => this.registerEnemy(e));
        this.autoAppendMissingAnimePools();
      },

      parseSpecialEffects(text) {
        const s = String(text || '').trim();
        const res = [];
        if (!s) return res;
        if (s.includes('減速')) res.push({ type: 'slow', label: '減速', power: 0.45, duration: 3.0, chance: 0.85 });
        if (s.includes('強擊退')) res.push({ type: 'knockback', label: '強擊退', power: 118, duration: 0.25, chance: 0.85 });
        else if (s.includes('擊退')) res.push({ type: 'knockback', label: '擊退', power: 68, duration: 0.2, chance: 0.55 });
        if (s.includes('毒') || s.includes('持續傷害') || s.includes('灼燒')) {
          res.push({ type: 'poison', label: '持續傷害', power: 0.25, duration: 4.0, tickInterval: 1.0, chance: 1.0 });
        }
        if (s.includes('治療') || s.includes('回復')) res.push({ type: 'heal', label: '治療', power: 1.0, duration: 0, chance: 1.0 });
        if (s.includes('暈眩') || s.includes('定身')) res.push({ type: 'stun', label: '暈眩', power: 1.0, duration: 1.6, chance: 0.5 });
        return res;
      },

      registerCharacter(raw) {
        if (!raw || typeof raw !== 'object') throw new Error('資料必須為 JSON 物件');
        const cid = String(raw.id || '').trim();
        if (!cid) throw new Error('缺少必要欄位：id');
        const roleType = String(raw.role_type || '近戰輸出').trim();
        const fallbackSkill = {
          name: roleType === '輔助治療' ? '治癒波動' : (roleType === '範圍法師' ? '次元奧義' : '超能爆發'),
          type: roleType === '輔助治療' ? 'global_heal' : (roleType === '範圍法師' ? 'domain_shadow' : 'black_flash'),
          cooldown: 18,
          icon: ROLE_ICONS[roleType] || '⚡',
          description: '依據角色定位自動生成的必殺技。'
        };
        const data = {
          id: cid,
          name: String(raw.name || cid),
          anime_source: String(raw.anime_source || '原創'),
          role_type: roleType,
          summon_cost: Math.max(1, Number(raw.summon_cost) || 100),
          summon_cooldown: Math.max(0.5, Number(raw.summon_cooldown) || 3.0),
          hp: Math.max(10, Number(raw.hp) || 300),
          attack: Math.max(0, Number(raw.attack) || 50),
          attack_interval: Math.max(0.25, Number(raw.attack_interval) || 1.5),
          attack_range: Math.max(45, Number(raw.attack_range) || 95),
          move_speed: Number(raw.move_speed) || ROLE_DEFAULT_SPEED[roleType] || 65,
          kb_count: Math.max(0, Number.isFinite(Number(raw.kb_count)) ? Number(raw.kb_count) : 2),
          special_effect: String(raw.special_effect || ''),
          description: String(raw.description || '尚未填寫角色簡介。'),
          unlock_condition: String(raw.unlock_condition || '轉蛋'),
          level_max: Math.max(1, Number(raw.level_max) || 30),
          base_upgrade_gain: Math.max(0, Number.isFinite(Number(raw.base_upgrade_gain)) ? Number(raw.base_upgrade_gain) : 0.1),
          color_hex: String(raw.color_hex || '#38bdf8'),
          is_aoe: typeof raw.is_aoe === 'boolean' ? raw.is_aoe : (roleType === '範圍法師' || roleType === '控制型'),
          active_skill: raw.active_skill && raw.active_skill.name ? raw.active_skill : fallbackSkill
        };
        data.parsed_effects = Array.isArray(raw.effects) ? raw.effects : this.parseSpecialEffects(data.special_effect);
        if (!this.characters.has(cid)) this.characterOrder.push(cid);
        this.characters.set(cid, data);
        return data;
      },

      registerEnemy(raw) {
        if (!raw || !raw.id) return;
        const roleType = String(raw.role_type || '近戰輸出');
        const data = {
          id: String(raw.id),
          name: String(raw.name || raw.id),
          anime_source: String(raw.anime_source || '未知'),
          role_type: roleType,
          hp: Math.max(10, Number(raw.hp) || 200),
          attack: Math.max(0, Number(raw.attack) || 40),
          attack_interval: Math.max(0.3, Number(raw.attack_interval) || 1.5),
          attack_range: Math.max(45, Number(raw.attack_range) || 80),
          move_speed: Number(raw.move_speed) || ROLE_DEFAULT_SPEED[roleType] || 60,
          kb_count: Math.max(0, Number(raw.kb_count ?? 2)),
          reward_gold: Math.max(0, Number(raw.reward_gold) || 50),
          is_boss: Boolean(raw.is_boss),
          special_effect: String(raw.special_effect || ''),
          description: String(raw.description || ''),
          color_hex: String(raw.color_hex || '#ef4444'),
          is_aoe: typeof raw.is_aoe === 'boolean' ? raw.is_aoe : (roleType === '範圍法師' || roleType === '控制型')
        };
        data.parsed_effects = this.parseSpecialEffects(data.special_effect);
        this.enemies.set(data.id, data);
      },

      autoAppendMissingAnimePools() {
        const covered = new Set(this.gachaPools.map(p => p.anime_filter));
        for (const anime of this.getAllAnimeSources()) {
          if (covered.has(anime)) continue;
          const gachaChars = this.getCharactersByAnimeAndUnlock(anime, '轉蛋');
          if (gachaChars.length > 0) {
            this.gachaPools.push({
              pool_id: `auto_pool_${anime}`,
              name: `${anime} 專屬池`,
              anime_filter: anime,
              cost_single: 150, cost_ten: 1350,
              banner_color: '#6366f1',
              description: `系統依據外部角色 JSON 自動生成的《${anime}》轉蛋池！`
            });
          }
        }
      },

      getCharacter(id) { return this.characters.get(id) || null; },
      getEnemy(id) { return this.enemies.get(id) || null; },
      getAllCharacters() { return this.characterOrder.map(id => this.characters.get(id)); },
      getAllAnimeSources() {
        const set = new Set();
        this.getAllCharacters().forEach(c => set.add(c.anime_source));
        return Array.from(set);
      },
      getAllRoleTypes() {
        const set = new Set();
        this.getAllCharacters().forEach(c => set.add(c.role_type));
        return Array.from(set);
      },
      filterCharacters(animeFilter = 'ALL', roleFilter = 'ALL', onlyIds = null) {
        const allowSet = Array.isArray(onlyIds) ? new Set(onlyIds) : null;
        return this.getAllCharacters().filter(c => {
          if (allowSet && !allowSet.has(c.id)) return false;
          if (animeFilter !== 'ALL' && c.anime_source !== animeFilter) return false;
          if (roleFilter !== 'ALL' && c.role_type !== roleFilter) return false;
          return true;
        });
      },
      getCharactersByAnimeAndUnlock(anime, cond) {
        return this.getAllCharacters().filter(c => (anime === 'ALL' || c.anime_source === anime) && c.unlock_condition === cond);
      },
      getGachaPoolCandidates(pool) {
        if (Array.isArray(pool.character_ids)) {
          return pool.character_ids.map(id => this.getCharacter(id)).filter(Boolean);
        }
        return this.getCharactersByAnimeAndUnlock(pool.anime_filter || 'ALL', '轉蛋');
      },
      getUnitStatsAtLevel(charId, level) {
        const base = this.getCharacter(charId);
        if (!base) return null;
        const lv = Math.max(1, Math.min(base.level_max, Number(level) || 1));
        const mul = 1 + (lv - 1) * base.base_upgrade_gain;
        return {
          ...base,
          level: lv,
          hp: Math.round(base.hp * mul),
          attack: Math.round(base.attack * mul),
          upgrade_cost_xp: Math.round(150 * Math.pow(1.28, lv - 1))
        };
      },
      setCustomImage(charId, file) {
        if (!file) return;
        const old = this.customImages.get(charId);
        if (old) URL.revokeObjectURL(old);
        const url = URL.createObjectURL(file);
        this.customImages.set(charId, url);
      },
      getCustomImage(charId) { return this.customImages.get(charId) || null; }
    };

    /* =========================================================================
     * 5. SaveManager（純記憶體單次遊玩進度 + Game Pass / VIP 權限管理）
     * ========================================================================= */
    const SaveManager = {
      MAX_TEAMS: 3, MAX_TEAM_SLOTS: 10, STAMINA_REGEN_MS: 120 * 1000, data: null,

      init() {
        this.data = this._createDefault();
        this.ensureInitialCharacters();
      },
      _createDefault() {
        return {
          unlocked_characters: [], character_levels: {}, cleared_stages: [],
          currency: 3000, gold_meta: 1500, stamina: 100, max_stamina: 100,
          last_stamina_ts: Date.now(), xp: 2500,
          teams: [[], [], []], active_team_index: 0,
          stats: { upgrade_count: 0, gacha_pulls: 0 }, claimed_tasks: [],
          owned_passes: [], vip_kit_last_ts: 0, vip_crown_visible: true, auto_summon_enabled: false
        };
      },
      ensureInitialCharacters() {
        const first = this.data.teams[0];
        for (const c of DataManager.getAllCharacters()) {
          if (c.unlock_condition === '初始解鎖') {
            if (!this.data.unlocked_characters.includes(c.id)) this.data.unlocked_characters.push(c.id);
            if (!this.data.character_levels[c.id]) this.data.character_levels[c.id] = 1;
            if (first.length < this.MAX_TEAM_SLOTS && !first.includes(c.id)) first.push(c.id);
          }
        }
      },
      hasPass(passId) {
        return Array.isArray(this.data?.owned_passes) && this.data.owned_passes.includes(passId);
      },
      buyPass(passId) {
        const pass = GAME_PASS_DEFS.find(p => p.id === passId);
        if (!pass) return { ok: false, msg: '找不到此通行證' };
        if (this.hasPass(passId)) return { ok: false, msg: '你已經擁有此通行證囉！' };
        if (this.data.currency < pass.price) return { ok: false, msg: `咒玉不足！（需要 ${pass.price} 💎）` };
        this.data.currency -= pass.price;
        this.data.owned_passes.push(passId);
        if (passId === 'max_stamina') {
          this.data.max_stamina = 200;
          this.data.stamina = Math.min(this.data.max_stamina, this.data.stamina + 100);
        } else if (passId === 'auto_summon') {
          this.data.auto_summon_enabled = true;
        }
        return { ok: true, pass, msg: `成功解鎖【${pass.name}】！` };
      },
      getRewardMultipliers() {
        const hasVip = this.hasPass('vip');
        const has2xXp = this.hasPass('double_xp');
        return {
          xp: (hasVip ? 1.5 : 1) * (has2xXp ? 2 : 1),
          currency: hasVip ? 1.5 : 1,
          gold: hasVip ? 1.5 : 1,
          tags: [...(hasVip ? ['👑 VIP +50%'] : []), ...(has2xXp ? ['✨ 2x XP'] : [])]
        };
      },
      getVipKitRemainSec() {
        if (!this.hasPass('vip')) return 0;
        const remainMs = VIP_KIT_COOLDOWN_MS - (Date.now() - (this.data.vip_kit_last_ts || 0));
        return Math.max(0, Math.ceil(remainMs / 1000));
      },
      claimVipKit() {
        if (!this.hasPass('vip')) return { ok: false, msg: '請先解鎖 VIP 尊榮通行證！' };
        const remain = this.getVipKitRemainSec();
        if (remain > 0) return { ok: false, msg: `VIP 禮包冷卻中（剩餘 ${remain} 秒）` };
        this.data.vip_kit_last_ts = Date.now();
        this.data.currency += 250;
        this.data.gold_meta += 400;
        this.data.xp += 500;
        return { ok: true, msg: '已領取 VIP 專屬禮包：💎+250・🪙+400・✨+500 XP！' };
      },
      recoverStamina() {
        const now = Date.now();
        if (this.data.stamina >= this.data.max_stamina) { this.data.last_stamina_ts = now; return; }
        const rec = Math.floor((now - this.data.last_stamina_ts) / this.STAMINA_REGEN_MS);
        if (rec > 0) {
          this.data.stamina = Math.min(this.data.max_stamina, this.data.stamina + rec);
          this.data.last_stamina_ts += rec * this.STAMINA_REGEN_MS;
        }
      },
      consumeStamina(amount) {
        this.recoverStamina();
        const cost = Math.max(0, Number(amount) || 0);
        if (this.data.stamina < cost) return false;
        this.data.stamina -= cost;
        this.data.last_stamina_ts = Date.now();
        return true;
      },
      isUnlocked(charId) {
        return this.data.unlocked_characters.includes(charId);
      },
      getCharLevel(charId) {
        return Number(this.data.character_levels[charId]) || 1;
      },
      unlockCharacter(charId) {
        if (!DataManager.getCharacter(charId)) return false;
        if (this.data.unlocked_characters.includes(charId)) return false;
        this.data.unlocked_characters.push(charId);
        this.data.character_levels[charId] = 1;
        return true;
      },
      upgradeCharacter(charId) {
        if (!this.isUnlocked(charId)) return { ok: false, msg: '尚未解鎖此角色' };
        const curLv = this.getCharLevel(charId);
        const st = DataManager.getUnitStatsAtLevel(charId, curLv);
        if (!st) return { ok: false, msg: '找不到角色資料' };
        if (curLv >= st.level_max) return { ok: false, msg: '已達最高等級' };
        if (this.data.xp < st.upgrade_cost_xp) return { ok: false, msg: `XP 不足（需要 ${st.upgrade_cost_xp}）` };
        this.data.xp -= st.upgrade_cost_xp;
        this.data.character_levels[charId] = curLv + 1;
        this.data.stats.upgrade_count = (this.data.stats.upgrade_count || 0) + 1;
        return { ok: true, newLevel: curLv + 1, msg: `強化成功！Lv.${curLv + 1}` };
      },
      getTeam(index) {
        const idx = Math.max(0, Math.min(this.MAX_TEAMS - 1, Number(index) || 0));
        return (this.data.teams[idx] || []).filter(cid => Boolean(DataManager.getCharacter(cid)));
      },
      getActiveTeam() {
        return this.getTeam(this.data.active_team_index);
      },
      toggleTeamMember(teamIdx, charId) {
        const idx = Math.max(0, Math.min(this.MAX_TEAMS - 1, Number(teamIdx) || 0));
        const team = this.getTeam(idx);
        if (team.includes(charId)) {
          this.data.teams[idx] = team.filter(id => id !== charId);
          return '已從隊伍移除';
        }
        if (team.length >= this.MAX_TEAM_SLOTS) return `隊伍已滿（上限 ${this.MAX_TEAM_SLOTS} 位）`;
        if (!this.isUnlocked(charId)) return '尚未解鎖此角色';
        team.push(charId);
        this.data.teams[idx] = team;
        return '已加入隊伍';
      },
      isStageCleared(stageId) {
        return this.data.cleared_stages.includes(stageId);
      },
      recordStageClear(stage) {
        const sid = stage?.stage_id || '';
        const firstClear = Boolean(sid && !this.data.cleared_stages.includes(sid));
        if (firstClear) this.data.cleared_stages.push(sid);
        const mult = this.getRewardMultipliers();
        const xp = Math.round((Number(stage?.reward_xp) || 0) * mult.xp);
        const cur = Math.round((Number(stage?.reward_currency) || 0) * mult.currency);
        const gold = Math.round((Number(stage?.reward_gold) || 0) * mult.gold);
        this.data.xp += xp;
        this.data.currency += cur;
        this.data.gold_meta += gold;
        let unlockedName = '';
        if (stage?.unlock_char_id && this.unlockCharacter(stage.unlock_char_id)) {
          const ch = DataManager.getCharacter(stage.unlock_char_id);
          unlockedName = ch ? ch.name : stage.unlock_char_id;
        }
        return { firstClear, xp, cur, gold, bonusTags: mult.tags, unlockedName };
      },
      getTaskProgress(task) {
        switch (task?.type) {
          case 'cleared_stages': return this.data.cleared_stages.length;
          case 'unlocked_count': return this.data.unlocked_characters.length;
          case 'upgrade_count': return this.data.stats.upgrade_count || 0;
          case 'gacha_pulls': return this.data.stats.gacha_pulls || 0;
          default: return 0;
        }
      },
      claimTask(taskId) {
        if (this.data.claimed_tasks.includes(taskId)) return false;
        const task = TASK_DEFS.find(t => t.id === taskId);
        if (!task || this.getTaskProgress(task) < task.target) return false;
        this.data.claimed_tasks.push(taskId);
        this.data.currency += Number(task.reward_currency) || 0;
        this.data.xp += Number(task.reward_xp) || 0;
        return true;
      }
    };

    /* =========================================================================
     * 6. 2.5D 方塊繪製工具與頭像 SVG 產生器
     * ========================================================================= */
    function drawBox3D(ctx, x, y, w, h, d, color, opts = {}) {
      const dx = d * 0.45;
      const dy = -d * 0.35;
      const topColor = opts.topColor || shadeHex(color, 0.24);
      const sideColor = opts.sideColor || shadeHex(color, -0.22);
      const strokeColor = opts.strokeColor || 'rgba(15,23,42,0.8)';
      const lineWidth = opts.lineWidth ?? 1.2;

      ctx.save();
      ctx.lineWidth = lineWidth;
      ctx.strokeStyle = strokeColor;

      // 頂面
      ctx.fillStyle = topColor;
      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.lineTo(x + dx, y + dy);
      ctx.lineTo(x + w + dx, y + dy);
      ctx.lineTo(x + w, y);
      ctx.closePath();
      ctx.fill();
      if (lineWidth > 0) ctx.stroke();

      // 右側面
      ctx.fillStyle = sideColor;
      ctx.beginPath();
      ctx.moveTo(x + w, y);
      ctx.lineTo(x + w + dx, y + dy);
      ctx.lineTo(x + w + dx, y + h + dy);
      ctx.lineTo(x + w, y + h);
      ctx.closePath();
      ctx.fill();
      if (lineWidth > 0) ctx.stroke();

      // 正面
      ctx.fillStyle = color;
      ctx.fillRect(x, y, w, h);
      if (lineWidth > 0) ctx.strokeRect(x, y, w, h);
      ctx.restore();
    }

    /* 2.5D 方塊頭像 SVG（支援自訂上傳圖片貼圖與全角色專屬造型） */
    function buildAvatarSVG(c, size = 44, isEnemy = false) {
      if (!c) return '';
      const custom = DataManager.getCustomImage(c.id);
      const col = c.color_hex || (isEnemy ? '#ef4444' : '#38bdf8');
      const top = shadeHex(col, 0.28);
      const side = shadeHex(col, -0.24);
      const id = c.id || '';
      const skin = id === 'jjk_panda' ? '#f8fafc'
        : (id === 'enemy_hanami' ? '#e7e5e4'
        : (id === 'enemy_jogo' ? '#57534e'
        : (id === 'enemy_flyhead' ? '#64748b'
        : (id === 'enemy_transfigured' ? '#c084fc'
        : (id === 'enemy_curse_dog' ? '#991b1b'
        : (isEnemy ? '#cbd5e1' : '#fde2c8'))))));

      let face = '';
      if (custom) {
        face = `<image href="${escapeHtml(custom)}" x="10" y="18" width="32" height="32" preserveAspectRatio="xMidYMid slice"/>`;
      } else {
        let extra = '';
        switch (id) {
          case 'jjk_gojo':
            extra = `<rect x="10" y="22" width="32" height="11" fill="#0f172a"/>
                     <circle cx="19" cy="27.5" r="3" fill="#0284c7" opacity="0.65"/><circle cx="33" cy="27.5" r="3" fill="#0284c7" opacity="0.65"/>
                     <circle cx="19" cy="27.5" r="2.2" fill="#7dd3fc"/><circle cx="33" cy="27.5" r="2.2" fill="#7dd3fc"/>
                     <circle cx="19" cy="27.5" r="1" fill="#fff"/><circle cx="33" cy="27.5" r="1" fill="#fff"/>
                     <polygon points="6,19 13,5 21,15 27,2 34,14 44,6 42,19" fill="#f8fafc" stroke="#94a3b8" stroke-width="1"/>
                     <rect x="10" y="42" width="32" height="8" fill="#0f172a"/>`;
            break;
          case 'jjk_yuji':
            extra = `<polygon points="8,19 13,8 21,16 26,6 33,15 41,8 43,19" fill="#fb7185" stroke="#0f172a" stroke-width="1.2"/>
                     <rect x="10" y="17" width="32" height="3.5" fill="#1e293b"/>
                     <circle cx="19" cy="30" r="2.6" fill="#0f172a"/><circle cx="33" cy="30" r="2.6" fill="#0f172a"/>
                     <circle cx="19.8" cy="29.2" r="0.9" fill="#fff"/><circle cx="33.8" cy="29.2" r="0.9" fill="#fff"/>
                     <line x1="15" y1="34" x2="21" y2="34" stroke="#7f1d1d" stroke-width="1.1"/>
                     <line x1="31" y1="34" x2="37" y2="34" stroke="#7f1d1d" stroke-width="1.1"/>
                     <path d="M21 40 Q26 43 31 40" stroke="#0f172a" stroke-width="1.9" fill="none" stroke-linecap="round"/>
                     <rect x="10" y="43" width="32" height="7" fill="#dc2626"/>`;
            break;
          case 'jjk_megumi':
            extra = `<polygon points="5,20 11,8 19,14 26,2 33,13 44,6 45,21 38,24 14,24" fill="#0f172a" stroke="#1e3a8a" stroke-width="1"/>
                     <polygon points="10,20 15,31 19,21" fill="#0f172a"/><polygon points="34,20 38,31 42,20" fill="#0f172a"/>
                     <circle cx="19" cy="31" r="2.4" fill="#1e3a8a"/><circle cx="33" cy="31" r="2.4" fill="#1e3a8a"/>
                     <circle cx="19" cy="31" r="1.2" fill="#38bdf8"/><circle cx="33" cy="31" r="1.2" fill="#38bdf8"/>
                     <line x1="22" y1="40" x2="30" y2="40" stroke="#0f172a" stroke-width="1.8"/>`;
            break;
          case 'jjk_nobara':
            extra = `<path d="M7,20 Q7,9 26,9 Q45,9 45,20 L46,40 L39,40 L39,23 L13,23 L13,40 L6,40 Z" fill="#c2410c" stroke="#0f172a" stroke-width="1.2"/>
                     <circle cx="20" cy="31" r="2.5" fill="#7c2d12"/><circle cx="32" cy="31" r="2.5" fill="#7c2d12"/>
                     <path d="M22 39 Q26 42 30 39" stroke="#7c2d12" stroke-width="1.8" fill="none"/>
                     <circle cx="44" cy="44" r="4" fill="#f97316" stroke="#fde047" stroke-width="1.3"/>`;
            break;
          case 'jjk_maki':
            extra = `<rect x="8" y="13" width="36" height="10" rx="2" fill="#065f46" stroke="#0f172a" stroke-width="1.1"/>
                     <polygon points="39,14 49,9 51,26 42,24" fill="#047857" stroke="#0f172a" stroke-width="1"/>
                     <rect x="12" y="25" width="12" height="7" rx="1" fill="#7f1d1d" opacity="0.82" stroke="#991b1b" stroke-width="1.4"/>
                     <rect x="28" y="25" width="12" height="7" rx="1" fill="#7f1d1d" opacity="0.82" stroke="#991b1b" stroke-width="1.4"/>
                     <line x1="24" y1="28.5" x2="28" y2="28.5" stroke="#450a0a" stroke-width="1.6"/>
                     <line x1="22" y1="40" x2="30" y2="40" stroke="#0f172a" stroke-width="1.8"/>`;
            break;
          case 'jjk_ijichi':
            extra = `<path d="M9,23 L9,14 Q26,11 43,14 L43,23 L36,19 L16,19 Z" fill="#1e293b"/>
                     <circle cx="19" cy="30" r="5" fill="rgba(255,255,255,0.22)" stroke="#334155" stroke-width="1.6"/>
                     <circle cx="33" cy="30" r="5" fill="rgba(255,255,255,0.22)" stroke="#334155" stroke-width="1.6"/>
                     <line x1="24" y1="30" x2="28" y2="30" stroke="#334155" stroke-width="1.5"/>
                     <circle cx="19" cy="30" r="1.7" fill="#0f172a"/><circle cx="33" cy="30" r="1.7" fill="#0f172a"/>
                     <polygon points="24,44 28,44 26,50" fill="#dc2626"/>`;
            break;
          case 'jjk_panda':
            extra = `<rect x="7" y="10" width="11" height="10" rx="3" fill="#0f172a"/><rect x="34" y="10" width="11" height="10" rx="3" fill="#0f172a"/>
                     <rect x="10" y="18" width="32" height="5" fill="#dc2626"/>
                     <rect x="13" y="26" width="10" height="8" rx="2" fill="#0f172a"/><rect x="29" y="26" width="10" height="8" rx="2" fill="#0f172a"/>
                     <circle cx="18" cy="30" r="1.9" fill="#fff"/><circle cx="34" cy="30" r="1.9" fill="#fff"/>
                     <ellipse cx="26" cy="38" rx="4" ry="2.6" fill="#0f172a"/>`;
            break;
          case 'jjk_shoko':
            extra = `<path d="M8,22 Q8,11 26,11 Q44,11 44,22 L44,41 L38,41 L38,24 L14,24 L14,41 L8,41 Z" fill="#78350f"/>
                     <circle cx="19" cy="30" r="2.2" fill="#0f172a"/><circle cx="33" cy="30" r="2.2" fill="#0f172a"/>
                     <circle cx="35" cy="34.5" r="1.1" fill="#0f172a"/>
                     <rect x="10" y="43" width="32" height="7" fill="#f8fafc"/>
                     <path d="M26 44 v5 M23.5 46.5 h5" stroke="#10b981" stroke-width="1.8"/>`;
            break;
          case 'jjk_inumaki':
            extra = `<polygon points="8,20 13,9 20,16 26,8 32,16 39,9 44,20" fill="#e2e8f0" stroke="#94a3b8" stroke-width="1"/>
                     <circle cx="19" cy="27" r="2.4" fill="#4c1d95"/><circle cx="33" cy="27" r="2.4" fill="#4c1d95"/>
                     <rect x="9" y="32" width="34" height="18" fill="#1e1b4b" stroke="#0f172a" stroke-width="1.5"/>
                     <rect x="24" y="33" width="4" height="16" fill="#cbd5e1"/>
                     <line x1="23" y1="36" x2="29" y2="36" stroke="#475569" stroke-width="1"/>
                     <line x1="23" y1="41" x2="29" y2="41" stroke="#475569" stroke-width="1"/>`;
            break;
          case 'jjk_nanami':
            extra = `<path d="M9,23 L9,13 L43,13 L43,21 L22,21 L14,25 Z" fill="#eab308" stroke="#a16207" stroke-width="1"/>
                     <rect x="12" y="25" width="12" height="7.5" rx="2" fill="#10b981" stroke="#eab308" stroke-width="1.6"/>
                     <rect x="28" y="25" width="12" height="7.5" rx="2" fill="#10b981" stroke="#eab308" stroke-width="1.6"/>
                     <line x1="24" y1="28.5" x2="28" y2="28.5" stroke="#eab308" stroke-width="1.8"/>
                     <polygon points="24,43 28,43 26,50" fill="#eab308"/>`;
            break;
          case 'jjk_todo':
            extra = `<rect x="9" y="13" width="34" height="8" fill="#0f172a"/>
                     <circle cx="26" cy="10" r="6" fill="#0f172a"/>
                     <circle cx="19" cy="29" r="2.3" fill="#0f172a"/><circle cx="33" cy="29" r="2.3" fill="#0f172a"/>
                     <path d="M16 20 L21 38" stroke="#b91c1c" stroke-width="2" stroke-linecap="round"/>
                     <path d="M20 39 Q26 44 32 39" stroke="#0f172a" stroke-width="2" fill="none"/>`;
            break;
          case 'jjk_yuta':
            extra = `<path d="M8,24 L9,12 Q26,8 43,12 L44,24 L37,20 L28,26 L20,19 Z" fill="#0f172a"/>
                     <circle cx="19" cy="31" r="2.5" fill="#1e3a8a"/><circle cx="33" cy="31" r="2.5" fill="#1e3a8a"/>
                     <path d="M14 35 h7 M31 35 h7" stroke="#64748b" stroke-width="1.1"/>
                     <rect x="10" y="42" width="32" height="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1"/>`;
            break;
          case 'jjk_sukuna_ally':
          case 'enemy_sukuna':
            extra = `<polygon points="8,19 15,8 26,14 35,7 44,19" fill="#fda4af" stroke="#881337" stroke-width="1.2"/>
                     <line x1="12" y1="22" x2="22" y2="22" stroke="#0f172a" stroke-width="2.2"/>
                     <line x1="30" y1="22" x2="40" y2="22" stroke="#0f172a" stroke-width="2.2"/>
                     <path d="M23 19 h6 M24 23 h4" stroke="#0f172a" stroke-width="1.5"/>
                     <circle cx="18" cy="28" r="2.4" fill="#dc2626"/><circle cx="34" cy="28" r="2.4" fill="#dc2626"/>
                     <circle cx="18" cy="34.5" r="1.5" fill="#ef4444"/><circle cx="34" cy="34.5" r="1.5" fill="#ef4444"/>
                     <path d="M19 41 Q26 45 33 41" stroke="#450a0a" stroke-width="2" fill="none"/>`;
            break;
          case 'enemy_flyhead':
            extra = `<polygon points="2,24 10,20 10,33" fill="#94a3b8" opacity="0.65"/>
                     <polygon points="50,24 42,20 42,33" fill="#94a3b8" opacity="0.65"/>
                     <circle cx="26" cy="31" r="7" fill="#0f172a"/><circle cx="26" cy="31" r="4.5" fill="#facc15"/>
                     <circle cx="26" cy="31" r="1.8" fill="#7f1d1d"/>
                     <path d="M18 42 h16" stroke="#0f172a" stroke-width="2.5"/>`;
            break;
          case 'enemy_curse_dog':
            extra = `<polygon points="10,19 14,7 22,18" fill="#450a0a"/><polygon points="30,18 38,7 42,19" fill="#450a0a"/>
                     <circle cx="19" cy="29" r="3" fill="#fbbf24"/><circle cx="33" cy="29" r="3" fill="#fbbf24"/>
                     <polygon points="14,38 18,45 22,38 26,45 30,38 34,45 38,38" fill="#fef2f2" stroke="#450a0a" stroke-width="1"/>`;
            break;
          case 'enemy_transfigured':
            extra = `<polygon points="10,18 16,10 24,18" fill="#3b0764"/>
                     <circle cx="18" cy="28" r="3.8" fill="#fef08a" stroke="#0f172a" stroke-width="1"/>
                     <circle cx="34" cy="33" r="2.2" fill="#22c55e" stroke="#0f172a" stroke-width="1"/>
                     <path d="M12 24 L40 42 M18 34 L16 39 M28 38 L26 43" stroke="#3b0764" stroke-width="1.8"/>`;
            break;
          case 'enemy_hanami':
            extra = `<polygon points="12,24 2,8 8,7 17,22" fill="#78350f" stroke="#292524" stroke-width="1"/>
                     <polygon points="40,24 50,8 44,7 35,22" fill="#78350f" stroke="#292524" stroke-width="1"/>
                     <rect x="13" y="25" width="10" height="8" rx="1" fill="#0f172a"/>
                     <rect x="29" y="25" width="10" height="8" rx="1" fill="#0f172a"/>
                     <path d="M14 43 h24" stroke="#166534" stroke-width="4"/>`;
            break;
          case 'enemy_jogo':
            extra = `<polygon points="12,20 18,5 34,5 40,20" fill="#44403c" stroke="#1c1917" stroke-width="1.4"/>
                     <ellipse cx="26" cy="5.5" rx="7" ry="2.5" fill="#f97316"/>
                     <circle cx="26" cy="30" r="8" fill="#fef3c7" stroke="#0f172a" stroke-width="1.5"/>
                     <circle cx="26" cy="30" r="3.2" fill="#0f172a"/>
                     <polygon points="14,42 19,46 24,42 29,46 34,42 38,45" fill="#0f172a"/>`;
            break;
          case 'naruto_uzumaki':
            extra = `<polygon points="7,18 14,5 22,13 28,3 35,13 44,6 43,18" fill="#facc15" stroke="#a16207" stroke-width="1"/>
                     <rect x="10" y="16" width="32" height="6.5" fill="#1e3a8a"/>
                     <rect x="19" y="17" width="14" height="4.5" fill="#e2e8f0" stroke="#64748b" stroke-width="0.8"/>
                     <circle cx="19" cy="29.5" r="2.5" fill="#0ea5e9"/><circle cx="33" cy="29.5" r="2.5" fill="#0ea5e9"/>
                     <path d="M12 34 h5 M12 37 h5 M35 34 h5 M35 37 h5" stroke="#9a3412" stroke-width="1.3"/>
                     <path d="M20 41 Q26 45 32 41" stroke="#0f172a" stroke-width="1.9" fill="none"/>`;
            break;
          case 'op_luffy':
            extra = `<ellipse cx="26" cy="17" rx="22" ry="5.5" fill="#facc15" stroke="#a16207" stroke-width="1.4"/>
                     <path d="M12,16 Q26,3 40,16 Z" fill="#facc15" stroke="#a16207" stroke-width="1.2"/>
                     <rect x="12" y="13" width="28" height="3.5" fill="#dc2626"/>
                     <circle cx="19" cy="29.5" r="2.4" fill="#0f172a"/><circle cx="33" cy="29.5" r="2.4" fill="#0f172a"/>
                     <path d="M16 33 L20 35" stroke="#7f1d1d" stroke-width="1.6"/>
                     <path d="M18 39 Q26 46 34 39 Z" fill="#ffffff" stroke="#0f172a" stroke-width="1.5"/>`;
            break;
          default: {
            const hairCol = shadeHex(col, -0.35);
            extra = `<rect x="9" y="12" width="34" height="9" rx="1" fill="${hairCol}"/>
                     <circle cx="19" cy="30" r="2.5" fill="${isEnemy ? '#ef4444' : '#0f172a'}"/>
                     <circle cx="33" cy="30" r="2.5" fill="${isEnemy ? '#ef4444' : '#0f172a'}"/>
                     <path d="M21 39 Q26 42 31 39" stroke="#0f172a" stroke-width="2" fill="none" stroke-linecap="round"/>`;
          }
        }
        face = `<rect x="10" y="18" width="32" height="32" fill="${skin}" stroke="#0f172a" stroke-width="1.8"/>${extra}`;
      }

      return `<svg width="${size}" height="${size}" viewBox="0 0 60 60" class="shrink-0 drop-shadow-md">
        <polygon points="10,18 22,9 54,9 42,18" fill="${top}" stroke="#0f172a" stroke-width="1.6"/>
        <polygon points="42,18 54,9 54,41 42,50" fill="${side}" stroke="#0f172a" stroke-width="1.6"/>
        ${face}
        <rect x="10" y="45" width="32" height="5" fill="${col}" opacity="0.85"/>
      </svg>`;
    }

    /* =========================================================================
     * 7. BattleEngine（完整 2.5D Roblox 戰場、縮放平移、小地圖、必殺技與領域展開）
     * ========================================================================= */
    const BattleEngine = {
      WORLD_W: 1240,
      ENEMY_BASE_X: 115,
      PLAYER_BASE_X: 1125,
      LANE_Y: 0, // 世界地面基準座標 y=0，向上為負、向下為正

      stage: null, active: false, paused: false, timeScale: 1, battleTime: 0, animClock: 0,
      playerBaseHp: 2000, playerBaseMaxHp: 2000, enemyBaseHp: 2000, enemyBaseMaxHp: 2000,
      money: 260, walletLv: 1, MAX_WALLET_LV: 8,
      cannonCharge: 0, CANNON_CHARGE_SEC: 18, cannonBeamTimer: 0, cannonRecoil: 0,
      autoSummon: false, autoSummonTimer: 0, autoSummonIdx: 0,

      allies: [], enemies: [], waves: [],
      summonCooldowns: {}, summonButtons: {},
      skillCooldowns: {}, skillButtons: {},
      projectiles: [], particles: [], slashArcs: [], lightningBolts: [], rings: [], floatingTexts: [],
      ambientParticles: [], domainStars: [], skyClouds: [],
      afterimages: [], groundCracks: [], domainSlashes: [], shadowHands: [],
      activeDomain: null,
      shakeTimer: 0, hitStopTimer: 0, blackFlashTimer: 0, bossBannerTimer: 0, bossShockwaveDone: false,

      /* 鏡頭縮放與拖曳平移（支援雙指捏合、滑鼠滾輪、拖曳、自動跟隨） */
      camZoom: 1.0, targetZoom: 1.0, minZoom: 1.0, maxZoom: 3.6,
      camX: 620, followMode: true,
      dragActive: false, dragLastX: 0, pinchDist: 0,
      mmDragging: false,
      canvas: null, ctx: null, mmCanvas: null, mmCtx: null,
      dpr: 1, viewW: 800, viewH: 400, fitScale: 0.8,
      rafId: null, lastFrameTs: 0, resizeObserver: null,

      initDom() {
        this.canvas = document.getElementById('battleCanvas');
        this.ctx = this.canvas.getContext('2d');
        this.mmCanvas = document.getElementById('battleMinimap');
        this.mmCtx = this.mmCanvas.getContext('2d');

        // 預先產生天空方塊雲與星空星點
        this.skyClouds = Array.from({ length: 7 }, (_, i) => ({
          x: i * 210 - 60, y: -230 - (i % 3) * 42, w: 68 + (i % 2) * 32, spd: 8 + (i % 3) * 4
        }));
        this.domainStars = Array.from({ length: 75 }, () => ({
          x: Math.random(), y: Math.random(), r: 1 + Math.random() * 2.4, p: Math.random() * Math.PI * 2
        }));

        // 鏡頭按鈕事件
        document.getElementById('zoomInBtn').onclick = () => this.adjustZoom(0.45);
        document.getElementById('zoomOutBtn').onclick = () => this.adjustZoom(-0.45);
        document.getElementById('zoomLabelBtn').onclick = () => {
          const steps = [1.0, 1.8, 2.6, 3.4];
          const next = steps.find(s => s > this.targetZoom + 0.1) || 1.0;
          this.targetZoom = next;
          this.followMode = next > 1.05;
          this.updateZoomUI();
        };
        document.getElementById('zoomFitBtn').onclick = () => {
          this.targetZoom = 1.0; this.camX = this.WORLD_W * 0.5; this.followMode = false; this.updateZoomUI();
        };
        document.getElementById('zoomFollowBtn').onclick = () => {
          this.followMode = !this.followMode;
          if (this.followMode && this.targetZoom < 1.5) this.targetZoom = 1.9;
          this.updateZoomUI();
        };

        // 畫布指標 / 觸控事件（滑鼠拖曳、滾輪、手機單指平移與雙指捏合）
        const c = this.canvas;
        c.addEventListener('wheel', e => {
          e.preventDefault();
          this.adjustZoom(e.deltaY < 0 ? 0.25 : -0.25);
        }, { passive: false });
        c.addEventListener('mousedown', e => {
          this.dragActive = true; this.dragLastX = e.clientX; this.followMode = false; this.updateZoomUI();
        });
        window.addEventListener('mousemove', e => {
          if (!this.dragActive || !this.active) return;
          const dx = e.clientX - this.dragLastX; this.dragLastX = e.clientX;
          this.panByPixels(dx);
        });
        window.addEventListener('mouseup', () => { this.dragActive = false; });

        c.addEventListener('touchstart', e => {
          if (e.touches.length === 1) {
            this.dragActive = true; this.dragLastX = e.touches[0].clientX; this.pinchDist = 0;
          } else if (e.touches.length === 2) {
            this.dragActive = false;
            this.pinchDist = Math.hypot(
              e.touches[0].clientX - e.touches[1].clientX,
              e.touches[0].clientY - e.touches[1].clientY
            );
          }
        }, { passive: true });
        c.addEventListener('touchmove', e => {
          if (!this.active && !this.paused) return;
          if (e.touches.length === 1 && this.dragActive) {
            const dx = e.touches[0].clientX - this.dragLastX; this.dragLastX = e.touches[0].clientX;
            if (Math.abs(dx) > 1.5) { this.followMode = false; this.updateZoomUI(); }
            this.panByPixels(dx);
          } else if (e.touches.length === 2 && this.pinchDist > 10) {
            e.preventDefault();
            const nd = Math.hypot(
              e.touches[0].clientX - e.touches[1].clientX,
              e.touches[0].clientY - e.touches[1].clientY
            );
            this.targetZoom = Math.max(this.minZoom, Math.min(this.maxZoom, this.targetZoom * (nd / this.pinchDist)));
            this.pinchDist = nd;
            this.updateZoomUI();
          }
        }, { passive: false });
        c.addEventListener('touchend', () => { this.dragActive = false; this.pinchDist = 0; });

        // 小地圖點擊/拖曳跳轉
        const mmWrap = document.getElementById('battleMinimapWrap');
        const jumpFromClientX = (clientX) => {
          const rect = mmWrap.getBoundingClientRect();
          const ratio = Math.max(0, Math.min(1, (clientX - rect.left) / Math.max(1, rect.width)));
          this.camX = ratio * this.WORLD_W;
          this.followMode = false;
          this.clampCamera();
          this.updateZoomUI();
        };
        mmWrap.addEventListener('mousedown', e => { this.mmDragging = true; jumpFromClientX(e.clientX); });
        window.addEventListener('mousemove', e => { if (this.mmDragging) jumpFromClientX(e.clientX); });
        window.addEventListener('mouseup', () => { this.mmDragging = false; });
        mmWrap.addEventListener('touchstart', e => { if (e.touches[0]) jumpFromClientX(e.touches[0].clientX); }, { passive: true });
        mmWrap.addEventListener('touchmove', e => { if (e.touches[0]) jumpFromClientX(e.touches[0].clientX); }, { passive: true });

        // 監聽容器大小變化
        if (typeof ResizeObserver !== 'undefined') {
          this.resizeObserver = new ResizeObserver(() => this.resizeCanvas());
          this.resizeObserver.observe(document.getElementById('battleCanvasWrap'));
        }
        window.addEventListener('resize', () => this.resizeCanvas());
      },

      adjustZoom(delta) {
        this.targetZoom = Math.max(this.minZoom, Math.min(this.maxZoom, this.targetZoom + delta));
        if (this.targetZoom <= 1.04) this.followMode = false;
        this.updateZoomUI();
      },
      panByPixels(dxPx) {
        const worldScale = Math.max(0.1, this.fitScale * this.camZoom);
        this.camX -= dxPx / worldScale;
        this.clampCamera();
      },
      clampCamera() {
        const worldScale = Math.max(0.1, this.fitScale * this.camZoom);
        const halfViewW = (this.viewW * 0.5) / worldScale;
        if (halfViewW >= this.WORLD_W * 0.5) {
          this.camX = this.WORLD_W * 0.5;
        } else {
          this.camX = Math.max(halfViewW, Math.min(this.WORLD_W - halfViewW, this.camX));
        }
      },
      updateZoomUI() {
        document.getElementById('zoomLabelBtn').textContent = `${this.targetZoom.toFixed(1)}x`;
        const fBtn = document.getElementById('zoomFollowBtn');
        fBtn.classList.toggle('btn-emerald', this.followMode);
        fBtn.classList.toggle('btn-slate', !this.followMode);
        document.getElementById('battleMinimapWrap').classList.toggle('hidden', this.camZoom < 1.15);
      },

      resizeCanvas() {
        const wrap = document.getElementById('battleCanvasWrap');
        if (!wrap || !this.canvas) return;
        const w = Math.max(100, wrap.clientWidth);
        const h = Math.max(120, wrap.clientHeight);
        this.dpr = Math.min(2, window.devicePixelRatio || 1);
        this.viewW = w; this.viewH = h;
        this.canvas.width = Math.round(w * this.dpr);
        this.canvas.height = Math.round(h * this.dpr);
        this.fitScale = w / this.WORLD_W;

        const mmWrap = document.getElementById('battleMinimapWrap');
        if (mmWrap && this.mmCanvas) {
          this.mmCanvas.width = Math.round(Math.max(160, mmWrap.clientWidth) * this.dpr);
          this.mmCanvas.height = Math.round(Math.max(16, mmWrap.clientHeight) * this.dpr);
        }
        this.clampCamera();
      },

      start(stageObj) {
        this.stage = stageObj;
        this.active = true;
        this.paused = false;
        this.timeScale = 1;
        this.battleTime = 0;
        this.playerBaseMaxHp = 2000; this.playerBaseHp = 2000;
        this.enemyBaseMaxHp = stageObj.enemy_base_hp || 2000; this.enemyBaseHp = this.enemyBaseMaxHp;
        this.money = SaveManager.hasPass('double_money') ? 520 : 260;
        this.walletLv = 1;
        this.cannonCharge = 0; this.cannonBeamTimer = 0; this.cannonRecoil = 0;
        this.autoSummon = SaveManager.hasPass('auto_summon') && Boolean(SaveManager.data.auto_summon_enabled);
        this.autoSummonTimer = 0.55; this.autoSummonIdx = 0;
        this.allies = []; this.enemies = [];
        this.projectiles = []; this.particles = []; this.slashArcs = [];
        this.lightningBolts = []; this.rings = []; this.floatingTexts = [];
        this.afterimages = []; this.groundCracks = []; this.domainSlashes = []; this.shadowHands = [];
        this.summonCooldowns = {}; this.skillCooldowns = {};
        this.activeDomain = null;
        this.shakeTimer = 0; this.hitStopTimer = 0; this.blackFlashTimer = 0; this.bossBannerTimer = 0; this.bossShockwaveDone = false;

        this.waves = (stageObj.waves || []).map(w => ({
          enemy_id: w.enemy_id, trigger: w.trigger || 'time',
          trigger_value: Number(w.trigger_value) || 1,
          repeat_interval: Number(w.repeat_interval) || 0,
          remaining: Math.max(1, Number(w.count) || 1),
          started: false, nextSpawn: 0
        }));

        // 環境飄落粒子（校舍微塵 / 森林花瓣 / 澀谷火星）
        this.ambientParticles = Array.from({ length: 28 }, () => ({
          x: Math.random() * this.WORLD_W,
          y: -Math.random() * 340,
          r: 2 + Math.random() * 2.5,
          spdY: 16 + Math.random() * 22,
          spdX: (Math.random() - 0.5) * 18
        }));

        document.getElementById('battleStageTitle').textContent = stageObj.name;
        document.getElementById('battleSpeedBtn').textContent = '1x';
        document.getElementById('battlePauseBtn').textContent = '暫停';
        document.getElementById('battleResultOverlay').classList.add('hidden');
        document.getElementById('bossBanner').classList.add('hidden');
        document.getElementById('domainCutin').classList.add('hidden');
        document.getElementById('domainStatusPill').classList.add('hidden');

        this.buildSummonBar();
        this.buildSkillBar();
        this.updateAutoBtnUI();

        requestAnimationFrame(() => {
          this.resizeCanvas();
          // 手機直向進入戰鬥時自動放大到舒適視野並追蹤前線
          const isPortrait = this.viewH > this.viewW;
          this.camZoom = isPortrait ? 2.0 : 1.15;
          this.targetZoom = this.camZoom;
          this.camX = this.WORLD_W * 0.55;
          this.followMode = isPortrait;
          this.updateZoomUI();
        });

        this.lastFrameTs = performance.now();
        if (this.rafId) cancelAnimationFrame(this.rafId);
        const loop = (ts) => {
          const rawDt = Math.min(0.05, Math.max(0.001, (ts - this.lastFrameTs) / 1000));
          this.lastFrameTs = ts;
          if (this.active && !this.paused) {
            if (this.hitStopTimer > 0) {
              this.hitStopTimer = Math.max(0, this.hitStopTimer - rawDt);
            } else {
              this.update(rawDt * this.timeScale, rawDt);
            }
          } else {
            this.animClock += rawDt;
            this.camZoom += (this.targetZoom - this.camZoom) * Math.min(1, rawDt * 10);
            this.clampCamera();
          }
          this.render();
          this.updateHUD();
          if (this.active || !document.getElementById('battleSection').classList.contains('hidden')) {
            this.rafId = requestAnimationFrame(loop);
          }
        };
        this.rafId = requestAnimationFrame(loop);
      },

      stop() {
        this.active = false;
        if (this.rafId) { cancelAnimationFrame(this.rafId); this.rafId = null; }
      },

      getWalletMax() { return 800 + (this.walletLv - 1) * 450; },
      getWalletIncome() { return Math.round((48 + (this.walletLv - 1) * 26) * (SaveManager.hasPass('double_money') ? 1.5 : 1)); },
      getWalletUpgradeCost() { return 140 + (this.walletLv - 1) * 160; },
      getCannonChargeSec() { return SaveManager.hasPass('overcharge_cannon') ? 11.25 : this.CANNON_CHARGE_SEC; },

      updateAutoBtnUI() {
        const btn = document.getElementById('battleAutoBtn');
        if (!btn) return;
        const owned = SaveManager.hasPass('auto_summon');
        btn.classList.remove('btn-slate', 'btn-emerald');
        if (!owned) { btn.classList.add('btn-slate'); btn.textContent = '🔒 自動'; }
        else if (this.autoSummon) { btn.classList.add('btn-emerald'); btn.textContent = '🤖 自動 ON'; }
        else { btn.classList.add('btn-slate'); btn.textContent = '🤖 自動 OFF'; }
      },

      toggleAutoSummon() {
        if (!SaveManager.hasPass('auto_summon')) {
          showToast('🔒 請先到「👑 VIP / 通行證」解鎖「自動出兵」通行證！');
          return;
        }
        this.autoSummon = !this.autoSummon;
        SaveManager.data.auto_summon_enabled = this.autoSummon;
        this.updateAutoBtnUI();
        SoundFX.play('click');
        showToast(this.autoSummon ? '🤖 已開啟自動輪流出兵！' : '已關閉自動出兵');
      },

      toggleSpeed() {
        const hasFast = SaveManager.hasPass('fast_mode');
        this.timeScale = hasFast ? (this.timeScale < 1.5 ? 2 : (this.timeScale < 2.5 ? 3 : 1)) : (this.timeScale < 1.5 ? 2 : 1);
        document.getElementById('battleSpeedBtn').textContent = `${this.timeScale}x`;
        SoundFX.play('click');
      },

      togglePause() {
        this.paused = !this.paused;
        document.getElementById('battlePauseBtn').textContent = this.paused ? '繼續' : '暫停';
        SoundFX.play('click');
      },

      buildSummonBar() {
        const bar = document.getElementById('battleSummonBar');
        bar.innerHTML = '';
        this.summonButtons = {};
        const team = SaveManager.getActiveTeam();
        if (team.length === 0) {
          bar.innerHTML = `<div class="flex items-center px-3 text-xs text-slate-400">尚未編入出戰角色</div>`;
          return;
        }
        team.forEach((cid, i) => {
          const stats = DataManager.getUnitStatsAtLevel(cid, SaveManager.getCharLevel(cid));
          if (!stats) return;
          const btn = document.createElement('button');
          btn.className = 'game-btn btn-slate shrink-0 w-[76px] sm:w-[92px] flex-col p-1 relative overflow-hidden';
          btn.style.background = `linear-gradient(180deg, ${shadeHex(stats.color_hex, 0.08)}, ${shadeHex(stats.color_hex, -0.45)})`;
          btn.style.borderColor = shadeHex(stats.color_hex, 0.35);
          btn.innerHTML = `
            <span class="absolute top-0.5 left-1 text-[9px] font-game opacity-70">${i < 9 ? i + 1 : 0}</span>
            <div class="cd-mask absolute inset-0 bg-black/65 pointer-events-none" style="height:0%; top:0;"></div>
            ${buildAvatarSVG(stats, 30, false)}
            <span class="text-[10px] font-black leading-none truncate max-w-full relative">${escapeHtml(stats.name.slice(0, 4))}</span>
            <span class="text-[10px] font-game text-amber-200 leading-none relative">$${stats.summon_cost}</span>
            <span class="cd-txt hidden absolute inset-0 flex items-center justify-center font-game text-sm text-white drop-shadow"></span>`;
          btn.onclick = () => this.summonAlly(cid);
          bar.appendChild(btn);
          this.summonButtons[cid] = {
            btn, stats,
            mask: btn.querySelector('.cd-mask'),
            cdTxt: btn.querySelector('.cd-txt')
          };
          this.summonCooldowns[cid] = 0;
        });
      },

      buildSkillBar() {
        const bar = document.getElementById('battleSkillBar');
        bar.innerHTML = '';
        this.skillButtons = {};
        const team = SaveManager.getActiveTeam();
        if (team.length === 0) {
          bar.innerHTML = `<span class="text-[10px] text-slate-500 px-2">尚無必殺技</span>`;
          return;
        }
        const label = document.createElement('span');
        label.className = 'shrink-0 text-[10px] sm:text-xs font-black text-fuchsia-300 px-1.5';
        label.textContent = '✨ 必殺/領域';
        bar.appendChild(label);

        team.forEach(cid => {
          const stats = DataManager.getUnitStatsAtLevel(cid, SaveManager.getCharLevel(cid));
          if (!stats || !stats.active_skill) return;
          const sk = stats.active_skill;
          const isDomain = String(sk.type || '').startsWith('domain_');
          const btn = document.createElement('button');
          btn.className = `game-btn shrink-0 px-2.5 py-1 text-[10px] sm:text-xs rounded-xl whitespace-nowrap ${isDomain ? 'btn-fuchsia' : 'btn-violet'}`;
          btn.innerHTML = `<span>${escapeHtml(sk.icon || '⚡')}</span><span>${escapeHtml(sk.name)}</span><span class="sk-cd font-game text-yellow-200 ml-0.5"></span>`;
          btn.onclick = () => this.triggerSkill(cid);
          bar.appendChild(btn);
          this.skillButtons[cid] = { btn, stats, sk, cdEl: btn.querySelector('.sk-cd') };
          this.skillCooldowns[cid] = 0; // 開場即可體驗必殺技與領域展開！
        });
      },

      upgradeWallet() {
        if (!this.active || this.paused || this.walletLv >= this.MAX_WALLET_LV) return;
        const cost = this.getWalletUpgradeCost();
        if (this.money < cost) return;
        this.money -= cost;
        this.walletLv += 1;
        SoundFX.play('upgrade');
        this.spawnText(this.PLAYER_BASE_X - 30, -118, `產速 Lv.${this.walletLv}!`, '#fbbf24', 18);
        this.spawnVfxBurst(this.PLAYER_BASE_X - 10, -82, '#fbbf24', 12, true);
      },

      fireCannon() {
        if (!this.active || this.paused || this.cannonCharge < this.getCannonChargeSec()) return;
        const isGoldCannon = SaveManager.hasPass('overcharge_cannon');
        const beamCol = isGoldCannon ? '#fbbf24' : '#38bdf8';
        this.cannonCharge = 0; this.cannonBeamTimer = 0.62; this.cannonRecoil = 24; this.shakeTimer = 0.45;
        SoundFX.play('cannon');
        this.rings.push({ x: this.PLAYER_BASE_X - 58, y: -56, r: 12, maxR: 135, color: beamCol, life: 0.42, maxLife: 0.42, ground: false });
        const dmg = Math.round((280 + this.walletLv * 55) * (isGoldCannon ? 1.4 : 1));
        for (const e of this.enemies) {
          if (e.state !== 'DEAD') {
            this.damageUnit(e, dmg, isGoldCannon ? '#fde047' : '#7dd3fc', true);
            this.spawnLightningBolt(e.x, -170, e.x, -10, beamCol, isGoldCannon);
            this.spawnGroundCrack(e.x, 34, beamCol);
            this.spawnVfxBurst(e.x, -26, beamCol, 12, true);
            if (e.kbCount > 0) this.forceKnockback(e, 165, 0.32);
          }
        }
      },

      summonAlly(cid) {
        if (!this.active || this.paused) return;
        if ((this.summonCooldowns[cid] || 0) > 0) return;
        const entry = this.summonButtons[cid];
        if (!entry || this.money < entry.stats.summon_cost) return;
        this.money -= entry.stats.summon_cost;
        this.summonCooldowns[cid] = entry.stats.summon_cooldown;
        SoundFX.play('summon');

        const u = this._createUnit(entry.stats, false, this.PLAYER_BASE_X - 42);
        this.allies.push(u);
        this.rings.push({ x: u.x, y: 0, r: 8, maxR: 52, color: u.color, life: 0.35, maxLife: 0.35, ground: true });
        this.spawnVfxBurst(u.x, -18, u.color, 9, false);
      },

      spawnEnemy(enemyId) {
        const stats = DataManager.getEnemy(enemyId);
        if (!stats) return;
        const u = this._createUnit(stats, true, this.ENEMY_BASE_X + 42);
        this.enemies.push(u);
        this.rings.push({ x: u.x, y: 0, r: 8, maxR: u.isBoss ? 92 : 42, color: '#ef4444', life: 0.36, maxLife: 0.36, ground: true });

        if (u.isBoss && !this.bossShockwaveDone) {
          this.bossShockwaveDone = true;
          this.shakeTimer = 0.55;
          SoundFX.play('boss');
          this.bossBannerTimer = 3.0;
          document.getElementById('bossBannerText').textContent = `${u.name} 降臨！`;
          document.getElementById('bossBanner').classList.remove('hidden');
          for (const a of this.allies) {
            if (a.state !== 'DEAD' && a.kbCount > 0) this.forceKnockback(a, 150, 0.34);
          }
          // 兩面宿儺 BOSS 登場自動展開「伏魔御廚子」
          if (enemyId === 'enemy_sukuna') {
            this.triggerDomain({
              kind: 'shrine', name: '伏魔御廚子', sub: 'DOMAIN EXPANSION · MALEVOLENT SHRINE',
              caster: u.name, duration: 7.0, isEnemy: true, tickDmg: 65
            });
          }
        }
      },

      _createUnit(stats, isEnemy, spawnX) {
        return {
          id: stats.id, name: stats.name, roleType: stats.role_type, isEnemy, isBoss: Boolean(stats.is_boss),
          color: stats.color_hex || (isEnemy ? '#ef4444' : '#38bdf8'),
          maxHp: stats.hp, hp: stats.hp, attack: stats.attack,
          attackInterval: stats.attack_interval, attackRange: stats.attack_range,
          moveSpeed: stats.move_speed, kbCount: stats.kb_count, isAoe: Boolean(stats.is_aoe),
          rewardGold: stats.reward_gold || 0, parsedEffects: stats.parsed_effects || [],
          x: spawnX, zOffset: (Math.random() - 0.5) * 18,
          scale: stats.is_boss ? 1.55 : (stats.role_type === '肉盾坦' ? 1.15 : (stats.role_type === '炮灰' ? 0.88 : 1.0)),
          radius: stats.is_boss ? 34 : (stats.role_type === '肉盾坦' ? 25 : 20),
          state: 'ADVANCE', attackTimer: 0.2, attackAnim: 0, kbTimer: 0, kbVelX: 0, kbSteps: 0,
          hitFlash: 0, deadTimer: 0, walkPhase: Math.random() * Math.PI * 2, spawnDrop: 18,
          effects: {}
        };
      },

      /* 觸發角色主動必殺技與電影級領域展開 */
      triggerSkill(cid) {
        if (!this.active || this.paused) return;
        const entry = this.skillButtons[cid];
        if (!entry || (this.skillCooldowns[cid] || 0) > 0) return;
        const { stats, sk } = entry;
        this.skillCooldowns[cid] = sk.cooldown || 20;
        const atkBase = stats.attack || 200;

        switch (sk.type) {
          case 'domain_void':
            this.triggerDomain({
              kind: 'void', name: sk.name, sub: 'DOMAIN EXPANSION · UNLIMITED VOID',
              caster: stats.name, duration: 8.0, isEnemy: false, tickDmg: Math.round(atkBase * 0.22)
            });
            for (const e of this.enemies) {
              if (e.state !== 'DEAD') {
                e.effects.stun = { timer: 4.5, power: 1 };
                this.damageUnit(e, Math.round(atkBase * 1.15), '#7dd3fc', true);
              }
            }
            break;

          case 'domain_shrine':
            this.triggerDomain({
              kind: 'shrine', name: sk.name, sub: 'DOMAIN EXPANSION · MALEVOLENT SHRINE',
              caster: stats.name, duration: 7.5, isEnemy: false, tickDmg: Math.round(atkBase * 0.35)
            });
            break;

          case 'domain_shadow':
            this.triggerDomain({
              kind: 'shadow', name: sk.name, sub: 'DOMAIN EXPANSION · CHIMERA SHADOW GARDEN',
              caster: stats.name, duration: 7.0, isEnemy: false, tickDmg: Math.round(atkBase * 0.28)
            });
            for (const e of this.enemies) {
              if (e.state !== 'DEAD') {
                e.effects.slow = { timer: 5.5, power: 0.65 };
                e.effects.poison = { timer: 5.0, tick: 0.8, interval: 0.8, power: Math.max(20, Math.round(atkBase * 0.25)) };
              }
            }
            break;

          case 'black_flash':
            SoundFX.play('blackflash');
            this.shakeTimer = 0.42; this.hitStopTimer = 0.07; this.blackFlashTimer = 0.28;
            this.spawnText(this.camX, -118, `⚡ ${sk.name}！`, '#fb7185', 28);
            this.enemies.filter(e => e.state !== 'DEAD').sort((a, b) => b.x - a.x).slice(0, 4).forEach(e => {
              this.damageUnit(e, Math.round(atkBase * 2.8), '#fb7185', true);
              this.spawnLightningBolt(e.x - 18, -170, e.x, -10, '#ef4444', true);
              this.spawnLightningBolt(e.x + 22, -135, e.x, -16, '#fb7185', true);
              this.spawnGroundCrack(e.x, 42, '#ef4444');
              this.rings.push({ x: e.x, y: -24, r: 8, maxR: 78, color: '#ef4444', life: 0.34, maxLife: 0.34, ground: false });
              this.spawnVfxBurst(e.x, -26, '#ef4444', 14, true);
              if (e.kbCount > 0) this.forceKnockback(e, 155, 0.28);
            });
            break;

          case 'global_stun':
            SoundFX.play('domain'); this.shakeTimer = 0.25;
            this.spawnText(this.camX, -110, `🗣️ ${sk.name}！`, '#e879f9', 26);
            for (const e of this.enemies) {
              if (e.state !== 'DEAD') {
                e.effects.stun = { timer: 3.2, power: 1 };
                e.effects.slow = { timer: 4.5, power: 0.5 };
                this.damageUnit(e, Math.round(atkBase * 1.0), '#d8b4fe', false);
              }
            }
            break;

          case 'global_heal':
            SoundFX.play('heal');
            this.playerBaseHp = Math.min(this.playerBaseMaxHp, this.playerBaseHp + 350);
            this.spawnText(this.PLAYER_BASE_X - 60, -110, `💚 ${sk.name}！`, '#4ade80', 22);
            for (const a of this.allies) {
              if (a.state !== 'DEAD') {
                const heal = Math.round(a.maxHp * 0.45);
                a.hp = Math.min(a.maxHp, a.hp + heal);
                this.spawnText(a.x, -56, `+${heal}`, '#4ade80', 14);
                this.spawnVfxBurst(a.x, -26, '#4ade80', 6, false);
              }
            }
            break;

          case 'push_all':
            SoundFX.play('cannon'); this.shakeTimer = 0.3;
            this.spawnText(this.camX, -108, `${sk.icon} ${sk.name}！`, '#fde047', 24);
            for (const e of this.enemies) {
              if (e.state !== 'DEAD') {
                this.damageUnit(e, Math.round(atkBase * 1.5), '#fde047', false);
                if (e.kbCount > 0) this.forceKnockback(e, 180, 0.35);
              }
            }
            break;

          case 'aoe_poison':
            SoundFX.play('hit');
            this.spawnText(this.camX, -108, `🔨 ${sk.name}！`, '#fb923c', 24);
            for (const e of this.enemies) {
              if (e.state !== 'DEAD') {
                this.damageUnit(e, Math.round(atkBase * 1.3), '#fb923c', false);
                e.effects.poison = { timer: 5.0, tick: 0.9, interval: 0.9, power: Math.max(25, Math.round(atkBase * 0.35)) };
              }
            }
            break;

          case 'gold_boost':
            SoundFX.play('upgrade');
            this.money = Math.min(this.getWalletMax(), this.money + 280);
            this.spawnText(this.PLAYER_BASE_X - 40, -105, '+$280 支援！', '#fbbf24', 20);
            break;

          case 'slash_wave':
          default:
            SoundFX.play('blackflash'); this.shakeTimer = 0.28;
            this.spawnText(this.camX, -108, `${sk.icon || '⚔️'} ${sk.name}！`, '#7dd3fc', 24);
            for (const e of this.enemies) {
              if (e.state !== 'DEAD') {
                this.slashArcs.push({ x: e.x, y: -28, r: 42, angle: -0.6 + Math.random() * 1.2, life: 0.26, maxLife: 0.26, color: stats.color_hex });
                this.damageUnit(e, Math.round(atkBase * 2.0), '#7dd3fc', true);
              }
            }
            break;
        }
      },

      triggerDomain(cfg) {
        SoundFX.play('domain');
        this.shakeTimer = 0.5;
        this.activeDomain = {
          ...cfg,
          timer: cfg.duration,
          maxDuration: cfg.duration,
          tickTimer: 0.65
        };

        // 播放上下黑邊電影級過場
        const cutin = document.getElementById('domainCutin');
        document.getElementById('domainCutinSub').textContent = cfg.sub || 'DOMAIN EXPANSION';
        document.getElementById('domainCutinTitle').textContent = `「${cfg.name}」`;
        document.getElementById('domainCutinCaster').textContent = `施術者：${cfg.caster}`;
        const mid = document.getElementById('domainCutinMid');
        mid.style.background = cfg.kind === 'shrine'
          ? 'linear-gradient(90deg, rgba(0,0,0,0.9), rgba(127,29,29,0.72), rgba(0,0,0,0.9))'
          : (cfg.kind === 'void'
            ? 'linear-gradient(90deg, rgba(2,6,23,0.92), rgba(14,165,233,0.65), rgba(2,6,23,0.92))'
            : 'linear-gradient(90deg, rgba(0,0,0,0.92), rgba(30,58,138,0.68), rgba(0,0,0,0.92))');
        cutin.classList.remove('hidden', 'domain-cutin-anim');
        void cutin.offsetWidth;
        cutin.classList.add('domain-cutin-anim');
        setTimeout(() => cutin.classList.add('hidden'), 1880);
      },

      update(dt, rawDt) {
        this.battleTime += dt;
        this.animClock += rawDt;
        this.money = Math.min(this.getWalletMax(), this.money + this.getWalletIncome() * dt);
        this.cannonCharge = Math.min(this.getCannonChargeSec(), this.cannonCharge + dt);
        if (this.cannonBeamTimer > 0) this.cannonBeamTimer = Math.max(0, this.cannonBeamTimer - dt);
        if (this.cannonRecoil > 0) this.cannonRecoil = Math.max(0, this.cannonRecoil - dt * 65);
        if (this.shakeTimer > 0) this.shakeTimer = Math.max(0, this.shakeTimer - rawDt);
        if (this.blackFlashTimer > 0) this.blackFlashTimer = Math.max(0, this.blackFlashTimer - rawDt);
        if (this.bossBannerTimer > 0) {
          this.bossBannerTimer -= rawDt;
          if (this.bossBannerTimer <= 0) document.getElementById('bossBanner').classList.add('hidden');
        }

        // 更新領域展開效果、全場斬擊雨與暗影觸手
        if (this.activeDomain) {
          const d = this.activeDomain;
          d.timer -= dt;
          d.tickTimer -= dt;
          if (d.kind === 'shrine' && this.domainSlashes.length < 22 && Math.random() < Math.min(1, dt * 18)) {
            this.domainSlashes.push({
              x: Math.random() * this.WORLD_W,
              y: -30 - Math.random() * 210,
              len: 90 + Math.random() * 140,
              angle: (Math.random() - 0.5) * 1.9,
              life: 0.18 + Math.random() * 0.1,
              maxLife: 0.28,
              color: Math.random() < 0.45 ? '#ef4444' : '#ffffff'
            });
          } else if (d.kind === 'shadow' && this.shadowHands.length < 14 && Math.random() < Math.min(1, dt * 10)) {
            this.shadowHands.push({
              x: 130 + Math.random() * (this.WORLD_W - 260),
              h: 0,
              targetH: 55 + Math.random() * 85,
              w: 14 + Math.random() * 12,
              life: 0.9,
              maxLife: 0.9
            });
          }
          if (d.tickTimer <= 0) {
            d.tickTimer = d.kind === 'shrine' ? 0.55 : 1.0;
            const pool = d.isEnemy ? this.allies : this.enemies;
            for (const target of pool) {
              if (target.state === 'DEAD') continue;
              if (d.kind === 'shrine') {
                this.slashArcs.push({
                  x: target.x + (Math.random() - 0.5) * 20, y: -22 - Math.random() * 26,
                  r: 36 + Math.random() * 14, angle: Math.random() * Math.PI,
                  life: 0.22, maxLife: 0.22, color: '#ef4444'
                });
              } else if (d.kind === 'void') {
                this.rings.push({ x: target.x, y: -32, r: 6, maxR: 48, color: '#7dd3fc', life: 0.35, maxLife: 0.35, ground: false });
              }
              this.damageUnit(target, d.tickDmg, d.kind === 'shrine' ? '#fca5a5' : '#93c5fd', false);
            }
          }
          if (d.timer <= 0) this.activeDomain = null;
        }

        // 雲朵與環境粒子
        for (const cl of this.skyClouds) {
          cl.x += cl.spd * rawDt;
          if (cl.x > this.WORLD_W + 120) cl.x = -140;
        }
        for (const ap of this.ambientParticles) {
          ap.y += ap.spdY * rawDt;
          ap.x += ap.spdX * rawDt;
          if (ap.y > 0) { ap.y = -340; ap.x = Math.random() * this.WORLD_W; }
        }

        // 冷卻倒數
        for (const cid of Object.keys(this.summonCooldowns)) {
          if (this.summonCooldowns[cid] > 0) this.summonCooldowns[cid] = Math.max(0, this.summonCooldowns[cid] - dt);
        }
        for (const cid of Object.keys(this.skillCooldowns)) {
          if (this.skillCooldowns[cid] > 0) this.skillCooldowns[cid] = Math.max(0, this.skillCooldowns[cid] - dt);
        }

        // 自動出兵通行證
        if (this.autoSummon) {
          this.autoSummonTimer -= dt;
          if (this.autoSummonTimer <= 0) {
            this.autoSummonTimer = 0.45;
            const teamIds = SaveManager.getActiveTeam();
            for (let k = 0; k < teamIds.length; k++) {
              const idx = (this.autoSummonIdx + k) % teamIds.length;
              const cid = teamIds[idx];
              const entry = this.summonButtons[cid];
              if (entry && (this.summonCooldowns[cid] || 0) <= 0 && this.money >= entry.stats.summon_cost) {
                this.summonAlly(cid);
                this.autoSummonIdx = (idx + 1) % teamIds.length;
                break;
              }
            }
          }
        }

        // 波次出怪
        const enemyRatio = this.enemyBaseHp / Math.max(1, this.enemyBaseMaxHp);
        for (const w of this.waves) {
          if (w.remaining <= 0) continue;
          if (!w.started) {
            if (w.trigger === 'time' && this.battleTime >= w.trigger_value) { w.started = true; w.nextSpawn = this.battleTime; }
            else if (w.trigger === 'base_hp_ratio' && enemyRatio <= w.trigger_value) { w.started = true; w.nextSpawn = this.battleTime; }
          }
          if (w.started && this.battleTime >= w.nextSpawn) {
            this.spawnEnemy(w.enemy_id);
            w.remaining -= 1;
            if (w.repeat_interval <= 0) {
              while (w.remaining > 0) { this.spawnEnemy(w.enemy_id); w.remaining -= 1; }
            } else {
              w.nextSpawn = this.battleTime + w.repeat_interval;
            }
          }
        }

        // 更新所有單位
        this._tickGroup(this.allies, dt);
        this._tickGroup(this.enemies, dt);
        this._softSeparate(this.allies, dt);
        this._softSeparate(this.enemies, dt);
        this.allies = this.allies.filter(u => u.state !== 'DEAD' || u.deadTimer > 0);
        this.enemies = this.enemies.filter(u => u.state !== 'DEAD' || u.deadTimer > 0);

        // 鏡頭平滑縮放與前線追蹤
        this.camZoom += (this.targetZoom - this.camZoom) * Math.min(1, rawDt * 9);
        if (this.followMode) {
          const aliveA = this.allies.filter(u => u.state !== 'DEAD');
          const aliveE = this.enemies.filter(u => u.state !== 'DEAD');
          let focusX = this.WORLD_W * 0.52;
          if (aliveA.length > 0 && aliveE.length > 0) {
            const frontA = Math.min(...aliveA.map(u => u.x));
            const frontE = Math.max(...aliveE.map(u => u.x));
            focusX = (frontA + frontE) * 0.5;
          } else if (aliveA.length > 0) {
            focusX = Math.min(...aliveA.map(u => u.x)) - 40;
          } else if (aliveE.length > 0) {
            focusX = Math.max(...aliveE.map(u => u.x)) + 40;
          }
          this.camX += (focusX - this.camX) * Math.min(1, rawDt * 4.5);
        }
        this.clampCamera();
        document.getElementById('battleMinimapWrap').classList.toggle('hidden', this.camZoom < 1.15);

        // 更新視覺特效（含投射物軌跡、殘影、地面裂紋、領域斬擊）
        this.projectiles = this.projectiles.filter(p => {
          p.life -= dt;
          const t = 1 - Math.max(0, p.life / p.maxLife);
          if (p.trail) {
            p.trail.push({ x: p.x, y: p.y });
            if (p.trail.length > 7) p.trail.shift();
          }
          p.x = p.x0 + (p.x1 - p.x0) * t;
          const arcH = p.kind === 'nail' || p.kind === 'slash' ? 4 : (p.kind === 'fireball' ? 28 : 18);
          p.y = p.y0 + (p.y1 - p.y0) * t - Math.sin(t * Math.PI) * arcH;
          return p.life > 0;
        });
        this.particles = this.particles.filter(p => {
          p.life -= dt;
          p.vy += p.g * dt;
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          p.rot += p.vrot * dt;
          if (p.y > 0) { p.y = 0; p.vy *= -0.45; p.vx *= 0.7; }
          return p.life > 0;
        });
        if (this.particles.length > 140) this.particles.splice(0, this.particles.length - 140);
        this.afterimages = this.afterimages.filter(a => { a.life -= rawDt; return a.life > 0; });
        this.groundCracks = this.groundCracks.filter(g => { g.life -= rawDt; return g.life > 0; });
        this.domainSlashes = this.domainSlashes.filter(s => { s.life -= rawDt; return s.life > 0; });
        this.shadowHands = this.shadowHands.filter(sh => {
          sh.life -= rawDt;
          const progress = 1 - Math.max(0, sh.life / sh.maxLife);
          sh.h = Math.sin(progress * Math.PI) * sh.targetH;
          return sh.life > 0;
        });
        this.slashArcs = this.slashArcs.filter(s => { s.life -= dt; return s.life > 0; });
        this.lightningBolts = this.lightningBolts.filter(b => { b.life -= dt; return b.life > 0; });
        this.rings = this.rings.filter(r => {
          r.life -= dt;
          const t = 1 - Math.max(0, r.life / r.maxLife);
          r.r = r.maxR * t;
          return r.life > 0;
        });
        this.floatingTexts = this.floatingTexts.filter(f => { f.life -= dt; f.y -= 36 * dt; return f.life > 0; });
      },

      _tickGroup(group, dt) {
        for (const u of group) {
          if (u.state === 'DEAD') { u.deadTimer -= dt; continue; }
          if (u.spawnDrop > 0) u.spawnDrop = Math.max(0, u.spawnDrop - dt * 95);
          if (u.hitFlash > 0) u.hitFlash -= dt;
          if (u.attackAnim > 0) u.attackAnim -= dt;
          if (u.attackTimer > 0) u.attackTimer -= dt;

          // 異常狀態處理
          for (const key of Object.keys(u.effects)) {
            const ef = u.effects[key];
            ef.timer -= dt;
            if (key === 'poison') {
              ef.tick -= dt;
              if (ef.tick <= 0) {
                ef.tick = ef.interval;
                this.damageUnit(u, ef.power, '#c084fc', false);
                if (u.state === 'DEAD') break;
              }
            }
            if (ef.timer <= 0) delete u.effects[key];
          }
          if (u.state === 'DEAD') continue;

          if (u.state === 'KNOCKBACK') {
            u.kbTimer -= dt;
            u.x = Math.max(this.ENEMY_BASE_X, Math.min(this.PLAYER_BASE_X, u.x + u.kbVelX * dt));
            if (u.kbTimer <= 0) u.state = 'ADVANCE';
            continue;
          }
          if (u.effects.stun) continue;

          const targets = this._acquireTargets(u);
          const canHitBase = u.roleType !== '輔助治療' && this._canHitBase(u);

          if (targets.length > 0 || canHitBase) {
            u.state = 'ATTACK';
            if (u.attackTimer <= 0) {
              this._executeAttack(u, targets, canHitBase);
              u.attackTimer = u.attackInterval;
              u.attackAnim = 0.24;
            }
          } else {
            u.state = 'ADVANCE';
            const dir = u.isEnemy ? 1 : -1;
            const slowMul = u.effects.slow ? Math.max(0.25, 1 - u.effects.slow.power) : 1;
            u.x = Math.max(this.ENEMY_BASE_X, Math.min(this.PLAYER_BASE_X, u.x + dir * u.moveSpeed * slowMul * dt));
            u.walkPhase += dt * 9 * slowMul;
          }
        }
      },

      _acquireTargets(u) {
        const found = [];
        const dir = u.isEnemy ? 1 : -1;
        if (u.roleType === '輔助治療') {
          const pool = u.isEnemy ? this.enemies : this.allies;
          let best = null, lowest = 0.99;
          for (const f of pool) {
            if (f === u || f.state === 'DEAD') continue;
            if (Math.abs(f.x - u.x) <= u.attackRange) {
              const r = f.hp / f.maxHp;
              if (r < lowest) { lowest = r; best = f; }
            }
          }
          if (best) found.push(best);
          return found;
        }
        const hostiles = u.isEnemy ? this.allies : this.enemies;
        let nearest = null, nearestDist = Infinity;
        for (const t of hostiles) {
          if (t.state === 'DEAD') continue;
          const diff = (t.x - u.x) * dir;
          if (diff >= -24 && diff <= u.attackRange) {
            if (u.isAoe) found.push(t);
            else if (diff < nearestDist) { nearestDist = diff; nearest = t; }
          }
        }
        if (!u.isAoe && nearest) found.push(nearest);
        return found;
      },

      _canHitBase(u) {
        const targetX = u.isEnemy ? this.PLAYER_BASE_X : this.ENEMY_BASE_X;
        const dir = u.isEnemy ? 1 : -1;
        return (targetX - u.x) * dir <= u.attackRange;
      },

      _executeAttack(u, targets, canHitBase) {
        if (u.roleType === '輔助治療') {
          for (const a of targets) {
            a.hp = Math.min(a.maxHp, a.hp + u.attack);
            this.spawnText(a.x, -54, `+${Math.round(u.attack)}`, '#4ade80', 14);
            this.spawnVfxBurst(a.x, -28, '#4ade80', 5, true);
            this.projectiles.push({ kind: 'heal', x0: u.x, y0: -28, x1: a.x, y1: -28, x: u.x, y: -28, color: '#4ade80', life: 0.24, maxLife: 0.24, trail: [] });
          }
          return;
        }
        const isRanged = u.attackRange >= 180;
        let hitAny = false;
        // 決定專屬投射物外觀
        const projKind = u.id === 'jjk_nobara' ? 'nail'
          : (u.id === 'jjk_gojo' ? (Math.random() < 0.35 ? 'purple' : (Math.random() < 0.5 ? 'red' : 'blue'))
          : (u.id === 'jjk_megumi' ? 'shadow'
          : (u.id === 'jjk_inumaki' ? 'soundwave'
          : (u.id === 'enemy_jogo' ? 'fireball'
          : (u.id === 'jjk_sukuna_ally' || u.id === 'enemy_sukuna' ? 'slash'
          : (u.id === 'jjk_yuta' ? 'beam'
          : (u.id === 'naruto_uzumaki' ? 'rasengan' : 'orb')))))));
        const projColor = projKind === 'purple' ? '#a855f7'
          : (projKind === 'red' ? '#ef4444'
          : (projKind === 'blue' ? '#38bdf8'
          : (projKind === 'fireball' ? '#f97316'
          : (projKind === 'nail' ? '#fb923c'
          : (projKind === 'rasengan' ? '#38bdf8' : u.color)))));

        // 衝刺揮擊殘影
        if (u.id === 'jjk_maki' || u.id === 'jjk_yuji' || u.id === 'jjk_gojo' || u.id === 'jjk_todo' || u.id === 'naruto_uzumaki') {
          this.spawnAfterimage(u);
        }

        for (const t of targets) {
          hitAny = true;
          if (isRanged || projKind === 'slash' || projKind === 'rasengan') {
            this.projectiles.push({
              kind: projKind, x0: u.x, y0: -28 * u.scale, x1: t.x, y1: -26 * t.scale,
              x: u.x, y: -28 * u.scale, color: projColor,
              life: projKind === 'purple' ? 0.30 : 0.22,
              maxLife: projKind === 'purple' ? 0.30 : 0.22, trail: []
            });
            if (projKind === 'purple') {
              this.rings.push({ x: t.x, y: -24, r: 6, maxR: 72, color: '#a855f7', life: 0.32, maxLife: 0.32, ground: false });
              this.spawnGroundCrack(t.x, 38, '#c084fc');
            }
          } else {
            this.slashArcs.push({
              x: (u.x + t.x) * 0.5, y: -26, r: 28 * u.scale,
              angle: u.isEnemy ? 0 : Math.PI, life: 0.22, maxLife: 0.22, color: u.id === 'jjk_nanami' ? '#facc15' : u.color
            });
            if (u.id === 'jjk_nanami') {
              // 十劃咒法七三標記閃光
              this.spawnText(t.x, -66, '7 : 3', '#facc15', 13);
            } else if (u.id === 'jjk_todo' || u.id === 'op_luffy') {
              this.rings.push({ x: t.x, y: -24, r: 8, maxR: 58, color: '#fde047', life: 0.26, maxLife: 0.26, ground: false });
              this.spawnGroundCrack(t.x, 28, '#f59e0b');
            }
          }
          const isHeavy = u.id === 'jjk_yuji' && Math.random() < 0.25;
          const dmg = isHeavy ? Math.round(u.attack * 1.85) : u.attack;
          if (isHeavy) {
            this.blackFlashTimer = 0.2;
            this.hitStopTimer = 0.04;
            this.shakeTimer = Math.max(this.shakeTimer, 0.22);
            this.spawnLightningBolt(u.x, -32, t.x, -26, '#ef4444', true);
            this.spawnLightningBolt(t.x - 16, -68, t.x + 12, -4, '#fb7185', true);
            this.spawnGroundCrack(t.x, 34, '#ef4444');
            this.rings.push({ x: t.x, y: -24, r: 8, maxR: 64, color: '#ef4444', life: 0.28, maxLife: 0.28, ground: false });
            this.spawnText(t.x, -76, '⚡ 黑閃!', '#fb7185', 19);
          }
          this.damageUnit(t, dmg, u.isEnemy ? '#fca5a5' : '#fde047', isHeavy);
          this._applyOnHitEffects(u, t);
        }
        if (canHitBase && (u.isAoe || !hitAny)) {
          const bx = u.isEnemy ? this.PLAYER_BASE_X : this.ENEMY_BASE_X;
          if (isRanged) {
            this.projectiles.push({
              kind: projKind, x0: u.x, y0: -28 * u.scale, x1: bx, y1: -44,
              x: u.x, y: -28 * u.scale, color: projColor, life: 0.22, maxLife: 0.22, trail: []
            });
          }
          this._hitBase(u.isEnemy, u.attack);
        }
        if (u.parsedEffects.some(e => e.type === 'heal')) {
          u.hp = Math.min(u.maxHp, u.hp + u.attack * 0.28);
        }
      },

      _applyOnHitEffects(attacker, target) {
        if (target.state === 'DEAD') return;
        for (const ef of attacker.parsedEffects) {
          if (ef.type === 'heal' || Math.random() > (ef.chance ?? 1)) continue;
          if (ef.type === 'knockback') {
            if (target.kbCount > 0) this.forceKnockback(target, ef.power || 70, ef.duration || 0.22);
            else this.spawnText(target.x, -62, '免疫', '#fbbf24', 12);
          } else if (ef.type === 'slow') {
            target.effects.slow = { timer: ef.duration || 3.0, power: ef.power || 0.45 };
          } else if (ef.type === 'stun') {
            target.effects.stun = { timer: ef.duration || 1.5, power: 1 };
          } else if (ef.type === 'poison') {
            target.effects.poison = {
              timer: ef.duration || 4.0, tick: ef.tickInterval || 1.0,
              interval: ef.tickInterval || 1.0, power: Math.max(10, Math.round(attacker.attack * (ef.power || 0.25)))
            };
          }
        }
      },

      damageUnit(u, amount, color, heavy = false) {
        if (u.state === 'DEAD') return;
        const dmg = Math.max(1, Math.round(amount));
        u.hp = Math.max(0, u.hp - dmg);
        u.hitFlash = 0.14;
        this.spawnText(u.x + (Math.random() - 0.5) * 16, -48 * u.scale, `-${dmg}`, color, heavy ? 17 : 13);

        if (u.hp <= 0) {
          u.state = 'DEAD';
          u.deadTimer = 0.32;
          SoundFX.play('kill');
          // Roblox R6 七部位方塊碎裂彈跳效果
          for (let i = 0; i < 7; i++) {
            this.particles.push({
              x: u.x + (Math.random() - 0.5) * 14, y: -18 - Math.random() * 26,
              vx: (Math.random() - 0.5) * 200, vy: -90 - Math.random() * 140,
              g: 520, size: 7 + Math.random() * 6, rot: Math.random() * 6, vrot: (Math.random() - 0.5) * 14,
              color: i === 0 ? '#fde2c8' : u.color, life: 0.75 + Math.random() * 0.35, maxLife: 1.1
            });
          }
          if (u.isEnemy && u.rewardGold > 0) {
            const gainGold = u.rewardGold * (SaveManager.hasPass('double_money') ? 2 : 1);
            this.money = Math.min(this.getWalletMax(), this.money + gainGold);
            this.spawnText(u.x, -68 * u.scale, `+$${gainGold}`, '#fbbf24', 15);
          }
          return;
        }
        if (u.kbCount > 0) {
          const steps = Math.floor((1 - u.hp / u.maxHp) * u.kbCount);
          if (steps > u.kbSteps) { u.kbSteps = steps; this.forceKnockback(u, 78, 0.22); }
        }
      },

      forceKnockback(u, dist, dur) {
        if (u.state === 'DEAD') return;
        this.spawnAfterimage(u);
        u.state = 'KNOCKBACK';
        u.kbTimer = dur;
        u.kbVelX = ((u.isEnemy ? -1 : 1) * dist) / dur;
      },

      spawnAfterimage(u) {
        if (this.afterimages.length > 28) this.afterimages.shift();
        this.afterimages.push({
          x: u.x, y: u.zOffset - u.spawnDrop, scale: u.scale,
          color: u.color, life: 0.26, maxLife: 0.26
        });
      },

      spawnGroundCrack(x, radius = 30, glowColor = '#f97316') {
        if (this.groundCracks.length > 14) this.groundCracks.shift();
        this.groundCracks.push({
          x, r: radius, color: glowColor, life: 1.5, maxLife: 1.5
        });
      },

      _softSeparate(group, dt) {
        for (let i = 0; i < group.length; i++) {
          const a = group[i];
          if (a.state !== 'ADVANCE') continue;
          for (let j = i + 1; j < group.length; j++) {
            const b = group[j];
            if (b.state === 'DEAD') continue;
            const dx = a.x - b.x;
            if (Math.abs(dx) < 16) {
              const push = (16 - Math.abs(dx)) * 1.4 * dt * (dx >= 0 ? 1 : -1);
              a.x = Math.max(this.ENEMY_BASE_X, Math.min(this.PLAYER_BASE_X, a.x + push));
              b.x = Math.max(this.ENEMY_BASE_X, Math.min(this.PLAYER_BASE_X, b.x - push));
            }
          }
        }
      },

      _hitBase(isEnemyAttacker, dmg) {
        if (!this.active) return;
        if (isEnemyAttacker) {
          this.playerBaseHp = Math.max(0, this.playerBaseHp - dmg);
          this.shakeTimer = 0.14;
          if (this.playerBaseHp <= 0) this.finish(false);
        } else {
          this.enemyBaseHp = Math.max(0, this.enemyBaseHp - dmg);
          this.shakeTimer = 0.14;
          if (this.enemyBaseHp <= 0) this.finish(true);
        }
      },

      finish(victory) {
        this.active = false;
        SoundFX.play(victory ? 'victory' : 'defeat');
        const overlay = document.getElementById('battleResultOverlay');
        const card = document.getElementById('battleResultCard');
        overlay.classList.remove('hidden');
        if (victory) {
          const r = SaveManager.recordStageClear(this.stage);
          card.innerHTML = `
            <div class="text-4xl">🏆</div>
            <div class="text-2xl sm:text-3xl font-black text-emerald-300">勝利！成功祓除</div>
            <div class="grid grid-cols-3 gap-2.5 text-center">
              <div class="p-3 rounded-xl bg-slate-800/80 border border-emerald-400/30"><div class="text-xs text-slate-400">XP</div><div class="text-lg font-black text-emerald-300">+${r.xp}</div></div>
              <div class="p-3 rounded-xl bg-slate-800/80 border border-violet-400/30"><div class="text-xs text-slate-400">咒玉</div><div class="text-lg font-black text-violet-300">+${r.cur}</div></div>
              <div class="p-3 rounded-xl bg-slate-800/80 border border-amber-400/30"><div class="text-xs text-slate-400">金幣</div><div class="text-lg font-black text-amber-300">+${r.gold}</div></div>
            </div>
            ${r.bonusTags.length > 0 ? `<div class="flex flex-wrap justify-center gap-1.5">${r.bonusTags.map(tag => `<span class="px-2.5 py-0.5 rounded-full vip-badge text-[11px] font-black">${escapeHtml(tag)} 已生效</span>`).join('')}</div>` : ''}
            ${r.unlockedName ? `<div class="p-3 rounded-xl bg-sky-500/20 border border-sky-400 text-sky-200 font-black text-sm">★ 解鎖新角色：${escapeHtml(r.unlockedName)}！</div>` : ''}
            <div class="flex justify-center gap-3 pt-1">
              <button id="resRetryBtn" class="game-btn btn-emerald px-5 py-2.5 text-sm">再次挑戰</button>
              <button id="resBackBtn" class="game-btn btn-cyan px-5 py-2.5 text-sm">返回地圖</button>
            </div>`;
        } else {
          card.innerHTML = `
            <div class="text-4xl">💥</div>
            <div class="text-2xl sm:text-3xl font-black text-rose-400">戰敗⋯⋯</div>
            <p class="text-sm text-slate-300">試著強化角色等級、升級產速，或善用領域展開反打吧！</p>
            <div class="flex justify-center gap-3 pt-1">
              <button id="resRetryBtn" class="game-btn btn-amber px-5 py-2.5 text-sm">重新挑戰</button>
              <button id="resBackBtn" class="game-btn btn-slate px-5 py-2.5 text-sm">返回地圖</button>
            </div>`;
        }
        document.getElementById('resRetryBtn').onclick = () => this.start(this.stage);
        document.getElementById('resBackBtn').onclick = () => { this.stop(); AppUI.navigate('stages'); };
      },

      spawnVfxBurst(x, y, color, count, upward) {
        for (let i = 0; i < count; i++) {
          this.particles.push({
            x, y, vx: (Math.random() - 0.5) * 160, vy: upward ? (-80 - Math.random() * 140) : (-40 - Math.random() * 90),
            g: upward ? 260 : 380, size: 4 + Math.random() * 4, rot: 0, vrot: 6, color, life: 0.45 + Math.random() * 0.2, maxLife: 0.65
          });
        }
      },

      spawnLightningBolt(x0, y0, x1, y1, color, isBlackFlash) {
        const pts = [{ x: x0, y: y0 }];
        for (let i = 1; i < 6; i++) {
          const t = i / 6;
          pts.push({
            x: x0 + (x1 - x0) * t + (Math.random() - 0.5) * 28,
            y: y0 + (y1 - y0) * t + (Math.random() - 0.5) * 12
          });
        }
        pts.push({ x: x1, y: y1 });
        this.lightningBolts.push({ pts, color, isBlackFlash, life: 0.24, maxLife: 0.24 });
      },

      spawnText(x, y, text, color, size = 15) {
        this.floatingTexts.push({ x, y, text, color, size, life: 0.8, maxLife: 0.8 });
      },

      updateHUD() {
        if (!this.stage) return;
        document.getElementById('battleMoneyBadge').textContent = `$${Math.floor(this.money)} / ${this.getWalletMax()}`;
        document.getElementById('enemyBaseHpText').textContent = Math.max(0, Math.round(this.enemyBaseHp));
        document.getElementById('playerBaseHpText').textContent = Math.max(0, Math.round(this.playerBaseHp));

        const wBtn = document.getElementById('battleWalletBtn');
        const wCost = this.getWalletUpgradeCost();
        document.getElementById('walletLvText').textContent = this.walletLv >= this.MAX_WALLET_LV ? '產速 MAX' : `產速 Lv.${this.walletLv}`;
        document.getElementById('walletCostText').textContent = this.walletLv >= this.MAX_WALLET_LV ? '已滿級' : `$${wCost}`;
        document.getElementById('walletRateText').textContent = `+${this.getWalletIncome()}/s`;
        wBtn.disabled = this.walletLv >= this.MAX_WALLET_LV || this.money < wCost;

        const pct = Math.min(100, Math.round((this.cannonCharge / this.getCannonChargeSec()) * 100));
        const cBtn = document.getElementById('battleCannonBtn');
        document.getElementById('cannonFillBar').style.height = `${pct}%`;
        document.getElementById('cannonPctText').textContent = pct >= 100 ? '發射!' : `${pct}%`;
        cBtn.disabled = pct < 100;
        cBtn.classList.toggle('cannon-ready', pct >= 100);

        for (const cid of Object.keys(this.summonButtons)) {
          const e = this.summonButtons[cid];
          const cd = this.summonCooldowns[cid] || 0;
          const maxCd = e.stats.summon_cooldown || 1;
          e.mask.style.height = cd > 0.05 ? `${Math.min(100, (cd / maxCd) * 100)}%` : '0%';
          e.cdTxt.classList.toggle('hidden', cd <= 0.05);
          e.cdTxt.textContent = cd > 0.05 ? `${cd.toFixed(1)}` : '';
          e.btn.disabled = cd > 0.05 || this.money < e.stats.summon_cost;
        }

        for (const cid of Object.keys(this.skillButtons)) {
          const e = this.skillButtons[cid];
          const cd = this.skillCooldowns[cid] || 0;
          e.cdEl.textContent = cd > 0.05 ? `${Math.ceil(cd)}s` : '';
          e.btn.disabled = cd > 0.05;
          e.btn.classList.toggle('skill-ready', cd <= 0.05);
        }

        const pill = document.getElementById('domainStatusPill');
        if (this.activeDomain) {
          pill.classList.remove('hidden');
          pill.textContent = `🌀 領域展開中：${this.activeDomain.name} (${this.activeDomain.timer.toFixed(1)}s)`;
        } else {
          pill.classList.add('hidden');
        }
      },

      /* ===================== 主畫面渲染（Roblox 2.5D + 領域背景） ===================== */
      render() {
        const ctx = this.ctx;
        if (!ctx || !this.stage) return;
        const w = this.viewW, h = this.viewH;

        ctx.save();
        ctx.scale(this.dpr, this.dpr);

        // 畫面震動
        const sx = this.shakeTimer > 0 ? (Math.random() - 0.5) * 10 : 0;
        const sy = this.shakeTimer > 0 ? (Math.random() - 0.5) * 8 : 0;

        // 1. 滿版天空背景 / 領域展開專屬空間
        const theme = this.stage.theme || 'school';
        if (this.activeDomain) {
          this._drawDomainBackdrop(ctx, this.activeDomain, w, h);
        } else {
          const sky = ctx.createLinearGradient(0, 0, 0, h);
          if (theme === 'forest') {
            sky.addColorStop(0, '#064e3b'); sky.addColorStop(0.65, '#15803d'); sky.addColorStop(1, '#0f172a');
          } else if (theme === 'shibuya') {
            sky.addColorStop(0, '#1e1b4b'); sky.addColorStop(0.6, '#4c1d95'); sky.addColorStop(1, '#0f172a');
          } else {
            sky.addColorStop(0, '#0f172a'); sky.addColorStop(0.62, '#1e3a5f'); sky.addColorStop(1, '#0b1120');
          }
          ctx.fillStyle = sky;
          ctx.fillRect(0, 0, w, h);
        }

        // 2. 轉換至世界座標（地面永遠位於畫面 68% 處，上方滿天空、下方滿積木 Baseplate）
        const worldScale = this.fitScale * this.camZoom;
        const groundScreenY = Math.round(h * 0.68);
        ctx.save();
        ctx.translate(w * 0.5 + sx, groundScreenY + sy);
        ctx.scale(worldScale, worldScale);
        ctx.translate(-this.camX, 0);

        // 延展滿版的積木顆粒地面 Baseplate（左右延伸超寬不露邊）
        const baseL = this.camX - (w / worldScale) - 100;
        const baseW = (w / worldScale) * 2 + 200;
        ctx.fillStyle = this.activeDomain?.kind === 'shrine' ? '#1c050a'
          : (this.activeDomain?.kind === 'shadow' ? '#050816'
          : (theme === 'forest' ? '#14532d' : (theme === 'shibuya' ? '#1e1b4b' : '#1e293b')));
        ctx.fillRect(baseL, -4, baseW, 560);
        ctx.fillStyle = this.activeDomain?.kind === 'shrine' ? '#dc2626'
          : (this.activeDomain?.kind === 'void' ? '#e0f2fe'
          : (theme === 'forest' ? '#22c55e' : (theme === 'shibuya' ? '#7c3aed' : '#38bdf8')));
        ctx.fillRect(baseL, -5, baseW, 5);

        // Roblox 積木顆粒 Studs 排列
        ctx.fillStyle = 'rgba(255,255,255,0.09)';
        const startStud = Math.floor(baseL / 44) * 44;
        for (let x = startStud; x < baseL + baseW; x += 44) {
          ctx.fillRect(x + 8, 8, 18, 6);
          ctx.fillRect(x + 28, 28, 18, 6);
        }

        // 地面裂紋 / 衝擊焦痕
        for (const g of this.groundCracks) {
          ctx.save();
          ctx.globalAlpha = Math.max(0, g.life / g.maxLife) * 0.78;
          ctx.strokeStyle = g.color; ctx.lineWidth = 2.5;
          ctx.beginPath(); ctx.ellipse(g.x, 0, g.r, g.r * 0.24, 0, 0, Math.PI * 2); ctx.stroke();
          ctx.strokeStyle = '#09090b'; ctx.lineWidth = 2;
          for (let i = 0; i < 6; i++) {
            const ang = (i / 6) * Math.PI * 2 + 0.3;
            ctx.beginPath();
            ctx.moveTo(g.x, 0);
            ctx.lineTo(g.x + Math.cos(ang) * g.r * 1.15, Math.sin(ang) * g.r * 0.28);
            ctx.stroke();
          }
          ctx.restore();
        }

        // 領域展開中繪製伏魔御廚子或嵌合暗影觸手；平時繪製場景
        if (this.activeDomain && this.activeDomain.kind === 'shrine') {
          this._drawMalevolentShrine(ctx, this.WORLD_W * 0.5, 0);
        } else if (this.activeDomain && this.activeDomain.kind === 'shadow') {
          this._drawShadowTendrils(ctx);
        } else if (!this.activeDomain) {
          this._drawScenery(ctx, theme);
        }

        // 地面環境粒子
        ctx.fillStyle = this.activeDomain?.kind === 'shrine' ? 'rgba(239,68,68,0.65)'
          : (theme === 'shibuya' ? 'rgba(251,146,60,0.55)'
          : (theme === 'forest' ? 'rgba(134,239,172,0.55)' : 'rgba(255,255,255,0.45)'));
        for (const ap of this.ambientParticles) {
          ctx.fillRect(ap.x, ap.y, ap.r, ap.r);
        }

        // 3. 2.5D 堡壘據點
        this._drawBase3D(ctx, this.ENEMY_BASE_X, 0, true, this.enemyBaseHp / Math.max(1, this.enemyBaseMaxHp));
        this._drawBase3D(ctx, this.PLAYER_BASE_X, 0, false, this.playerBaseHp / Math.max(1, this.playerBaseMaxHp));

        // 3.5 高速衝刺/擊退殘影
        for (const a of this.afterimages) {
          ctx.save();
          ctx.globalAlpha = Math.max(0, a.life / a.maxLife) * 0.4;
          ctx.fillStyle = a.color;
          ctx.fillRect(a.x - 11 * a.scale, a.y - 38 * a.scale, 22 * a.scale, 36 * a.scale);
          ctx.fillRect(a.x - 9 * a.scale, a.y - 56 * a.scale, 18 * a.scale, 18 * a.scale);
          ctx.restore();
        }

        // 4. 依深度排序繪製所有 2.5D R6 角色
        const allUnits = [...this.allies, ...this.enemies].sort((a, b) => a.zOffset - b.zOffset);
        for (const u of allUnits) {
          this._drawUnitR6(ctx, u);
        }

        // 5. 咒力砲動態能量光束
        if (this.cannonBeamTimer > 0) {
          const beamRatio = this.cannonBeamTimer / 0.62;
          const beamH = 68 * beamRatio;
          const isGold = SaveManager.hasPass('overcharge_cannon');
          const grad = ctx.createLinearGradient(0, -56 - beamH, 0, -56 + beamH);
          grad.addColorStop(0, isGold ? 'rgba(250,204,21,0)' : 'rgba(56,189,248,0)');
          grad.addColorStop(0.35, isGold ? 'rgba(245,158,11,0.85)' : 'rgba(14,165,233,0.78)');
          grad.addColorStop(0.5, 'rgba(255,255,255,1)');
          grad.addColorStop(0.65, isGold ? 'rgba(245,158,11,0.85)' : 'rgba(14,165,233,0.78)');
          grad.addColorStop(1, isGold ? 'rgba(250,204,21,0)' : 'rgba(56,189,248,0)');
          ctx.fillStyle = grad;
          ctx.fillRect(this.ENEMY_BASE_X, -56 - beamH, this.PLAYER_BASE_X - this.ENEMY_BASE_X - 40, beamH * 2);
        }

        // 5.5 領域斬擊風暴線條（伏魔御廚子）
        for (const ds of this.domainSlashes) {
          ctx.save();
          ctx.translate(ds.x, ds.y); ctx.rotate(ds.angle);
          ctx.globalAlpha = Math.max(0, ds.life / ds.maxLife);
          ctx.strokeStyle = ds.color; ctx.lineWidth = 4;
          ctx.beginPath(); ctx.moveTo(-ds.len * 0.5, 0); ctx.lineTo(ds.len * 0.5, 0); ctx.stroke();
          ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 1.5;
          ctx.beginPath(); ctx.moveTo(-ds.len * 0.4, 0); ctx.lineTo(ds.len * 0.4, 0); ctx.stroke();
          ctx.restore();
        }

        // 6. 衝擊環、特色投射物、刀光、閃電、碎裂積木、浮動傷害
        for (const r of this.rings) {
          const alpha = Math.max(0, r.life / r.maxLife);
          ctx.save();
          ctx.strokeStyle = r.color;
          ctx.globalAlpha = alpha;
          ctx.lineWidth = 3.5;
          ctx.beginPath();
          if (r.ground) ctx.ellipse(r.x, r.y, r.r, r.r * 0.3, 0, 0, Math.PI * 2);
          else ctx.arc(r.x, r.y, r.r, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();
        }
        for (const p of this.projectiles) {
          this._drawProjectile(ctx, p);
        }
        for (const s of this.slashArcs) {
          ctx.save();
          ctx.translate(s.x, s.y); ctx.rotate(s.angle);
          ctx.globalAlpha = Math.max(0, s.life / s.maxLife);
          ctx.strokeStyle = '#09090b'; ctx.lineWidth = 10;
          ctx.beginPath(); ctx.arc(0, 0, s.r, -0.95, 0.95); ctx.stroke();
          ctx.strokeStyle = s.color; ctx.lineWidth = 6;
          ctx.beginPath(); ctx.arc(0, 0, s.r, -0.9, 0.9); ctx.stroke();
          ctx.strokeStyle = '#fff'; ctx.lineWidth = 2.5;
          ctx.beginPath(); ctx.arc(0, 0, s.r, -0.8, 0.8); ctx.stroke();
          ctx.restore();
        }
        for (const b of this.lightningBolts) {
          ctx.save();
          ctx.globalAlpha = Math.max(0, b.life / b.maxLife);
          ctx.strokeStyle = b.isBlackFlash ? '#09090b' : '#ffffff';
          ctx.lineWidth = 8; ctx.beginPath();
          b.pts.forEach((pt, idx) => idx === 0 ? ctx.moveTo(pt.x, pt.y) : ctx.lineTo(pt.x, pt.y));
          ctx.stroke();
          ctx.strokeStyle = b.color; ctx.lineWidth = 3.2; ctx.stroke();
          ctx.restore();
        }
        for (const p of this.particles) {
          ctx.save();
          ctx.translate(p.x, p.y); ctx.rotate(p.rot);
          ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.size * 0.5, -p.size * 0.5, p.size, p.size);
          ctx.strokeStyle = 'rgba(0,0,0,0.45)'; ctx.lineWidth = 1;
          ctx.strokeRect(-p.size * 0.5, -p.size * 0.5, p.size, p.size);
          ctx.restore();
        }
        ctx.textAlign = 'center';
        for (const f of this.floatingTexts) {
          ctx.save();
          ctx.globalAlpha = Math.max(0, f.life / f.maxLife);
          ctx.font = `900 ${f.size}px "Fredoka", "Noto Sans TC", sans-serif`;
          ctx.strokeStyle = '#09090b'; ctx.lineWidth = 3.5;
          ctx.strokeText(f.text, f.x, f.y);
          ctx.fillStyle = f.color;
          ctx.fillText(f.text, f.x, f.y);
          ctx.restore();
        }

        ctx.restore();

        // 7. 黑閃電影感全螢幕暗紅衝擊閃光
        if (this.blackFlashTimer > 0) {
          const bfA = Math.min(0.65, (this.blackFlashTimer / 0.28) * 0.65);
          const vgrad = ctx.createRadialGradient(w * 0.5, h * 0.5, Math.min(w, h) * 0.15, w * 0.5, h * 0.5, Math.max(w, h) * 0.72);
          vgrad.addColorStop(0, `rgba(255,255,255,${bfA * 0.15})`);
          vgrad.addColorStop(0.65, `rgba(185,28,28,${bfA * 0.45})`);
          vgrad.addColorStop(1, `rgba(9,9,11,${bfA * 0.95})`);
          ctx.fillStyle = vgrad;
          ctx.fillRect(0, 0, w, h);
        }

        ctx.restore();

        // 更新小地圖
        if (this.camZoom >= 1.15) this._renderMinimap();
      },

      _drawProjectile(ctx, p) {
        // 殘影軌跡
        if (p.trail && p.trail.length > 1) {
          ctx.save();
          ctx.strokeStyle = p.color;
          ctx.lineCap = 'round';
          for (let i = 1; i < p.trail.length; i++) {
            ctx.globalAlpha = (i / p.trail.length) * 0.45;
            ctx.lineWidth = (i / p.trail.length) * (p.kind === 'purple' ? 14 : 7);
            ctx.beginPath();
            ctx.moveTo(p.trail[i - 1].x, p.trail[i - 1].y);
            ctx.lineTo(p.trail[i].x, p.trail[i].y);
            ctx.stroke();
          }
          ctx.restore();
        }
        ctx.save();
        ctx.translate(p.x, p.y);
        const angle = Math.atan2(p.y1 - p.y0, p.x1 - p.x0);
        if (p.kind === 'nail') {
          ctx.rotate(angle);
          ctx.fillStyle = '#cbd5e1'; ctx.fillRect(-10, -2, 18, 4);
          ctx.fillStyle = '#f97316'; ctx.fillRect(-12, -4, 4, 8);
          ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.moveTo(8, -2.5); ctx.lineTo(15, 0); ctx.lineTo(8, 2.5); ctx.fill();
        } else if (p.kind === 'purple') {
          const g = ctx.createRadialGradient(0, 0, 2, 0, 0, 22);
          g.addColorStop(0, '#ffffff'); g.addColorStop(0.4, '#c084fc'); g.addColorStop(1, 'rgba(88,28,135,0)');
          ctx.fillStyle = g; ctx.beginPath(); ctx.arc(0, 0, 22, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 2;
          ctx.beginPath(); ctx.arc(0, 0, 14, this.animClock * 9, this.animClock * 9 + 4.2); ctx.stroke();
        } else if (p.kind === 'fireball') {
          ctx.fillStyle = '#f97316'; ctx.beginPath(); ctx.arc(0, 0, 11, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.arc(-1, -1, 6, 0, Math.PI * 2); ctx.fill();
        } else if (p.kind === 'heal') {
          ctx.fillStyle = '#4ade80';
          ctx.fillRect(-7, -2.5, 14, 5); ctx.fillRect(-2.5, -7, 5, 14);
        } else if (p.kind === 'slash') {
          ctx.rotate(angle);
          ctx.strokeStyle = '#ef4444'; ctx.lineWidth = 5;
          ctx.beginPath(); ctx.arc(-6, 0, 14, -1.0, 1.0); ctx.stroke();
          ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 2;
          ctx.beginPath(); ctx.arc(-6, 0, 14, -0.8, 0.8); ctx.stroke();
        } else if (p.kind === 'soundwave') {
          ctx.rotate(angle);
          ctx.strokeStyle = '#c084fc'; ctx.lineWidth = 3.5;
          ctx.beginPath(); ctx.arc(-4, 0, 11, -0.9, 0.9); ctx.stroke();
          ctx.beginPath(); ctx.arc(-10, 0, 7, -0.9, 0.9); ctx.stroke();
        } else if (p.kind === 'rasengan') {
          ctx.fillStyle = 'rgba(56,189,248,0.85)'; ctx.beginPath(); ctx.arc(0, 0, 11, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = '#e0f2fe'; ctx.lineWidth = 2;
          ctx.beginPath(); ctx.arc(0, 0, 8, this.animClock * 14, this.animClock * 14 + 3.8); ctx.stroke();
          ctx.fillStyle = '#ffffff'; ctx.beginPath(); ctx.arc(0, 0, 4, 0, Math.PI * 2); ctx.fill();
        } else if (p.kind === 'shadow') {
          ctx.fillStyle = '#0f172a'; ctx.beginPath(); ctx.arc(0, 0, 9, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 2; ctx.stroke();
        } else {
          ctx.fillStyle = p.color; ctx.beginPath(); ctx.arc(0, 0, 8, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(0, 0, 3.5, 0, Math.PI * 2); ctx.fill();
        }
        ctx.restore();
      },

      _drawDomainBackdrop(ctx, domain, w, h) {
        if (domain.kind === 'void') {
          const g = ctx.createRadialGradient(w * 0.5, h * 0.35, 18, w * 0.5, h * 0.45, Math.max(w, h) * 0.85);
          g.addColorStop(0, '#f0f9ff');
          g.addColorStop(0.14, '#0ea5e9');
          g.addColorStop(0.42, '#1e3a8a');
          g.addColorStop(0.75, '#0f172a');
          g.addColorStop(1, '#020617');
          ctx.fillStyle = g;
          ctx.fillRect(0, 0, w, h);
          // 放射高速資訊光束
          ctx.save();
          ctx.translate(w * 0.5, h * 0.35);
          for (let i = 0; i < 24; i++) {
            const ang = (i / 24) * Math.PI * 2 + this.animClock * 0.25;
            ctx.strokeStyle = i % 2 === 0 ? 'rgba(224,242,254,0.22)' : 'rgba(56,189,248,0.18)';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(Math.cos(ang) * 48, Math.sin(ang) * 48);
            ctx.lineTo(Math.cos(ang) * Math.max(w, h), Math.sin(ang) * Math.max(w, h));
            ctx.stroke();
          }
          // 雙層旋轉星雲白環
          ctx.save();
          ctx.rotate(this.animClock * 0.45);
          ctx.strokeStyle = 'rgba(255,255,255,0.6)'; ctx.lineWidth = 3;
          ctx.beginPath(); ctx.ellipse(0, 0, w * 0.26, h * 0.13, 0, 0, Math.PI * 2); ctx.stroke();
          ctx.restore();
          ctx.save();
          ctx.rotate(-this.animClock * 0.3);
          ctx.strokeStyle = 'rgba(125,211,252,0.5)'; ctx.lineWidth = 2;
          ctx.beginPath(); ctx.ellipse(0, 0, w * 0.18, h * 0.24, 0.3, 0, Math.PI * 2); ctx.stroke();
          ctx.restore();
          // 中心無量黑洞瞳孔
          ctx.fillStyle = '#020617'; ctx.beginPath(); ctx.arc(0, 0, 26, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 2.5; ctx.stroke();
          ctx.restore();
          // 星空閃爍星點
          for (const st of this.domainStars) {
            const a = 0.4 + 0.6 * Math.sin(this.animClock * 4.5 + st.p);
            ctx.fillStyle = `rgba(255,255,255,${a})`;
            ctx.beginPath(); ctx.arc(st.x * w, st.y * h * 0.85, st.r, 0, Math.PI * 2); ctx.fill();
          }
        } else if (domain.kind === 'shrine') {
          const g = ctx.createRadialGradient(w * 0.5, h * 0.45, 40, w * 0.5, h * 0.5, Math.max(w, h) * 0.85);
          g.addColorStop(0, '#7f1d1d'); g.addColorStop(0.55, '#2b050b'); g.addColorStop(1, '#090205');
          ctx.fillStyle = g;
          ctx.fillRect(0, 0, w, h);
          // 漫畫放射速度線
          ctx.save();
          ctx.translate(w * 0.5, h * 0.42);
          for (let i = 0; i < 40; i++) {
            const ang = (i / 40) * Math.PI * 2 + this.animClock * 0.2;
            ctx.strokeStyle = i % 3 === 0 ? 'rgba(239,68,68,0.36)' : 'rgba(255,255,255,0.16)';
            ctx.lineWidth = i % 2 === 0 ? 3 : 1.5;
            ctx.beginPath();
            ctx.moveTo(Math.cos(ang) * 85, Math.sin(ang) * 65);
            ctx.lineTo(Math.cos(ang) * Math.max(w, h), Math.sin(ang) * Math.max(w, h));
            ctx.stroke();
          }
          ctx.restore();
        } else {
          // 嵌合暗翳庭暗影結界
          const g = ctx.createRadialGradient(w * 0.5, h * 0.45, 20, w * 0.5, h * 0.45, Math.max(w, h) * 0.78);
          g.addColorStop(0, '#1e3a8a'); g.addColorStop(0.45, '#0b1120'); g.addColorStop(1, '#000000');
          ctx.fillStyle = g;
          ctx.fillRect(0, 0, w, h);
          // 暗影中隱約發光的式神雙眼
          const eyeAlpha = 0.3 + 0.35 * Math.sin(this.animClock * 3.2);
          ctx.fillStyle = `rgba(56,189,248,${eyeAlpha})`;
          [[0.22, 0.28], [0.76, 0.24], [0.35, 0.44], [0.64, 0.38]].forEach(([ex, ey]) => {
            ctx.beginPath(); ctx.ellipse(ex * w - 9, ey * h, 5, 2.5, 0.2, 0, Math.PI * 2); ctx.fill();
            ctx.beginPath(); ctx.ellipse(ex * w + 9, ey * h, 5, 2.5, -0.2, 0, Math.PI * 2); ctx.fill();
          });
        }
      },

      _drawShadowTendrils(ctx) {
        for (const sh of this.shadowHands) {
          ctx.save();
          ctx.fillStyle = '#020617';
          ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(sh.x - sh.w * 0.6, 0);
          ctx.quadraticCurveTo(sh.x - sh.w, -sh.h * 0.5, sh.x, -sh.h);
          ctx.quadraticCurveTo(sh.x + sh.w, -sh.h * 0.5, sh.x + sh.w * 0.6, 0);
          ctx.closePath();
          ctx.fill(); ctx.stroke();
          ctx.restore();
        }
      },

      _drawMalevolentShrine(ctx, cx, gy) {
        // 巨大 2.5D 伏魔御廚子紅柱神社 + 白骨骸骨 + 巨口 + 牛角飛簷
        ctx.save();
        const rad = ctx.createRadialGradient(cx, gy - 140, 20, cx, gy - 140, 260);
        rad.addColorStop(0, 'rgba(220,38,38,0.62)');
        rad.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.fillStyle = rad;
        ctx.beginPath(); ctx.arc(cx, gy - 140, 260, 0, Math.PI * 2); ctx.fill();

        // 紅柱主體與側支柱
        drawBox3D(ctx, cx - 122, gy - 160, 18, 160, 16, '#7f1d1d');
        drawBox3D(ctx, cx + 104, gy - 160, 18, 160, 16, '#7f1d1d');
        drawBox3D(ctx, cx - 102, gy - 172, 26, 172, 20, '#991b1b');
        drawBox3D(ctx, cx + 76, gy - 172, 26, 172, 20, '#991b1b');
        ctx.fillStyle = '#090205';
        ctx.fillRect(cx - 76, gy - 155, 152, 155);
        // 巨口利齒
        ctx.fillStyle = '#fee2e2';
        for (let i = -3; i <= 3; i++) {
          ctx.beginPath(); ctx.moveTo(cx + i * 18 - 6, gy - 124); ctx.lineTo(cx + i * 18 + 6, gy - 124); ctx.lineTo(cx + i * 18, gy - 106); ctx.fill();
          ctx.beginPath(); ctx.moveTo(cx + i * 18 - 6, gy - 68); ctx.lineTo(cx + i * 18 + 6, gy - 68); ctx.lineTo(cx + i * 18, gy - 84); ctx.fill();
        }
        // 雙層飛簷屋頂與鬼角
        drawBox3D(ctx, cx - 154, gy - 208, 308, 36, 30, '#1e293b', { topColor: '#334155', sideColor: '#0f172a' });
        drawBox3D(ctx, cx - 106, gy - 242, 212, 34, 24, '#0f172a', { topColor: '#475569' });
        ctx.fillStyle = '#e2e8f0';
        ctx.beginPath(); ctx.moveTo(cx - 106, gy - 235); ctx.lineTo(cx - 144, gy - 270); ctx.lineTo(cx - 88, gy - 242); ctx.fill();
        ctx.beginPath(); ctx.moveTo(cx + 106, gy - 235); ctx.lineTo(cx + 144, gy - 270); ctx.lineTo(cx + 88, gy - 242); ctx.fill();
        // 底座白骨骷髏堆
        for (let i = -4; i <= 4; i++) {
          ctx.fillStyle = '#e2e8f0';
          ctx.beginPath(); ctx.arc(cx + i * 28, gy - 12, 13, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = '#0f172a';
          ctx.fillRect(cx + i * 28 - 5, gy - 16, 3.5, 3.5);
          ctx.fillRect(cx + i * 28 + 2, gy - 16, 3.5, 3.5);
        }
        ctx.restore();
      },

      _drawScenery(ctx, theme) {
        // 漂浮方塊雲
        for (const cl of this.skyClouds) {
          drawBox3D(ctx, cl.x, cl.y, cl.w, 22, 14, theme === 'shibuya' ? '#4c1d95' : '#94a3b8', { lineWidth: 1 });
        }
        if (theme === 'forest') {
          [240, 460, 740, 960].forEach(tx => {
            drawBox3D(ctx, tx - 10, -85, 20, 85, 14, '#78350f');
            drawBox3D(ctx, tx - 38, -135, 76, 54, 24, '#15803d', { topColor: '#4ade80' });
            drawBox3D(ctx, tx - 24, -162, 48, 30, 18, '#16a34a', { topColor: '#86efac' });
          });
        } else if (theme === 'shibuya') {
          [240, 510, 800].forEach((bx, idx) => {
            const bh = 175 + (idx % 2) * 38;
            drawBox3D(ctx, bx, -bh, 118, bh, 28, '#1e1b4b');
            ctx.fillStyle = idx % 2 === 0 ? '#a855f7' : '#ec4899';
            ctx.fillRect(bx + 12, -135, 94, 8);
            ctx.fillRect(bx + 12, -92, 64, 6);
            ctx.fillStyle = '#38bdf8';
            for (let r = 0; r < 3; r++) ctx.fillRect(bx + 18 + r * 28, -56, 16, 20);
          });
        } else {
          // 杉澤高校校舍與屋頂護欄
          [260, 710].forEach(bx => {
            drawBox3D(ctx, bx, -112, 200, 112, 26, '#334155', { topColor: '#64748b' });
            drawBox3D(ctx, bx - 4, -120, 208, 8, 26, '#475569');
            ctx.fillStyle = '#fef08a';
            for (let row = 0; row < 2; row++) {
              for (let col = 0; col < 5; col++) {
                ctx.fillRect(bx + 18 + col * 34, -92 + row * 38, 19, 22);
              }
            }
          });
        }
      },

      _drawBase3D(ctx, x, y, isEnemy, hpRatio) {
        const recoil = isEnemy ? 0 : this.cannonRecoil;
        const rx = x - 38 + recoil * 0.2;
        const mainCol = isEnemy ? '#b91c1c' : '#0284c7';
        const trimCol = isEnemy ? '#fca5a5' : '#7dd3fc';
        drawBox3D(ctx, rx - 8, y - 18, 92, 18, 26, '#334155');
        drawBox3D(ctx, rx, y - 128, 76, 112, 24, mainCol, { strokeColor: trimCol, lineWidth: 2 });
        drawBox3D(ctx, rx - 6, y - 144, 88, 18, 26, shadeHex(mainCol, 0.2));

        // 堡壘頂端旋轉能量水晶與發光環
        const floatY = y - 172 + Math.sin(this.animClock * 3.5 + (isEnemy ? 2 : 0)) * 5;
        ctx.save();
        ctx.translate(x + 2, floatY);
        ctx.strokeStyle = isEnemy ? 'rgba(248,113,113,0.55)' : 'rgba(56,189,248,0.65)';
        ctx.lineWidth = 2;
        ctx.beginPath(); ctx.ellipse(0, 0, 22, 7, this.animClock * 1.4, 0, Math.PI * 2); ctx.stroke();
        ctx.rotate(Math.PI / 4);
        ctx.fillStyle = isEnemy ? '#f87171' : '#38bdf8';
        ctx.fillRect(-10, -10, 20, 20);
        ctx.strokeStyle = '#fff'; ctx.lineWidth = 2; ctx.strokeRect(-10, -10, 20, 20);
        ctx.restore();

        // 我方咒力砲砲口
        if (!isEnemy) {
          const chargeRatio = Math.min(1, this.cannonCharge / this.getCannonChargeSec());
          const isGold = SaveManager.hasPass('overcharge_cannon');
          drawBox3D(ctx, rx - 30 + recoil * 0.5, y - 68, 34, 22, 16, '#0f172a', { lineWidth: 2 });
          ctx.fillStyle = chargeRatio >= 1
            ? (isGold ? '#fef08a' : '#e0f2fe')
            : (isGold ? `rgba(250,204,21,${0.25 + chargeRatio * 0.65})` : `rgba(56,189,248,${0.25 + chargeRatio * 0.65})`);
          ctx.fillRect(rx - 32 + recoil * 0.5, y - 64, 6, 14);
        } else {
          // 敵方據點雙眼與邪惡裂縫
          ctx.fillStyle = '#fef08a';
          ctx.beginPath(); ctx.arc(rx + 22, y - 76, 7, 0, Math.PI * 2); ctx.fill();
          ctx.beginPath(); ctx.arc(rx + 54, y - 76, 7, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = '#7f1d1d';
          ctx.fillRect(rx + 20, y - 78, 4, 4);
          ctx.fillRect(rx + 52, y - 78, 4, 4);
        }

        // 世界空間血條
        const bw = 96, bx = x - bw * 0.5 + 2, by = y - 198;
        ctx.fillStyle = 'rgba(0,0,0,0.75)';
        ctx.fillRect(bx, by, bw, 10);
        ctx.fillStyle = isEnemy ? '#ef4444' : '#38bdf8';
        ctx.fillRect(bx + 1, by + 1, (bw - 2) * Math.max(0, Math.min(1, hpRatio)), 8);
      },

      _drawUnitAura(ctx, u, s) {
        const isSpecial = u.isBoss || u.id === 'jjk_gojo' || u.id === 'jjk_yuta' || u.id === 'jjk_sukuna_ally' || u.id === 'naruto_uzumaki';
        if (!isSpecial) return;
        const auraCol = u.id === 'jjk_gojo' ? '#38bdf8'
          : (u.id === 'jjk_yuta' ? '#e879f9'
          : (u.id === 'naruto_uzumaki' ? '#facc15'
          : (u.id === 'enemy_hanami' ? '#22c55e'
          : (u.id === 'enemy_jogo' ? '#f97316' : '#ef4444'))));
        ctx.save();
        const pulse = 0.25 + 0.14 * Math.sin(this.animClock * 7 + u.walkPhase);
        const rad = ctx.createRadialGradient(0, -32 * s, 4 * s, 0, -32 * s, 38 * s);
        rad.addColorStop(0, auraCol);
        rad.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.globalAlpha = pulse;
        ctx.fillStyle = rad;
        ctx.beginPath(); ctx.arc(0, -32 * s, 38 * s, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
      },

      _drawRikaGhost(ctx, s) {
        const hover = Math.sin(this.animClock * 4.5) * 4 * s;
        ctx.save();
        ctx.translate(22 * s, -48 * s + hover);
        ctx.globalAlpha = 0.72;
        ctx.fillStyle = '#f1f5f9'; ctx.strokeStyle = '#a855f7'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.ellipse(0, 0, 12 * s, 16 * s, 0.18, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        ctx.fillStyle = '#e879f9'; ctx.fillRect(-5 * s, -5 * s, 4 * s, 4 * s);
        ctx.fillStyle = '#0f172a'; ctx.beginPath(); ctx.arc(-4 * s, 6 * s, 3 * s, 0, Math.PI); ctx.fill();
        ctx.restore();
      },

      _drawUnitR6(ctx, u) {
        const s = u.scale;
        const baseX = u.x;
        const isFlying = u.id === 'enemy_flyhead';
        const hoverY = isFlying ? -18 + Math.sin(this.animClock * 9 + u.walkPhase) * 6 : 0;
        const footY = u.zOffset - u.spawnDrop + hoverY;
        const dir = u.isEnemy ? 1 : -1;
        const breathe = Math.sin(this.animClock * 4.5 + u.walkPhase) * 1.4 * s;
        const swing = u.state === 'ADVANCE' ? Math.sin(u.walkPhase) * 0.45 : 0;
        const punch = u.attackAnim > 0 ? Math.sin((u.attackAnim / 0.24) * Math.PI) * 14 * dir : 0;
        const tilt = u.state === 'KNOCKBACK' ? -0.26 * dir : 0;

        // 腳下陰影（固定貼地）
        ctx.fillStyle = 'rgba(0,0,0,0.38)';
        ctx.beginPath(); ctx.ellipse(baseX, u.zOffset + 2, 16 * s, 5 * s, 0, 0, Math.PI * 2); ctx.fill();

        const col = u.hitFlash > 0 ? '#ffffff' : u.color;
        const skin = u.id === 'jjk_panda' ? '#f8fafc'
          : (u.id === 'enemy_hanami' ? '#e7e5e4'
          : (u.id === 'enemy_jogo' ? '#57534e'
          : (u.id === 'enemy_transfigured' ? '#c084fc'
          : (u.id === 'enemy_curse_dog' ? '#991b1b'
          : (isFlying ? '#64748b' : (u.isEnemy ? '#94a3b8' : '#fde2c8'))))));

        ctx.save();
        ctx.translate(baseX + punch, footY);
        ctx.rotate(tilt);
        if (u.state === 'DEAD') {
          ctx.globalAlpha = Math.max(0, u.deadTimer / 0.32);
          ctx.translate(0, -18 * s);
        }

        // 特級/BOSS 咒力光環與乙骨里香靈體
        this._drawUnitAura(ctx, u, s);
        if (u.id === 'jjk_yuta') this._drawRikaGhost(ctx, s);

        if (isFlying) {
          // 蠅頭飛行翅膀
          const flap = Math.sin(this.animClock * 26) * 0.65;
          ctx.save(); ctx.translate(-10 * s, -22 * s); ctx.rotate(-0.3 + flap);
          ctx.fillStyle = 'rgba(203,213,225,0.65)'; ctx.fillRect(-16 * s, -4 * s, 16 * s, 8 * s); ctx.restore();
          ctx.save(); ctx.translate(10 * s, -22 * s); ctx.rotate(0.3 - flap);
          ctx.fillStyle = 'rgba(203,213,225,0.65)'; ctx.fillRect(0, -4 * s, 16 * s, 8 * s); ctx.restore();
        } else if (u.id === 'enemy_curse_dog') {
          // 低級咒靈犬獸形四肢與尖刺背脊
          drawBox3D(ctx, -18 * s, -26 * s, 36 * s, 16 * s, 12 * s, '#450a0a');
          drawBox3D(ctx, -14 * s, -10 * s, 7 * s, 10 * s, 6 * s, '#7f1d1d');
          drawBox3D(ctx, 8 * s, -10 * s, 7 * s, 10 * s, 6 * s, '#7f1d1d');
          drawBox3D(ctx, 8 * s, -36 * s, 16 * s, 15 * s, 10 * s, '#7f1d1d');
          ctx.fillStyle = '#fbbf24'; ctx.fillRect(18 * s, -32 * s, 4 * s, 4 * s);
          ctx.fillStyle = '#fef2f2'; ctx.fillRect(20 * s, -24 * s, 4 * s, 3 * s);
        } else {
          // 雙腳（R6 擺動）
          const pantsCol = (u.id === 'jjk_sukuna_ally' || u.id === 'enemy_sukuna') ? '#f8fafc'
            : (u.id === 'op_luffy' ? '#1d4ed8'
            : (u.id === 'naruto_uzumaki' ? '#f97316'
            : (u.id === 'jjk_nanami' ? '#d6d3d1' : '#1e293b')));
          ctx.save(); ctx.translate(-6 * s, -16 * s); ctx.rotate(swing);
          drawBox3D(ctx, -4 * s, 0, 8 * s, 16 * s, 6 * s, u.hitFlash > 0 ? '#fff' : pantsCol); ctx.restore();
          ctx.save(); ctx.translate(6 * s, -16 * s); ctx.rotate(-swing);
          drawBox3D(ctx, -4 * s, 0, 8 * s, 16 * s, 6 * s, u.hitFlash > 0 ? '#fff' : shadeHex(pantsCol, -0.1)); ctx.restore();
        }

        if (u.id !== 'enemy_curse_dog') {
          const torsoCol = u.id === 'jjk_yuta' ? '#f8fafc'
            : (u.id === 'jjk_shoko' ? '#f8fafc'
            : (u.id === 'jjk_nanami' ? '#d6d3d1'
            : (u.id === 'jjk_sukuna_ally' || u.id === 'enemy_sukuna' ? '#f1f5f9'
            : (u.id === 'jjk_panda' ? '#0f172a'
            : (u.id === 'op_luffy' ? '#dc2626'
            : (u.id === 'naruto_uzumaki' ? '#f97316'
            : (u.id === 'enemy_jogo' ? '#44403c' : col)))))));

          // 身體 Torso
          drawBox3D(ctx, -11 * s, -38 * s + breathe, 22 * s, 22 * s, 10 * s, u.hitFlash > 0 ? '#fff' : torsoCol);

          // 專屬服裝細節
          if (u.id === 'jjk_yuji') {
            ctx.fillStyle = '#dc2626'; ctx.fillRect(-10 * s, -38 * s + breathe, 20 * s, 6 * s);
          } else if (u.id === 'jjk_nanami') {
            ctx.fillStyle = '#eab308'; ctx.fillRect(-2 * s, -36 * s + breathe, 4 * s, 14 * s);
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-1.5 * s, -33 * s + breathe, 2 * s, 2 * s); ctx.fillRect(-0.5 * s, -28 * s + breathe, 2 * s, 2 * s);
          } else if (u.id === 'jjk_ijichi') {
            ctx.fillStyle = '#ffffff'; ctx.fillRect(-4 * s, -37 * s + breathe, 8 * s, 11 * s);
            ctx.fillStyle = '#dc2626'; ctx.fillRect(-1.5 * s, -36 * s + breathe, 3 * s, 10 * s);
          } else if (u.id === 'jjk_shoko') {
            ctx.fillStyle = '#10b981'; ctx.fillRect(-5 * s, -30 * s + breathe, 10 * s, 3.5 * s); ctx.fillRect(-1.8 * s, -33.2 * s + breathe, 3.6 * s, 10 * s);
          } else if (u.id === 'jjk_sukuna_ally' || u.id === 'enemy_sukuna') {
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-11 * s, -24 * s + breathe, 22 * s, 5 * s);
            ctx.fillStyle = '#dc2626'; ctx.fillRect(-6 * s, -36 * s + breathe, 3 * s, 10 * s);
          } else if (u.id === 'jjk_panda') {
            ctx.fillStyle = '#f8fafc'; ctx.fillRect(-8 * s, -32 * s + breathe, 16 * s, 12 * s);
          } else if (u.id === 'op_luffy') {
            ctx.fillStyle = '#fde2c8'; ctx.fillRect(-4 * s, -37 * s + breathe, 8 * s, 18 * s);
          } else if (u.id === 'naruto_uzumaki') {
            ctx.fillStyle = '#1e293b'; ctx.fillRect(-11 * s, -38 * s + breathe, 22 * s, 6 * s);
          }

          // 手臂與專屬武器（左臂為前手）
          const armCol = u.id === 'jjk_panda' ? '#0f172a' : (u.hitFlash > 0 ? '#fff' : shadeHex(torsoCol, -0.14));
          ctx.save();
          ctx.translate(-14 * s, -36 * s + breathe);
          ctx.rotate(-swing + (u.attackAnim > 0 && !u.isEnemy ? -1.15 : 0));
          drawBox3D(ctx, -4 * s, 0, 8 * s, 18 * s, 6 * s, armCol);
          if (u.id === 'jjk_maki') {
            // 游雲三節棍
            drawBox3D(ctx, -18 * s, 11 * s, 26 * s, 4.5 * s, 3 * s, '#dc2626');
          } else if (u.id === 'jjk_nanami') {
            // 繃帶鈍刀
            drawBox3D(ctx, -18 * s, 10 * s, 22 * s, 6 * s, 3 * s, '#e2e8f0');
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-11 * s, 10 * s, 2.5 * s, 6 * s); ctx.fillRect(-5 * s, 10 * s, 2.5 * s, 6 * s);
          } else if (u.id === 'jjk_yuta') {
            // 太刀
            drawBox3D(ctx, -20 * s, 12 * s, 26 * s, 3.5 * s, 2 * s, '#f8fafc');
          } else if (u.id === 'jjk_nobara') {
            // 鐵鎚
            drawBox3D(ctx, -12 * s, 11 * s, 12 * s, 3 * s, 2 * s, '#92400e');
            drawBox3D(ctx, -15 * s, 8 * s, 6 * s, 9 * s, 5 * s, '#475569');
          } else if (u.id === 'naruto_uzumaki') {
            // 手心螺旋丸
            ctx.fillStyle = '#38bdf8'; ctx.beginPath(); ctx.arc(-4 * s, 18 * s, 6.5 * s, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#e0f2fe'; ctx.beginPath(); ctx.arc(-4 * s, 18 * s, 3 * s, 0, Math.PI * 2); ctx.fill();
          } else if (u.id === 'jjk_yuji') {
            // 纏繞咒力的紅藍拳光
            ctx.fillStyle = 'rgba(239,68,68,0.65)'; ctx.beginPath(); ctx.arc(0, 18 * s, 5.5 * s, 0, Math.PI * 2); ctx.fill();
          } else if (u.id === 'jjk_shoko') {
            ctx.fillStyle = 'rgba(74,222,128,0.75)'; ctx.beginPath(); ctx.arc(0, 18 * s, 5 * s, 0, Math.PI * 2); ctx.fill();
          } else if (u.id === 'enemy_transfigured') {
            // 變異尖刺巨爪
            drawBox3D(ctx, -5 * s, 14 * s, 10 * s, 10 * s, 5 * s, '#581c87');
          }
          ctx.restore();

          ctx.save();
          ctx.translate(14 * s, -36 * s + breathe);
          ctx.rotate(swing + (u.attackAnim > 0 && u.isEnemy ? -1.15 : 0));
          drawBox3D(ctx, -4 * s, 0, 8 * s, 18 * s, 6 * s, armCol);
          ctx.restore();

          // 頭部
          drawBox3D(ctx, -9 * s, -56 * s + breathe, 18 * s, 18 * s, 10 * s, u.hitFlash > 0 ? '#fff' : skin);
          this._drawCharacterHeadDetails(ctx, u, s, breathe, dir);

          // 五條悟身旁環繞的微型「蒼」與「赫」
          if (u.id === 'jjk_gojo') {
            const ang = this.animClock * 3.8;
            const bx = Math.cos(ang) * 23 * s, by = -44 * s + Math.sin(ang) * 6 * s;
            const rx = Math.cos(ang + Math.PI) * 23 * s, ry = -44 * s + Math.sin(ang + Math.PI) * 6 * s;
            ctx.fillStyle = '#38bdf8'; ctx.beginPath(); ctx.arc(bx, by, 4.5 * s, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#ef4444'; ctx.beginPath(); ctx.arc(rx, ry, 4.5 * s, 0, Math.PI * 2); ctx.fill();
          }
          // 伏黑惠腳邊微型玉犬影子
          if (u.id === 'jjk_megumi') {
            ctx.fillStyle = '#0f172a'; ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 1.2;
            ctx.fillRect(-26 * s, -12 * s, 12 * s, 10 * s); ctx.strokeRect(-26 * s, -12 * s, 12 * s, 10 * s);
          }
        }

        // 異常狀態視覺圈
        if (u.effects.slow) { ctx.strokeStyle = '#60a5fa'; ctx.lineWidth = 2.5; ctx.beginPath(); ctx.arc(0, -28 * s, 22 * s, 0, Math.PI * 2); ctx.stroke(); }
        if (u.effects.poison) { ctx.strokeStyle = '#c084fc'; ctx.lineWidth = 2; ctx.beginPath(); ctx.arc(0, -28 * s, 25 * s, 0, Math.PI * 2); ctx.stroke(); }
        if (u.effects.stun) {
          ctx.strokeStyle = '#facc15'; ctx.lineWidth = 2.5;
          ctx.beginPath(); ctx.ellipse(0, -68 * s, 13 * s, 4 * s, this.animClock * 4, 0, Math.PI * 2); ctx.stroke();
        }
        ctx.restore();

        // 血條、名稱 & VIP 專屬友軍頭頂金皇冠（自動閃避高髮型/帽子/火山）
        const bw = Math.max(36, 44 * s), bx = baseX - bw * 0.5;
        const headClear = u.id === 'enemy_jogo' ? 76 : (u.id === 'jjk_gojo' || u.id === 'enemy_hanami' || u.id === 'op_luffy' ? 74 : (u.id === 'enemy_curse_dog' ? 48 : 68));
        const by = footY - headClear * s - 6;
        if (!u.isEnemy && SaveManager.hasPass('vip') && SaveManager.data.vip_crown_visible) {
          const cy = by - 4 + Math.sin(this.animClock * 5 + u.walkPhase) * 1.5;
          ctx.save();
          ctx.fillStyle = '#fde047'; ctx.strokeStyle = '#713f12'; ctx.lineWidth = 1.2;
          ctx.beginPath();
          ctx.moveTo(baseX - 7, cy); ctx.lineTo(baseX - 8, cy - 8); ctx.lineTo(baseX - 3, cy - 4);
          ctx.lineTo(baseX, cy - 10); ctx.lineTo(baseX + 3, cy - 4); ctx.lineTo(baseX + 8, cy - 8);
          ctx.lineTo(baseX + 7, cy); ctx.closePath(); ctx.fill(); ctx.stroke();
          ctx.restore();
        }
        ctx.fillStyle = 'rgba(0,0,0,0.8)';
        ctx.fillRect(bx, by, bw, 5);
        ctx.fillStyle = u.isEnemy ? '#ef4444' : '#22c55e';
        ctx.fillRect(bx + 1, by + 1, (bw - 2) * Math.max(0, Math.min(1, u.hp / u.maxHp)), 3);

        ctx.font = '700 10px "Noto Sans TC", sans-serif';
        ctx.textAlign = 'center';
        ctx.fillStyle = 'rgba(255,255,255,0.92)';
        ctx.fillText(u.name.slice(0, 4), baseX, footY + 13);
      },

      _drawCharacterHeadDetails(ctx, u, s, b, dir) {
        const y0 = -56 * s + b;
        switch (u.id) {
          case 'jjk_gojo':
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-9 * s, y0 + 5 * s, 18 * s, 6 * s);
            ctx.fillStyle = '#7dd3fc'; ctx.fillRect(-6 * s, y0 + 7 * s, 3 * s, 2.2 * s); ctx.fillRect(3 * s, y0 + 7 * s, 3 * s, 2.2 * s);
            drawBox3D(ctx, -10.5 * s, y0 - 6 * s, 21 * s, 7 * s, 10 * s, '#f8fafc');
            break;
          case 'jjk_yuji':
            drawBox3D(ctx, -10 * s, y0 - 5 * s, 20 * s, 6 * s, 10 * s, '#fb7185');
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s); ctx.fillRect(2.5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s);
            break;
          case 'jjk_megumi':
            drawBox3D(ctx, -11 * s, y0 - 6 * s, 22 * s, 7 * s, 10 * s, '#0f172a');
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-12 * s, y0 - 9 * s, 5 * s, 6 * s); ctx.fillRect(7 * s, y0 - 9 * s, 5 * s, 6 * s);
            ctx.fillStyle = '#38bdf8'; ctx.fillRect(-5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s); ctx.fillRect(2.5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s);
            break;
          case 'jjk_nobara':
            drawBox3D(ctx, -10.5 * s, y0 - 3 * s, 21 * s, 6 * s, 10 * s, '#c2410c');
            ctx.fillStyle = '#c2410c'; ctx.fillRect(-11 * s, y0 + 2 * s, 3 * s, 12 * s); ctx.fillRect(8 * s, y0 + 2 * s, 3 * s, 12 * s);
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-5 * s, y0 + 8 * s, 2.4 * s, 2.4 * s); ctx.fillRect(2.5 * s, y0 + 8 * s, 2.4 * s, 2.4 * s);
            break;
          case 'jjk_maki':
            drawBox3D(ctx, -10 * s, y0 - 3 * s, 20 * s, 5 * s, 10 * s, '#065f46');
            ctx.fillStyle = '#065f46'; ctx.fillRect(9 * s, y0 - 2 * s, 5 * s, 11 * s);
            ctx.fillStyle = '#991b1b'; ctx.fillRect(-7 * s, y0 + 6 * s, 6 * s, 4 * s); ctx.fillRect(1 * s, y0 + 6 * s, 6 * s, 4 * s);
            break;
          case 'jjk_ijichi':
            drawBox3D(ctx, -9.5 * s, y0 - 3 * s, 19 * s, 4 * s, 10 * s, '#1e293b');
            ctx.strokeStyle = '#334155'; ctx.lineWidth = 1.2;
            ctx.strokeRect(-7 * s, y0 + 6 * s, 5.5 * s, 4.5 * s); ctx.strokeRect(1.5 * s, y0 + 6 * s, 5.5 * s, 4.5 * s);
            break;
          case 'jjk_panda':
            ctx.fillStyle = '#0f172a';
            ctx.fillRect(-10.5 * s, y0 - 5 * s, 5.5 * s, 5.5 * s); ctx.fillRect(5 * s, y0 - 5 * s, 5.5 * s, 5.5 * s);
            ctx.fillStyle = '#dc2626'; ctx.fillRect(-9 * s, y0, 18 * s, 3 * s);
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-6 * s, y0 + 6 * s, 4.5 * s, 4.5 * s); ctx.fillRect(1.5 * s, y0 + 6 * s, 4.5 * s, 4.5 * s);
            break;
          case 'jjk_shoko':
            drawBox3D(ctx, -10 * s, y0 - 3 * s, 20 * s, 6 * s, 10 * s, '#78350f');
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-5 * s, y0 + 8 * s, 2.2 * s, 2.2 * s); ctx.fillRect(2.5 * s, y0 + 8 * s, 2.2 * s, 2.2 * s);
            break;
          case 'jjk_inumaki':
            drawBox3D(ctx, -10 * s, y0 - 4 * s, 20 * s, 6 * s, 10 * s, '#e2e8f0');
            ctx.fillStyle = '#1e1b4b'; ctx.fillRect(-9.5 * s, y0 + 10 * s, 19 * s, 9 * s);
            ctx.fillStyle = '#4c1d95'; ctx.fillRect(-5 * s, y0 + 6 * s, 2.5 * s, 2.5 * s); ctx.fillRect(2.5 * s, y0 + 6 * s, 2.5 * s, 2.5 * s);
            break;
          case 'jjk_nanami':
            drawBox3D(ctx, -10 * s, y0 - 4 * s, 20 * s, 5 * s, 10 * s, '#eab308');
            ctx.fillStyle = '#10b981'; ctx.fillRect(-7.5 * s, y0 + 6 * s, 6.5 * s, 4.5 * s); ctx.fillRect(1 * s, y0 + 6 * s, 6.5 * s, 4.5 * s);
            break;
          case 'jjk_todo':
            drawBox3D(ctx, -9.5 * s, y0 - 3 * s, 19 * s, 4 * s, 10 * s, '#0f172a');
            ctx.fillStyle = '#0f172a'; ctx.beginPath(); ctx.arc(0, y0 - 5 * s, 4 * s, 0, Math.PI * 2); ctx.fill();
            ctx.strokeStyle = '#b91c1c'; ctx.lineWidth = 1.6; ctx.beginPath(); ctx.moveTo(-4 * s, y0 + 4 * s); ctx.lineTo(-1 * s, y0 + 13 * s); ctx.stroke();
            break;
          case 'jjk_yuta':
            drawBox3D(ctx, -10 * s, y0 - 4 * s, 20 * s, 6 * s, 10 * s, '#0f172a');
            ctx.fillStyle = '#1e3a8a'; ctx.fillRect(-5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s); ctx.fillRect(2.5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s);
            break;
          case 'jjk_sukuna_ally':
          case 'enemy_sukuna':
            drawBox3D(ctx, -10 * s, y0 - 5 * s, 20 * s, 6 * s, 10 * s, '#fda4af');
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-7 * s, y0 + 4 * s, 5 * s, 2 * s); ctx.fillRect(2 * s, y0 + 4 * s, 5 * s, 2 * s);
            ctx.fillStyle = '#dc2626'; ctx.fillRect(-6 * s, y0 + 8 * s, 3 * s, 2.5 * s); ctx.fillRect(3 * s, y0 + 8 * s, 3 * s, 2.5 * s);
            ctx.fillStyle = '#ef4444'; ctx.fillRect(-6 * s, y0 + 12 * s, 2 * s, 2 * s); ctx.fillRect(4 * s, y0 + 12 * s, 2 * s, 2 * s);
            break;
          case 'enemy_jogo':
            drawBox3D(ctx, -7 * s, y0 - 9 * s, 14 * s, 9 * s, 10 * s, '#44403c');
            ctx.fillStyle = '#f97316'; ctx.fillRect(-4 * s, y0 - 12 * s - Math.sin(this.animClock * 8) * 2, 8 * s, 4 * s);
            ctx.fillStyle = '#fef3c7'; ctx.beginPath(); ctx.arc(0, y0 + 8 * s, 4.5 * s, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-1.5 * s, y0 + 6.5 * s, 3 * s, 3 * s);
            break;
          case 'enemy_hanami':
            ctx.fillStyle = '#78350f';
            ctx.fillRect(-14 * s, y0 - 7 * s, 6 * s, 10 * s); ctx.fillRect(8 * s, y0 - 7 * s, 6 * s, 10 * s);
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-6 * s, y0 + 6 * s, 4.5 * s, 5 * s); ctx.fillRect(1.5 * s, y0 + 6 * s, 4.5 * s, 5 * s);
            break;
          case 'enemy_flyhead':
            ctx.fillStyle = '#facc15'; ctx.beginPath(); ctx.arc(0, y0 + 8 * s, 4.5 * s, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#7f1d1d'; ctx.fillRect(-1.5 * s, y0 + 6.5 * s, 3 * s, 3 * s);
            break;
          case 'enemy_transfigured':
            ctx.fillStyle = '#fef08a'; ctx.fillRect(-6 * s, y0 + 6 * s, 4 * s, 4 * s);
            ctx.fillStyle = '#22c55e'; ctx.fillRect(3 * s, y0 + 9 * s, 3 * s, 3 * s);
            break;
          case 'naruto_uzumaki':
            drawBox3D(ctx, -10.5 * s, y0 - 5 * s, 21 * s, 6 * s, 10 * s, '#facc15');
            ctx.fillStyle = '#1e3a8a'; ctx.fillRect(-9.5 * s, y0 + 1 * s, 19 * s, 4.5 * s);
            ctx.fillStyle = '#e2e8f0'; ctx.fillRect(-4 * s, y0 + 1.5 * s, 8 * s, 3.5 * s);
            ctx.fillStyle = '#0ea5e9'; ctx.fillRect(-5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s); ctx.fillRect(2.5 * s, y0 + 8 * s, 2.5 * s, 2.5 * s);
            break;
          case 'op_luffy':
            ctx.fillStyle = '#facc15'; ctx.fillRect(-15 * s, y0 - 1 * s, 30 * s, 4 * s);
            drawBox3D(ctx, -10 * s, y0 - 8 * s, 20 * s, 7 * s, 10 * s, '#facc15');
            ctx.fillStyle = '#dc2626'; ctx.fillRect(-10 * s, y0 - 3 * s, 20 * s, 2.5 * s);
            ctx.fillStyle = '#0f172a'; ctx.fillRect(-5 * s, y0 + 7 * s, 2.5 * s, 2.5 * s); ctx.fillRect(2.5 * s, y0 + 7 * s, 2.5 * s, 2.5 * s);
            break;
          default: {
            const eyeOff = dir * 2 * s;
            drawBox3D(ctx, -9.5 * s, y0 - 3 * s, 19 * s, 4 * s, 10 * s, shadeHex(u.color, -0.35));
            ctx.fillStyle = u.isEnemy ? '#ef4444' : '#0f172a';
            ctx.fillRect(-5 * s + eyeOff, y0 + 7 * s, 2.5 * s, 2.5 * s);
            ctx.fillRect(2.5 * s + eyeOff, y0 + 7 * s, 2.5 * s, 2.5 * s);
          }
        }
      },

      _renderMinimap() {
        const ctx = this.mmCtx;
        if (!ctx || !this.mmCanvas) return;
        const w = this.mmCanvas.width, h = this.mmCanvas.height;
        ctx.clearRect(0, 0, w, h);
        ctx.fillStyle = 'rgba(15,23,42,0.8)';
        ctx.fillRect(0, 0, w, h);

        const toX = wx => (wx / this.WORLD_W) * w;
        ctx.fillStyle = '#ef4444'; ctx.fillRect(toX(this.ENEMY_BASE_X) - 3, 2, 6, h - 4);
        ctx.fillStyle = '#38bdf8'; ctx.fillRect(toX(this.PLAYER_BASE_X) - 3, 2, 6, h - 4);
        for (const e of this.enemies) if (e.state !== 'DEAD') {
          ctx.fillStyle = e.isBoss ? '#fbbf24' : '#f87171';
          ctx.fillRect(toX(e.x) - 2, h * 0.35, 4, h * 0.5);
        }
        for (const a of this.allies) if (a.state !== 'DEAD') {
          ctx.fillStyle = '#34d399';
          ctx.fillRect(toX(a.x) - 2, h * 0.35, 4, h * 0.5);
        }
        // 目前視窗框
        const worldScale = this.fitScale * this.camZoom;
        const halfView = (this.viewW * 0.5) / worldScale;
        const vx = toX(this.camX - halfView);
        const vw = toX(halfView * 2);
        ctx.strokeStyle = '#fef08a'; ctx.lineWidth = Math.max(2, this.dpr * 1.5);
        ctx.strokeRect(vx, 1, vw, h - 2);
      }
    };

    /* =========================================================================
     * 8. AppUI（完整 10 大頁面流程控制器）
     * ========================================================================= */
    const AppUI = {
      currentPage: 'title',
      encAnimeFilter: 'ALL', encRoleFilter: 'ALL',
      teamAnimeFilter: 'ALL', teamRoleFilter: 'ALL',
      selectedCharId: '', vipTimerId: null,

      init() {
        document.getElementById('hudHomeBtn').onclick = () => { SoundFX.play('click'); this.navigate('lobby'); };
        document.getElementById('hudDbBtn').onclick = () => { SoundFX.play('click'); this.navigate('database'); };
        document.getElementById('hudPassBtn').onclick = () => { SoundFX.play('click'); this.navigate('passes'); };
        document.getElementById('hudAudioBtn').onclick = () => this.toggleAudioUI();
        document.getElementById('battleAudioBtn').onclick = () => this.toggleAudioUI();
        document.getElementById('battleRetreatBtn').onclick = () => { SoundFX.play('click'); BattleEngine.stop(); this.navigate('stages'); };
        document.getElementById('battleAutoBtn').onclick = () => BattleEngine.toggleAutoSummon();
        document.getElementById('battleSpeedBtn').onclick = () => BattleEngine.toggleSpeed();
        document.getElementById('battlePauseBtn').onclick = () => BattleEngine.togglePause();
        document.getElementById('battleWalletBtn').onclick = () => BattleEngine.upgradeWallet();
        document.getElementById('battleCannonBtn').onclick = () => BattleEngine.fireCannon();

        // 點擊 Modal 背景關閉
        document.getElementById('modalBackdrop').addEventListener('click', e => {
          if (e.target.id === 'modalBackdrop') e.currentTarget.classList.add('hidden');
        });

        // 鍵盤快捷鍵（1~0 召喚、Space 咒力砲、P 暫停）
        window.addEventListener('keydown', e => {
          if (!BattleEngine.active || e.target.tagName === 'TEXTAREA' || e.target.tagName === 'INPUT') return;
          if (e.code === 'Space') { e.preventDefault(); BattleEngine.fireCannon(); }
          else if (e.key.toLowerCase() === 'p') BattleEngine.togglePause();
          else if (/^[0-9]$/.test(e.key)) {
            const idx = e.key === '0' ? 9 : Number(e.key) - 1;
            const cid = SaveManager.getActiveTeam()[idx];
            if (cid) BattleEngine.summonAlly(cid);
          }
        });

        BattleEngine.initDom();
        this.navigate('title');
      },

      toggleAudioUI() {
        const on = SoundFX.toggle();
        const icon = on ? '🔊' : '🔇';
        document.getElementById('hudAudioBtn').textContent = icon;
        document.getElementById('battleAudioBtn').textContent = icon;
        showToast(on ? '已開啟音效' : '已靜音');
      },

      refreshHud() {
        SaveManager.recoverStamina();
        const d = SaveManager.data;
        const vipBadge = SaveManager.hasPass('vip') ? `<span class="px-2 py-0.5 rounded-full vip-badge font-black">👑 VIP</span>` : '';
        document.getElementById('hudStats').innerHTML = `
          ${vipBadge}
          <span class="px-2 py-0.5 rounded-lg bg-violet-500/20 border border-violet-400/40 text-violet-200">💎 ${d.currency}</span>
          <span class="px-2 py-0.5 rounded-lg bg-amber-500/20 border border-amber-400/40 text-amber-200">🪙 ${d.gold_meta}</span>
          <span class="px-2 py-0.5 rounded-lg bg-sky-500/20 border border-sky-400/40 text-sky-200">⚡ ${d.stamina}/${d.max_stamina}</span>
          <span class="px-2 py-0.5 rounded-lg bg-emerald-500/20 border border-emerald-400/40 text-emerald-200">✨ ${d.xp}</span>
          <span class="px-2 py-0.5 rounded-lg bg-slate-700/60 border border-slate-500/40 text-slate-200">📘 ${d.unlocked_characters.length}/${DataManager.characters.size}</span>
        `;
      },

      navigate(page) {
        if (this.vipTimerId) { clearInterval(this.vipTimerId); this.vipTimerId = null; }
        this.currentPage = page;
        const isBattle = page === 'battle';
        const isTitle = page === 'title';
        document.getElementById('topHud').classList.toggle('hidden', isTitle || isBattle);
        document.getElementById('appContainer').classList.toggle('hidden', isBattle);
        const bs = document.getElementById('battleSection');
        bs.classList.toggle('hidden', !isBattle);
        bs.classList.toggle('flex', isBattle);
        if (isBattle) return;

        this.refreshHud();
        const container = document.getElementById('appContainer');
        switch (page) {
          case 'title': this.renderTitle(container); break;
          case 'lobby': this.renderLobby(container); break;
          case 'stages': this.renderStages(container); break;
          case 'team': this.renderTeam(container); break;
          case 'encyclopedia': this.renderEncyclopedia(container); break;
          case 'gacha': this.renderGacha(container); break;
          case 'shop': this.renderShop(container); break;
          case 'tasks': this.renderTasks(container); break;
          case 'passes': this.renderPasses(container); break;
          case 'database': this.renderDatabase(container); break;
        }
      },

      /* 1. 標題頁 */
      renderTitle(el) {
        const heroes = DataManager.getAllCharacters().slice(0, 5);
        el.innerHTML = `
          <div class="flex-1 flex flex-col items-center justify-center text-center gap-6 py-8">
            <div class="flex items-center justify-center gap-2 sm:gap-4 pop-in">
              ${heroes.map(c => `<div class="p-1.5 rounded-2xl bg-slate-900/70 border border-slate-600/50 shadow-xl">${buildAvatarSVG(c, 50, false)}</div>`).join('')}
            </div>
            <div class="space-y-2 pop-in">
              <div class="inline-block px-3 py-1 rounded-full bg-sky-500/20 border border-sky-400/50 text-sky-300 text-xs font-black tracking-widest">ROBLOX 2.5D × 開放式 JSON 塔防</div>
              <h1 class="text-4xl sm:text-6xl font-black bg-gradient-to-b from-white via-sky-200 to-cyan-400 bg-clip-text text-transparent drop-shadow-lg">跨次元大戰爭</h1>
              <p class="text-xs sm:text-sm text-slate-300 max-w-md mx-auto">已載入 <strong class="text-amber-300">${DataManager.characters.size}</strong> 位角色・<strong class="text-sky-300">${DataManager.getAllAnimeSources().length}</strong> 部作品・<strong class="text-fuchsia-300">領域展開</strong> 與 <strong class="text-yellow-300">VIP 通行證</strong> 全數就緒！</p>
            </div>
            <button id="titleStartBtn" class="game-btn btn-cyan px-12 py-4 text-xl sm:text-2xl gacha-glow">⚔️ 開始遊戲</button>
          </div>`;
        document.getElementById('titleStartBtn').onclick = () => { SoundFX.unlock(); SoundFX.play('click'); this.navigate('lobby'); };
      },

      /* 2. 主大廳 */
      renderLobby(el) {
        const teamIds = SaveManager.getActiveTeam();
        const isVip = SaveManager.hasPass('vip');
        const ownedPassBadges = GAME_PASS_DEFS.filter(p => SaveManager.hasPass(p.id))
          .map(p => `<span class="px-2 py-0.5 rounded-full text-[10px] font-black border border-white/40 text-white" style="background:${p.bannerBg}">${p.icon} ${p.shortName}</span>`).join('');
        const previewHtml = teamIds.length > 0
          ? teamIds.map(cid => {
              const c = DataManager.getCharacter(cid);
              return `<div class="flex flex-col items-center px-2 py-1.5 rounded-xl bg-slate-900/75 border ${isVip ? 'border-amber-400/70' : 'border-slate-600/50'}">${buildAvatarSVG(c, 36, false)}<span class="text-[10px] font-bold mt-0.5">${escapeHtml(c.name.slice(0, 4))}</span><span class="text-[9px] text-amber-300 font-game">Lv.${SaveManager.getCharLevel(cid)}</span></div>`;
            }).join('')
          : `<span class="text-xs text-slate-400">尚未編入出戰角色，請先到「隊伍編成」加入！</span>`;

        el.innerHTML = `
          <div class="space-y-4 flex-1 flex flex-col">
            <div class="glass-card roblox-studs ${isVip ? 'vip-card-glow' : ''} p-4 space-y-3">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div>
                  <div class="flex flex-wrap items-center gap-2 text-lg font-black ${isVip ? 'text-amber-300' : 'text-sky-300'}">
                    ${isVip ? '<span class="px-2 py-0.5 rounded-full vip-badge text-xs">👑 VIP</span>' : ''}
                    <span>主大廳｜隊伍 ${SaveManager.data.active_team_index + 1}</span>
                  </div>
                  <div class="text-xs text-slate-400">隨時可在「資料庫/新增」貼上 JSON 擴充任意動漫角色與領域展開</div>
                  ${ownedPassBadges ? `<div class="flex flex-wrap gap-1 mt-1.5">${ownedPassBadges}</div>` : ''}
                </div>
                <button id="lobbyQuickBattle" class="game-btn btn-red px-5 py-2 text-sm">⚔️ 快速出擊</button>
              </div>
              <div class="flex flex-wrap gap-2">${previewHtml}</div>
            </div>

            <!-- VIP / Game Pass 橫幅 -->
            <button id="lobbyPassBanner" class="glass-card vip-card-glow roblox-studs w-full p-3.5 flex flex-wrap items-center justify-between gap-3 text-left transition hover:brightness-110" style="background: linear-gradient(110deg, #422006, #854d0e 55%, #1e293b);">
              <div class="flex items-center gap-3">
                <span class="text-3xl drop-shadow">👑</span>
                <div>
                  <div class="font-black text-base sm:text-lg text-amber-200">${isVip ? 'VIP 貴賓室｜領取專屬禮包與管理通行證' : 'Game Pass 通行證商店｜解鎖 Roblox 風 VIP 特權！'}</div>
                  <div class="text-xs text-amber-100/80">已擁有 ${SaveManager.data.owned_passes.length}/${GAME_PASS_DEFS.length} 項通行證（自動出兵、3x極速、金色皇冠、雙倍收益）</div>
                </div>
              </div>
              <span class="game-btn btn-gold px-4 py-1.5 text-xs sm:text-sm shrink-0">${isVip ? '進入貴賓室' : '前往選購'}</span>
            </button>

            <div class="grid grid-cols-2 lg:grid-cols-3 gap-3 flex-1">
              <button data-nav="stages" class="game-btn btn-red flex-col p-5 text-center text-2xl">🗺️<span class="text-base font-black">出擊地圖</span></button>
              <button data-nav="team" class="game-btn btn-cyan flex-col p-5 text-center text-2xl">🧩<span class="text-base font-black">隊伍編成</span></button>
              <button data-nav="encyclopedia" class="game-btn btn-emerald flex-col p-5 text-center text-2xl">📘<span class="text-base font-black">圖鑑 / 強化</span></button>
              <button data-nav="gacha" class="game-btn btn-violet flex-col p-5 text-center text-2xl">🎰<span class="text-base font-black">轉蛋召喚</span></button>
              <button data-nav="shop" class="game-btn btn-amber flex-col p-5 text-center text-2xl">🛒<span class="text-base font-black">商店</span></button>
              <button data-nav="tasks" class="game-btn btn-teal flex-col p-5 text-center text-2xl">🏆<span class="text-base font-black">任務中心</span></button>
            </div>
          </div>`;
        document.getElementById('lobbyQuickBattle').onclick = () => { SoundFX.play('click'); this.navigate('stages'); };
        document.getElementById('lobbyPassBanner').onclick = () => { SoundFX.play('click'); this.navigate('passes'); };
        el.querySelectorAll('[data-nav]').forEach(b => b.onclick = () => { SoundFX.play('click'); this.navigate(b.dataset.nav); });
      },

      /* 3. 地圖選擇 */
      renderStages(el) {
        el.innerHTML = `
          <div class="space-y-4">
            <h2 class="text-xl sm:text-2xl font-black text-sky-300">🗺️ 關卡選擇（支援縮放平移與領域展開）</h2>
            <div class="space-y-3">
              ${DataManager.stages.map(st => {
                const cleared = SaveManager.isStageCleared(st.stage_id);
                const unlockChar = st.unlock_char_id ? DataManager.getCharacter(st.unlock_char_id) : null;
                return `
                  <div class="glass-card roblox-studs p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-l-4" style="border-left-color:${st.theme === 'forest' ? '#22c55e' : (st.theme === 'shibuya' ? '#a855f7' : '#38bdf8')}">
                    <div class="space-y-1.5">
                      <div class="flex flex-wrap items-center gap-2">
                        <span class="text-lg font-black">${escapeHtml(st.name)}</span>
                        ${cleared ? `<span class="px-2 py-0.5 rounded-full bg-emerald-500/20 border border-emerald-400/50 text-emerald-300 text-[10px] font-black">✓ 已通關</span>` : ''}
                      </div>
                      <p class="text-xs sm:text-sm text-slate-300">${escapeHtml(st.description)}</p>
                      <div class="flex flex-wrap gap-2 text-[11px] font-bold">
                        <span class="px-2 py-0.5 rounded-lg bg-slate-800 text-sky-300">⚡ 體力 ${st.energy_cost}</span>
                        <span class="px-2 py-0.5 rounded-lg bg-slate-800 text-rose-300">🏰 敵據點 ${st.enemy_base_hp}</span>
                        <span class="px-2 py-0.5 rounded-lg bg-slate-800 text-emerald-300">XP +${st.reward_xp}</span>
                        <span class="px-2 py-0.5 rounded-lg bg-slate-800 text-violet-300">💎 +${st.reward_currency}</span>
                        <span class="px-2 py-0.5 rounded-lg bg-slate-800 text-amber-300">🪙 +${st.reward_gold}</span>
                        ${unlockChar ? `<span class="px-2 py-0.5 rounded-lg bg-amber-500/20 text-amber-200 border border-amber-400/40">🎁 首通解鎖：${escapeHtml(unlockChar.name)}</span>` : ''}
                      </div>
                    </div>
                    <button data-play-stage="${st.stage_id}" class="game-btn btn-red px-6 py-3 text-sm shrink-0">⚔️ 出擊！</button>
                  </div>`;
              }).join('')}
            </div>
          </div>`;
        el.querySelectorAll('[data-play-stage]').forEach(btn => {
          btn.onclick = () => {
            const st = DataManager.stages.find(s => s.stage_id === btn.dataset.playStage);
            if (!st) return;
            if (!SaveManager.consumeStamina(st.energy_cost)) { showToast('體力不足！請到商店補充或等待恢復。'); return; }
            if (SaveManager.getActiveTeam().length === 0) { showToast('請先到隊伍編成加入至少 1 位角色！'); return; }
            SoundFX.play('click');
            this.navigate('battle');
            BattleEngine.start(st);
          };
        });
      },

      /* 4. 隊伍編成 */
      renderTeam(el) {
        const curIdx = SaveManager.data.active_team_index;
        const activeIds = SaveManager.getTeam(curIdx);
        const list = DataManager.filterCharacters(this.teamAnimeFilter, this.teamRoleFilter, SaveManager.data.unlocked_characters);

        el.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h2 class="text-xl font-black text-sky-300">🧩 隊伍編成（最多 10 人・僅儲存角色 id）</h2>
              <div class="flex gap-2">
                ${[0, 1, 2].map(i => `<button data-team-tab="${i}" class="game-btn ${i === curIdx ? 'btn-cyan' : 'btn-slate'} px-3 py-1.5 text-xs">隊伍 ${i + 1}</button>`).join('')}
              </div>
            </div>

            <div class="glass-card roblox-studs p-3 flex flex-wrap gap-2">
              ${Array.from({ length: SaveManager.MAX_TEAM_SLOTS }, (_, i) => {
                const cid = activeIds[i];
                if (!cid) return `<div class="w-[74px] h-[76px] rounded-xl border-2 border-dashed border-slate-700 flex items-center justify-center text-[10px] text-slate-500">空位 ${i + 1}</div>`;
                const c = DataManager.getCharacter(cid);
                return `<button data-toggle-char="${cid}" class="w-[74px] h-[76px] rounded-xl bg-sky-900/60 border border-sky-400/60 flex flex-col items-center justify-center p-1 hover:bg-rose-900/60 transition">
                  ${buildAvatarSVG(c, 34, false)}
                  <span class="text-[10px] font-black truncate max-w-full">${escapeHtml(c.name.slice(0, 4))}</span>
                  <span class="text-[9px] text-rose-200">移除</span>
                </button>`;
              }).join('')}
            </div>

            <div class="flex flex-wrap items-center gap-2 text-xs">
              <span class="font-bold text-slate-400">作品篩選：</span>
              <select id="teamAnimeSel" class="bg-slate-800 border border-slate-600 rounded-lg px-2.5 py-1.5 text-white">
                <option value="ALL">全部作品</option>
                ${DataManager.getAllAnimeSources().map(a => `<option value="${escapeHtml(a)}" ${a === this.teamAnimeFilter ? 'selected' : ''}>${escapeHtml(a)}</option>`).join('')}
              </select>
              <span class="font-bold text-slate-400">定位：</span>
              <select id="teamRoleSel" class="bg-slate-800 border border-slate-600 rounded-lg px-2.5 py-1.5 text-white">
                <option value="ALL">全部定位</option>
                ${DataManager.getAllRoleTypes().map(r => `<option value="${escapeHtml(r)}" ${r === this.teamRoleFilter ? 'selected' : ''}>${escapeHtml(r)}</option>`).join('')}
              </select>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5">
              ${list.map(c => {
                const inTeam = activeIds.includes(c.id);
                return `<button data-toggle-char="${c.id}" class="glass-card p-3 flex flex-col items-center gap-1 text-center transition hover:brightness-110 ${inTeam ? 'border-emerald-400 bg-emerald-950/40' : ''}">
                  ${buildAvatarSVG(c, 42, false)}
                  <div class="text-xs font-black truncate max-w-full">${escapeHtml(c.name)}</div>
                  <div class="text-[10px] text-sky-300">《${escapeHtml(c.anime_source)}》</div>
                  <div class="text-[10px] text-slate-300">${escapeHtml(c.role_type)}｜$${c.summon_cost}</div>
                  <span class="px-2 py-0.5 rounded-full text-[9px] font-black ${inTeam ? 'bg-emerald-500 text-slate-950' : 'bg-slate-700 text-slate-200'}">${inTeam ? '已出戰' : '點選編入'}</span>
                </button>`;
              }).join('')}
            </div>
          </div>`;

        el.querySelectorAll('[data-team-tab]').forEach(b => b.onclick = () => {
          SaveManager.data.active_team_index = Number(b.dataset.teamTab); SoundFX.play('click'); this.renderTeam(el);
        });
        el.querySelectorAll('[data-toggle-char]').forEach(b => b.onclick = () => {
          showToast(SaveManager.toggleTeamMember(curIdx, b.dataset.toggleChar)); SoundFX.play('click'); this.renderTeam(el);
        });
        document.getElementById('teamAnimeSel').onchange = e => { this.teamAnimeFilter = e.target.value; this.renderTeam(el); };
        document.getElementById('teamRoleSel').onchange = e => { this.teamRoleFilter = e.target.value; this.renderTeam(el); };
      },

      /* 5. 角色圖鑑與強化 */
      renderEncyclopedia(el) {
        const list = DataManager.filterCharacters(this.encAnimeFilter, this.encRoleFilter);
        if (!list.find(c => c.id === this.selectedCharId) && list.length > 0) this.selectedCharId = list[0].id;
        const sel = DataManager.getCharacter(this.selectedCharId);
        const unlocked = sel ? SaveManager.isUnlocked(sel.id) : false;
        const curLv = sel ? SaveManager.getCharLevel(sel.id) : 1;
        const curSt = sel ? DataManager.getUnitStatsAtLevel(sel.id, curLv) : null;
        const nxtSt = sel ? DataManager.getUnitStatsAtLevel(sel.id, curLv + 1) : null;

        el.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h2 class="text-xl font-black text-emerald-300">📘 角色圖鑑 / 強化</h2>
              <div class="flex flex-wrap items-center gap-2 text-xs">
                <select id="encAnimeSel" class="bg-slate-800 border border-slate-600 rounded-lg px-2.5 py-1.5 text-white">
                  <option value="ALL">全部作品 (${DataManager.getAllAnimeSources().length})</option>
                  ${DataManager.getAllAnimeSources().map(a => `<option value="${escapeHtml(a)}" ${a === this.encAnimeFilter ? 'selected' : ''}>${escapeHtml(a)}</option>`).join('')}
                </select>
                <select id="encRoleSel" class="bg-slate-800 border border-slate-600 rounded-lg px-2.5 py-1.5 text-white">
                  <option value="ALL">全部定位</option>
                  ${DataManager.getAllRoleTypes().map(r => `<option value="${escapeHtml(r)}" ${r === this.encRoleFilter ? 'selected' : ''}>${escapeHtml(r)}</option>`).join('')}
                </select>
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
              <div class="lg:col-span-2 grid grid-cols-2 sm:grid-cols-3 gap-2.5 content-start">
                ${list.map(c => {
                  const isOwn = SaveManager.isUnlocked(c.id);
                  const isSel = c.id === this.selectedCharId;
                  return `<button data-sel-char="${c.id}" class="glass-card p-3 flex flex-col items-center gap-1 text-center transition ${isSel ? 'border-sky-400 bg-sky-950/50' : ''} ${!isOwn ? 'opacity-65' : ''}">
                    ${buildAvatarSVG(c, 46, false)}
                    <div class="text-xs font-black truncate max-w-full">${escapeHtml(c.name)}</div>
                    <div class="text-[10px] text-sky-300">《${escapeHtml(c.anime_source)}》</div>
                    <div class="text-[10px] text-slate-300">${escapeHtml(c.role_type)}｜${isOwn ? `Lv.${SaveManager.getCharLevel(c.id)}` : '未解鎖'}</div>
                  </button>`;
                }).join('')}
              </div>

              <div class="glass-card roblox-studs p-4 space-y-3 h-fit">
                ${sel ? `
                  <div class="flex items-center gap-3">
                    ${buildAvatarSVG(sel, 58, false)}
                    <div class="min-w-0">
                      <div class="text-lg font-black truncate" style="color:${sel.color_hex}">${escapeHtml(sel.name)}</div>
                      <div class="text-xs text-sky-300">《${escapeHtml(sel.anime_source)}》・${escapeHtml(sel.role_type)}</div>
                      <div class="text-[10px] text-slate-400">解鎖：${escapeHtml(sel.unlock_condition)}</div>
                    </div>
                  </div>
                  <div class="grid grid-cols-2 gap-2 text-xs">
                    <div class="p-2 rounded-xl bg-slate-900/70">等級：<strong class="text-amber-300">Lv.${curLv}/${sel.level_max}</strong></div>
                    <div class="p-2 rounded-xl bg-slate-900/70">費用：<strong class="text-yellow-300">$${sel.summon_cost}</strong></div>
                    <div class="p-2 rounded-xl bg-slate-900/70">HP：<strong>${curSt.hp}</strong> → <span class="text-emerald-300">${nxtSt.hp}</span></div>
                    <div class="p-2 rounded-xl bg-slate-900/70">攻擊：<strong>${curSt.attack}</strong> → <span class="text-rose-300">${nxtSt.attack}</span></div>
                    <div class="p-2 rounded-xl bg-slate-900/70">射程：<strong>${sel.attack_range}</strong></div>
                    <div class="p-2 rounded-xl bg-slate-900/70">KB：<strong>${sel.kb_count === 0 ? '免疫' : sel.kb_count}</strong></div>
                  </div>
                  <div class="text-xs text-slate-300 leading-relaxed">${escapeHtml(sel.description)}</div>
                  <div class="p-2.5 rounded-xl bg-fuchsia-950/50 border border-fuchsia-400/40 text-xs">
                    <div class="font-black text-fuchsia-300">${escapeHtml(sel.active_skill.icon)} 必殺技：${escapeHtml(sel.active_skill.name)} (CD ${sel.active_skill.cooldown}s)</div>
                    <div class="text-[11px] text-slate-300 mt-0.5">${escapeHtml(sel.active_skill.description)}</div>
                  </div>
                  <div class="space-y-2 pt-1">
                    <button id="encUpgradeBtn" class="game-btn ${unlocked ? 'btn-emerald' : 'btn-slate'} w-full py-2.5 text-sm" ${!unlocked || curLv >= sel.level_max ? 'disabled' : ''}>
                      ${unlocked ? (curLv >= sel.level_max ? '已達最高等級' : `⬆️ 強化至 Lv.${curLv + 1} (${curSt.upgrade_cost_xp} XP)`) : '尚未解鎖此角色'}
                    </button>
                    <label class="game-btn btn-slate w-full py-2 text-xs cursor-pointer">
                      🖼️ 測試替換角色頭像圖片
                      <input id="encImgInput" type="file" accept="image/*" class="hidden" />
                    </label>
                  </div>
                ` : '<div class="text-xs text-slate-400">請選擇左側角色</div>'}
              </div>
            </div>
          </div>`;

        document.getElementById('encAnimeSel').onchange = e => { this.encAnimeFilter = e.target.value; this.renderEncyclopedia(el); };
        document.getElementById('encRoleSel').onchange = e => { this.encRoleFilter = e.target.value; this.renderEncyclopedia(el); };
        el.querySelectorAll('[data-sel-char]').forEach(b => b.onclick = () => {
          this.selectedCharId = b.dataset.selChar; SoundFX.play('click'); this.renderEncyclopedia(el);
        });
        const upBtn = document.getElementById('encUpgradeBtn');
        if (upBtn) upBtn.onclick = () => {
          const res = SaveManager.upgradeCharacter(this.selectedCharId);
          SoundFX.play(res.ok ? 'upgrade' : 'click'); showToast(res.msg);
          this.refreshHud(); this.renderEncyclopedia(el);
        };
        const imgIn = document.getElementById('encImgInput');
        if (imgIn) imgIn.onchange = e => {
          const file = e.target.files?.[0];
          if (file) { DataManager.setCustomImage(this.selectedCharId, file); showToast('已套用自訂頭像！'); this.renderEncyclopedia(el); }
        };
      },

      /* 6. 多作品轉蛋召喚 */
      renderGacha(el) {
        el.innerHTML = `
          <div class="space-y-4">
            <h2 class="text-xl font-black text-violet-300">🎰 多作品轉蛋召喚（新增動漫會自動產生專屬池）</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              ${DataManager.gachaPools.map(pool => {
                const cands = DataManager.getGachaPoolCandidates(pool);
                return `
                  <div class="glass-card roblox-studs gacha-glow p-5 space-y-3" style="border-color:${pool.banner_color}">
                    <div class="flex items-center justify-between gap-2">
                      <h3 class="text-xl font-black" style="color:${pool.banner_color}">${escapeHtml(pool.name)}</h3>
                      <span class="px-2.5 py-0.5 rounded-full bg-slate-900/80 text-xs font-bold">收錄 ${cands.length} 位</span>
                    </div>
                    <p class="text-xs text-slate-300">${escapeHtml(pool.description)}</p>
                    <div class="flex flex-wrap gap-1.5">
                      ${cands.slice(0, 6).map(c => buildAvatarSVG(c, 34, false)).join('')}
                    </div>
                    <div class="flex gap-2 pt-1">
                      <button data-pull="${pool.pool_id}" data-times="1" class="game-btn btn-cyan flex-1 py-2.5 text-sm">單抽 (💎${pool.cost_single})</button>
                      <button data-pull="${pool.pool_id}" data-times="10" class="game-btn btn-violet flex-1 py-2.5 text-sm">十連 (💎${pool.cost_ten})</button>
                    </div>
                  </div>`;
              }).join('')}
            </div>
          </div>`;
        el.querySelectorAll('[data-pull]').forEach(btn => btn.onclick = () => {
          const pool = DataManager.gachaPools.find(p => p.pool_id === btn.dataset.pull);
          const times = Number(btn.dataset.times);
          if (!pool) return;
          const cost = times === 10 ? pool.cost_ten : pool.cost_single;
          const candidates = DataManager.getGachaPoolCandidates(pool);
          if (candidates.length === 0) { showToast('此卡池目前沒有可抽取的角色！'); return; }
          if (SaveManager.data.currency < cost) { showToast(`咒玉不足！（需要 ${cost} 💎）`); return; }

          SaveManager.data.currency -= cost;
          SaveManager.data.stats.gacha_pulls += times;
          SoundFX.play('gacha');
          const results = [];
          const dupXp = SaveManager.hasPass('double_xp') ? 600 : 300;
          for (let i = 0; i < times; i++) {
            const pick = candidates[Math.floor(Math.random() * candidates.length)];
            const isNew = SaveManager.unlockCharacter(pick.id);
            if (!isNew) SaveManager.data.xp += dupXp;
            results.push({ pick, isNew });
          }
          this.refreshHud();
          openModal(`
            <div class="space-y-4 text-center">
              <div class="text-2xl font-black text-violet-300">✨ ${escapeHtml(pool.name)} 召喚結果</div>
              <div class="grid ${times === 1 ? 'grid-cols-1 max-w-[160px] mx-auto' : 'grid-cols-2 sm:grid-cols-5'} gap-2">
                ${results.map((r, i) => `
                  <div class="pop-in p-2 rounded-xl bg-slate-900/90 border ${r.isNew ? 'border-amber-400' : 'border-slate-700'} flex flex-col items-center gap-1" style="animation-delay:${i * 55}ms">
                    ${buildAvatarSVG(r.pick, 44, false)}
                    <div class="text-xs font-black truncate max-w-full">${escapeHtml(r.pick.name)}</div>
                    <div class="text-[10px] font-bold ${r.isNew ? 'text-amber-300' : 'text-emerald-300'}">${r.isNew ? '★ NEW' : `+${dupXp} XP`}</div>
                  </div>`).join('')}
              </div>
              <button onclick="document.getElementById('modalBackdrop').classList.add('hidden')" class="game-btn btn-cyan px-6 py-2.5 text-sm">確認</button>
            </div>`);
        });
      },

      /* 7. 商店 */
      renderShop(el) {
        const supplies = [
          { id: 'stamina', name: '補充體力 +50', price: 200, desc: '立即恢復 50 點體力' },
          { id: 'xp', name: '經驗書禮包 (XP +1500)', price: 300, desc: '快速強化角色等級' },
          { id: 'currency', name: '召喚咒玉禮包 (💎 +450)', price: 500, desc: '可進行 3 次轉蛋召喚或購買通行證' }
        ];
        const shopChars = DataManager.getCharactersByAnimeAndUnlock('ALL', '商店購買');
        el.innerHTML = `
          <div class="space-y-4">
            <h2 class="text-xl font-black text-amber-300">🛒 商店｜補給與角色直購</h2>
            <button id="shopGoPassesBtn" class="game-btn btn-gold w-full py-3 text-sm sm:text-base">👑 前往 Game Pass 通行證專區（VIP / 自動出兵 / 3x 極速）</button>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
              ${supplies.map(s => `
                <div class="glass-card p-4 flex flex-col justify-between gap-3">
                  <div>
                    <div class="font-black text-base">${s.name}</div>
                    <div class="text-xs text-slate-400">${s.desc}</div>
                  </div>
                  <button data-buy-sup="${s.id}" data-price="${s.price}" class="game-btn btn-amber w-full py-2 text-sm">🪙 ${s.price} 購買</button>
                </div>`).join('')}
            </div>
            <h3 class="text-lg font-black text-emerald-300 pt-2">角色直購（自動列出 JSON「商店購買」角色）</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${shopChars.map(c => {
                const owned = SaveManager.isUnlocked(c.id);
                return `<div class="glass-card p-4 flex items-center justify-between gap-3">
                  <div class="flex items-center gap-3">${buildAvatarSVG(c, 46, false)}<div><div class="font-black">${escapeHtml(c.name)}</div><div class="text-xs text-sky-300">《${escapeHtml(c.anime_source)}》・${escapeHtml(c.role_type)}</div></div></div>
                  <button data-buy-char="${c.id}" class="game-btn ${owned ? 'btn-slate' : 'btn-emerald'} px-4 py-2 text-xs" ${owned ? 'disabled' : ''}>${owned ? '已擁有' : '🪙 600 解鎖'}</button>
                </div>`;
              }).join('')}
            </div>
          </div>`;
        document.getElementById('shopGoPassesBtn').onclick = () => { SoundFX.play('click'); this.navigate('passes'); };
        el.querySelectorAll('[data-buy-sup]').forEach(b => b.onclick = () => {
          const price = Number(b.dataset.price);
          if (SaveManager.data.gold_meta < price) { showToast('金幣不足！'); return; }
          SaveManager.data.gold_meta -= price;
          if (b.dataset.buySup === 'stamina') SaveManager.data.stamina = Math.min(SaveManager.data.max_stamina, SaveManager.data.stamina + 50);
          else if (b.dataset.buySup === 'xp') SaveManager.data.xp += 1500;
          else if (b.dataset.buySup === 'currency') SaveManager.data.currency += 450;
          SoundFX.play('upgrade'); showToast('購買成功！'); this.refreshHud();
        });
        el.querySelectorAll('[data-buy-char]').forEach(b => b.onclick = () => {
          if (SaveManager.data.gold_meta < 600) { showToast('金幣不足！'); return; }
          SaveManager.data.gold_meta -= 600;
          SaveManager.unlockCharacter(b.dataset.buyChar);
          SoundFX.play('upgrade'); showToast('已解鎖新角色！'); this.refreshHud(); this.renderShop(el);
        });
      },

      /* 8. 任務中心 */
      renderTasks(el) {
        el.innerHTML = `
          <div class="space-y-4">
            <h2 class="text-xl font-black text-teal-300">🏆 任務中心</h2>
            <div class="space-y-2.5">
              ${TASK_DEFS.map(t => {
                const prog = SaveManager.getTaskProgress(t);
                const claimed = SaveManager.data.claimed_tasks.includes(t.id);
                const ready = prog >= t.target && !claimed;
                return `<div class="glass-card p-4 flex flex-wrap items-center justify-between gap-3">
                  <div class="space-y-1">
                    <div class="font-black text-base">${escapeHtml(t.title)}</div>
                    <div class="text-xs text-slate-300">進度：${Math.min(prog, t.target)} / ${t.target}　|　獎勵：💎+${t.reward_currency}・✨+${t.reward_xp} XP</div>
                  </div>
                  <button data-claim-task="${t.id}" class="game-btn ${ready ? 'btn-emerald' : 'btn-slate'} px-4 py-2 text-xs" ${ready ? '' : 'disabled'}>${claimed ? '已領取' : (ready ? '領取獎勵' : '進行中')}</button>
                </div>`;
              }).join('')}
            </div>
          </div>`;
        el.querySelectorAll('[data-claim-task]').forEach(b => b.onclick = () => {
          if (SaveManager.claimTask(b.dataset.claimTask)) {
            SoundFX.play('upgrade'); showToast('領取成功！'); this.refreshHud(); this.renderTasks(el);
          }
        });
      },

      /* 9. Roblox 風格 Game Pass 通行證商店 & VIP 貴賓室 */
      renderPasses(el) {
        const isVip = SaveManager.hasPass('vip');
        const vipDef = GAME_PASS_DEFS[0];
        const otherPasses = GAME_PASS_DEFS.slice(1);
        const remainSec = SaveManager.getVipKitRemainSec();
        const fmtSec = s => `${Math.floor(s / 60)}:${String(s % 60).padStart(2, '0')}`;

        el.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h2 class="text-xl sm:text-2xl font-black text-amber-300">👑 Game Pass 通行證 & VIP 系統</h2>
              <span class="px-3 py-1 rounded-full bg-slate-900/90 border border-amber-400/40 text-[11px] sm:text-xs text-amber-200 font-bold">
                已擁有 ${SaveManager.data.owned_passes.length} / ${GAME_PASS_DEFS.length}・全數僅使用遊戲內免費咒玉
              </span>
            </div>

            <!-- VIP 主打通行證 / 貴賓室 -->
            <div class="glass-card vip-card-glow roblox-studs p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4" style="background: linear-gradient(125deg, #422006, #713f12 52%, #0f172a);">
              <div class="space-y-2.5 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="text-4xl drop-shadow">👑</span>
                  <div>
                    <div class="flex flex-wrap items-center gap-2">
                      <h3 class="text-xl sm:text-2xl font-black text-yellow-200">${escapeHtml(vipDef.name)}</h3>
                      <span class="px-2.5 py-0.5 rounded-full vip-badge text-[10px] font-black">${isVip ? '已啟用 VIP' : vipDef.badge}</span>
                    </div>
                    <div class="text-xs text-amber-100/80">像 Roblox 一樣永久享有尊榮金冠外觀與全資源收益加成！</div>
                  </div>
                </div>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-1.5 text-xs text-amber-50/95">
                  ${vipDef.perks.map(pk => `<li class="flex items-start gap-1.5"><span class="text-yellow-300 font-black">✦</span><span>${escapeHtml(pk)}</span></li>`).join('')}
                </ul>
              </div>
              <div class="flex flex-col gap-2 shrink-0 min-w-[200px]">
                ${isVip ? `
                  <button id="vipClaimKitBtn" class="game-btn ${remainSec > 0 ? 'btn-slate' : 'btn-gold'} py-3 px-4 text-sm" ${remainSec > 0 ? 'disabled' : ''}>
                    ${remainSec > 0 ? `🎁 禮包冷卻 ${fmtSec(remainSec)}` : '🎁 領取 VIP 專屬禮包'}
                  </button>
                  <button id="vipToggleCrownBtn" class="game-btn ${SaveManager.data.vip_crown_visible ? 'btn-emerald' : 'btn-slate'} py-2 px-4 text-xs">
                    ${SaveManager.data.vip_crown_visible ? '👑 角色金皇冠：顯示中' : '👑 角色金皇冠：已隱藏'}
                  </button>
                ` : `
                  <button data-buy-pass="vip" class="game-btn btn-gold py-3.5 px-5 text-base">解鎖 VIP（💎 ${vipDef.price}）</button>
                `}
              </div>
            </div>

            <!-- 其他 Game Pass 網格 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5">
              ${otherPasses.map(p => {
                const owned = SaveManager.hasPass(p.id);
                return `
                  <div class="glass-card overflow-hidden flex flex-col justify-between ${owned ? 'border-emerald-400/80' : ''}">
                    <div>
                      <div class="roblox-studs p-4 flex items-center gap-2.5 border-b border-white/15" style="background:${p.bannerBg}">
                        <div class="w-12 h-12 rounded-2xl bg-slate-950/35 border-2 border-white/50 flex items-center justify-center text-2xl shadow-lg">${p.icon}</div>
                        <div>
                          <div class="font-black text-white text-sm sm:text-base drop-shadow">${escapeHtml(p.name)}</div>
                          <span class="inline-block px-2 py-0.5 rounded-full bg-black/35 text-white text-[10px] font-bold">${owned ? '✓ 已擁有' : escapeHtml(p.badge)}</span>
                        </div>
                      </div>
                      <ul class="p-3.5 space-y-1.5 text-xs text-slate-200">
                        ${p.perks.map(pk => `<li class="flex items-start gap-1.5"><span style="color:${p.accent}" class="font-black">✓</span><span>${escapeHtml(pk)}</span></li>`).join('')}
                      </ul>
                    </div>
                    <div class="px-3.5 pb-3.5">
                      <button data-buy-pass="${p.id}" class="game-btn ${owned ? 'btn-slate' : 'btn-emerald'} w-full py-2.5 text-sm" ${owned ? 'disabled' : ''}>
                        ${owned ? '✓ 已解鎖並生效中' : `購買通行證（💎 ${p.price}）`}
                      </button>
                    </div>
                  </div>`;
              }).join('')}
            </div>

            <div class="text-center text-xs text-slate-400 pt-1">
              ※ 本系統為模擬 Roblox Game Pass 的純遊戲內體驗，可透過通關、任務或商店金幣兌換免費咒玉解鎖。
            </div>
          </div>`;

        el.querySelectorAll('[data-buy-pass]').forEach(btn => {
          btn.onclick = () => {
            const res = SaveManager.buyPass(btn.dataset.buyPass);
            if (!res.ok) { SoundFX.play('click'); showToast(res.msg); return; }
            SoundFX.play('vip');
            this.refreshHud();
            const p = res.pass;
            openModal(`
              <div class="text-center space-y-4">
                <div class="pop-in w-20 h-20 mx-auto rounded-3xl roblox-studs border-2 border-yellow-200 flex items-center justify-center text-4xl shadow-2xl" style="background:${p.bannerBg}">${p.icon}</div>
                <div class="space-y-1">
                  <div class="text-xs font-black tracking-widest text-amber-300 uppercase">Game Pass Unlocked</div>
                  <div class="text-2xl sm:text-3xl font-black text-white">${escapeHtml(p.name)}</div>
                </div>
                <ul class="text-left max-w-sm mx-auto space-y-1.5 text-xs sm:text-sm text-slate-200 bg-slate-900/80 p-3.5 rounded-xl border border-amber-400/35">
                  ${p.perks.map(pk => `<li class="flex items-start gap-2"><span class="text-amber-300 font-black">★</span><span>${escapeHtml(pk)}</span></li>`).join('')}
                </ul>
                <button onclick="document.getElementById('modalBackdrop').classList.add('hidden')" class="game-btn btn-gold px-7 py-2.5 text-sm">太棒了！立即體驗</button>
              </div>`);
            this.renderPasses(el);
          };
        });

        const claimBtn = document.getElementById('vipClaimKitBtn');
        if (claimBtn) claimBtn.onclick = () => {
          const res = SaveManager.claimVipKit();
          SoundFX.play(res.ok ? 'vip' : 'click');
          showToast(res.msg); this.refreshHud(); this.renderPasses(el);
        };
        const crownBtn = document.getElementById('vipToggleCrownBtn');
        if (crownBtn) crownBtn.onclick = () => {
          SaveManager.data.vip_crown_visible = !SaveManager.data.vip_crown_visible;
          SoundFX.play('click');
          showToast(SaveManager.data.vip_crown_visible ? '👑 已開啟友軍頭頂金皇冠！' : '已隱藏友軍頭頂金皇冠');
          this.renderPasses(el);
        };

        if (isVip && remainSec > 0) {
          this.vipTimerId = setInterval(() => {
            const b = document.getElementById('vipClaimKitBtn');
            if (!b) { clearInterval(this.vipTimerId); this.vipTimerId = null; return; }
            const rem = SaveManager.getVipKitRemainSec();
            if (rem <= 0) {
              clearInterval(this.vipTimerId); this.vipTimerId = null;
              b.disabled = false; b.classList.remove('btn-slate'); b.classList.add('btn-gold');
              b.textContent = '🎁 領取 VIP 專屬禮包';
            } else {
              b.textContent = `🎁 禮包冷卻 ${fmtSec(rem)}`;
            }
          }, 1000);
        }
      },

      /* 10. 開放式資料庫 / 新增動漫角色 JSON 編輯器 */
      renderDatabase(el) {
        el.innerHTML = `
          <div class="space-y-4">
            <h2 class="text-xl font-black text-teal-300">📦 開放式角色資料庫 / 即時 JSON 擴充</h2>
            <div class="glass-card p-4 space-y-3">
              <p class="text-xs sm:text-sm text-slate-300">不用修改程式碼！只要填入標準 JSON（支援單筆物件或陣列），圖鑑、隊伍篩選、轉蛋卡池與戰鬥系統會<strong>立刻自動更新</strong>。</p>
              <div class="flex flex-wrap gap-2">
                <button data-tpl="sukuna" class="game-btn btn-red px-3 py-1.5 text-xs">⛩️ 載入範本：兩面宿儺 (伏魔御廚子)</button>
                <button data-tpl="naruto" class="game-btn btn-amber px-3 py-1.5 text-xs">🌀 載入範本：漩渦鳴人 (火影)</button>
                <button data-tpl="luffy" class="game-btn btn-cyan px-3 py-1.5 text-xs">👒 載入範本：魯夫 (海賊王)</button>
              </div>
              <textarea id="dbJsonArea" rows="12" class="w-full p-3 rounded-xl bg-slate-950 border border-slate-700 text-emerald-300 font-mono text-xs leading-relaxed focus:outline-none focus:border-teal-400">${escapeHtml(JSON.stringify(PRESET_TEMPLATES.sukuna, null, 2))}</textarea>
              <div class="flex flex-wrap gap-2">
                <button id="dbImportBtn" class="game-btn btn-emerald px-5 py-2.5 text-sm">✅ 匯入並即時套用</button>
                <button id="dbCopyAllBtn" class="game-btn btn-slate px-4 py-2.5 text-sm">📋 複製目前完整角色 JSON</button>
              </div>
            </div>
          </div>`;
        el.querySelectorAll('[data-tpl]').forEach(b => b.onclick = () => {
          document.getElementById('dbJsonArea').value = JSON.stringify(PRESET_TEMPLATES[b.dataset.tpl], null, 2);
          SoundFX.play('click');
        });
        document.getElementById('dbImportBtn').onclick = () => {
          try {
            const parsed = JSON.parse(document.getElementById('dbJsonArea').value);
            const list = Array.isArray(parsed) ? parsed : [parsed];
            let count = 0;
            list.forEach(item => { DataManager.registerCharacter(item); count++; });
            DataManager.autoAppendMissingAnimePools();
            SaveManager.ensureInitialCharacters();
            SoundFX.play('upgrade');
            this.refreshHud();
            showToast(`✅ 成功匯入 ${count} 位角色！快去圖鑑、隊伍與戰鬥體驗！`);
          } catch (err) {
            showToast(`JSON 格式錯誤：${err.message}`);
          }
        };
        document.getElementById('dbCopyAllBtn').onclick = () => {
          const text = JSON.stringify(DataManager.getAllCharacters(), null, 2);
          const ta = document.createElement('textarea');
          ta.value = text; ta.style.position = 'fixed'; ta.style.left = '-9999px';
          document.body.appendChild(ta); ta.select();
          try { document.execCommand('copy'); showToast('已複製完整角色 JSON 到剪貼簿！'); }
          catch (e) { showToast('複製失敗，請手動選取。'); }
          ta.remove();
        };
      }
    };

    /* =========================================================================
     * 9. 應用程式啟動
     * ========================================================================= */
    window.addEventListener('load', () => {
      DataManager.init();
      SaveManager.init();
      AppUI.init();
    });
  </script>
</body>
</html>
```
