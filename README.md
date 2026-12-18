# game
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>나도 과거로 가면 워렌버핏</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      color-scheme: dark;
    }
    body {
      font-family: 'Inter', 'Noto Sans KR', system-ui, -apple-system, sans-serif;
      background: #000000;
      color: #f8fafc;
    }
    .num {
      font-variant-numeric: tabular-nums;
    }
    .up { color: #f04452; }
    .down { color: #3182f6; }
    .flat { color: #94a3b8; }
    .tv-row {
      position: relative;
      border-bottom: 1px solid #1a1a1d;
      transition: background-color 0.14s ease;
    }
    .tv-row:last-child {
      border-bottom: none;
    }
    .tv-flag {
      position: absolute;
      left: 0;
      top: 50%;
      transform: translateY(-50%);
      width: 6px;
      height: 16px;
      background: #f04452;
      clip-path: polygon(0 0, 100% 0, 62% 50%, 100% 100%, 0 100%);
    }
    .scrollbar-thin::-webkit-scrollbar { width: 5px; height: 5px; }
    .scrollbar-thin::-webkit-scrollbar-thumb { background: #27272a; border-radius: 999px; }
    .scrollbar-thin::-webkit-scrollbar-track { background: transparent; }
    @keyframes popIn {
      from { opacity: 0; transform: translateY(6px) scale(0.985); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .pop-in { animation: popIn 0.22s ease-out; }
    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 0 0 rgba(250, 204, 21, 0.22); }
      50% { box-shadow: 0 0 0 6px rgba(250, 204, 21, 0); }
    }
    .pulse-cta { animation: pulseGlow 2.4s infinite; }
    input[type=number]::-webkit-inner-spin-button,
    input[type=number]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type=number] {
      -moz-appearance: textfield;
    }
  </style>
</head>
<body class="min-h-screen antialiased selection:bg-amber-400/30">
  <div id="app" class="max-w-5xl mx-auto px-3 sm:px-5 py-3 sm:py-5 flex flex-col gap-3">
    <!-- Top Header -->
    <header class="bg-[#0e0e11] border border-zinc-800/90 rounded-2xl px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-full bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center text-black font-black text-base shrink-0">
          W
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2 flex-wrap">
            <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-white truncate">나도 과거로 가면 워렌버핏</h1>
            <span id="phaseBadge" class="text-[11px] font-bold px-2 py-0.5 rounded-full border border-rose-500/40 bg-rose-500/15 text-rose-300">장 시작 · 매수 전용</span>
          </div>
          <p id="dateSubtitle" class="text-xs text-zinc-400 num mt-0.5">Day 1 / 21 · 2026-11-18</p>
        </div>
      </div>

      <!-- KPI Strip -->
      <div class="flex items-center gap-4 sm:gap-6 flex-wrap">
        <div>
          <div class="text-[11px] text-zinc-500">총 자산</div>
          <div id="kpiTotal" class="text-sm sm:text-base font-extrabold num text-white">10,000,000원</div>
        </div>
        <div>
          <div class="text-[11px] text-zinc-500">현금</div>
          <div id="kpiCash" class="text-sm sm:text-base font-bold num text-zinc-200">10,000,000원</div>
        </div>
        <div>
          <div class="text-[11px] text-zinc-500">수익률</div>
          <div id="kpiReturn" class="text-sm sm:text-base font-extrabold num flat">0.00%</div>
        </div>
      </div>

      <!-- Utility Toggles -->
      <div class="flex items-center gap-1.5 flex-wrap">
        <button id="toggleBlind" type="button" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-zinc-300 hover:bg-zinc-800 transition">
          블라인드 OFF
        </button>
        <button id="toggleFee" type="button" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-zinc-300 hover:bg-zinc-800 transition">
          수수료 0%
        </button>
        <button id="toggleSound" type="button" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-emerald-300 hover:bg-zinc-800 transition" aria-label="효과음 토글">
          소리 ON
        </button>
        <button id="btnResetTop" type="button" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-zinc-300 hover:text-white hover:bg-zinc-800 transition">
          초기화
        </button>
      </div>
    </header>

    <!-- Progress Strip -->
    <div class="bg-[#0e0e11] border border-zinc-800/80 rounded-xl px-3.5 py-2 flex items-center gap-3">
      <div class="flex items-center gap-2 text-xs font-semibold shrink-0">
        <span class="inline-flex items-center gap-1" id="stepOpenChip">
          <span class="w-2 h-2 rounded-full bg-rose-500"></span>
          <span class="text-white">장 시작 (매수)</span>
        </span>
        <span class="text-zinc-600">→</span>
        <span class="inline-flex items-center gap-1" id="stepCloseChip">
          <span class="w-2 h-2 rounded-full bg-zinc-700"></span>
          <span class="text-zinc-500">장 마감 (매도)</span>
        </span>
        <span class="text-zinc-600">→</span>
        <span class="text-zinc-500">다음 날</span>
      </div>
      <div class="flex-1 h-1.5 bg-zinc-800 rounded-full overflow-hidden">
        <div id="progressBar" class="h-full bg-gradient-to-r from-amber-400 to-orange-500 rounded-full transition-all duration-300" style="width: 4.76%"></div>
      </div>
      <span id="progressText" class="text-xs font-bold text-zinc-300 num shrink-0">1 / 21일</span>
    </div>

    <!-- Main Content: Watchlist (Left) + Order & Holdings (Right) -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-3 items-start">
      <!-- Left: TradingView-style Price Watchlist -->
      <section class="lg:col-span-7 flex flex-col gap-3">
        <div class="bg-[#0a0a0c] border border-zinc-800/90 rounded-2xl overflow-hidden">
          <!-- List Header -->
          <div class="px-4 py-3 border-b border-zinc-800/80 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <h2 class="text-sm font-extrabold text-white">왓치리스트</h2>
              <span id="listPriceModeLabel" class="text-[11px] font-semibold px-2 py-0.5 rounded-md bg-zinc-800 text-zinc-300">당일 시가 표시</span>
            </div>
            <span class="text-[11px] text-zinc-500">종목을 눌러 거래 · 단축키 1~5</span>
          </div>

          <!-- Watchlist Rows -->
          <div id="watchlistRows" class="divide-y divide-zinc-900"></div>
        </div>

        <!-- Always-Visible Holdings Window -->
        <div class="bg-[#0a0a0c] border border-zinc-800/90 rounded-2xl overflow-hidden">
          <div class="px-4 py-3 border-b border-zinc-800/80 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <h2 class="text-sm font-extrabold text-white">보유 종목</h2>
              <span id="holdingsCountBadge" class="text-[11px] font-bold px-1.5 py-0.5 rounded-md bg-amber-400/15 text-amber-300 num">0</span>
            </div>
            <span id="holdingsTotalSummary" class="text-xs font-bold num text-zinc-400">평가금액 0원</span>
          </div>
          <div id="holdingsView" class="divide-y divide-zinc-900 max-h-72 overflow-y-auto scrollbar-thin">
            <div class="text-center text-xs text-zinc-500 py-8">보유 중인 종목이 없습니다.<br/>위 왓치리스트에서 종목을 선택해 시가에 매수하세요.</div>
          </div>
        </div>
      </section>

      <!-- Right: Phase-Locked Order Panel + Trade History -->
      <aside class="lg:col-span-5 flex flex-col gap-3">
        <!-- Main Order Card -->
        <div class="bg-[#0e0e11] border border-zinc-800/90 rounded-2xl p-4 flex flex-col gap-3.5">
          <!-- Selected Stock Mini Header -->
          <div class="flex items-center justify-between gap-2 pb-3 border-b border-zinc-800/80">
            <div class="flex items-center gap-2.5 min-w-0">
              <div id="orderStockIcon" class="w-9 h-9 rounded-full flex items-center justify-center font-black text-sm text-white shrink-0">S</div>
              <div class="min-w-0">
                <div id="selectedName" class="text-base font-extrabold text-white truncate">삼성전자</div>
                <div id="selectedCode" class="text-[11px] text-zinc-500 num truncate">005930 · 전자 · 반도체</div>
              </div>
            </div>
            <div class="text-right shrink-0">
              <div id="selectedPrice" class="text-lg font-extrabold num text-white">196,900원</div>
              <div id="selectedChange" class="text-[11px] font-bold num up">+6,600  +3.47%</div>
            </div>
          </div>

          <!-- Mode Header -->
          <div class="flex items-center justify-between">
            <div>
              <h3 id="orderPanelTitle" class="text-sm font-extrabold text-white">시가 매수</h3>
              <p id="orderPanelDesc" class="text-[11px] text-zinc-400 mt-0.5">장 시작 단계에서는 매수 거래만 가능합니다.</p>
            </div>
            <span id="orderModePill" class="text-[11px] font-bold px-2 py-1 rounded-lg bg-rose-500/15 text-rose-300 border border-rose-500/30">매수 전용</span>
          </div>

          <!-- Buy Controls (OPEN Phase - NO PERCENTAGE BUTTONS) -->
          <div id="buyControls" class="flex flex-col gap-3">
            <div class="flex items-center justify-between text-xs">
              <span class="text-zinc-400">매수 가능 수량</span>
              <span id="maxBuyQty" class="font-bold text-zinc-200 num">0주</span>
            </div>
            <div class="flex items-center gap-1.5">
              <button id="buyMinusBtn" type="button" class="w-11 h-11 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700/80 text-lg font-bold text-zinc-200 transition shrink-0">−</button>
              <div class="relative flex-1">
                <input id="buyQtyInput" type="number" min="0" step="1" value="0" class="w-full h-11 bg-black border border-zinc-700 focus:border-rose-500 outline-none rounded-xl pl-3 pr-9 text-right text-base font-extrabold num text-white" aria-label="매수 수량" />
                <span class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-bold text-zinc-500 pointer-events-none">주</span>
              </div>
              <button id="buyPlusBtn" type="button" class="w-11 h-11 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700/80 text-lg font-bold text-zinc-200 transition shrink-0">+</button>
            </div>
            <div class="flex items-center justify-between text-xs bg-black/70 border border-zinc-800/80 rounded-xl px-3 py-2.5">
              <span class="text-zinc-400">예상 매수 금액</span>
              <span id="estBuyAmount" class="font-extrabold text-rose-300 num">0원</span>
            </div>
            <button id="btnBuy" type="button" class="w-full py-3 rounded-xl font-extrabold text-sm bg-rose-600 hover:bg-rose-500 active:scale-[0.99] text-white transition disabled:opacity-40 disabled:cursor-not-allowed">
              시가 매수 실행
            </button>
          </div>

          <!-- Sell Controls (CLOSE Phase) -->
          <div id="sellControls" class="hidden flex-col gap-3">
            <div class="flex items-center justify-between text-xs">
              <span class="text-zinc-400">보유 수량</span>
              <span id="maxSellQty" class="font-bold text-zinc-200 num">0주</span>
            </div>
            <div class="flex items-center gap-1.5">
              <button id="sellMinusBtn" type="button" class="w-11 h-11 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700/80 text-lg font-bold text-zinc-200 transition shrink-0">−</button>
              <div class="relative flex-1">
                <input id="sellQtyInput" type="number" min="0" step="1" value="0" class="w-full h-11 bg-black border border-zinc-700 focus:border-sky-500 outline-none rounded-xl pl-3 pr-9 text-right text-base font-extrabold num text-white" aria-label="매도 수량" />
                <span class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-bold text-zinc-500 pointer-events-none">주</span>
              </div>
              <button id="sellPlusBtn" type="button" class="w-11 h-11 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700/80 text-lg font-bold text-zinc-200 transition shrink-0">+</button>
            </div>
            <div class="flex items-center justify-between text-xs bg-black/70 border border-zinc-800/80 rounded-xl px-3 py-2.5">
              <span id="estSellLabel" class="text-zinc-400">예상 정산 금액</span>
              <span id="estSellAmount" class="font-extrabold text-sky-300 num">0원</span>
            </div>
            <button id="btnSell" type="button" class="w-full py-3 rounded-xl font-extrabold text-sm bg-sky-600 hover:bg-sky-500 active:scale-[0.99] text-white transition disabled:opacity-40 disabled:cursor-not-allowed">
              종가 매도 실행
            </button>
            <button id="btnSellAll" type="button" class="w-full py-2.5 rounded-xl font-bold text-xs border border-sky-500/40 bg-sky-500/10 hover:bg-sky-500/20 text-sky-200 transition disabled:opacity-40 disabled:cursor-not-allowed">
              보유 종목 전체 일괄 매도
            </button>
          </div>

          <!-- Next Phase / Day Button -->
          <div class="border-t border-zinc-800/80 pt-3">
            <button id="btnAdvance" type="button" class="pulse-cta w-full py-3.5 rounded-xl font-extrabold text-sm bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-300 hover:to-orange-400 active:scale-[0.99] text-black transition">
              장 마감으로 이동 (종가 확인) →
            </button>
            <p id="advanceHint" class="text-[11px] text-center text-zinc-500 mt-1.5">매수를 마쳤다면 장 마감으로 이동해 종가를 확인하세요.</p>
          </div>
        </div>

        <!-- Trade Logs Card -->
        <div class="bg-[#0a0a0c] border border-zinc-800/90 rounded-2xl overflow-hidden">
          <div class="px-4 py-2.5 border-b border-zinc-800/80 flex items-center justify-between">
            <h3 class="text-xs font-extrabold text-zinc-200">거래 내역</h3>
            <span id="logsCountBadge" class="text-[11px] font-bold text-zinc-500 num">0건</span>
          </div>
          <div id="logsView" class="p-3 max-h-56 overflow-y-auto scrollbar-thin flex flex-col gap-1.5">
            <div class="text-center text-xs text-zinc-600 py-5">아직 거래 내역이 없습니다.</div>
          </div>
        </div>
      </aside>
    </main>

    <!-- Footer Disclaimer -->
    <footer class="text-center text-[11px] text-zinc-600 py-1">
      실제 2026년 11월 18일 ~ 12월 16일 과거 시세(Investing.com 기준)를 내장한 학습·오락용 시뮬레이션이며, 투자 자문이 아닙니다.
    </footer>
  </div>

  <!-- Toast Container -->
  <div id="toastWrap" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 flex flex-col gap-2 items-center pointer-events-none"></div>

  <!-- Final Result Modal -->
  <div id="resultModal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5">
    <div class="bg-[#111114] border border-zinc-700/90 rounded-3xl max-w-2xl w-full max-h-[92vh] overflow-y-auto scrollbar-thin p-5 sm:p-6 shadow-2xl pop-in">
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="text-xs font-bold text-amber-300 bg-amber-400/15 border border-amber-400/30 px-2.5 py-0.5 rounded-full">21거래일 완주</span>
          <h2 class="text-xl sm:text-2xl font-extrabold text-white mt-2">최종 투자 성적표</h2>
          <p id="resultVerdict" class="text-sm text-zinc-300 mt-1">-</p>
        </div>
        <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center shrink-0">
          <span id="resultGrade" class="text-3xl font-black text-black">A</span>
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 mt-5">
        <div class="bg-black/70 border border-zinc-800 rounded-xl p-3">
          <div class="text-[11px] text-zinc-500">최종 총 자산</div>
          <div id="resFinalAsset" class="text-base font-extrabold num text-white mt-0.5">-</div>
        </div>
        <div class="bg-black/70 border border-zinc-800 rounded-xl p-3">
          <div class="text-[11px] text-zinc-500">순수익</div>
          <div id="resProfit" class="text-base font-extrabold num mt-0.5">-</div>
        </div>
        <div class="bg-black/70 border border-zinc-800 rounded-xl p-3">
          <div class="text-[11px] text-zinc-500">최종 수익률</div>
          <div id="resReturn" class="text-base font-extrabold num mt-0.5">-</div>
        </div>
        <div class="bg-black/70 border border-zinc-800 rounded-xl p-3">
          <div class="text-[11px] text-zinc-500">단순 보유 평균 대비</div>
          <div id="resAlpha" class="text-base font-extrabold num mt-0.5">-</div>
        </div>
        <div class="bg-black/70 border border-zinc-800 rounded-xl p-3">
          <div class="text-[11px] text-zinc-500">매도 승률</div>
          <div id="resWinRate" class="text-base font-extrabold num text-zinc-100 mt-0.5">-</div>
        </div>
        <div class="bg-black/70 border border-zinc-800 rounded-xl p-3">
          <div class="text-[11px] text-zinc-500">최대 낙폭 (MDD)</div>
          <div id="resMdd" class="text-base font-extrabold num down mt-0.5">-</div>
        </div>
      </div>

      <div class="mt-5">
        <h3 class="text-xs font-bold text-zinc-400 mb-2">기간 실제 종목 등락 (블라인드 공개)</h3>
        <div id="resStockTable" class="bg-black/70 border border-zinc-800 rounded-xl divide-y divide-zinc-800/80 text-xs"></div>
      </div>

      <div class="mt-5 bg-black/60 border border-zinc-800 rounded-2xl p-3.5">
        <div class="flex items-center justify-between gap-2 mb-2.5">
          <h3 class="text-xs font-bold text-zinc-300">수익 인증샷 카드</h3>
          <span class="text-[11px] text-zinc-500">1080×1080 PNG</span>
        </div>
        <div class="flex justify-center">
          <canvas id="shareCardCanvas" width="1080" height="1080" class="w-full max-w-[300px] aspect-square rounded-2xl border border-zinc-800 shadow-lg"></canvas>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 mt-3">
          <button id="btnShareKakao" type="button" class="sm:col-span-2 py-3 rounded-xl font-extrabold text-sm bg-[#FEE500] hover:bg-[#f5dc00] active:scale-[0.99] text-[#191919] transition flex items-center justify-center gap-1.5 shadow-lg shadow-yellow-500/10">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 3C6.48 3 2 6.58 2 11c0 2.83 1.84 5.31 4.62 6.72l-.95 3.55c-.08.3.26.54.52.36l4.23-2.81c.52.05 1.04.08 1.58.08 5.52 0 10-3.58 10-8s-4.48-8-10-8z"/></svg>
            <span>카카오톡으로 수익 사진 공유</span>
          </button>
          <button id="btnDownloadCard" type="button" class="py-3 rounded-xl font-bold text-xs bg-zinc-800 hover:bg-zinc-700 border border-zinc-700 text-zinc-100 transition">
            이미지 저장
          </button>
        </div>
        <button id="btnCopySummary" type="button" class="w-full mt-2 py-2 rounded-xl font-semibold text-xs bg-zinc-900 hover:bg-zinc-800 border border-zinc-800 text-zinc-300 transition">
          수익 결과 문구 복사
        </button>
        <p class="text-[10px] text-center text-zinc-500 mt-2">모바일에서는 공유 창에서 카카오톡을 선택하면 사진과 함께 바로 전송되며, PC에서는 이미지가 저장되고 문구가 복사됩니다.</p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mt-4">
        <button id="btnReplayNormal" type="button" class="py-3 rounded-xl font-extrabold text-sm bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-300 hover:to-orange-400 text-black transition">
          일반 모드로 다시 시작
        </button>
        <button id="btnReplayBlind" type="button" class="py-3 rounded-xl font-extrabold text-sm bg-zinc-800 hover:bg-zinc-700 border border-zinc-700 text-white transition">
          블라인드 모드로 도전
        </button>
      </div>
    </div>
  </div>

  <!-- Confirm Reset Modal -->
  <div id="resetModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-[#111114] border border-zinc-700/90 rounded-2xl max-w-sm w-full p-5 shadow-2xl pop-in">
      <h3 class="text-base font-extrabold text-white">게임을 처음부터 다시 시작할까요?</h3>
      <p class="text-xs text-zinc-400 mt-1.5">현재 보유 종목과 거래 내역이 모두 초기화되고 1,000만 원으로 Day 1부터 시작합니다.</p>
      <div class="flex items-center gap-2 mt-4">
        <button id="btnResetCancel" type="button" class="flex-1 py-2.5 rounded-xl text-xs font-bold bg-zinc-800 hover:bg-zinc-700 text-zinc-200 transition">취소</button>
        <button id="btnResetConfirm" type="button" class="flex-1 py-2.5 rounded-xl text-xs font-extrabold bg-amber-400 hover:bg-amber-300 text-black transition">초기화</button>
      </div>
    </div>
  </div>

  <script>
    // Verified historical OHLCV data (2026-11-16 ~ 2026-12-16, 23 trading days)
    // Source: Investing.com historical data (retrieved 2026-12-18).
    // Tuple: [date, open, high, low, close, volumeLabel]
    const STOCKS = [
      {
        id: 'samsung',
        code: '005930',
        name: '삼성전자',
        blindName: '종목 A',
        sector: '전자 · 반도체',
        badge: 'S',
        badgeBg: '#1d4ed8',
        data: [
          ['2026-11-16', 206500, 208000, 195000, 196800, '15.55M'],
          ['2026-11-17', 191400, 195900, 190100, 190300, '15.79M'],
          ['2026-11-18', 196900, 199950, 188800, 194700, '17.10M'],
          ['2026-11-19', 196000, 196900, 189800, 196900, '12.29M'],
          ['2026-11-20', 188100, 189300, 181400, 183100, '16.66M'],
          ['2026-11-23', 177600, 179600, 171500, 177500, '18.66M'],
          ['2026-11-24', 193200, 193700, 187500, 189400, '15.67M'],
          ['2026-11-25', 178500, 179900, 170000, 170700, '19.81M'],
          ['2026-11-26', 172900, 176700, 170700, 171300, '13.11M'],
          ['2026-11-27', 171200, 179900, 169000, 179100, '13.61M'],
          ['2026-11-30', 182500, 191700, 181200, 191700, '21.98M'],
          ['2026-12-01', 194100, 198700, 189200, 193200, '17.06M'],
          ['2026-12-02', 197300, 202500, 193100, 195500, '15.73M'],
          ['2026-12-03', 195500, 202000, 194500, 201000, '13.24M'],
          ['2026-12-04', 207500, 210500, 188400, 188800, '25.33M'],
          ['2026-12-07', 193000, 193700, 183100, 185500, '15.13M'],
          ['2026-12-08', 180500, 187000, 180300, 187000, '10.98M'],
          ['2026-12-09', 182800, 184200, 181200, 182400, '11.16M'],
          ['2026-12-10', 190000, 191700, 184100, 186900, '24.60M'],
          ['2026-12-11', 178300, 179300, 175900, 175900, '14.73M'],
          ['2026-12-14', 179700, 180300, 174800, 175500, '14.78M'],
          ['2026-12-15', 174500, 176400, 169400, 171700, '20.27M'],
          ['2026-12-16', 167500, 175100, 166700, 174000, '15.54M']
        ]
      },
      {
        id: 'skhynix',
        code: '000660',
        name: 'SK하이닉스',
        blindName: '종목 B',
        sector: '메모리 · AI',
        badge: 'H',
        badgeBg: '#dc2626',
        data: [
          ['2026-11-16', 1216000, 1222000, 1113000, 1120000, '4.04M'],
          ['2026-11-17', 1098000, 1150000, 1092000, 1098000, '3.51M'],
          ['2026-11-18', 1154000, 1173000, 1108000, 1144000, '3.42M'],
          ['2026-11-19', 1154000, 1186000, 1115000, 1183000, '2.56M'],
          ['2026-11-20', 1117000, 1124000, 1096000, 1113000, '3.10M'],
          ['2026-11-23', 1079000, 1099000, 1044000, 1085000, '3.78M'],
          ['2026-11-24', 1212000, 1212000, 1158000, 1158000, '3.29M'],
          ['2026-11-25', 1094000, 1097000, 1027000, 1030000, '3.51M'],
          ['2026-11-26', 1053000, 1098000, 1041000, 1053000, '3.29M'],
          ['2026-11-27', 1040000, 1110000, 1022000, 1110000, '2.88M'],
          ['2026-11-30', 1165000, 1237000, 1153000, 1237000, '6.08M'],
          ['2026-12-01', 1275000, 1329000, 1236000, 1260000, '4.78M'],
          ['2026-12-02', 1304000, 1332000, 1275000, 1291000, '3.60M'],
          ['2026-12-03', 1286000, 1364000, 1279000, 1337000, '3.22M'],
          ['2026-12-04', 1387000, 1431000, 1245000, 1253000, '5.54M'],
          ['2026-12-07', 1280000, 1285000, 1207000, 1234000, '2.99M'],
          ['2026-12-08', 1190000, 1270000, 1185000, 1270000, '3.09M'],
          ['2026-12-09', 1238000, 1255000, 1226000, 1229000, '2.04M'],
          ['2026-12-10', 1298000, 1312000, 1250000, 1268000, '3.13M'],
          ['2026-12-11', 1189000, 1198000, 1163000, 1165000, '2.84M'],
          ['2026-12-14', 1202000, 1223000, 1185000, 1191000, '2.50M'],
          ['2026-12-15', 1181000, 1187000, 1115000, 1155000, '3.24M'],
          ['2026-12-16', 1110000, 1199000, 1101000, 1176000, '3.28M']
        ]
      },
      {
        id: 'hyundai',
        code: '005380',
        name: '현대차',
        blindName: '종목 C',
        sector: '자동차',
        badge: 'M',
        badgeBg: '#0284c7',
        data: [
          ['2026-11-16', 270000, 274000, 264000, 265500, '312.04K'],
          ['2026-11-17', 262000, 262500, 257500, 259000, '288.40K'],
          ['2026-11-18', 260000, 271500, 252000, 267000, '430.24K'],
          ['2026-11-19', 268500, 271500, 258500, 267500, '355.39K'],
          ['2026-11-20', 258500, 263000, 252500, 255000, '313.71K'],
          ['2026-11-23', 246000, 250500, 240500, 247500, '323.23K'],
          ['2026-11-24', 252500, 279000, 252500, 275000, '682.81K'],
          ['2026-11-25', 266000, 274500, 265500, 269500, '390.16K'],
          ['2026-11-26', 270500, 275500, 258000, 259000, '359.59K'],
          ['2026-11-27', 260000, 271000, 259500, 269000, '373.06K'],
          ['2026-11-30', 273500, 282500, 273500, 282000, '689.87K'],
          ['2026-12-01', 279500, 283500, 277000, 280000, '476.04K'],
          ['2026-12-02', 281000, 284000, 269000, 273500, '565.80K'],
          ['2026-12-03', 273000, 282500, 271500, 280000, '446.03K'],
          ['2026-12-04', 292500, 296000, 267000, 269500, '834.36K'],
          ['2026-12-07', 270000, 271500, 261000, 268000, '257.10K'],
          ['2026-12-08', 263500, 271000, 262500, 270500, '296.08K'],
          ['2026-12-09', 265500, 283000, 265500, 274500, '562.86K'],
          ['2026-12-10', 279500, 282500, 274500, 278000, '494.66K'],
          ['2026-12-11', 268000, 278000, 264500, 271500, '589.81K'],
          ['2026-12-14', 274000, 277000, 268500, 271000, '287.62K'],
          ['2026-12-15', 271000, 271000, 263500, 269000, '412.32K'],
          ['2026-12-16', 263500, 266500, 259000, 266000, '358.54K']
        ]
      },
      {
        id: 'naver',
        code: '035420',
        name: 'NAVER',
        blindName: '종목 D',
        sector: '인터넷 · AI',
        badge: 'N',
        badgeBg: '#16a34a',
        data: [
          ['2026-11-16', 173300, 178300, 170700, 172900, '761.33K'],
          ['2026-11-17', 170400, 172900, 169200, 170000, '532.98K'],
          ['2026-11-18', 170900, 172700, 168000, 170300, '499.79K'],
          ['2026-11-19', 170300, 172400, 167100, 168300, '541.51K'],
          ['2026-11-20', 165400, 166800, 160900, 161600, '693.64K'],
          ['2026-11-23', 156500, 157800, 144900, 150000, '1.49M'],
          ['2026-11-24', 155100, 159100, 155100, 156100, '670.04K'],
          ['2026-11-25', 151700, 161400, 151700, 159000, '796.32K'],
          ['2026-11-26', 158000, 162200, 158000, 160200, '520.14K'],
          ['2026-11-27', 160400, 164300, 159900, 163400, '404.34K'],
          ['2026-11-30', 164100, 165000, 161100, 164200, '1.10M'],
          ['2026-12-01', 164700, 166300, 162700, 164600, '430.22K'],
          ['2026-12-02', 165800, 166900, 164700, 166200, '508.89K'],
          ['2026-12-03', 164100, 170300, 164100, 169600, '468.42K'],
          ['2026-12-04', 171200, 173100, 162000, 162200, '721.76K'],
          ['2026-12-07', 163400, 167000, 159400, 161300, '532.33K'],
          ['2026-12-08', 160200, 163200, 158900, 162900, '389.59K'],
          ['2026-12-09', 161500, 165300, 161000, 163700, '389.80K'],
          ['2026-12-10', 166200, 167700, 164200, 164500, '749.27K'],
          ['2026-12-11', 160000, 161800, 158600, 159000, '702.58K'],
          ['2026-12-14', 159300, 162000, 158900, 159600, '539.59K'],
          ['2026-12-15', 159100, 161000, 151600, 155900, '990.67K'],
          ['2026-12-16', 153600, 154100, 145800, 147700, '1.24M']
        ]
      },
      {
        id: 'kakao',
        code: '035720',
        name: '카카오',
        blindName: '종목 E',
        sector: '플랫폼',
        badge: 'K',
        badgeBg: '#eab308',
        badgeText: '#000000',
        data: [
          ['2026-11-16', 31950, 32750, 31950, 32450, '1.46M'],
          ['2026-11-17', 32350, 32350, 31650, 31700, '962.65K'],
          ['2026-11-18', 31700, 32150, 31400, 31800, '1.02M'],
          ['2026-11-19', 32000, 32700, 31500, 31900, '1.24M'],
          ['2026-11-20', 31300, 32250, 30700, 31000, '1.39M'],
          ['2026-11-23', 30550, 30700, 28300, 28950, '1.86M'],
          ['2026-11-24', 29200, 30500, 29200, 30350, '1.76M'],
          ['2026-11-25', 29850, 31250, 29250, 31000, '1.04M'],
          ['2026-11-26', 30500, 31250, 30150, 30200, '605.99K'],
          ['2026-11-27', 30200, 31300, 30200, 31050, '778.17K'],
          ['2026-11-30', 31400, 32100, 30700, 31500, '1.79M'],
          ['2026-12-01', 31450, 31800, 30750, 31000, '1.14M'],
          ['2026-12-02', 31050, 31450, 30850, 31350, '1.19M'],
          ['2026-12-03', 31450, 31750, 31100, 31750, '1.07M'],
          ['2026-12-04', 31750, 31950, 30450, 30450, '1.32M'],
          ['2026-12-07', 30750, 31700, 30700, 30850, '1.10M'],
          ['2026-12-08', 30850, 31250, 30500, 31250, '582.05K'],
          ['2026-12-09', 31100, 31500, 30900, 31200, '728.02K'],
          ['2026-12-10', 31400, 32050, 31050, 32000, '1.62M'],
          ['2026-12-11', 31300, 31650, 30150, 30350, '1.75M'],
          ['2026-12-14', 30750, 32300, 30550, 31850, '1.48M'],
          ['2026-12-15', 31850, 32000, 30450, 31300, '1.62M'],
          ['2026-12-16', 31050, 31200, 29150, 29500, '2.10M']
        ]
      }
    ];

    const INITIAL_CASH = 10_000_000;
    const START_INDEX = 2; // 2026-11-18
    const END_INDEX = STOCKS[0].data.length - 1; // 2026-12-16
    const TOTAL_DAYS = END_INDEX - START_INDEX + 1; // 21
    const FEE_RATE = 0.002;

    let audioCtx = null;
    function ensureAudio() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (AC) audioCtx = new AC();
      }
      if (audioCtx && audioCtx.state === 'suspended') {
        audioCtx.resume().catch(() => {});
      }
    }

    function playTone(type) {
      if (!state.soundOn) return;
      ensureAudio();
      if (!audioCtx) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      if (type === 'buy') {
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(520, now);
        osc.frequency.exponentialRampToValueAtTime(760, now + 0.09);
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.14);
        osc.start(now); osc.stop(now + 0.15);
      } else if (type === 'sell') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(660, now);
        osc.frequency.exponentialRampToValueAtTime(880, now + 0.11);
        gain.gain.setValueAtTime(0.09, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
        osc.start(now); osc.stop(now + 0.17);
      } else if (type === 'gain') {
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(523, now);
        osc.frequency.setValueAtTime(659, now + 0.07);
        osc.frequency.setValueAtTime(784, now + 0.14);
        gain.gain.setValueAtTime(0.07, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
        osc.start(now); osc.stop(now + 0.29);
      } else if (type === 'loss') {
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(300, now);
        osc.frequency.exponentialRampToValueAtTime(210, now + 0.18);
        gain.gain.setValueAtTime(0.045, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
        osc.start(now); osc.stop(now + 0.25);
      } else if (type === 'finish') {
        [523, 659, 784, 1046].forEach((freq, i) => {
          const o = audioCtx.createOscillator();
          const g = audioCtx.createGain();
          o.type = 'triangle';
          o.connect(g); g.connect(audioCtx.destination);
          o.frequency.setValueAtTime(freq, now + i * 0.09);
          g.gain.setValueAtTime(0.08, now + i * 0.09);
          g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.09 + 0.35);
          o.start(now + i * 0.09); o.stop(now + i * 0.09 + 0.36);
        });
      } else {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(440, now);
        gain.gain.setValueAtTime(0.04, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
        osc.start(now); osc.stop(now + 0.09);
      }
    }

    function makeInitialState(blind = false, feeOn = false, soundOn = true) {
      return {
        dayIdx: START_INDEX,
        phase: 'OPEN', // 'OPEN' (buy only) | 'CLOSE' (sell only)
        selectedIdx: 0,
        cash: INITIAL_CASH,
        holdings: {}, // stockId -> { qty, avgPrice }
        logs: [],
        equityPeak: INITIAL_CASH,
        maxDrawdown: 0,
        blind,
        feeOn,
        soundOn,
        gameOver: false
      };
    }

    let state = makeInitialState(false, false, true);
    let lastResultData = null;

    const fmtWon = (n) => `${Math.round(n).toLocaleString('ko-KR')}원`;
    const fmtNum = (n) => Math.round(n).toLocaleString('ko-KR');
    const fmtSignedNum = (n) => `${n > 0 ? '+' : n < 0 ? '-' : ''}${Math.abs(Math.round(n)).toLocaleString('ko-KR')}`;
    const fmtPct = (n) => `${n > 0 ? '+' : ''}${n.toFixed(2)}%`;
    const pctClass = (n) => (n > 0.0001 ? 'up' : n < -0.0001 ? 'down' : 'flat');

    function getDisplayName(stock) {
      return state.blind ? stock.blindName : stock.name;
    }

    function getDisplaySub(stock) {
      return state.blind ? stock.sector : `${stock.code} · ${stock.sector}`;
    }

    function getPriceForPhase(stock, dayIdx = state.dayIdx, phase = state.phase) {
      const row = stock.data[dayIdx];
      return phase === 'OPEN' ? row[1] : row[4];
    }

    function getTotalStockValue(phase = state.phase, dayIdx = state.dayIdx) {
      let stockVal = 0;
      for (const stock of STOCKS) {
        const h = state.holdings[stock.id];
        if (h && h.qty > 0) {
          stockVal += h.qty * getPriceForPhase(stock, dayIdx, phase);
        }
      }
      return stockVal;
    }

    function getTotalAsset(phase = state.phase, dayIdx = state.dayIdx) {
      return state.cash + getTotalStockValue(phase, dayIdx);
    }

    function recordEquitySnapshot(asset) {
      if (asset > state.equityPeak) state.equityPeak = asset;
      if (state.equityPeak > 0) {
        const dd = ((asset - state.equityPeak) / state.equityPeak) * 100;
        if (dd < state.maxDrawdown) state.maxDrawdown = dd;
      }
    }

    function showToast(msg, tone = 'neutral') {
      const wrap = document.getElementById('toastWrap');
      const el = document.createElement('div');
      const colors = {
        buy: 'bg-rose-950/95 border-rose-500/50 text-rose-100',
        sell: 'bg-sky-950/95 border-sky-500/50 text-sky-100',
        warn: 'bg-amber-950/95 border-amber-400/50 text-amber-100',
        neutral: 'bg-zinc-900/95 border-zinc-700 text-zinc-100'
      };
      el.className = `pop-in px-3.5 py-2 rounded-xl border text-xs font-bold shadow-xl backdrop-blur ${colors[tone] || colors.neutral}`;
      el.textContent = msg;
      wrap.appendChild(el);
      setTimeout(() => {
        el.style.transition = 'opacity 0.25s ease';
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 260);
      }, 2000);
    }

    function currentDayNum() {
      return state.dayIdx - START_INDEX + 1;
    }

    function updateEstBuy() {
      const stock = STOCKS[state.selectedIdx];
      const price = getPriceForPhase(stock, state.dayIdx, 'OPEN');
      const maxQty = price > 0 ? Math.floor(state.cash / price) : 0;
      const input = document.getElementById('buyQtyInput');
      let qty = parseInt(input.value, 10);
      if (Number.isNaN(qty) || qty < 0) qty = 0;
      if (qty > maxQty) qty = maxQty;
      document.getElementById('estBuyAmount').textContent = fmtWon(qty * price);
      document.getElementById('btnBuy').disabled = state.phase !== 'OPEN' || qty <= 0 || state.gameOver;
    }

    function updateEstSell() {
      const stock = STOCKS[state.selectedIdx];
      const h = state.holdings[stock.id];
      const heldQty = h ? h.qty : 0;
      const price = getPriceForPhase(stock, state.dayIdx, 'CLOSE');
      const input = document.getElementById('sellQtyInput');
      let qty = parseInt(input.value, 10);
      if (Number.isNaN(qty) || qty < 0) qty = 0;
      if (qty > heldQty) qty = heldQty;
      const gross = qty * price;
      const fee = state.feeOn ? Math.round(gross * FEE_RATE) : 0;
      const net = gross - fee;
      document.getElementById('estSellLabel').textContent = state.feeOn ? '예상 정산 금액 (수수료 반영)' : '예상 정산 금액';
      document.getElementById('estSellAmount').textContent = fmtWon(net);
      document.getElementById('btnSell').disabled = state.phase !== 'CLOSE' || qty <= 0 || state.gameOver;
      const totalHeldCount = Object.values(state.holdings).filter((x) => x.qty > 0).length;
      document.getElementById('btnSellAll').disabled = state.phase !== 'CLOSE' || totalHeldCount === 0 || state.gameOver;
    }

    function executeBuy() {
      if (state.phase !== 'OPEN' || state.gameOver) return;
      const stock = STOCKS[state.selectedIdx];
      const price = getPriceForPhase(stock, state.dayIdx, 'OPEN');
      const maxQty = price > 0 ? Math.floor(state.cash / price) : 0;
      let qty = parseInt(document.getElementById('buyQtyInput').value, 10) || 0;
      qty = Math.max(0, Math.min(qty, maxQty));
      if (qty <= 0) return;

      const cost = qty * price;
      state.cash -= cost;
      const prev = state.holdings[stock.id] || { qty: 0, avgPrice: 0 };
      const newQty = prev.qty + qty;
      const newAvg = (prev.avgPrice * prev.qty + cost) / newQty;
      state.holdings[stock.id] = { qty: newQty, avgPrice: newAvg };

      state.logs.unshift({
        dayNum: currentDayNum(),
        date: stock.data[state.dayIdx][0],
        stockId: stock.id,
        side: 'BUY',
        qty,
        price,
        fee: 0,
        pnl: 0,
        pnlPct: 0,
        dayIdx: state.dayIdx
      });

      document.getElementById('buyQtyInput').value = '0';
      playTone('buy');
      showToast(`${getDisplayName(stock)} ${fmtNum(qty)}주 시가 매수`, 'buy');
      render();
    }

    function sellStock(stock, qty, silent = false) {
      const h = state.holdings[stock.id];
      if (!h || h.qty <= 0) return 0;
      const sellQty = Math.max(0, Math.min(qty, h.qty));
      if (sellQty <= 0) return 0;

      const price = getPriceForPhase(stock, state.dayIdx, 'CLOSE');
      const gross = sellQty * price;
      const fee = state.feeOn ? Math.round(gross * FEE_RATE) : 0;
      const net = gross - fee;
      const costBasis = h.avgPrice * sellQty;
      const pnl = net - costBasis;
      const pnlPct = costBasis > 0 ? (pnl / costBasis) * 100 : 0;

      state.cash += net;
      h.qty -= sellQty;
      if (h.qty <= 0) {
        delete state.holdings[stock.id];
      }

      state.logs.unshift({
        dayNum: currentDayNum(),
        date: stock.data[state.dayIdx][0],
        stockId: stock.id,
        side: 'SELL',
        qty: sellQty,
        price,
        fee,
        pnl,
        pnlPct,
        dayIdx: state.dayIdx
      });

      if (!silent) {
        playTone('sell');
        showToast(`${getDisplayName(stock)} ${fmtNum(sellQty)}주 종가 매도 (${pnl >= 0 ? '+' : ''}${fmtWon(pnl)})`, 'sell');
      }
      return pnl;
    }

    function executeSell() {
      if (state.phase !== 'CLOSE' || state.gameOver) return;
      const stock = STOCKS[state.selectedIdx];
      const h = state.holdings[stock.id];
      if (!h || h.qty <= 0) return;
      const qty = parseInt(document.getElementById('sellQtyInput').value, 10) || 0;
      if (qty <= 0) return;
      sellStock(stock, qty, false);
      document.getElementById('sellQtyInput').value = '0';
      render();
    }

    function executeSellAll() {
      if (state.phase !== 'CLOSE' || state.gameOver) return;
      const entries = STOCKS.filter((s) => state.holdings[s.id] && state.holdings[s.id].qty > 0);
      if (entries.length === 0) return;
      let totalPnl = 0;
      for (const s of entries) {
        totalPnl += sellStock(s, state.holdings[s.id].qty, true);
      }
      document.getElementById('sellQtyInput').value = '0';
      playTone(totalPnl >= 0 ? 'gain' : 'loss');
      showToast(`보유 종목 전체 일괄 매도 (${totalPnl >= 0 ? '+' : ''}${fmtWon(totalPnl)})`, 'sell');
      render();
    }

    function advancePhase() {
      if (state.gameOver) return;
      if (state.phase === 'OPEN') {
        const prevAsset = getTotalAsset('OPEN', state.dayIdx);
        state.phase = 'CLOSE';
        const closeAsset = getTotalAsset('CLOSE', state.dayIdx);
        recordEquitySnapshot(closeAsset);
        if (Object.keys(state.holdings).length > 0) {
          playTone(closeAsset >= prevAsset ? 'gain' : 'loss');
        } else {
          playTone('neutral');
        }
        document.getElementById('sellQtyInput').value = '0';
        render();
      } else {
        if (state.dayIdx >= END_INDEX) {
          finishGame();
          return;
        }
        const heldLeft = Object.values(state.holdings).reduce((acc, x) => acc + x.qty, 0);
        state.dayIdx += 1;
        state.phase = 'OPEN';
        recordEquitySnapshot(getTotalAsset('OPEN', state.dayIdx));
        document.getElementById('buyQtyInput').value = '0';
        playTone('neutral');
        if (heldLeft > 0) {
          showToast(`보유 주식 ${fmtNum(heldLeft)}주 유지 상태로 다음 날 이동`, 'warn');
        }
        render();
      }
    }

    function finishGame() {
      const remaining = STOCKS.filter((s) => state.holdings[s.id] && state.holdings[s.id].qty > 0);
      for (const s of remaining) {
        sellStock(s, state.holdings[s.id].qty, true);
      }
      state.gameOver = true;
      const finalAsset = state.cash;
      recordEquitySnapshot(finalAsset);
      const profit = finalAsset - INITIAL_CASH;
      const retPct = (profit / INITIAL_CASH) * 100;

      const bnhReturns = STOCKS.map((s) => {
        const startP = s.data[START_INDEX][1];
        const endP = s.data[END_INDEX][4];
        return ((endP - startP) / startP) * 100;
      });
      const avgBnh = bnhReturns.reduce((a, b) => a + b, 0) / bnhReturns.length;
      const alpha = retPct - avgBnh;

      const sellLogs = state.logs.filter((l) => l.side === 'SELL');
      const winCount = sellLogs.filter((l) => l.pnl > 0).length;
      const winRate = sellLogs.length > 0 ? (winCount / sellLogs.length) * 100 : 0;

      let grade = 'C';
      let verdict = '시장 변동성 속에서도 끝까지 완주했습니다.';
      if (retPct >= 15) {
        grade = 'S';
        verdict = '전설의 타임슬립 워렌 버핏! 한 달 만에 시장을 지배했습니다.';
      } else if (retPct >= 7) {
        grade = 'A';
        verdict = '훌륭한 타이밍 감각입니다! 오마하의 현인이 탐낼 수익률이에요.';
      } else if (retPct >= 0) {
        grade = 'B';
        verdict = '하락장이 섞인 한 달에서 자산을 지켜내며 플러스로 마감했습니다.';
      } else if (retPct >= -7) {
        grade = 'C';
        verdict = '아쉽지만 큰 손실은 방어했습니다. 한 번 더 도전해 보세요.';
      } else {
        grade = 'D';
        verdict = '변동성 장세에 크게 흔들렸습니다. 블라인드 모드로 다시 도전해 보세요!';
      }

      document.getElementById('resultGrade').textContent = grade;
      document.getElementById('resultVerdict').textContent = verdict;
      document.getElementById('resFinalAsset').textContent = fmtWon(finalAsset);

      const pEl = document.getElementById('resProfit');
      pEl.textContent = `${profit >= 0 ? '+' : ''}${fmtWon(profit)}`;
      pEl.className = `text-base font-extrabold num mt-0.5 ${pctClass(profit)}`;

      const rEl = document.getElementById('resReturn');
      rEl.textContent = fmtPct(retPct);
      rEl.className = `text-base font-extrabold num mt-0.5 ${pctClass(retPct)}`;

      const aEl = document.getElementById('resAlpha');
      aEl.textContent = `${alpha >= 0 ? '+' : ''}${alpha.toFixed(2)}%p`;
      aEl.className = `text-base font-extrabold num mt-0.5 ${pctClass(alpha)}`;

      document.getElementById('resWinRate').textContent = sellLogs.length > 0 ? `${winRate.toFixed(1)}% (${winCount}/${sellLogs.length})` : '매도 기록 없음';
      document.getElementById('resMdd').textContent = `${state.maxDrawdown.toFixed(2)}%`;

      document.getElementById('resStockTable').innerHTML = STOCKS.map((s, i) => {
        const startP = s.data[START_INDEX][1];
        const endP = s.data[END_INDEX][4];
        const pct = bnhReturns[i];
        return `
          <div class="px-3 py-2 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <span class="font-bold text-white">${s.name}</span>
              <span class="text-zinc-500 num">${s.code}</span>
            </div>
            <div class="flex items-center gap-3 shrink-0 num">
              <span class="text-zinc-400 hidden sm:inline">${fmtWon(startP)} → ${fmtWon(endP)}</span>
              <span class="font-extrabold w-16 text-right ${pctClass(pct)}">${fmtPct(pct)}</span>
            </div>
          </div>
        `;
      }).join('');

      lastResultData = {
        finalAsset,
        profit,
        retPct,
        alpha,
        winRate,
        winCount,
        sellCount: sellLogs.length,
        mdd: state.maxDrawdown,
        grade,
        verdict,
        blind: state.blind,
        feeOn: state.feeOn
      };
      drawShareCard(lastResultData);

      document.getElementById('resultModal').classList.remove('hidden');
      playTone('finish');
      render();
    }

    function render() {
      const totalAsset = getTotalAsset();
      const totalProfit = totalAsset - INITIAL_CASH;
      const totalReturn = (totalProfit / INITIAL_CASH) * 100;
      const dayNum = currentDayNum();
      const stock = STOCKS[state.selectedIdx];
      const curRow = stock.data[state.dayIdx];
      const prevRow = stock.data[state.dayIdx - 1];
      const isOpen = state.phase === 'OPEN';

      // Header
      const phaseBadge = document.getElementById('phaseBadge');
      if (isOpen) {
        phaseBadge.textContent = '장 시작 · 매수 전용';
        phaseBadge.className = 'text-[11px] font-bold px-2 py-0.5 rounded-full border border-rose-500/40 bg-rose-500/15 text-rose-300';
      } else {
        phaseBadge.textContent = '장 마감 · 매도 전용';
        phaseBadge.className = 'text-[11px] font-bold px-2 py-0.5 rounded-full border border-sky-500/40 bg-sky-500/15 text-sky-300';
      }

      document.getElementById('dateSubtitle').textContent = state.blind
        ? `Day ${dayNum} / ${TOTAL_DAYS} · 블라인드 모드`
        : `Day ${dayNum} / ${TOTAL_DAYS} · ${curRow[0]}`;

      document.getElementById('kpiTotal').textContent = fmtWon(totalAsset);
      document.getElementById('kpiCash').textContent = fmtWon(state.cash);
      const retEl = document.getElementById('kpiReturn');
      retEl.textContent = fmtPct(totalReturn);
      retEl.className = `text-sm sm:text-base font-extrabold num ${pctClass(totalReturn)}`;

      // Toggles
      const tBlind = document.getElementById('toggleBlind');
      tBlind.textContent = state.blind ? '블라인드 ON' : '블라인드 OFF';
      tBlind.className = state.blind
        ? 'text-xs font-bold px-2.5 py-1.5 rounded-lg border border-amber-400/50 bg-amber-400/15 text-amber-300 transition'
        : 'text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-zinc-300 hover:bg-zinc-800 transition';

      const tFee = document.getElementById('toggleFee');
      tFee.textContent = state.feeOn ? '수수료 0.2%' : '수수료 0%';
      tFee.className = state.feeOn
        ? 'text-xs font-bold px-2.5 py-1.5 rounded-lg border border-sky-400/50 bg-sky-400/15 text-sky-300 transition'
        : 'text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-zinc-300 hover:bg-zinc-800 transition';

      const tSound = document.getElementById('toggleSound');
      tSound.textContent = state.soundOn ? '소리 ON' : '소리 OFF';
      tSound.className = state.soundOn
        ? 'text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-emerald-300 hover:bg-zinc-800 transition'
        : 'text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-zinc-700/80 bg-zinc-900 text-zinc-500 hover:bg-zinc-800 transition';

      // Progress
      document.getElementById('stepOpenChip').innerHTML = isOpen
        ? '<span class="w-2 h-2 rounded-full bg-rose-500"></span><span class="text-white">장 시작 (매수)</span>'
        : '<span class="w-2 h-2 rounded-full bg-zinc-700"></span><span class="text-zinc-500">장 시작 (매수)</span>';
      document.getElementById('stepCloseChip').innerHTML = !isOpen
        ? '<span class="w-2 h-2 rounded-full bg-sky-500"></span><span class="text-white">장 마감 (매도)</span>'
        : '<span class="w-2 h-2 rounded-full bg-zinc-700"></span><span class="text-zinc-500">장 마감 (매도)</span>';

      document.getElementById('progressBar').style.width = `${(dayNum / TOTAL_DAYS) * 100}%`;
      document.getElementById('progressText').textContent = `${dayNum} / ${TOTAL_DAYS}일`;

      // TradingView-style Watchlist Rows
      document.getElementById('listPriceModeLabel').textContent = isOpen ? '당일 시가 표시' : '당일 종가 표시';
      const rowsWrap = document.getElementById('watchlistRows');
      rowsWrap.innerHTML = STOCKS.map((s, idx) => {
        const r = s.data[state.dayIdx];
        const p = s.data[state.dayIdx - 1];
        const active = idx === state.selectedIdx;
        const held = state.holdings[s.id]?.qty > 0;
        const price = isOpen ? r[1] : r[4];
        const prevRef = isOpen ? p[4] : r[1];
        const diff = price - prevRef;
        const diffPct = prevRef > 0 ? (diff / prevRef) * 100 : 0;
        const subText = state.blind ? s.sector : `${s.code} · ${s.sector}`;
        const iconTextColor = s.badgeText || '#ffffff';

        return `
          <button type="button" data-select-stock="${idx}" class="tv-row w-full px-4 py-3.5 flex items-center justify-between gap-3 text-left ${active ? 'bg-zinc-900/95' : 'bg-[#0a0a0c] hover:bg-zinc-900/60'}">
            ${held ? '<span class="tv-flag" title="보유 종목"></span>' : ''}
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-10 h-10 rounded-full flex items-center justify-center font-black text-base shrink-0" style="background:${s.badgeBg}; color:${iconTextColor}">
                ${s.badge}
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-1.5">
                  <span class="text-[15px] font-extrabold text-white truncate">${getDisplayName(s)}</span>
                  ${active ? '<span class="w-1.5 h-1.5 rounded-full bg-amber-400 shrink-0"></span>' : ''}
                </div>
                <div class="text-xs text-zinc-500 truncate mt-0.5">${subText}</div>
              </div>
            </div>
            <div class="text-right shrink-0 num">
              <div class="text-[17px] font-extrabold text-white tracking-tight">${fmtNum(price)}</div>
              <div class="text-xs font-semibold ${pctClass(diff)} mt-0.5">${fmtSignedNum(diff)}  ${fmtPct(diffPct)}</div>
            </div>
          </button>
        `;
      }).join('');

      rowsWrap.querySelectorAll('[data-select-stock]').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.selectedIdx = parseInt(btn.dataset.selectStock, 10);
          document.getElementById('buyQtyInput').value = '0';
          document.getElementById('sellQtyInput').value = '0';
          render();
        });
      });

      // Selected stock mini header in order card
      const oIcon = document.getElementById('orderStockIcon');
      oIcon.textContent = stock.badge;
      oIcon.style.background = stock.badgeBg;
      oIcon.style.color = stock.badgeText || '#ffffff';

      document.getElementById('selectedName').textContent = getDisplayName(stock);
      document.getElementById('selectedCode').textContent = getDisplaySub(stock);

      const activePrice = isOpen ? curRow[1] : curRow[4];
      const prevRef = isOpen ? prevRow[4] : curRow[1];
      const diff = activePrice - prevRef;
      const diffPct = prevRef > 0 ? (diff / prevRef) * 100 : 0;

      document.getElementById('selectedPrice').textContent = fmtWon(activePrice);
      const chEl = document.getElementById('selectedChange');
      chEl.textContent = `${fmtSignedNum(diff)}  ${fmtPct(diffPct)}`;
      chEl.className = `text-[11px] font-bold num ${pctClass(diff)}`;

      // Order Panel Mode
      const buyControls = document.getElementById('buyControls');
      const sellControls = document.getElementById('sellControls');
      const orderTitle = document.getElementById('orderPanelTitle');
      const orderDesc = document.getElementById('orderPanelDesc');
      const orderPill = document.getElementById('orderModePill');
      const btnAdvance = document.getElementById('btnAdvance');
      const advanceHint = document.getElementById('advanceHint');
      const holding = state.holdings[stock.id];

      if (isOpen) {
        buyControls.classList.remove('hidden');
        buyControls.classList.add('flex');
        sellControls.classList.add('hidden');
        sellControls.classList.remove('flex');
        orderTitle.textContent = '시가 매수';
        orderDesc.textContent = '장 시작 단계에서는 매수 거래만 가능합니다.';
        orderPill.textContent = '매수 전용';
        orderPill.className = 'text-[11px] font-bold px-2 py-1 rounded-lg bg-rose-500/15 text-rose-300 border border-rose-500/30';
        const maxBuy = activePrice > 0 ? Math.floor(state.cash / activePrice) : 0;
        document.getElementById('maxBuyQty').textContent = `${fmtNum(maxBuy)}주`;
        btnAdvance.textContent = '장 마감으로 이동 (종가 확인) →';
        advanceHint.textContent = '매수를 마쳤다면 장 마감으로 이동해 종가를 확인하세요.';
        updateEstBuy();
      } else {
        buyControls.classList.add('hidden');
        buyControls.classList.remove('flex');
        sellControls.classList.remove('hidden');
        sellControls.classList.add('flex');
        orderTitle.textContent = '종가 매도';
        orderDesc.textContent = '장 마감 단계에서는 매도 거래만 가능합니다.';
        orderPill.textContent = '매도 전용';
        orderPill.className = 'text-[11px] font-bold px-2 py-1 rounded-lg bg-sky-500/15 text-sky-300 border border-sky-500/30';
        document.getElementById('maxSellQty').textContent = `${fmtNum(holding ? holding.qty : 0)}주`;
        if (state.dayIdx >= END_INDEX) {
          btnAdvance.textContent = '최종 결과 정산하기 →';
          advanceHint.textContent = '마지막 거래일입니다. 남은 주식은 종가로 자동 정산됩니다.';
        } else {
          btnAdvance.textContent = '다음 날 장 시작으로 이동 →';
          advanceHint.textContent = '매도를 마쳤다면 다음 날 시가로 이동하세요.';
        }
        updateEstSell();
      }
      btnAdvance.disabled = state.gameOver;

      // Always-Visible Holdings Window
      const heldEntries = STOCKS.filter((s) => state.holdings[s.id] && state.holdings[s.id].qty > 0);
      const totalEval = getTotalStockValue(state.phase, state.dayIdx);
      document.getElementById('holdingsCountBadge').textContent = String(heldEntries.length);
      document.getElementById('holdingsTotalSummary').textContent = `평가금액 ${fmtWon(totalEval)}`;

      const holdingsView = document.getElementById('holdingsView');
      if (heldEntries.length === 0) {
        holdingsView.innerHTML = `<div class="text-center text-xs text-zinc-500 py-8">보유 중인 종목이 없습니다.<br/>${isOpen ? '위 왓치리스트에서 종목을 선택해 시가에 매수하세요.' : '현금 100%로 다음 날을 준비 중입니다.'}</div>`;
      } else {
        holdingsView.innerHTML = heldEntries.map((s) => {
          const h = state.holdings[s.id];
          const curP = getPriceForPhase(s, state.dayIdx, state.phase);
          const evalAmt = h.qty * curP;
          const pnl = evalAmt - h.qty * h.avgPrice;
          const pnlPct = h.avgPrice > 0 ? ((curP - h.avgPrice) / h.avgPrice) * 100 : 0;
          const sIdx = STOCKS.findIndex((x) => x.id === s.id);
          const iconTextColor = s.badgeText || '#ffffff';
          return `
            <button type="button" data-jump-stock="${sIdx}" class="w-full px-4 py-3 flex items-center justify-between gap-3 text-left hover:bg-zinc-900/70 transition">
              <div class="flex items-center gap-3 min-w-0">
                <div class="w-8 h-8 rounded-full flex items-center justify-center font-black text-xs shrink-0" style="background:${s.badgeBg}; color:${iconTextColor}">
                  ${s.badge}
                </div>
                <div class="min-w-0">
                  <div class="text-sm font-extrabold text-white truncate">${getDisplayName(s)}</div>
                  <div class="text-[11px] text-zinc-500 num mt-0.5">${fmtNum(h.qty)}주 · 평단 ${fmtNum(h.avgPrice)}원</div>
                </div>
              </div>
              <div class="text-right num shrink-0">
                <div class="text-sm font-extrabold text-white">${fmtWon(evalAmt)}</div>
                <div class="text-xs font-bold ${pctClass(pnl)} mt-0.5">${fmtSignedNum(pnl)}원  ${fmtPct(pnlPct)}</div>
              </div>
            </button>
          `;
        }).join('');
        holdingsView.querySelectorAll('[data-jump-stock]').forEach((b) => {
          b.addEventListener('click', () => {
            state.selectedIdx = parseInt(b.dataset.jumpStock, 10);
            document.getElementById('buyQtyInput').value = '0';
            document.getElementById('sellQtyInput').value = '0';
            render();
          });
        });
      }

      // Trade Logs
      document.getElementById('logsCountBadge').textContent = `${state.logs.length}건`;
      const logsView = document.getElementById('logsView');
      if (state.logs.length === 0) {
        logsView.innerHTML = '<div class="text-center text-xs text-zinc-600 py-5">아직 거래 내역이 없습니다.</div>';
      } else {
        logsView.innerHTML = state.logs.slice(0, 40).map((l) => {
          const s = STOCKS.find((x) => x.id === l.stockId);
          const isBuy = l.side === 'BUY';
          return `
            <div class="bg-black/60 border border-zinc-800/80 rounded-lg px-2.5 py-1.5 flex items-center justify-between gap-2 text-[11px]">
              <div class="min-w-0">
                <span class="font-extrabold ${isBuy ? 'text-rose-400' : 'text-sky-400'}">${isBuy ? '매수' : '매도'}</span>
                <span class="font-bold text-zinc-200 ml-1">${getDisplayName(s)}</span>
                <span class="text-zinc-500 ml-1 num">D${l.dayNum}</span>
              </div>
              <div class="text-right num shrink-0">
                <div class="text-zinc-200 font-semibold">${fmtNum(l.qty)}주 @ ${fmtNum(l.price)}</div>
                ${!isBuy ? `<div class="${pctClass(l.pnl)} font-bold">${fmtSignedNum(l.pnl)}원</div>` : ''}
              </div>
            </div>
          `;
        }).join('');
      }
    }

    function drawRoundedRect(ctx, x, y, w, h, r) {
      ctx.beginPath();
      ctx.moveTo(x + r, y);
      ctx.lineTo(x + w - r, y);
      ctx.quadraticCurveTo(x + w, y, x + w, y + r);
      ctx.lineTo(x + w, y + h - r);
      ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
      ctx.lineTo(x + r, y + h);
      ctx.quadraticCurveTo(x, y + h, x, y + h - r);
      ctx.lineTo(x, y + r);
      ctx.quadraticCurveTo(x, y, x + r, y);
      ctx.closePath();
    }

    function drawShareCard(res) {
      const canvas = document.getElementById('shareCardCanvas');
      if (!canvas || !res) return;
      const ctx = canvas.getContext('2d');
      const W = 1080;
      const H = 1080;
      canvas.width = W;
      canvas.height = H;

      // Background
      const bg = ctx.createLinearGradient(0, 0, W, H);
      bg.addColorStop(0, '#09090b');
      bg.addColorStop(1, '#18181b');
      ctx.fillStyle = bg;
      ctx.fillRect(0, 0, W, H);

      // Subtle glow
      const glow = ctx.createRadialGradient(W * 0.8, H * 0.16, 40, W * 0.8, H * 0.16, 420);
      glow.addColorStop(0, res.retPct >= 0 ? 'rgba(240, 68, 82, 0.22)' : 'rgba(49, 130, 246, 0.22)');
      glow.addColorStop(1, 'rgba(0, 0, 0, 0)');
      ctx.fillStyle = glow;
      ctx.fillRect(0, 0, W, H);

      // Outer border
      ctx.strokeStyle = 'rgba(250, 204, 21, 0.28)';
      ctx.lineWidth = 4;
      drawRoundedRect(ctx, 44, 44, W - 88, H - 88, 44);
      ctx.stroke();

      // Top W badge
      const badgeGrad = ctx.createLinearGradient(88, 88, 172, 172);
      badgeGrad.addColorStop(0, '#fbbf24');
      badgeGrad.addColorStop(1, '#f97316');
      ctx.fillStyle = badgeGrad;
      drawRoundedRect(ctx, 90, 92, 84, 84, 26);
      ctx.fill();
      ctx.fillStyle = '#09090b';
      ctx.font = '900 46px Inter, Noto Sans KR, sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('W', 132, 136);

      // Title
      ctx.textAlign = 'left';
      ctx.fillStyle = '#ffffff';
      ctx.font = '800 42px Inter, Noto Sans KR, sans-serif';
      ctx.fillText('나도 과거로 가면 워렌버핏', 196, 122);
      ctx.fillStyle = '#a1a1aa';
      ctx.font = '600 24px Inter, Noto Sans KR, sans-serif';
      const modeTag = `${res.blind ? '블라인드 모드' : '일반 모드'} · ${res.feeOn ? '수수료 0.2%' : '수수료 0%'}`;
      ctx.fillText(`2026.11.18 ~ 12.16 (21거래일) · ${modeTag}`, 196, 162);

      // Grade box
      ctx.fillStyle = badgeGrad;
      drawRoundedRect(ctx, W - 220, 92, 130, 130, 32);
      ctx.fill();
      ctx.fillStyle = '#09090b';
      ctx.font = '900 72px Inter, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(res.grade, W - 155, 160);

      // Hero Profit Section
      ctx.textAlign = 'left';
      ctx.fillStyle = '#a1a1aa';
      ctx.font = '700 28px Inter, Noto Sans KR, sans-serif';
      ctx.fillText('최종 수익률', 94, 300);

      const retColor = res.retPct > 0.0001 ? '#f04452' : res.retPct < -0.0001 ? '#3182f6' : '#e4e4e7';
      ctx.fillStyle = retColor;
      ctx.font = '900 132px Inter, Noto Sans KR, sans-serif';
      ctx.fillText(fmtPct(res.retPct), 90, 415);

      ctx.fillStyle = '#f4f4f5';
      ctx.font = '800 46px Inter, Noto Sans KR, sans-serif';
      ctx.fillText(`순수익 ${res.profit >= 0 ? '+' : ''}${fmtWon(res.profit)}`, 94, 505);

      ctx.fillStyle = '#d4d4d8';
      ctx.font = '600 28px Inter, Noto Sans KR, sans-serif';
      ctx.fillText(res.verdict, 94, 565);

      // Divider
      ctx.strokeStyle = '#27272a';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(90, 625);
      ctx.lineTo(W - 90, 625);
      ctx.stroke();

      // KPI Cards (2x2)
      const kpis = [
        { label: '최종 총 자산', value: fmtWon(res.finalAsset), color: '#ffffff' },
        { label: '단순 보유 평균 대비', value: `${res.alpha >= 0 ? '+' : ''}${res.alpha.toFixed(2)}%p`, color: res.alpha >= 0 ? '#f04452' : '#3182f6' },
        { label: '매도 승률', value: res.sellCount > 0 ? `${res.winRate.toFixed(1)}% (${res.winCount}/${res.sellCount})` : '기록 없음', color: '#f4f4f5' },
        { label: '최대 낙폭 (MDD)', value: `${res.mdd.toFixed(2)}%`, color: '#3182f6' }
      ];
      const cw = 434;
      const ch = 128;
      kpis.forEach((k, i) => {
        const col = i % 2;
        const row = Math.floor(i / 2);
        const x = 90 + col * (cw + 32);
        const y = 668 + row * (ch + 24);
        ctx.fillStyle = '#111115';
        ctx.strokeStyle = '#27272a';
        ctx.lineWidth = 2;
        drawRoundedRect(ctx, x, y, cw, ch, 24);
        ctx.fill();
        ctx.stroke();
        ctx.fillStyle = '#a1a1aa';
        ctx.font = '600 22px Inter, Noto Sans KR, sans-serif';
        ctx.textAlign = 'left';
        ctx.fillText(k.label, x + 28, y + 42);
        ctx.fillStyle = k.color;
        ctx.font = '800 36px Inter, Noto Sans KR, sans-serif';
        ctx.fillText(k.value, x + 28, y + 90);
      });

      // Footer
      ctx.fillStyle = '#71717a';
      ctx.font = '600 22px Inter, Noto Sans KR, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('초기 시드 1,000만 원 · 실제 최근 1개월 시세 시뮬레이션', W / 2, H - 86);
    }

    function buildShareText(res) {
      return [
        '[나도 과거로 가면 워렌버핏] 21거래일 결과',
        `등급: ${res.grade} | 수익률: ${fmtPct(res.retPct)}`,
        `최종 자산: ${fmtWon(res.finalAsset)} (순수익 ${res.profit >= 0 ? '+' : ''}${fmtWon(res.profit)})`,
        `단순 보유 대비: ${res.alpha >= 0 ? '+' : ''}${res.alpha.toFixed(2)}%p | MDD: ${res.mdd.toFixed(2)}%`,
        res.verdict
      ].join('\n');
    }

    function fallbackCopyText(text) {
      try {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        ta.remove();
        return true;
      } catch (e) {
        return false;
      }
    }

    async function copyShareSummary() {
      if (!lastResultData) return;
      const text = buildShareText(lastResultData);
      try {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          await navigator.clipboard.writeText(text);
        } else {
          fallbackCopyText(text);
        }
      } catch (e) {
        fallbackCopyText(text);
      }
      showToast('수익 결과 문구를 복사했습니다. 카카오톡에 붙여넣어 보세요!', 'neutral');
    }

    function downloadShareCard() {
      const canvas = document.getElementById('shareCardCanvas');
      if (!canvas) return;
      const link = document.createElement('a');
      link.download = `warren_buffett_result_${currentDayNum()}d.png`;
      link.href = canvas.toDataURL('image/png');
      link.click();
      showToast('수익 인증샷 PNG 이미지를 저장했습니다.', 'neutral');
    }

    async function shareCardToKakao() {
      if (!lastResultData) return;
      const canvas = document.getElementById('shareCardCanvas');
      const text = buildShareText(lastResultData);
      if (!canvas) return;

      const blob = await new Promise((resolve) => canvas.toBlob(resolve, 'image/png'));
      if (blob && typeof File === 'function') {
        const file = new File([blob], 'warren_buffett_profit.png', { type: 'image/png' });
        if (navigator.canShare && navigator.canShare({ files: [file] })) {
          try {
            await navigator.share({
              title: '나도 과거로 가면 워렌버핏',
              text,
              files: [file]
            });
            showToast('공유 창이 열렸습니다. 카카오톡을 선택해 보세요!', 'neutral');
            return;
          } catch (err) {
            if (err && err.name === 'AbortError') return;
          }
        }
      }

      // Desktop / unsupported share fallback: save PNG + copy summary text
      downloadShareCard();
      await copyShareSummary();
      showToast('이미지 저장 & 문구 복사 완료! 카카오톡에 올려 공유하세요.', 'warn');
    }

    function bindEvents() {
      // Quantity steppers
      document.getElementById('buyMinusBtn').addEventListener('click', () => {
        const input = document.getElementById('buyQtyInput');
        const next = Math.max(0, (parseInt(input.value, 10) || 0) - 1);
        input.value = String(next);
        updateEstBuy();
      });
      document.getElementById('buyPlusBtn').addEventListener('click', () => {
        const stock = STOCKS[state.selectedIdx];
        const price = getPriceForPhase(stock, state.dayIdx, 'OPEN');
        const maxQty = price > 0 ? Math.floor(state.cash / price) : 0;
        const input = document.getElementById('buyQtyInput');
        const next = Math.min(maxQty, (parseInt(input.value, 10) || 0) + 1);
        input.value = String(next);
        updateEstBuy();
      });
      document.getElementById('sellMinusBtn').addEventListener('click', () => {
        const input = document.getElementById('sellQtyInput');
        const next = Math.max(0, (parseInt(input.value, 10) || 0) - 1);
        input.value = String(next);
        updateEstSell();
      });
      document.getElementById('sellPlusBtn').addEventListener('click', () => {
        const stock = STOCKS[state.selectedIdx];
        const held = state.holdings[stock.id]?.qty || 0;
        const input = document.getElementById('sellQtyInput');
        const next = Math.min(held, (parseInt(input.value, 10) || 0) + 1);
        input.value = String(next);
        updateEstSell();
      });

      document.getElementById('buyQtyInput').addEventListener('input', updateEstBuy);
      document.getElementById('sellQtyInput').addEventListener('input', updateEstSell);
      document.getElementById('btnBuy').addEventListener('click', executeBuy);
      document.getElementById('btnSell').addEventListener('click', executeSell);
      document.getElementById('btnSellAll').addEventListener('click', executeSellAll);
      document.getElementById('btnAdvance').addEventListener('click', advancePhase);

      // Toggles
      document.getElementById('toggleBlind').addEventListener('click', () => {
        state.blind = !state.blind;
        showToast(state.blind ? '블라인드 모드 ON (종목명·날짜 숨김)' : '블라인드 모드 OFF', 'neutral');
        render();
      });

      document.getElementById('toggleFee').addEventListener('click', () => {
        state.feeOn = !state.feeOn;
        showToast(state.feeOn ? '실전 매도 수수료 0.2% 적용' : '수수료 무료(0%) 모드', 'neutral');
        render();
      });

      document.getElementById('toggleSound').addEventListener('click', () => {
        state.soundOn = !state.soundOn;
        if (state.soundOn) playTone('neutral');
        render();
      });

      // Reset Modal
      document.getElementById('btnResetTop').addEventListener('click', () => {
        document.getElementById('resetModal').classList.remove('hidden');
      });
      document.getElementById('btnResetCancel').addEventListener('click', () => {
        document.getElementById('resetModal').classList.add('hidden');
      });
      document.getElementById('btnResetConfirm').addEventListener('click', () => {
        document.getElementById('resetModal').classList.add('hidden');
        document.getElementById('resultModal').classList.add('hidden');
        state = makeInitialState(state.blind, state.feeOn, state.soundOn);
        render();
        showToast('게임이 초기화되었습니다.', 'neutral');
      });

      // Replay Buttons
      document.getElementById('btnReplayNormal').addEventListener('click', () => {
        document.getElementById('resultModal').classList.add('hidden');
        state = makeInitialState(false, state.feeOn, state.soundOn);
        render();
      });
      document.getElementById('btnReplayBlind').addEventListener('click', () => {
        document.getElementById('resultModal').classList.add('hidden');
        state = makeInitialState(true, state.feeOn, state.soundOn);
        render();
      });
      document.getElementById('btnShareKakao').addEventListener('click', shareCardToKakao);
      document.getElementById('btnDownloadCard').addEventListener('click', downloadShareCard);
      document.getElementById('btnCopySummary').addEventListener('click', copyShareSummary);

      // Keyboard shortcuts
      window.addEventListener('keydown', (e) => {
        if (['INPUT', 'TEXTAREA'].includes(document.activeElement?.tagName)) return;
        if (state.gameOver) return;
        if (e.key >= '1' && e.key <= '5') {
          state.selectedIdx = parseInt(e.key, 10) - 1;
          document.getElementById('buyQtyInput').value = '0';
          document.getElementById('sellQtyInput').value = '0';
          render();
        } else if (e.key === 'n' || e.key === 'N') {
          advancePhase();
        }
      });
    }

    window.addEventListener('load', () => {
      bindEvents();
      render();
    });
  </script>
</body>
</html>