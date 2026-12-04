<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>하루 한 편 독해 트레이너</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Pretendard Korean Font -->
  <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Pretendard', '-apple-system', 'BlinkMacSystemFont', 'system-ui', 'Roboto', 'sans-serif'],
          },
          colors: {
            paper: '#F9F8F6',
            ink: '#1F2421',
            slateAccent: '#2B4C7E',
            slateAccentHover: '#223D66',
            mutedText: '#5C6460',
            borderWarm: '#E6E2DC',
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #F9F8F6;
      color: #1F2421;
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
      -webkit-font-smoothing: antialiased;
    }
    /* Smooth blur transition for Blind Mode */
    .blind-blur {
      filter: blur(7px);
      user-select: none;
      pointer-events: none;
      transition: filter 0.3s ease;
    }
    .blind-clear {
      filter: blur(0px);
      transition: filter 0.3s ease;
    }
    /* Subtle scrollbar for flow strip */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    /* Sentence Highlighter styles */
    .sentence-chip {
      cursor: pointer;
      border-radius: 0.25rem;
      padding: 0.1rem 0.2rem;
      transition: background-color 0.15s ease, box-shadow 0.15s ease;
    }
    .sentence-chip:hover {
      background-color: rgba(43, 76, 126, 0.08);
    }
    .hl-claim {
      background-color: #FEF08A;
      box-shadow: inset 0 -2px 0 #EAB308;
      color: #1F2421;
      font-weight: 500;
    }
    .hl-pivot {
      background-color: #FFEDD5;
      box-shadow: inset 0 -2px 0 #F97316;
      color: #1F2421;
    }
    .hl-both {
      background: linear-gradient(180deg, #FFEDD5 0%, #FEF08A 100%);
      box-shadow: inset 0 -2px 0 #EA580C;
      color: #1F2421;
      font-weight: 500;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-[#2B4C7E]/15 selection:text-[#2B4C7E]">

  <!-- Top Sticky Header -->
  <header class="sticky top-0 z-30 bg-[#F9F8F6]/90 backdrop-blur-md border-b border-borderWarm">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand / Title -->
      <div class="flex items-center gap-2.5">
        <div class="w-8 h-8 rounded-lg bg-slateAccent text-white flex items-center justify-center font-bold text-sm shadow-sm">
          독
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold tracking-tight text-ink leading-tight">하루 한 편 독해 트레이너</h1>
          <p class="text-[11px] text-mutedText hidden sm:block">4단계 정독 워크플로우</p>
        </div>
      </div>

      <!-- Right Controls: Stopwatch & Tabs -->
      <div class="flex items-center gap-2 sm:gap-4 w-full sm:w-auto justify-between sm:justify-end">
        <!-- Daily Practice Stopwatch -->
        <div class="flex items-center gap-1.5 bg-white border border-borderWarm rounded-lg px-2.5 py-1.5 shadow-sm">
          <span class="w-2 h-2 rounded-full bg-slate-300" id="stopwatchDot"></span>
          <span id="stopwatchDisplay" class="font-mono text-xs sm:text-sm font-semibold text-ink tabular-nums w-12 text-center">00:00</span>
          <button id="stopwatchToggleBtn" type="button" onclick="toggleStopwatch()" class="text-xs px-2 py-0.5 rounded bg-paper hover:bg-slate-200/70 text-ink font-medium transition" title="훈련 타이머 시작/일시정지">
            시작
          </button>
          <button type="button" onclick="resetStopwatch()" class="text-xs px-1.5 py-0.5 rounded text-mutedText hover:text-ink transition" title="초기화">
            ↺
          </button>
        </div>

        <!-- Tab Switcher -->
        <nav class="flex bg-white border border-borderWarm rounded-lg p-1 shadow-sm" aria-label="메인 탭">
          <button id="tabPractice" type="button" onclick="switchTab('practice')" class="px-3 py-1 rounded-md text-xs sm:text-sm font-semibold transition bg-slateAccent text-white">
            오늘의 훈련
          </button>
          <button id="tabArchive" type="button" onclick="switchTab('archive')" class="px-3 py-1 rounded-md text-xs sm:text-sm font-medium text-mutedText hover:text-ink transition flex items-center gap-1.5">
            기록 보관함
            <span id="archiveCountBadge" class="inline-flex items-center justify-center px-1.5 py-0.5 text-[11px] font-bold rounded-full bg-paper text-slateAccent border border-borderWarm">0</span>
          </button>
        </nav>
      </div>
    </div>
  </header>

  <!-- Main Container -->
  <main class="flex-1 max-w-4xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- ==================== VIEW 1: TODAY'S PRACTICE ==================== -->
    <div id="practiceView" class="space-y-6">

      <!-- 0. Article Setup Bar -->
      <section class="bg-white rounded-2xl border border-borderWarm p-5 sm:p-6 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <div class="flex items-center gap-2">
            <span class="text-xs font-bold uppercase tracking-wider text-slateAccent bg-slateAccent/10 px-2.5 py-1 rounded-full">지문·기사 준비</span>
            <span class="text-xs text-mutedText">사진으로 찍거나 본문을 붙여넣어 시작해 보세요.</span>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <input id="ocrImageInput" type="file" accept="image/*" class="hidden" onchange="handleImageOcrUpload(event)" />
            <button id="ocrUploadBtn" type="button" onclick="document.getElementById('ocrImageInput').click()" class="text-xs sm:text-sm font-semibold text-white bg-slateAccent hover:bg-slateAccentHover px-3 py-1.5 rounded-lg shadow-sm transition inline-flex items-center gap-1.5 disabled:opacity-60">
              <span>📷</span>
              <span>사진 찍기 / 업로드</span>
            </button>
            <button type="button" onclick="loadExamSampleArticle()" class="text-xs sm:text-sm font-semibold text-amber-800 bg-amber-50 hover:bg-amber-100 border border-amber-200 px-3 py-1.5 rounded-lg transition">
              📄 국어 비문학 샘플
            </button>
            <button type="button" onclick="loadSampleArticle()" class="text-xs sm:text-sm font-semibold text-slateAccent bg-slateAccent/10 hover:bg-slateAccent/15 px-3 py-1.5 rounded-lg transition">
              ✨ 기사 샘플
            </button>
            <button type="button" onclick="toggleArticleInput()" id="toggleInputBtn" class="text-xs sm:text-sm font-medium text-mutedText hover:text-ink border border-borderWarm px-3 py-1.5 rounded-lg transition">
              본문 입력 접기
            </button>
          </div>
        </div>

        <!-- OCR Image Upload Status & Preview -->
        <div id="ocrStatusBox" class="hidden mb-4 rounded-xl border border-slateAccent/25 bg-slateAccent/[0.04] p-3.5">
          <div class="flex items-center gap-3">
            <img id="ocrPreviewImg" src="" alt="업로드된 지문 사진 미리보기" class="w-14 h-14 object-cover rounded-lg border border-borderWarm shrink-0 hidden" />
            <div class="flex-1 min-w-0">
              <div id="ocrLoadingRow" class="flex items-center gap-2 text-xs sm:text-sm font-semibold text-slateAccent">
                <span class="inline-block w-4 h-4 border-2 border-slateAccent border-t-transparent rounded-full animate-spin shrink-0"></span>
                <span>AI가 사진 속 지문을 읽고 문단을 정리하고 있습니다...</span>
              </div>
              <p id="ocrStatusMessage" class="text-xs text-mutedText mt-0.5">문제 번호나 선택지가 함께 찍혀도 지문 본문만 깔끔하게 추출합니다.</p>
            </div>
            <button type="button" onclick="dismissOcrStatus()" class="text-xs text-mutedText hover:text-ink px-2 py-1 shrink-0" title="닫기">✕</button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-3">
          <div class="sm:col-span-2">
            <label for="articleTitle" class="block text-xs font-semibold text-mutedText mb-1">기사 제목</label>
            <input id="articleTitle" type="text" placeholder="예: AI 에이전트 시대, SaaS의 과금 모델은 어떻게 바뀔까?" class="w-full rounded-xl border border-borderWarm bg-paper/50 px-3.5 py-2.5 text-sm text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition" />
          </div>
          <div>
            <label for="articleUrl" class="block text-xs font-semibold text-mutedText mb-1">기사 링크 (선택)</label>
            <input id="articleUrl" type="url" placeholder="https://..." class="w-full rounded-xl border border-borderWarm bg-paper/50 px-3.5 py-2.5 text-sm text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition" />
          </div>
        </div>

        <!-- Collapsible Article Body Input -->
        <div id="articleBodyContainer" class="mt-3 pt-3 border-t border-borderWarm/70">
          <div class="flex items-center justify-between mb-1.5">
            <label for="articleRawText" class="text-xs font-semibold text-mutedText">기사 본문 붙여넣기 (문단별로 자동 분리됩니다)</label>
            <span class="text-[11px] text-mutedText">엔터(줄바꿈) 기준으로 문단이 나뉩니다</span>
          </div>
          <textarea id="articleRawText" rows="5" placeholder="하이젠버그 등 읽고 있는 기사의 본문을 여기에 붙여넣은 뒤 [문단 나누기 적용]을 눌러주세요." class="w-full rounded-xl border border-borderWarm bg-paper/50 p-3.5 text-sm leading-relaxed text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition"></textarea>
          <div class="flex justify-end gap-2 mt-2.5">
            <button type="button" onclick="clearArticleText()" class="text-xs font-medium text-mutedText hover:text-ink px-3 py-2 rounded-lg transition">
              본문 비우기
            </button>
            <button type="button" onclick="parseArticleParagraphs()" class="text-xs sm:text-sm font-semibold bg-slateAccent hover:bg-slateAccentHover text-white px-4 py-2 rounded-xl shadow-sm transition">
              문단 나누기 적용
            </button>
          </div>
        </div>
      </section>

      <!-- 1. Step 1: 읽기 전 1분 뼈대 예측 -->
      <section class="bg-white rounded-2xl border border-borderWarm p-5 sm:p-6 shadow-sm">
        <div class="flex flex-wrap items-start justify-between gap-3 mb-4">
          <div>
            <div class="flex items-center gap-2 mb-1">
              <span class="w-6 h-6 rounded-full bg-slateAccent text-white text-xs font-bold flex items-center justify-center">1</span>
              <h2 class="text-base sm:text-lg font-bold text-ink">읽기 전 1분 뼈대 예측</h2>
            </div>
            <p class="text-xs sm:text-sm text-mutedText">제목과 소제목만 먼저 훑어보고, 이 글이 제기할 문제의식과 결론을 미리 예측해 보세요.</p>
          </div>

          <!-- 60-Second Countdown Timer -->
          <div class="flex items-center gap-2">
            <button id="oneMinTimerBtn" type="button" onclick="toggleOneMinTimer()" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl border border-slateAccent/30 bg-slateAccent/5 hover:bg-slateAccent/10 text-slateAccent text-xs sm:text-sm font-semibold transition">
              <span id="oneMinTimerIcon">⏱</span>
              <span id="oneMinTimerLabel">1분 타이머 시작</span>
            </button>
            <button id="oneMinResetBtn" type="button" onclick="resetOneMinTimer()" class="hidden text-xs text-mutedText hover:text-ink px-2 py-2 rounded-lg transition" title="1분 타이머 초기화">
              초기화
            </button>
          </div>
        </div>

        <textarea id="predictionInput" rows="3" placeholder="예: AI 에이전트가 확산되면서 기존 좌석당 과금 모델이 흔들리고 있으며, 결국 성과 기반이나 하이브리드 과금으로 이동할 것이라는 결론이 나올 것 같다." class="w-full rounded-xl border border-borderWarm bg-paper/40 p-3.5 text-sm leading-relaxed text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition"></textarea>
      </section>

      <!-- 2. Step 2: 읽으면서 문단별 역할 표시 / 형광펜 훈련 -->
      <section class="bg-white rounded-2xl border border-borderWarm p-5 sm:p-6 shadow-sm">
        <div class="flex flex-wrap items-start justify-between gap-3 mb-4">
          <div>
            <div class="flex items-center gap-2 mb-1">
              <span class="w-6 h-6 rounded-full bg-slateAccent text-white text-xs font-bold flex items-center justify-center">2</span>
              <h2 class="text-base sm:text-lg font-bold text-ink">읽으면서 구조 표시하기</h2>
            </div>
            <p id="step2Subtitle" class="text-xs sm:text-sm text-mutedText">세부 내용을 외우기보다, 각 문단이 글 전체에서 어떤 기능을 하는지 태그를 달아보세요.</p>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <!-- Quick Blind Mode Indicator if active -->
            <div id="blindBadgeStep2" class="hidden items-center gap-1.5 px-3 py-1.5 rounded-full bg-amber-50 border border-amber-200 text-amber-800 text-xs font-semibold">
              <span>🙈 기사 가리기 모드 켜짐</span>
            </div>

            <!-- Mode Switcher: Paragraph Tagging vs Sentence Highlighter -->
            <div class="inline-flex bg-paper border border-borderWarm rounded-xl p-1">
              <button id="modeTagBtn" type="button" onclick="setStep2Mode('tag')" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-slateAccent text-white shadow-sm">
                🏷️ 문단 역할 태그
              </button>
              <button id="modeHighlightBtn" type="button" onclick="setStep2Mode('highlight')" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition text-mutedText hover:text-ink">
                🖍️ 핵심 문장 형광펜
              </button>
            </div>
          </div>
        </div>

        <!-- Mode A Toolbar: Summary Filter Bar, Distribution Bar, Self-Check & Structural Flow -->
        <div id="tagModeToolbar" class="bg-paper rounded-xl border border-borderWarm p-3.5 mb-4 space-y-3">
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="setTagFilter('all')" id="filter-all" class="filter-pill text-xs font-semibold px-3 py-1.5 rounded-lg bg-ink text-white transition">
              전체 <span id="count-all" class="ml-1 opacity-80">0</span>
            </button>
            <button type="button" onclick="setTagFilter('claim')" id="filter-claim" class="filter-pill text-xs font-semibold px-3 py-1.5 rounded-lg bg-white border border-blue-200 text-blue-700 hover:bg-blue-50 transition">
              핵심 주장 <span id="count-claim" class="ml-1">0</span>
            </button>
            <button type="button" onclick="setTagFilter('evidence')" id="filter-evidence" class="filter-pill text-xs font-semibold px-3 py-1.5 rounded-lg bg-white border border-emerald-200 text-emerald-700 hover:bg-emerald-50 transition">
              사례/데이터 <span id="count-evidence" class="ml-1">0</span>
            </button>
            <button type="button" onclick="setTagFilter('counter')" id="filter-counter" class="filter-pill text-xs font-semibold px-3 py-1.5 rounded-lg bg-white border border-amber-200 text-amber-700 hover:bg-amber-50 transition">
              반론/전환 <span id="count-counter" class="ml-1">0</span>
            </button>
            <button type="button" onclick="setTagFilter('background')" id="filter-background" class="filter-pill text-xs font-semibold px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-slate-600 hover:bg-slate-100 transition">
              배경/설명 <span id="count-background" class="ml-1">0</span>
            </button>
          </div>

          <!-- Real-time Tag Distribution Bar -->
          <div id="tagDistributionWrap" class="hidden pt-2 border-t border-borderWarm/70 space-y-1.5">
            <div class="flex items-center justify-between text-[11px] text-mutedText">
              <span class="font-bold">실시간 태그 분포</span>
              <span id="tagDistributionSummary" class="tabular-nums">0/0 문단 태깅됨</span>
            </div>
            <div id="tagDistributionBar" class="w-full h-2.5 bg-white rounded-full overflow-hidden flex border border-borderWarm/80"></div>
            <div id="tagDistributionLegend" class="flex flex-wrap items-center gap-x-3 gap-y-1 text-[11px] text-mutedText"></div>
          </div>

          <!-- Local 1st-Pass Self-Check Hints -->
          <div id="selfCheckHintsWrap" class="hidden pt-2 border-t border-borderWarm/70">
            <div class="rounded-lg bg-amber-50/80 border border-amber-200/80 p-3 space-y-1.5">
              <div class="flex items-center gap-1.5 text-xs font-bold text-amber-900">
                <span>💡 1차 자가 점검 힌트</span>
              </div>
              <ul id="selfCheckHintsList" class="text-xs text-amber-900/90 space-y-1 list-disc list-inside"></ul>
            </div>
          </div>

          <!-- Structural Flow Strip -->
          <div class="pt-2 border-t border-borderWarm/70 flex items-center gap-2 overflow-x-auto no-scrollbar">
            <span class="text-[11px] font-bold text-mutedText shrink-0">글의 흐름:</span>
            <div id="structuralFlow" class="flex items-center gap-1.5 text-xs text-mutedText">
              <span class="italic">문단에 역할을 표시하면 논리 흐름이 여기에 나타납니다.</span>
            </div>
          </div>
        </div>

        <!-- Mode B Toolbar: Sentence Highlighter Palette & Skeleton Preview -->
        <div id="highlightModeToolbar" class="hidden bg-paper rounded-xl border border-borderWarm p-3.5 mb-4 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2">
              <button id="toolClaimBtn" type="button" onclick="setHighlightTool('claim')" class="text-xs font-semibold px-3 py-2 rounded-lg border transition bg-yellow-200 border-yellow-400 text-ink shadow-sm ring-2 ring-yellow-400/50">
                🖍️ 핵심 주장 형광펜
              </button>
              <button id="toolPivotBtn" type="button" onclick="setHighlightTool('pivot')" class="text-xs font-semibold px-3 py-2 rounded-lg border transition bg-white border-amber-200 text-amber-800 hover:bg-amber-50">
                🔺 전환/반론 (△)
              </button>
              <button id="toolEraserBtn" type="button" onclick="setHighlightTool('eraser')" class="text-xs font-semibold px-3 py-2 rounded-lg border transition bg-white border-borderWarm text-mutedText hover:text-ink hover:bg-slate-50">
                🧹 지우개
              </button>
            </div>
            <div class="flex items-center gap-2 text-xs text-mutedText">
              <span>형광펜 <strong id="hlClaimCount" class="text-ink">0</strong></span>
              <span>·</span>
              <span>전환(△) <strong id="hlPivotCount" class="text-ink">0</strong></span>
              <button type="button" onclick="clearAllHighlights()" class="ml-1 text-[11px] text-mutedText hover:text-red-600 underline">초기화</button>
            </div>
          </div>

          <p class="text-[11px] sm:text-xs text-mutedText">
            💡 <strong>훈련 원칙:</strong> 문장을 클릭해 표시하세요. 핵심 주장 형광펜은 <strong>문단당 1문장 이하</strong>로 고르고, 흐름이 꺾이는 곳(그러나·하지만·의문 제기 등)에는 <strong>△ 전환</strong>을 찍어보세요.
          </p>

          <!-- Over-marking Warning -->
          <div id="hlWarningBox" class="hidden rounded-lg bg-amber-50 border border-amber-200 px-3 py-2 text-xs text-amber-900"></div>

          <!-- Highlighted Skeleton Preview -->
          <div id="hlSkeletonWrap" class="hidden pt-2 border-t border-borderWarm/70 space-y-1.5">
            <div class="text-[11px] font-bold text-slateAccent">✨ 형광펜·전환(△)으로 추려낸 글의 뼈대</div>
            <div id="hlSkeletonList" class="space-y-1.5 text-xs sm:text-sm text-ink bg-white rounded-lg border border-borderWarm/80 p-3"></div>
          </div>
        </div>

        <!-- Paragraphs List Wrapper (Affected by Blind Mode) -->
        <div class="relative">
          <div id="paragraphsContainer" class="space-y-3 blind-clear">
            <!-- Rendered dynamically -->
          </div>

          <!-- Manual Note Fallback when no article is pasted -->
          <div id="manualParagraphBox" class="mt-4 pt-4 border-t border-dashed border-borderWarm">
            <p class="text-xs font-semibold text-mutedText mb-2">기사 본문을 붙여넣지 않으셨나요? 직접 문단 메모를 추가할 수도 있습니다.</p>
            <div class="flex flex-col sm:flex-row gap-2">
              <input id="manualNoteInput" type="text" placeholder="예: 3문단 - 오픈AI의 새로운 과금 정책 사례 제시" class="flex-1 rounded-xl border border-borderWarm bg-paper/50 px-3.5 py-2 text-sm text-ink focus:outline-none focus:ring-2 focus:ring-slateAccent/30" onkeydown="if(event.key==='Enter'){event.preventDefault(); addManualParagraph();}" />
              <button type="button" onclick="addManualParagraph()" class="px-4 py-2 rounded-xl bg-white border border-borderWarm hover:bg-paper text-xs sm:text-sm font-semibold text-ink transition shrink-0">
                + 문단 메모 추가
              </button>
            </div>
          </div>
        </div>

        <!-- AI Paragraph Tagging / Highlighting Feedback Section -->
        <div class="mt-5 pt-5 border-t border-borderWarm">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h3 id="aiFeedbackTitle" class="text-sm font-bold text-ink flex items-center gap-1.5">
                <span>🎯 AI 문단 태깅 정밀 피드백</span>
              </h3>
              <p id="aiFeedbackDesc" class="text-xs text-mutedText mt-0.5">내가 고른 문단 역할이 글의 논리 구조에 맞는지 AI에게 점검받아 보세요.</p>
            </div>
            <button id="aiFeedbackBtn" type="button" onclick="requestAiFeedback()" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slateAccent hover:bg-slateAccentHover text-white text-xs sm:text-sm font-semibold shadow-sm transition disabled:opacity-60 disabled:cursor-not-allowed">
              <span id="aiFeedbackBtnIcon">✨</span>
              <span id="aiFeedbackBtnText">AI 문단 태깅 피드백 받기</span>
            </button>
          </div>

          <!-- Loading Indicator -->
          <div id="aiFeedbackLoading" class="hidden mt-4 rounded-xl border border-slateAccent/20 bg-slateAccent/5 p-5 text-center">
            <div class="inline-block w-6 h-6 border-2 border-slateAccent border-t-transparent rounded-full animate-spin mb-2"></div>
            <p class="text-xs sm:text-sm font-semibold text-slateAccent">기사 문단과 선택한 태그를 정밀 분석하고 있습니다...</p>
            <p class="text-[11px] text-mutedText mt-0.5">잠시만 기다려 주세요.</p>
          </div>

          <!-- Error Message Box -->
          <div id="aiFeedbackError" class="hidden mt-4 rounded-xl border border-red-200 bg-red-50 p-4 text-xs sm:text-sm text-red-800">
            <p class="font-semibold mb-1">피드백을 불러오는 중 문제가 발생했습니다.</p>
            <p id="aiFeedbackErrorText" class="text-xs text-red-700/90"></p>
          </div>

          <!-- AI Feedback Results Panel -->
          <div id="aiFeedbackResults" class="hidden mt-4 space-y-4">
            <!-- Rendered dynamically -->
          </div>
        </div>
      </section>

      <!-- 3. Step 3: 기사 덮고 4단계 논리 구조 요약 -->
      <section class="bg-white rounded-2xl border border-borderWarm p-5 sm:p-6 shadow-sm">
        <div class="flex flex-wrap items-start justify-between gap-3 mb-4">
          <div>
            <div class="flex items-center gap-2 mb-1">
              <span class="w-6 h-6 rounded-full bg-slateAccent text-white text-xs font-bold flex items-center justify-center">3</span>
              <h2 class="text-base sm:text-lg font-bold text-ink">기사 덮고 4단계 논리 구조 요약</h2>
            </div>
            <p class="text-xs sm:text-sm text-mutedText">한 줄로 가볍게 정리해도 좋고, 원할 때는 한 문단으로 길게 재구성해 보세요.</p>
          </div>

          <!-- Blind Mode Toggle -->
          <button id="blindModeToggle" type="button" onclick="toggleBlindMode()" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl border border-borderWarm bg-paper hover:bg-slate-200/60 text-xs sm:text-sm font-semibold text-ink transition">
            <span id="blindModeIcon">👁️</span>
            <span id="blindModeLabel">기사 가리기 모드</span>
          </button>
        </div>

        <div class="space-y-4">
          <!-- Stage 1: 배경 -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="summary1" class="text-xs sm:text-sm font-semibold text-ink flex items-center gap-1.5">
                <span class="px-2 py-0.5 rounded-md bg-slate-100 text-slate-700 border border-slate-200 text-[11px] font-bold">1. 배경</span>
                <span class="font-normal text-mutedText">상황/맥락 — 지금 무슨 상황인가요?</span>
              </label>
              <span id="charCount1" class="text-[11px] text-mutedText tabular-nums">0자</span>
            </div>
            <textarea id="summary1" rows="3" oninput="updateCharCount(1)" placeholder="이 기사가 다루는 핵심 현상이나 배경 상황을 내 언어로 적어보세요." class="w-full rounded-xl border border-borderWarm bg-paper/40 p-3.5 text-sm leading-relaxed text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition"></textarea>
          </div>

          <!-- Stage 2: 전환 (선택 사항) -->
          <div>
            <div class="flex flex-wrap items-center justify-between gap-2 mb-1.5">
              <label for="summary2" class="text-xs sm:text-sm font-semibold text-ink flex flex-wrap items-center gap-1.5">
                <span class="px-2 py-0.5 rounded-md bg-amber-50 text-amber-700 border border-amber-200 text-[11px] font-bold">2. 전환</span>
                <span class="px-1.5 py-0.5 rounded bg-paper text-mutedText border border-borderWarm text-[10px] font-semibold">선택 사항</span>
                <span class="font-normal text-mutedText">반론/문제 제기 — 그런데 어떤 문제나 반전이 있나요?</span>
              </label>
              <div class="flex items-center gap-3">
                <label class="inline-flex items-center gap-1.5 text-xs text-mutedText cursor-pointer select-none">
                  <input id="noCounterCheckbox" type="checkbox" onchange="toggleNoCounter()" class="rounded border-borderWarm text-slateAccent focus:ring-slateAccent/30" />
                  <span>이 글엔 전환 없음</span>
                </label>
                <span id="charCount2" class="text-[11px] text-mutedText tabular-nums">0자</span>
              </div>
            </div>
            <textarea id="summary2" rows="3" oninput="updateCharCount(2)" placeholder="앞선 흐름을 꺾는 반론이나 핵심 문제 제기가 있다면 적어보세요. (없다면 비워두거나 위 체크박스를 선택하세요)" class="w-full rounded-xl border border-borderWarm bg-paper/40 p-3.5 text-sm leading-relaxed text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition disabled:opacity-50 disabled:bg-slate-100/80 disabled:cursor-not-allowed"></textarea>
          </div>

          <!-- Stage 3: 근거 -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="summary3" class="text-xs sm:text-sm font-semibold text-ink flex items-center gap-1.5">
                <span class="px-2 py-0.5 rounded-md bg-emerald-50 text-emerald-700 border border-emerald-200 text-[11px] font-bold">3. 근거</span>
                <span class="font-normal text-mutedText">핵심 사례/데이터 — 주장을 뒷받침하는 숫자나 사례는?</span>
              </label>
              <span id="charCount3" class="text-[11px] text-mutedText tabular-nums">0자</span>
            </div>
            <textarea id="summary3" rows="3" oninput="updateCharCount(3)" placeholder="필자의 주장을 설득력 있게 만드는 핵심 통계, 기업 사례, 연구 결과 등을 정리해 보세요." class="w-full rounded-xl border border-borderWarm bg-paper/40 p-3.5 text-sm leading-relaxed text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition"></textarea>
          </div>

          <!-- Stage 4: 주장 -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="summary4" class="text-xs sm:text-sm font-semibold text-ink flex items-center gap-1.5">
                <span class="px-2 py-0.5 rounded-md bg-blue-50 text-blue-700 border border-blue-200 text-[11px] font-bold">4. 주장</span>
                <span class="font-normal text-mutedText">필자의 결론 — 그래서 필자가 진짜 하고 싶은 말은?</span>
              </label>
              <span id="charCount4" class="text-[11px] text-mutedText tabular-nums">0자</span>
            </div>
            <textarea id="summary4" rows="3" oninput="updateCharCount(4)" placeholder="필자의 최종 결론, 제언, 혹은 앞으로의 전망을 한눈에 들어오게 적어보세요." class="w-full rounded-xl border border-borderWarm bg-paper/40 p-3.5 text-sm leading-relaxed text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition"></textarea>
          </div>
        </div>
      </section>

      <!-- 4. Step 4: 모르는 용어 추측 & 질문 하나 남기기 -->
      <section class="bg-white rounded-2xl border border-borderWarm p-5 sm:p-6 shadow-sm space-y-6">
        <div>
          <div class="flex items-center gap-2 mb-1">
            <span class="w-6 h-6 rounded-full bg-slateAccent text-white text-xs font-bold flex items-center justify-center">4</span>
            <h2 class="text-base sm:text-lg font-bold text-ink">모르는 용어 추측 & 질문 하나 남기기</h2>
          </div>
          <p class="text-xs sm:text-sm text-mutedText">생소한 용어는 먼저 문맥으로 뜻을 짐작해 본 뒤 나중에 찾아보고, 글을 덮으며 비판적 질문을 하나 남겨보세요.</p>
        </div>

        <!-- Vocab Table/List -->
        <div>
          <div class="flex items-center justify-between mb-2.5">
            <h3 class="text-sm font-bold text-ink">용어 문맥 추측 노트</h3>
            <button type="button" onclick="addVocabRow()" class="text-xs font-semibold text-slateAccent bg-slateAccent/10 hover:bg-slateAccent/15 px-3 py-1.5 rounded-lg transition">
              + 용어 추가
            </button>
          </div>

          <div id="vocabList" class="space-y-2.5">
            <!-- Rendered dynamically -->
          </div>
        </div>

        <!-- Critical Question -->
        <div class="pt-4 border-t border-borderWarm/70">
          <label for="criticalQuestion" class="block text-sm font-bold text-ink mb-1">나만의 질문 하나 남기기</label>
          <p class="text-xs text-mutedText mb-2">기사 내용 중 동의하기 어려운 부분, 빠진 관점, 혹은 더 파고들고 싶은 질문을 적어보세요.</p>
          <textarea id="criticalQuestion" rows="2" placeholder="예: 성과 기반 과금이 도입되면, AI의 오류로 발생한 손실 책임은 벤더와 고객사 중 누가 지게 될까?" class="w-full rounded-xl border border-borderWarm bg-paper/40 p-3.5 text-sm leading-relaxed text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent transition"></textarea>
        </div>
      </section>

      <!-- Bottom Action Bar -->
      <div class="flex flex-wrap items-center justify-between gap-3 pt-2 pb-8">
        <button type="button" onclick="confirmResetForm()" id="resetFormBtn" class="text-xs sm:text-sm font-medium text-mutedText hover:text-red-600 px-3 py-2.5 rounded-xl transition">
          새 글로 초기화
        </button>
        <div class="flex flex-wrap items-center gap-2 ml-auto">
          <button type="button" onclick="copyFeedbackPrompt()" class="px-3.5 py-2.5 rounded-xl border border-slateAccent/30 bg-slateAccent/5 hover:bg-slateAccent/10 text-xs sm:text-sm font-semibold text-slateAccent shadow-sm transition">
            📝 원문+태그 피드백용 복사
          </button>
          <button type="button" onclick="copyCurrentSummary()" class="px-4 py-2.5 rounded-xl border border-borderWarm bg-white hover:bg-paper text-xs sm:text-sm font-semibold text-ink shadow-sm transition">
            📋 요약 복사하기
          </button>
          <button type="button" onclick="saveCurrentSession()" class="px-5 py-2.5 rounded-xl bg-slateAccent hover:bg-slateAccentHover text-white text-xs sm:text-sm font-semibold shadow-sm transition">
            ✓ 오늘의 훈련 저장하기
          </button>
        </div>
      </div>

    </div>

    <!-- ==================== VIEW 2: SAVED ARCHIVE ==================== -->
    <div id="archiveView" class="hidden space-y-6">

      <!-- Progress Tracker Card -->
      <section class="bg-white rounded-2xl border border-borderWarm p-5 sm:p-6 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-4">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-slateAccent bg-slateAccent/10 px-2.5 py-1 rounded-full">나의 독해 기록</span>
            <h2 class="text-lg sm:text-xl font-bold text-ink mt-2">지금까지 총 <span id="totalReadCount" class="text-slateAccent">0</span>편의 기사를 정독했습니다</h2>
            <p class="text-xs sm:text-sm text-mutedText mt-0.5">한 달(30편) 목표를 향해 매일 한 편씩 쌓아가 보세요.</p>
          </div>
          <div class="w-full sm:w-56">
            <div class="flex justify-between text-xs font-semibold text-mutedText mb-1.5">
              <span>30편 챌린지</span>
              <span id="goalPercentText">0%</span>
            </div>
            <div class="w-full h-2.5 bg-paper rounded-full overflow-hidden border border-borderWarm/60">
              <div id="goalProgressBar" class="h-full bg-slateAccent rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Search Bar -->
      <div class="flex items-center gap-2">
        <input id="archiveSearchInput" type="text" oninput="renderArchive()" placeholder="기사 제목이나 요약 내용으로 검색..." class="w-full rounded-xl border border-borderWarm bg-white px-4 py-2.5 text-sm text-ink placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-slateAccent/30 focus:border-slateAccent shadow-sm transition" />
      </div>

      <!-- Archive List -->
      <div id="archiveList" class="space-y-4">
        <!-- Rendered dynamically -->
      </div>

    </div>

  </main>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-xl bg-ink text-white text-xs sm:text-sm font-medium shadow-lg opacity-0 pointer-events-none transition-all duration-300 translate-y-2">
    알림 메시지
  </div>

  <script>
    // ==================== STATE & CONSTANTS ====================
    const STORAGE_KEY = 'daily_reading_trainer_archive_v1';

    const TAG_META = {
      claim: { label: '핵심 주장', badgeClass: 'bg-blue-50 text-blue-700 border-blue-200', activeClass: 'bg-blue-600 text-white border-blue-600', dot: 'bg-blue-500' },
      evidence: { label: '사례/데이터', badgeClass: 'bg-emerald-50 text-emerald-700 border-emerald-200', activeClass: 'bg-emerald-600 text-white border-emerald-600', dot: 'bg-emerald-500' },
      counter: { label: '반론/전환', badgeClass: 'bg-amber-50 text-amber-700 border-amber-200', activeClass: 'bg-amber-500 text-white border-amber-500', dot: 'bg-amber-500' },
      background: { label: '배경/설명', badgeClass: 'bg-slate-100 text-slate-600 border-slate-200', activeClass: 'bg-slate-600 text-white border-slate-600', dot: 'bg-slate-400' }
    };

    let state = {
      paragraphs: [], // { id, text, tag: null | 'claim' | 'evidence' | 'counter' | 'background', sentences: [{ text, claim: bool, pivot: bool }] }
      step2Mode: 'tag', // 'tag' | 'highlight'
      highlightTool: 'claim', // 'claim' | 'pivot' | 'eraser'
      activeFilter: 'all',
      blindMode: false,
      vocab: [
        { id: Date.now(), term: '', guess: '', actual: '' }
      ],
      articleInputOpen: true,
      resetConfirmPending: false,
      deleteConfirmId: null,
      aiFeedback: null, // Structured JSON from Gemini API (Tag mode)
      aiFeedbackFilter: 'all', // 'all' | 'reconsider' | 'appropriate'
      aiHighlightFeedback: null, // Structured JSON from Gemini API (Highlight mode)
      aiLoading: false
    };

    // Stopwatch state
    let swInterval = null;
    let swSeconds = 0;

    // 1-Min Countdown state
    let oneMinInterval = null;
    let oneMinRemaining = 60;

    // Sample Article Data (Realistic Tech/Business Analysis)
    const SAMPLE_ARTICLE = {
      title: 'AI 에이전트 시대, SaaS의 "좌석당 과금" 모델은 종말을 맞을까?',
      url: 'https://example.com/ai-agent-saas-pricing',
      body: `지난 20년간 글로벌 소프트웨어 산업을 지탱해 온 가장 강력한 수익 공식은 '좌석당 과금(Per-seat Pricing)'이었다. 기업이 직원을 더 많이 채용할수록 슬랙, 세일즈포스, 노션 같은 SaaS 도구의 구독 계정도 비례해서 늘어나는 구조였다. 성장하는 기업을 고객으로 두기만 하면 소프트웨어 기업의 매출도 자동으로 커지는 완벽한 선순환이었다.

하지만 생성형 AI가 단순한 보조 도구(Copilot)를 넘어 스스로 업무를 완결하는 'AI 에이전트'로 진화하면서 이 공식에 균열이 생기고 있다. 과거에는 고객 상담원 100명이 쓰던 소프트웨어를 이제는 AI 에이전트와 관리자 10명만으로 충분히 처리할 수 있게 되었기 때문이다. 즉, 소프트웨어가 뛰어난 생산성을 발휘할수록 오히려 고객사가 결제하는 좌석 수는 줄어드는 역설이 발생한다.

실제로 글로벌 고객지원 소프트웨어 기업 인터콤(Intercom)과 세일즈포스는 발 빠르게 과금 실험에 나섰다. 인터콤은 자사 AI 상담원 '핀(Fin)'이 고객 문의를 사람 개입 없이 완전히 해결했을 때만 건당 0.99달러를 청구하는 '성과 기반 과금(Outcome-based Pricing)'을 도입했다. 클라르나(Klarna) 역시 AI 도입 후 고객 상담 인력 700명분의 업무를 자동화했다고 발표하며 기존 좌석 기반 SaaS 지출을 대폭 삭감한 바 있다.

물론 좌석당 과금이 하루아침에 사라질 것이라는 전망은 지나치게 성급하다는 반론도 만만치 않다. 기업 CFO 입장에서 매달 비용이 들쭉날쭉한 사용량·성과 기반 과금은 예산 예측을 어렵게 만들기 때문이다. 또한 AI가 만들어낸 '성과'의 기준을 어디까지로 볼 것인지에 대한 객관적인 합의도 아직 부족하다.

결국 향후 B2B 소프트웨어 시장은 기존의 고정 구독료에 AI 에이전트의 처리량이나 성과를 결합한 '하이브리드 과금'으로 재편될 가능성이 높다. 이제 SaaS 기업에게 중요한 질문은 "우리 제품을 몇 명이 로그인해서 쓰는가"가 아니라 "우리 제품이 고객사의 실제 비즈니스 결과를 얼마나 만들어냈는가"로 완전히 이동하고 있다.`
    };

    // Civil Service Exam Non-fiction Sample
    const EXAM_SAMPLE_ARTICLE = {
      title: '[비문학 연습] 공유 자원의 비극과 공동체 자율 관리',
      url: '',
      body: `누구나 자유롭게 이용할 수 있는 공유 자원은 개인이 자신의 이익을 극대화하려 할 때 결국 고갈되고 만다는 이론이 오랫동안 정설로 받아들여졌다. 목초지나 어장처럼 소유권이 불분명한 자원은 남보다 먼저 소비하는 쪽이 유리하기 때문이다. 기존 경제학에서는 이러한 비극을 막기 위해 자원을 개인에게 나누어 사유화하거나, 국가가 강력한 규제로 직접 통제하는 두 가지 해법만을 제시해 왔다.

정치경제학자 엘리너 오스트롬은 국가의 개입이나 사유화라는 이분법적 접근에 의문을 제기했다. 자원을 직접 이용하는 지역 공동체 구성원들이 스스로 규칙을 만들고 합의를 이끌어낸다면, 외부의 강제 없이도 공유 자원을 지속 가능하게 관리할 수 있다는 것이다.

스위스 알프스 산간 마을의 공동 목초지는 수백 년 동안 황폐해지지 않고 유지되어 왔다. 마을 주민들은 겨울에 사육할 수 있는 가축 수만큼만 여름 목초지에 방목하도록 엄격한 자체 규약을 정했고, 이를 어길 경우 벌금을 부과하는 상호 감시 체계를 운영했다. 일본의 일부 산촌 마을 역시 주민들이 직접 산림 채취 시기와 물량을 통제하며 숲을 보존해 왔다.

공공 자원을 다루는 정책은 일방적인 행정 규제나 시장 논리에만 의존하는 방식에서 벗어나야 한다. 현장을 가장 잘 아는 이해당사자들이 자율적으로 규칙을 설계하고 갈등을 조정할 수 있도록 제도적 기반을 마련해 주는 것이 훨씬 효과적인 대안이 될 수 있다.`
    };

    // ==================== INITIALIZATION ====================
    window.onload = function () {
      renderParagraphs();
      renderVocab();
      updateArchiveBadge();
      renderArchive();
    };

    // ==================== TOAST NOTIFICATION ====================
    let toastTimer = null;
    function showToast(message) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-2');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2400);
    }

    // ==================== TAB SWITCHING ====================
    function switchTab(tab) {
      const practiceView = document.getElementById('practiceView');
      const archiveView = document.getElementById('archiveView');
      const tabPractice = document.getElementById('tabPractice');
      const tabArchive = document.getElementById('tabArchive');

      if (tab === 'practice') {
        practiceView.classList.remove('hidden');
        archiveView.classList.add('hidden');
        tabPractice.className = 'px-3 py-1 rounded-md text-xs sm:text-sm font-semibold transition bg-slateAccent text-white';
        tabArchive.className = 'px-3 py-1 rounded-md text-xs sm:text-sm font-medium text-mutedText hover:text-ink transition flex items-center gap-1.5';
      } else {
        practiceView.classList.add('hidden');
        archiveView.classList.remove('hidden');
        tabArchive.className = 'px-3 py-1 rounded-md text-xs sm:text-sm font-semibold transition bg-slateAccent text-white flex items-center gap-1.5';
        tabPractice.className = 'px-3 py-1 rounded-md text-xs sm:text-sm font-medium text-mutedText hover:text-ink transition';
        renderArchive();
      }
    }

    // ==================== DAILY STOPWATCH ====================
    function formatTime(totalSec) {
      const m = String(Math.floor(totalSec / 60)).padStart(2, '0');
      const s = String(totalSec % 60).padStart(2, '0');
      return `${m}:${s}`;
    }

    function toggleStopwatch() {
      const btn = document.getElementById('stopwatchToggleBtn');
      const dot = document.getElementById('stopwatchDot');
      if (swInterval) {
        clearInterval(swInterval);
        swInterval = null;
        btn.textContent = '계속';
        dot.classList.remove('bg-emerald-500', 'animate-pulse');
        dot.classList.add('bg-amber-400');
      } else {
        swInterval = setInterval(() => {
          swSeconds++;
          document.getElementById('stopwatchDisplay').textContent = formatTime(swSeconds);
        }, 1000);
        btn.textContent = '일시정지';
        dot.classList.remove('bg-slate-300', 'bg-amber-400');
        dot.classList.add('bg-emerald-500', 'animate-pulse');
      }
    }

    function resetStopwatch() {
      clearInterval(swInterval);
      swInterval = null;
      swSeconds = 0;
      document.getElementById('stopwatchDisplay').textContent = '00:00';
      document.getElementById('stopwatchToggleBtn').textContent = '시작';
      const dot = document.getElementById('stopwatchDot');
      dot.className = 'w-2 h-2 rounded-full bg-slate-300';
    }

    // ==================== STEP 0: ARTICLE SETUP ====================
    function toggleArticleInput() {
      state.articleInputOpen = !state.articleInputOpen;
      const container = document.getElementById('articleBodyContainer');
      const btn = document.getElementById('toggleInputBtn');
      if (state.articleInputOpen) {
        container.classList.remove('hidden');
        btn.textContent = '본문 입력 접기';
      } else {
        container.classList.add('hidden');
        btn.textContent = '본문 입력 펼치기';
      }
    }

    function loadSampleArticle() {
      document.getElementById('articleTitle').value = SAMPLE_ARTICLE.title;
      document.getElementById('articleUrl').value = SAMPLE_ARTICLE.url;
      document.getElementById('articleRawText').value = SAMPLE_ARTICLE.body;
      parseArticleParagraphs(true);
      showToast('샘플 기사를 불러왔습니다. 1단계부터 시작해 보세요!');
    }

    function loadExamSampleArticle() {
      document.getElementById('articleTitle').value = EXAM_SAMPLE_ARTICLE.title;
      document.getElementById('articleUrl').value = '';
      document.getElementById('articleRawText').value = EXAM_SAMPLE_ARTICLE.body;
      parseArticleParagraphs(true);
      setStep2Mode('highlight');
      showToast('국어 비문학 샘플을 불러왔습니다. 핵심 문장에 형광펜을 칠해 보세요!');
    }

    // ==================== PHOTO OCR (GEMINI VISION) ====================
    function dismissOcrStatus() {
      document.getElementById('ocrStatusBox').classList.add('hidden');
    }

    function resizeImageToBase64(file, maxDimension = 1600) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onerror = () => reject(new Error('이미지 파일을 읽을 수 없습니다.'));
        reader.onload = (e) => {
          const img = new Image();
          img.onerror = () => reject(new Error('올바른 이미지 형식이 아닙니다.'));
          img.onload = () => {
            let { width, height } = img;
            if (width > maxDimension || height > maxDimension) {
              if (width > height) {
                height = Math.round((height * maxDimension) / width);
                width = maxDimension;
              } else {
                width = Math.round((width * maxDimension) / height);
                height = maxDimension;
              }
            }
            const canvas = document.createElement('canvas');
            canvas.width = width;
            canvas.height = height;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, width, height);
            const dataUrl = canvas.toDataURL('image/jpeg', 0.85);
            const base64 = dataUrl.split(',')[1];
            resolve({ dataUrl, base64, mimeType: 'image/jpeg' });
          };
          img.src = e.target.result;
        };
        reader.readAsDataURL(file);
      });
    }

    async function handleImageOcrUpload(event) {
      const file = event.target.files?.[0];
      event.target.value = ''; // Allow re-uploading same file
      if (!file) return;

      const statusBox = document.getElementById('ocrStatusBox');
      const previewImg = document.getElementById('ocrPreviewImg');
      const loadingRow = document.getElementById('ocrLoadingRow');
      const statusMsg = document.getElementById('ocrStatusMessage');
      const uploadBtn = document.getElementById('ocrUploadBtn');

      statusBox.classList.remove('hidden');
      loadingRow.classList.remove('hidden');
      statusMsg.textContent = '문제 번호나 선택지가 함께 찍혀도 지문 본문만 깔끔하게 추출합니다.';
      statusMsg.className = 'text-xs text-mutedText mt-0.5';
      uploadBtn.disabled = true;

      try {
        const { dataUrl, base64, mimeType } = await resizeImageToBase64(file);
        previewImg.src = dataUrl;
        previewImg.classList.remove('hidden');

        const prompt = `이 사진은 한국어 국어 비문학 시험 지문 또는 기사 본문입니다.
사진 속 글자를 정확하게 읽어 지문 본문만 추출해 주세요.

규칙:
1. 시험 문제 번호(예: "문 12."), 발문("다음 글의 내용과 일치하는 것은?"), 객관식 선지(①②③④)나 손글씨 낙서는 제외하고 오직 '지문 본문'만 깔끔하게 추출합니다.
2. 원문의 문단 구분(들여쓰기나 줄바꿈)을 정확히 살려 각 문단 사이를 빈 줄(\\n\\n)로 구분하고, 한 문단 안의 불필요한 줄바꿈은 자연스럽게 이어 붙여 주세요.
3. 지문의 핵심 주제를 잘 나타내는 짧은 제목을 title 필드에 작성해 주세요.`;

        const payload = {
          contents: [{
            role: 'user',
            parts: [
              { text: prompt },
              { inlineData: { mimeType, data: base64 } }
            ]
          }],
          generationConfig: {
            responseMimeType: 'application/json',
            responseSchema: {
              type: 'OBJECT',
              properties: {
                title: { type: 'STRING' },
                body: { type: 'STRING' }
              },
              required: ['title', 'body']
            }
          }
        };

        const result = await fetchGeminiWithRetry(payload);
        const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (!text) throw new Error('사진에서 텍스트를 인식하지 못했습니다.');

        const parsed = JSON.parse(text);
        if (!parsed.body || !parsed.body.trim()) {
          throw new Error('추출된 지문 본문이 비어 있습니다. 글자가 선명하게 나온 사진으로 다시 시도해 주세요.');
        }

        document.getElementById('articleTitle').value = parsed.title || '사진에서 추출한 지문';
        document.getElementById('articleRawText').value = parsed.body.trim();
        parseArticleParagraphs(true);
        setStep2Mode('highlight');

        loadingRow.classList.add('hidden');
        statusMsg.textContent = '✅ 지문 추출이 완료되어 바로 형광펜 훈련 모드에 적용했습니다! 오탈자가 있다면 [본문 입력 펼치기]에서 수정할 수 있습니다.';
        statusMsg.className = 'text-xs font-semibold text-emerald-700';
        showToast('사진 속 지문을 추출했습니다! 이제 형광펜으로 핵심 문장을 칠해보세요.');
      } catch (err) {
        loadingRow.classList.add('hidden');
        statusMsg.textContent = `⚠️ 추출 실패: ${err.message || '다시 시도해 주세요.'}`;
        statusMsg.className = 'text-xs font-semibold text-red-700';
      } finally {
        uploadBtn.disabled = false;
      }
    }

    function clearArticleText() {
      document.getElementById('articleRawText').value = '';
      showToast('본문 입력란을 비웠습니다.');
    }

    function splitIntoSentences(text) {
      const cleaned = String(text || '').trim();
      if (!cleaned) return [];
      const sentences = [];
      let current = '';
      for (let i = 0; i < cleaned.length; i++) {
        const ch = cleaned[i];
        current += ch;
        const isEndPunct = ch === '.' || ch === '?' || ch === '!';
        const nextIsSpaceOrEnd = i === cleaned.length - 1 || /\s/.test(cleaned[i + 1]);
        if (isEndPunct && nextIsSpaceOrEnd) {
          const prev = i > 0 ? cleaned[i - 1] : '';
          const nextChar = i + 1 < cleaned.length ? cleaned[i + 1] : '';
          const isDecimal = ch === '.' && /\d/.test(prev) && /\d/.test(nextChar);
          const isListNum = ch === '.' && /^\s*\d+\.$/.test(current);
          if (!isDecimal && !isListNum) {
            const trimmed = current.trim();
            if (trimmed) sentences.push({ text: trimmed, claim: false, pivot: false });
            current = '';
          }
        }
      }
      if (current.trim()) {
        sentences.push({ text: current.trim(), claim: false, pivot: false });
      }
      return sentences;
    }

    function parseArticleParagraphs(autoCollapse = false) {
      const raw = document.getElementById('articleRawText').value.trim();
      if (!raw) {
        showToast('먼저 기사 본문을 입력해 주세요.');
        return;
      }
      const chunks = raw.split(/\n+/).map(s => s.trim()).filter(Boolean);
      state.paragraphs = chunks.map((text, idx) => ({
        id: Date.now() + idx,
        text,
        tag: null,
        sentences: splitIntoSentences(text)
      }));
      state.activeFilter = 'all';
      state.aiFeedback = null;
      state.aiHighlightFeedback = null;
      document.getElementById('aiFeedbackResults').classList.add('hidden');
      document.getElementById('aiFeedbackError').classList.add('hidden');
      renderParagraphs();
      if (autoCollapse || state.articleInputOpen) {
        state.articleInputOpen = false;
        document.getElementById('articleBodyContainer').classList.add('hidden');
        document.getElementById('toggleInputBtn').textContent = '본문 입력 펼치기';
      }
      showToast(`총 ${chunks.length}개의 문단으로 나누었습니다.`);
    }

    // ==================== STEP 1: 1-MINUTE TIMER ====================
    function updateOneMinTimerUI() {
      const label = document.getElementById('oneMinTimerLabel');
      const resetBtn = document.getElementById('oneMinResetBtn');
      const btn = document.getElementById('oneMinTimerBtn');
      if (oneMinRemaining === 60 && !oneMinInterval) {
        label.textContent = '1분 타이머 시작';
        resetBtn.classList.add('hidden');
        btn.classList.remove('bg-amber-50', 'border-amber-300', 'text-amber-800');
      } else if (oneMinRemaining === 0) {
        label.textContent = '1분 완료! 이제 읽기 시작';
        resetBtn.classList.remove('hidden');
        btn.classList.add('bg-amber-50', 'border-amber-300', 'text-amber-800');
      } else {
        label.textContent = oneMinInterval ? `남은 시간 ${oneMinRemaining}초 (일시정지)` : `남은 시간 ${oneMinRemaining}초 (계속)`;
        resetBtn.classList.remove('hidden');
      }
    }

    function toggleOneMinTimer() {
      if (oneMinRemaining === 0) {
        resetOneMinTimer();
      }
      if (oneMinInterval) {
        clearInterval(oneMinInterval);
        oneMinInterval = null;
      } else {
        oneMinInterval = setInterval(() => {
          oneMinRemaining--;
          if (oneMinRemaining <= 0) {
            oneMinRemaining = 0;
            clearInterval(oneMinInterval);
            oneMinInterval = null;
            showToast('1분이 지났습니다! 이제 본격적으로 글을 읽어보세요.');
          }
          updateOneMinTimerUI();
        }, 1000);
      }
      updateOneMinTimerUI();
    }

    function resetOneMinTimer() {
      clearInterval(oneMinInterval);
      oneMinInterval = null;
      oneMinRemaining = 60;
      updateOneMinTimerUI();
    }

    // ==================== STEP 2: PARAGRAPH TAGGING & SENTENCE HIGHLIGHTER ====================
    function setStep2Mode(mode) {
      state.step2Mode = mode;
      const tagBtn = document.getElementById('modeTagBtn');
      const hlBtn = document.getElementById('modeHighlightBtn');
      const tagToolbar = document.getElementById('tagModeToolbar');
      const hlToolbar = document.getElementById('highlightModeToolbar');
      const subtitle = document.getElementById('step2Subtitle');
      const aiTitle = document.getElementById('aiFeedbackTitle');
      const aiDesc = document.getElementById('aiFeedbackDesc');
      const aiBtnText = document.getElementById('aiFeedbackBtnText');

      if (mode === 'tag') {
        tagBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-slateAccent text-white shadow-sm';
        hlBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition text-mutedText hover:text-ink';
        tagToolbar.classList.remove('hidden');
        hlToolbar.classList.add('hidden');
        subtitle.textContent = '세부 내용을 외우기보다, 각 문단이 글 전체에서 어떤 기능을 하는지 태그를 달아보세요.';
        aiTitle.innerHTML = '<span>🎯 AI 문단 태깅 정밀 피드백</span>';
        aiDesc.textContent = '내가 고른 문단 역할이 글의 논리 구조에 맞는지 AI에게 점검받아 보세요.';
        aiBtnText.textContent = 'AI 문단 태깅 피드백 받기';
        if (state.aiFeedback) {
          renderAiFeedback();
          document.getElementById('aiFeedbackResults').classList.remove('hidden');
        } else {
          document.getElementById('aiFeedbackResults').classList.add('hidden');
        }
      } else {
        hlBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-slateAccent text-white shadow-sm';
        tagBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold transition text-mutedText hover:text-ink';
        hlToolbar.classList.remove('hidden');
        tagToolbar.classList.add('hidden');
        subtitle.textContent = '공무원 국어 비문학 훈련: 문장을 클릭해 핵심 주장 형광펜과 전환(△)을 표시해 보세요.';
        aiTitle.innerHTML = '<span>🖍️ AI 형광펜 정밀 피드백</span>';
        aiDesc.textContent = '내가 칠한 핵심 문장이 진짜 주장인지, 사례나 배경에 낚이지 않았는지 AI가 짚어드립니다.';
        aiBtnText.textContent = 'AI 형광펜 피드백 받기';
        if (state.aiHighlightFeedback) {
          renderAiHighlightFeedback();
          document.getElementById('aiFeedbackResults').classList.remove('hidden');
        } else {
          document.getElementById('aiFeedbackResults').classList.add('hidden');
        }
      }
      document.getElementById('aiFeedbackError').classList.add('hidden');
      renderParagraphs();
    }

    function setHighlightTool(tool) {
      state.highlightTool = tool;
      const claimBtn = document.getElementById('toolClaimBtn');
      const pivotBtn = document.getElementById('toolPivotBtn');
      const eraserBtn = document.getElementById('toolEraserBtn');

      claimBtn.className = tool === 'claim'
        ? 'text-xs font-semibold px-3 py-2 rounded-lg border transition bg-yellow-200 border-yellow-400 text-ink shadow-sm ring-2 ring-yellow-400/50'
        : 'text-xs font-semibold px-3 py-2 rounded-lg border transition bg-white border-yellow-300 text-ink hover:bg-yellow-50';

      pivotBtn.className = tool === 'pivot'
        ? 'text-xs font-semibold px-3 py-2 rounded-lg border transition bg-amber-200 border-amber-400 text-amber-950 shadow-sm ring-2 ring-amber-400/50'
        : 'text-xs font-semibold px-3 py-2 rounded-lg border transition bg-white border-amber-200 text-amber-800 hover:bg-amber-50';

      eraserBtn.className = tool === 'eraser'
        ? 'text-xs font-semibold px-3 py-2 rounded-lg border transition bg-ink border-ink text-white shadow-sm'
        : 'text-xs font-semibold px-3 py-2 rounded-lg border transition bg-white border-borderWarm text-mutedText hover:text-ink hover:bg-slate-50';
    }

    function toggleSentenceMark(paragraphId, sentenceIndex) {
      const p = state.paragraphs.find(item => item.id === paragraphId);
      if (!p || !p.sentences || !p.sentences[sentenceIndex]) return;
      const s = p.sentences[sentenceIndex];
      if (state.highlightTool === 'claim') {
        s.claim = !s.claim;
      } else if (state.highlightTool === 'pivot') {
        s.pivot = !s.pivot;
      } else if (state.highlightTool === 'eraser') {
        s.claim = false;
        s.pivot = false;
      }
      renderParagraphs();
    }

    function clearAllHighlights() {
      state.paragraphs.forEach(p => {
        (p.sentences || []).forEach(s => {
          s.claim = false;
          s.pivot = false;
        });
      });
      renderParagraphs();
      showToast('모든 형광펜과 전환(△) 표시를 지웠습니다.');
    }

    function updateHighlightSummary() {
      let claimCount = 0;
      let pivotCount = 0;
      const overmarkedParagraphs = [];
      const skeletonItems = [];

      state.paragraphs.forEach((p, pIdx) => {
        let pClaims = 0;
        (p.sentences || []).forEach(s => {
          if (s.claim) { claimCount++; pClaims++; }
          if (s.pivot) pivotCount++;
          if (s.claim || s.pivot) {
            skeletonItems.push({ pNum: pIdx + 1, text: s.text, claim: s.claim, pivot: s.pivot });
          }
        });
        if (pClaims >= 2) overmarkedParagraphs.push(pIdx + 1);
      });

      document.getElementById('hlClaimCount').textContent = claimCount;
      document.getElementById('hlPivotCount').textContent = pivotCount;

      const warnBox = document.getElementById('hlWarningBox');
      if (overmarkedParagraphs.length > 0) {
        warnBox.classList.remove('hidden');
        warnBox.innerHTML = `💡 <strong>${overmarkedParagraphs.map(n => `${n}문단`).join(', ')}</strong>에 핵심 주장 형광펜이 2문장 이상 칠해졌습니다. 문단당 딱 1문장만 남겨보는 연습을 해보세요!`;
      } else {
        warnBox.classList.add('hidden');
      }

      const skelWrap = document.getElementById('hlSkeletonWrap');
      const skelList = document.getElementById('hlSkeletonList');
      if (skeletonItems.length === 0) {
        skelWrap.classList.add('hidden');
      } else {
        skelWrap.classList.remove('hidden');
        skelList.innerHTML = skeletonItems.map(item => `
          <div class="flex items-start gap-2 leading-relaxed">
            <span class="text-[11px] font-bold text-mutedText bg-paper px-1.5 py-0.5 rounded border border-borderWarm shrink-0 mt-0.5">${item.pNum}문단</span>
            <p class="flex-1">
              ${item.pivot ? `<span class="inline-block font-bold text-amber-700 mr-1">△</span>` : ''}
              <span class="${item.claim ? 'bg-yellow-200/80 px-1 rounded' : ''}">${escapeHtml(item.text)}</span>
            </p>
          </div>
        `).join('');
      }
    }

    function toggleParagraphTag(id, tagKey) {
      const p = state.paragraphs.find(item => item.id === id);
      if (!p) return;
      p.tag = p.tag === tagKey ? null : tagKey;
      renderParagraphs();
    }

    function addManualParagraph() {
      const input = document.getElementById('manualNoteInput');
      const text = input.value.trim();
      if (!text) return;
      state.paragraphs.push({
        id: Date.now(),
        text,
        tag: null,
        sentences: splitIntoSentences(text)
      });
      input.value = '';
      renderParagraphs();
    }

    function removeParagraph(id) {
      state.paragraphs = state.paragraphs.filter(p => p.id !== id);
      renderParagraphs();
    }

    function setTagFilter(filterKey) {
      state.activeFilter = filterKey;
      renderParagraphs();
    }

    function quickAddTermFromParagraph() {
      const selection = window.getSelection().toString().trim();
      if (selection && selection.length <= 40) {
        addVocabRow(selection);
        showToast(`"${selection}" 용어를 4단계 노트에 추가했습니다.`);
      } else {
        addVocabRow('');
        showToast('4단계 용어 노트에 새 항목을 추가했습니다.');
      }
      document.getElementById('vocabList').scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    function renderParagraphs() {
      const container = document.getElementById('paragraphsContainer');

      // Update counts
      const counts = { all: state.paragraphs.length, claim: 0, evidence: 0, counter: 0, background: 0 };
      state.paragraphs.forEach(p => {
        if (p.tag && counts[p.tag] !== undefined) counts[p.tag]++;
      });

      Object.keys(counts).forEach(k => {
        const el = document.getElementById(`count-${k}`);
        if (el) el.textContent = counts[k];
      });

      // Update filter button styles
      ['all', 'claim', 'evidence', 'counter', 'background'].forEach(k => {
        const btn = document.getElementById(`filter-${k}`);
        if (!btn) return;
        if (state.activeFilter === k) {
          btn.classList.add('ring-2', 'ring-offset-1', 'ring-slateAccent/50');
        } else {
          btn.classList.remove('ring-2', 'ring-offset-1', 'ring-slateAccent/50');
        }
      });

      // Update structural flow
      const flowEl = document.getElementById('structuralFlow');
      const tagged = state.paragraphs.filter(p => p.tag);
      if (tagged.length === 0) {
        flowEl.innerHTML = `<span class="italic text-mutedText">문단에 역할을 표시하면 논리 흐름이 여기에 나타납니다.</span>`;
      } else {
        flowEl.innerHTML = tagged.map((p, i) => {
          const meta = TAG_META[p.tag];
          const arrow = i < tagged.length - 1 ? `<span class="text-slate-300">→</span>` : '';
          return `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-md border text-[11px] font-semibold shrink-0 ${meta.badgeClass}">${meta.label}</span>${arrow}`;
        }).join('');
      }

      // Render real-time tag distribution & 1st-pass self-check
      renderDistributionAndSelfCheck(counts, tagged.length);
      updateHighlightSummary();

      // Render paragraphs
      const filtered = (state.step2Mode === 'highlight' || state.activeFilter === 'all')
        ? state.paragraphs
        : state.paragraphs.filter(p => p.tag === state.activeFilter);

      if (state.paragraphs.length === 0) {
        container.innerHTML = `
          <div class="text-center py-8 px-4 rounded-xl border border-dashed border-borderWarm bg-paper/40">
            <p class="text-sm font-medium text-mutedText">아직 불러온 지문이나 기사가 없습니다.</p>
            <p class="text-xs text-slate-400 mt-1">위에서 [📷 사진 찍기 / 업로드]를 누르거나 샘플 지문을 불러와 보세요.</p>
          </div>
        `;
        return;
      }

      if (filtered.length === 0) {
        container.innerHTML = `
          <div class="text-center py-6 px-4 rounded-xl bg-paper/50 text-xs text-mutedText">
            선택한 역할 태그가 지정된 문단이 아직 없습니다.
          </div>
        `;
        return;
      }

      if (state.step2Mode === 'highlight') {
        container.innerHTML = filtered.map((p) => {
          const originalIndex = state.paragraphs.findIndex(item => item.id === p.id) + 1;
          if (!p.sentences || p.sentences.length === 0) {
            p.sentences = splitIntoSentences(p.text);
          }
          const claimCnt = p.sentences.filter(s => s.claim).length;
          const pivotCnt = p.sentences.filter(s => s.pivot).length;

          return `
            <div class="rounded-xl border border-borderWarm bg-white p-4 sm:p-5 transition hover:shadow-sm">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
                <div class="flex items-center gap-2">
                  <span class="text-xs font-bold text-mutedText bg-paper px-2 py-0.5 rounded-md border border-borderWarm/70">문단 ${originalIndex}</span>
                  ${claimCnt > 0 ? `<span class="text-[11px] font-semibold px-2 py-0.5 rounded-md border bg-yellow-100 text-yellow-900 border-yellow-300">🖍️ 핵심 ${claimCnt}</span>` : ''}
                  ${pivotCnt > 0 ? `<span class="text-[11px] font-semibold px-2 py-0.5 rounded-md border bg-amber-50 text-amber-800 border-amber-200">△ 전환 ${pivotCnt}</span>` : ''}
                </div>
                <div class="flex items-center gap-1.5">
                  <button type="button" onclick="quickAddTermFromParagraph()" class="text-[11px] font-medium text-mutedText hover:text-slateAccent bg-paper hover:bg-slateAccent/10 px-2 py-1 rounded-md transition" title="드래그한 단어를 용어 노트에 추가">
                    + 용어
                  </button>
                  <button type="button" onclick="removeParagraph(${p.id})" class="text-xs text-slate-300 hover:text-red-500 px-1 transition" title="문단 삭제">
                    ✕
                  </button>
                </div>
              </div>
              <p class="text-sm sm:text-[15px] leading-loose text-ink">
                ${p.sentences.map((s, sIdx) => {
                  const hlClass = (s.claim && s.pivot) ? 'hl-both' : s.claim ? 'hl-claim' : s.pivot ? 'hl-pivot' : '';
                  const pivotMark = s.pivot ? '<span class="font-bold text-amber-700 mr-0.5">△</span>' : '';
                  return `<span onclick="toggleSentenceMark(${p.id}, ${sIdx})" class="sentence-chip ${hlClass}" title="클릭해서 형광펜/전환 표시">${pivotMark}${escapeHtml(s.text)}</span>`;
                }).join(' ')}
              </p>
            </div>
          `;
        }).join('');
        return;
      }

      container.innerHTML = filtered.map((p) => {
        const originalIndex = state.paragraphs.findIndex(item => item.id === p.id) + 1;
        const activeMeta = p.tag ? TAG_META[p.tag] : null;
        return `
          <div class="rounded-xl border border-borderWarm bg-white p-4 sm:p-5 transition hover:shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
              <div class="flex items-center gap-2">
                <span class="text-xs font-bold text-mutedText bg-paper px-2 py-0.5 rounded-md border border-borderWarm/70">문단 ${originalIndex}</span>
                ${activeMeta ? `<span class="text-[11px] font-semibold px-2 py-0.5 rounded-md border ${activeMeta.badgeClass}">${activeMeta.label}</span>` : ''}
              </div>
              <div class="flex items-center gap-1.5">
                <button type="button" onclick="quickAddTermFromParagraph()" class="text-[11px] font-medium text-mutedText hover:text-slateAccent bg-paper hover:bg-slateAccent/10 px-2 py-1 rounded-md transition" title="드래그한 단어를 용어 노트에 추가">
                  + 용어
                </button>
                <button type="button" onclick="removeParagraph(${p.id})" class="text-xs text-slate-300 hover:text-red-500 px-1 transition" title="문단 삭제">
                  ✕
                </button>
              </div>
            </div>
            <p class="text-sm sm:text-[15px] leading-relaxed text-ink mb-3.5">${escapeHtml(p.text)}</p>
            <div class="flex flex-wrap items-center gap-1.5">
              ${Object.entries(TAG_META).map(([key, meta]) => {
                const isSelected = p.tag === key;
                const cls = isSelected ? meta.activeClass : `bg-paper/70 hover:bg-paper text-mutedText border-borderWarm`;
                return `
                  <button type="button" onclick="toggleParagraphTag(${p.id}, '${key}')" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg border transition ${cls}">
                    ${meta.label}
                  </button>
                `;
              }).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    function renderDistributionAndSelfCheck(counts, taggedCount) {
      const distWrap = document.getElementById('tagDistributionWrap');
      const distSummary = document.getElementById('tagDistributionSummary');
      const distBar = document.getElementById('tagDistributionBar');
      const distLegend = document.getElementById('tagDistributionLegend');
      const hintsWrap = document.getElementById('selfCheckHintsWrap');
      const hintsList = document.getElementById('selfCheckHintsList');

      if (!distWrap || !hintsWrap) return;

      if (taggedCount === 0) {
        distWrap.classList.add('hidden');
        hintsWrap.classList.add('hidden');
        return;
      }

      distWrap.classList.remove('hidden');
      distSummary.textContent = `${taggedCount}/${state.paragraphs.length} 문단 태깅됨`;

      const keys = ['claim', 'evidence', 'counter', 'background'];
      distBar.innerHTML = keys.map(k => {
        const pct = (counts[k] / taggedCount) * 100;
        if (pct <= 0) return '';
        return `<div class="${TAG_META[k].dot} h-full transition-all duration-300" style="width: ${pct}%" title="${TAG_META[k].label} ${Math.round(pct)}%"></div>`;
      }).join('');

      distLegend.innerHTML = keys.map(k => {
        const pct = Math.round((counts[k] / taggedCount) * 100);
        return `
          <span class="inline-flex items-center gap-1">
            <span class="w-2 h-2 rounded-full ${TAG_META[k].dot}"></span>
            <span>${TAG_META[k].label} ${pct}%</span>
          </span>
        `;
      }).join('');

      // 1st-Pass Self-Check Hints
      const hints = [];
      if (taggedCount >= 3 && (counts.background / taggedCount) > 0.6) {
        hints.push(`배경/설명 비중이 ${Math.round((counts.background / taggedCount) * 100)}%로 높습니다. 필자의 평가나 주장이 담긴 문단이 배경으로 묶이지 않았는지 확인해 보세요.`);
      }

      const dataLikeRegex = /(\d+%|\d+(,\d+)*\s*(억|조|만|천|달러|원|명|건)|보고서|조사|연구|실제로)/;
      const missedEvidence = [];
      const pivotRegex = /^(하지만|그러나|반면|물론|그런데|다만)/;
      const missedCounter = [];

      state.paragraphs.forEach((p, idx) => {
        if (!p.tag) return;
        if (p.tag !== 'evidence' && dataLikeRegex.test(p.text)) {
          missedEvidence.push(idx + 1);
        }
        if (p.tag !== 'counter' && pivotRegex.test(p.text.trim())) {
          missedCounter.push(idx + 1);
        }
      });

      if (missedEvidence.length > 0) {
        hints.push(`${missedEvidence.slice(0, 4).map(n => `${n}문단`).join(', ')}에 구체적 수치나 사례 표현이 보입니다. '사례/데이터'가 더 어울리지 않는지 확인해 보세요.`);
      }
      if (missedCounter.length > 0) {
        hints.push(`${missedCounter.slice(0, 4).map(n => `${n}문단`).join(', ')}이 역접/전환 표현으로 시작합니다. '반론/전환' 역할인지 다시 살펴보세요.`);
      }

      if (hints.length > 0) {
        hintsWrap.classList.remove('hidden');
        hintsList.innerHTML = hints.map(h => `<li>${escapeHtml(h)}</li>`).join('');
      } else {
        hintsWrap.classList.add('hidden');
      }
    }

    // ==================== GEMINI API HELPER ====================
    async function fetchGeminiWithRetry(payload, maxRetries = 3) {
      const apiKey = '';
      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

      let lastError = null;
      for (let attempt = 0; attempt < maxRetries; attempt++) {
        try {
          const response = await fetch(url, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            const errBody = await response.text().catch(() => '');
            throw new Error(`API 요청 실패 (HTTP ${response.status})${errBody ? `: ${errBody.slice(0, 120)}` : ''}`);
          }

          return await response.json();
        } catch (err) {
          lastError = err;
          if (attempt < maxRetries - 1) {
            await new Promise(resolve => setTimeout(resolve, 1000 * Math.pow(2, attempt)));
          }
        }
      }
      throw lastError || new Error('AI 서버와 통신하지 못했습니다.');
    }

    async function requestAiFeedback() {
      if (state.step2Mode === 'highlight') {
        await requestAiHighlightFeedback();
      } else {
        await requestAiTaggingFeedback();
      }
    }

    async function requestAiHighlightFeedback() {
      if (state.paragraphs.length === 0) {
        showToast('먼저 지문을 불러와 주세요.');
        return;
      }

      const hasAnyMark = state.paragraphs.some(p => (p.sentences || []).some(s => s.claim || s.pivot));
      if (!hasAnyMark) {
        showToast('먼저 최소 1개 이상의 문장에 형광펜이나 전환(△)을 표시해 주세요.');
        return;
      }

      const btn = document.getElementById('aiFeedbackBtn');
      const loadingEl = document.getElementById('aiFeedbackLoading');
      const errorEl = document.getElementById('aiFeedbackError');
      const errorTextEl = document.getElementById('aiFeedbackErrorText');
      const resultsEl = document.getElementById('aiFeedbackResults');

      state.aiLoading = true;
      btn.disabled = true;
      loadingEl.classList.remove('hidden');
      errorEl.classList.add('hidden');
      resultsEl.classList.add('hidden');

      const title = document.getElementById('articleTitle').value.trim() || '제목 없는 지문';
      const systemPrompt = `당신은 공무원 국어 비문학 독해를 지도하는 일타 강사입니다.
사용자가 지문의 각 문단에서 '핵심 주장(형광펜)'과 '전환/반론(△)' 문장을 직접 표시했습니다.
문단당 핵심 주장 형광펜은 1문장 이하로 고르는 것이 원칙이며, 단순 배경이나 구체적 사례/데이터만 있는 문단은 핵심 주장을 칠하지 않는 것이 좋습니다.

규칙:
1. overallScore는 0~100 사이의 정수로 핵심 파악 정확도를 채점합니다.
2. overallComment는 사용자의 형광펜 습관(핵심을 잘 짚었는지, 사례나 배경에 낚였는지, 너무 많이 칠했는지 등)을 2~3문장으로 명쾌하게 피드백합니다.
3. paragraphReviews에는 모든 문단(1부터 시작)에 대해 평가합니다.
   - status: 'good'(정확함), 'missed'(핵심 주장이나 전환을 놓침), 'overmarked'(한 문단에 너무 많이 칠함), 'wrong_target'(사례·배경 등 핵심이 아닌 문장에 칠함) 중 하나.
   - recommendedClaimSentenceIndex: 해당 문단에서 가장 추천하는 핵심 주장 문장의 0-based 인덱스. 단순 사례/배경 문단이라 칠할 필요가 없으면 -1.
   - recommendedPivotSentenceIndex: 전환/반론 표지가 있는 문장의 0-based 인덱스. 없으면 -1.
   - reason: 왜 그렇게 판단하는지 1~2문장으로 명확하게 설명합니다.`;

      const formattedParagraphs = state.paragraphs.map((p, pIdx) => {
        const sLines = (p.sentences || []).map((s, sIdx) => {
          const marks = [];
          if (s.claim) marks.push('🖍️핵심형광펜');
          if (s.pivot) marks.push('△전환');
          const markStr = marks.length ? ` [사용자 표시: ${marks.join(', ')}]` : '';
          return `  (${sIdx}) ${s.text}${markStr}`;
        }).join('\n');
        return `[문단 ${pIdx + 1}]\n${sLines}`;
      }).join('\n\n');

      const payload = {
        contents: [{ role: 'user', parts: [{ text: `[지문 제목] ${title}\n\n${formattedParagraphs}` }] }],
        systemInstruction: { parts: [{ text: systemPrompt }] },
        generationConfig: {
          responseMimeType: 'application/json',
          responseSchema: {
            type: 'OBJECT',
            properties: {
              overallScore: { type: 'INTEGER' },
              overallComment: { type: 'STRING' },
              paragraphReviews: {
                type: 'ARRAY',
                items: {
                  type: 'OBJECT',
                  properties: {
                    paragraphIndex: { type: 'INTEGER' },
                    status: { type: 'STRING', enum: ['good', 'missed', 'overmarked', 'wrong_target'] },
                    recommendedClaimSentenceIndex: { type: 'INTEGER' },
                    recommendedPivotSentenceIndex: { type: 'INTEGER' },
                    reason: { type: 'STRING' }
                  },
                  required: ['paragraphIndex', 'status', 'recommendedClaimSentenceIndex', 'recommendedPivotSentenceIndex', 'reason']
                }
              }
            },
            required: ['overallScore', 'overallComment', 'paragraphReviews']
          }
        }
      };

      try {
        const result = await fetchGeminiWithRetry(payload);
        const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (!text) throw new Error('AI 응답에서 피드백 데이터를 찾을 수 없습니다.');

        state.aiHighlightFeedback = JSON.parse(text);
        renderAiHighlightFeedback();
        resultsEl.classList.remove('hidden');
        showToast('AI 형광펜 피드백이 도착했습니다!');
      } catch (err) {
        errorTextEl.textContent = err.message || '네트워크 상태를 확인한 뒤 잠시 후 다시 시도해 주세요.';
        errorEl.classList.remove('hidden');
      } finally {
        state.aiLoading = false;
        btn.disabled = false;
        loadingEl.classList.add('hidden');
      }
    }

    function applyRecommendedHighlight(paragraphIndex, claimIdx, pivotIdx) {
      const p = state.paragraphs[paragraphIndex - 1];
      if (!p || !p.sentences) return;
      p.sentences.forEach((s, idx) => {
        s.claim = idx === claimIdx;
        s.pivot = idx === pivotIdx;
      });
      if (state.aiHighlightFeedback?.paragraphReviews) {
        const rev = state.aiHighlightFeedback.paragraphReviews.find(r => r.paragraphIndex === paragraphIndex);
        if (rev) {
          rev.status = 'good';
          rev.appliedByUser = true;
        }
      }
      renderParagraphs();
      renderAiHighlightFeedback();
      showToast(`${paragraphIndex}문단에 추천 형광펜을 적용했습니다.`);
    }

    function renderAiHighlightFeedback() {
      const container = document.getElementById('aiFeedbackResults');
      const data = state.aiHighlightFeedback;
      if (!data) {
        container.classList.add('hidden');
        return;
      }

      const statusMeta = {
        good: { label: '정확함 ✅', cls: 'text-emerald-700 bg-emerald-50 border-emerald-200', card: 'border-emerald-200/80 bg-white' },
        missed: { label: '핵심 놓침 🔍', cls: 'text-amber-800 bg-amber-100/80 border-amber-200', card: 'border-amber-200 bg-amber-50/30' },
        overmarked: { label: '과다 표시 ✂️', cls: 'text-amber-800 bg-amber-100/80 border-amber-200', card: 'border-amber-200 bg-amber-50/30' },
        wrong_target: { label: '초점 어긋남 🔄', cls: 'text-red-700 bg-red-50 border-red-200', card: 'border-red-200/80 bg-red-50/20' }
      };

      const scoreColor = data.overallScore >= 80 ? 'text-emerald-700 bg-emerald-50 border-emerald-200'
        : data.overallScore >= 60 ? 'text-blue-700 bg-blue-50 border-blue-200'
        : 'text-amber-800 bg-amber-50 border-amber-200';

      container.innerHTML = `
        <div class="rounded-2xl border border-slateAccent/25 bg-slateAccent/[0.03] p-4 sm:p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs font-bold uppercase tracking-wider text-slateAccent">🖍️ 형광펜 독해 정밀 분석</span>
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full border text-xs sm:text-sm font-bold ${scoreColor}">
              핵심 포착 ${escapeHtml(data.overallScore)}점
            </span>
          </div>
          <p class="text-xs sm:text-sm leading-relaxed text-ink">${escapeHtml(data.overallComment)}</p>
        </div>

        <div class="space-y-2.5">
          ${(data.paragraphReviews || []).map(rev => {
            const meta = statusMeta[rev.status] || statusMeta.good;
            const p = state.paragraphs[rev.paragraphIndex - 1];
            const recClaimText = p?.sentences?.[rev.recommendedClaimSentenceIndex]?.text;
            const recPivotText = p?.sentences?.[rev.recommendedPivotSentenceIndex]?.text;

            return `
              <div class="rounded-xl border ${meta.card} p-3.5 sm:p-4 space-y-2.5">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <div class="flex flex-wrap items-center gap-2">
                    <span class="text-xs font-bold text-ink bg-paper px-2 py-0.5 rounded-md border border-borderWarm">문단 ${rev.paragraphIndex}</span>
                    <span class="text-xs font-semibold px-2 py-0.5 rounded-md border ${meta.cls}">
                      ${rev.appliedByUser ? '적용 완료 ✅' : meta.label}
                    </span>
                  </div>
                  ${rev.status !== 'good' ? `
                    <button type="button" onclick="applyRecommendedHighlight(${rev.paragraphIndex}, ${rev.recommendedClaimSentenceIndex}, ${rev.recommendedPivotSentenceIndex})" class="text-xs font-semibold text-white bg-slateAccent hover:bg-slateAccentHover px-3 py-1.5 rounded-lg shadow-sm transition">
                      추천 형광펜 적용
                    </button>
                  ` : ''}
                </div>
                <p class="text-xs sm:text-sm leading-relaxed text-ink/90">${escapeHtml(rev.reason)}</p>
                ${(recClaimText || recPivotText) ? `
                  <div class="text-xs bg-paper/80 rounded-lg p-2.5 border border-borderWarm/80 space-y-1">
                    ${recPivotText ? `<p><span class="font-bold text-amber-700">추천 전환(△):</span> ${escapeHtml(recPivotText)}</p>` : ''}
                    ${recClaimText ? `<p><span class="font-bold text-yellow-800 bg-yellow-200/70 px-1 rounded">추천 핵심 주장:</span> ${escapeHtml(recClaimText)}</p>` : ''}
                  </div>
                ` : `<p class="text-[11px] text-mutedText">💡 이 문단은 배경·사례 중심이므로 형광펜 없이 가볍게 넘어가도 좋습니다.</p>`}
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    async function requestAiTaggingFeedback() {
      const taggedParagraphs = state.paragraphs
        .map((p, idx) => ({ index: idx + 1, id: p.id, text: p.text, tag: p.tag }))
        .filter(p => p.tag);

      if (taggedParagraphs.length === 0) {
        showToast('먼저 최소 1개 이상의 문단에 역할 태그를 달아주세요.');
        return;
      }

      const btn = document.getElementById('aiFeedbackBtn');
      const loadingEl = document.getElementById('aiFeedbackLoading');
      const errorEl = document.getElementById('aiFeedbackError');
      const errorTextEl = document.getElementById('aiFeedbackErrorText');
      const resultsEl = document.getElementById('aiFeedbackResults');

      state.aiLoading = true;
      btn.disabled = true;
      loadingEl.classList.remove('hidden');
      errorEl.classList.add('hidden');
      resultsEl.classList.add('hidden');

      const title = document.getElementById('articleTitle').value.trim() || '제목 없는 기사';
      const s1 = document.getElementById('summary1').value.trim();
      const noCounter = document.getElementById('noCounterCheckbox').checked;
      const s2 = noCounter ? '' : document.getElementById('summary2').value.trim();
      const s3 = document.getElementById('summary3').value.trim();
      const s4 = document.getElementById('summary4').value.trim();
      const question = document.getElementById('criticalQuestion').value.trim();

      const systemPrompt = `당신은 한국어 비문학·경제·테크 기사 정독을 지도하는 전문 독해 코치입니다.
사용자가 기사의 각 문단에 부여한 역할 태그(claim: 핵심 주장, evidence: 사례/데이터, counter: 반론/전환, background: 배경/설명)가 글의 논리 구조상 적절한지 정밀하게 평가해 주세요.

평가 기준:
- claim(핵심 주장): 필자의 핵심 논지, 결론, 문제 제기, 강한 평가가 담긴 문단.
- evidence(사례/데이터): 주장을 뒷받침하는 구체적 기업 사례, 수치, 통계, 연구 결과.
- counter(반론/전환): 앞의 내용에 대한 반론, 한계 지적, 관점이나 흐름의 전환.
- background(배경/설명): 독자의 이해를 돕는 상황 설명, 역사적 맥락, 개념 정의.

규칙:
1. overallScore는 0~100 사이의 정수로 태깅 일치도를 평가합니다.
2. overallComment는 사용자의 전반적인 태깅 경향(예: 배경/설명 비중이 지나치게 높은지, 핵심 주장을 잘 짚었는지 등)을 2~3문장으로 친절하고 구체적으로 작성합니다.
3. paragraphFeedbacks에는 사용자가 태깅한 모든 문단에 대해 평가합니다. 적절하면 isAppropriate: true, 다른 태그가 더 적합하면 isAppropriate: false로 하고 recommendedTag를 제시하며 reason에 1~2문장으로 명확한 이유를 설명합니다.
4. 사용자가 4단계 논리 구조 요약(배경-전환-근거-주장)이나 나만의 질문을 작성했다면 bonusFeedback에 짧은 칭찬과 보완점을 2~3문장으로 작성하고, 작성하지 않았다면 빈 문자열("")을 반환합니다.`;

      const userContentParts = [
        `[기사 제목] ${title}`,
        `\n[문단별 본문 및 사용자 선택 태그]`,
        ...taggedParagraphs.map(p => `- 문단 ${p.index} (사용자 선택: ${p.tag} / ${TAG_META[p.tag].label}): ${p.text}`)
      ];

      if (s1 || s2 || s3 || s4) {
        const summaryLines = [`\n[사용자의 4단계 논리 구조 요약]`];
        summaryLines.push(`1) 배경: ${s1 || '-'}`);
        if (s2) summaryLines.push(`2) 전환: ${s2}`);
        summaryLines.push(`3) 근거: ${s3 || '-'}`);
        summaryLines.push(`4) 주장: ${s4 || '-'}`);
        userContentParts.push(summaryLines.join('\n'));
      }
      if (question) {
        userContentParts.push(`\n[사용자의 나만의 질문]\n${question}`);
      }

      const payload = {
        contents: [{ role: 'user', parts: [{ text: userContentParts.join('\n') }] }],
        systemInstruction: { parts: [{ text: systemPrompt }] },
        generationConfig: {
          responseMimeType: 'application/json',
          responseSchema: {
            type: 'OBJECT',
            properties: {
              overallScore: { type: 'INTEGER' },
              overallComment: { type: 'STRING' },
              paragraphFeedbacks: {
                type: 'ARRAY',
                items: {
                  type: 'OBJECT',
                  properties: {
                    paragraphIndex: { type: 'INTEGER' },
                    isAppropriate: { type: 'BOOLEAN' },
                    userTag: { type: 'STRING', enum: ['claim', 'evidence', 'counter', 'background'] },
                    recommendedTag: { type: 'STRING', enum: ['claim', 'evidence', 'counter', 'background'] },
                    reason: { type: 'STRING' }
                  },
                  required: ['paragraphIndex', 'isAppropriate', 'userTag', 'recommendedTag', 'reason']
                }
              },
              bonusFeedback: { type: 'STRING' }
            },
            required: ['overallScore', 'overallComment', 'paragraphFeedbacks', 'bonusFeedback']
          }
        }
      };

      try {
        const result = await fetchGeminiWithRetry(payload);
        const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (!text) throw new Error('AI 응답에서 피드백 데이터를 찾을 수 없습니다.');

        const parsed = JSON.parse(text);
        state.aiFeedback = parsed;
        state.aiFeedbackFilter = 'all';
        renderAiFeedback();
        resultsEl.classList.remove('hidden');
        showToast('AI 문단 태깅 피드백이 도착했습니다!');
      } catch (err) {
        errorTextEl.textContent = err.message || '네트워크 상태를 확인한 뒤 잠시 후 다시 시도해 주세요.';
        errorEl.classList.remove('hidden');
      } finally {
        state.aiLoading = false;
        btn.disabled = false;
        loadingEl.classList.add('hidden');
      }
    }

    function setAiFeedbackFilter(filterKey) {
      state.aiFeedbackFilter = filterKey;
      renderAiFeedback();
    }

    function applyRecommendedTag(paragraphIndex, recommendedTag) {
      const target = state.paragraphs[paragraphIndex - 1];
      if (!target || !TAG_META[recommendedTag]) return;
      target.tag = recommendedTag;

      // Update feedback item to reflect applied state
      if (state.aiFeedback && Array.isArray(state.aiFeedback.paragraphFeedbacks)) {
        const fb = state.aiFeedback.paragraphFeedbacks.find(item => item.paragraphIndex === paragraphIndex);
        if (fb) {
          fb.userTag = recommendedTag;
          fb.isAppropriate = true;
          fb.appliedByUser = true;
        }
      }

      renderParagraphs();
      renderAiFeedback();
      showToast(`문단 ${paragraphIndex}의 태그를 '${TAG_META[recommendedTag].label}'(으)로 수정했습니다.`);
    }

    function renderAiFeedback() {
      const container = document.getElementById('aiFeedbackResults');
      const data = state.aiFeedback;
      if (!data) {
        container.classList.add('hidden');
        return;
      }

      const items = data.paragraphFeedbacks || [];
      const appropriateCount = items.filter(i => i.isAppropriate).length;
      const reconsiderCount = items.filter(i => !i.isAppropriate).length;

      const filtered = items.filter(i => {
        if (state.aiFeedbackFilter === 'appropriate') return i.isAppropriate;
        if (state.aiFeedbackFilter === 'reconsider') return !i.isAppropriate;
        return true;
      });

      const scoreColor = data.overallScore >= 80 ? 'text-emerald-700 bg-emerald-50 border-emerald-200'
        : data.overallScore >= 60 ? 'text-blue-700 bg-blue-50 border-blue-200'
        : 'text-amber-800 bg-amber-50 border-amber-200';

      container.innerHTML = `
        <!-- Overall Summary Card -->
        <div class="rounded-2xl border border-slateAccent/25 bg-slateAccent/[0.03] p-4 sm:p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <span class="text-xs font-bold uppercase tracking-wider text-slateAccent">종합 분석 리포트</span>
            </div>
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full border text-xs sm:text-sm font-bold ${scoreColor}">
              태깅 일치도 ${escapeHtml(data.overallScore)}점
            </span>
          </div>
          <p class="text-xs sm:text-sm leading-relaxed text-ink">${escapeHtml(data.overallComment)}</p>
        </div>

        <!-- Filter Tabs -->
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" onclick="setAiFeedbackFilter('all')" class="text-xs font-semibold px-3 py-1.5 rounded-lg border transition ${state.aiFeedbackFilter === 'all' ? 'bg-ink text-white border-ink' : 'bg-white text-mutedText border-borderWarm hover:bg-paper'}">
            전체 (${items.length})
          </button>
          <button type="button" onclick="setAiFeedbackFilter('reconsider')" class="text-xs font-semibold px-3 py-1.5 rounded-lg border transition ${state.aiFeedbackFilter === 'reconsider' ? 'bg-amber-500 text-white border-amber-500' : 'bg-white text-amber-700 border-amber-200 hover:bg-amber-50'}">
            재고 추천 🔄 (${reconsiderCount})
          </button>
          <button type="button" onclick="setAiFeedbackFilter('appropriate')" class="text-xs font-semibold px-3 py-1.5 rounded-lg border transition ${state.aiFeedbackFilter === 'appropriate' ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-emerald-700 border-emerald-200 hover:bg-emerald-50'}">
            적절함 ✅ (${appropriateCount})
          </button>
        </div>

        <!-- Paragraph Feedback Cards -->
        <div class="space-y-2.5">
          ${filtered.length === 0 ? `
            <div class="text-center py-6 rounded-xl bg-paper/50 border border-borderWarm text-xs text-mutedText">
              해당 조건에 맞는 문단 피드백이 없습니다.
            </div>
          ` : filtered.map(item => {
            const userMeta = TAG_META[item.userTag] || { label: item.userTag, badgeClass: 'bg-slate-100 text-slate-600 border-slate-200' };
            const recMeta = TAG_META[item.recommendedTag] || { label: item.recommendedTag, badgeClass: 'bg-slate-100 text-slate-600 border-slate-200' };
            const cardBorder = item.isAppropriate ? 'border-emerald-200/80 bg-white' : 'border-amber-200 bg-amber-50/30';

            return `
              <div class="rounded-xl border ${cardBorder} p-3.5 sm:p-4 space-y-2.5">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <div class="flex flex-wrap items-center gap-2">
                    <span class="text-xs font-bold text-ink bg-paper px-2 py-0.5 rounded-md border border-borderWarm">문단 ${item.paragraphIndex}</span>
                    ${item.isAppropriate ? `
                      <span class="text-xs font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-md">
                        ${item.appliedByUser ? '수정 완료 ✅' : '적절함 ✅'}
                      </span>
                      <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md border ${userMeta.badgeClass}">${userMeta.label}</span>
                    ` : `
                      <span class="text-xs font-semibold text-amber-800 bg-amber-100/80 border border-amber-200 px-2 py-0.5 rounded-md">재고 추천 🔄</span>
                      <div class="inline-flex items-center gap-1.5 text-[11px] font-semibold">
                        <span class="px-2 py-0.5 rounded-md border ${userMeta.badgeClass} line-through opacity-75">${userMeta.label}</span>
                        <span class="text-mutedText">→</span>
                        <span class="px-2 py-0.5 rounded-md border ${recMeta.badgeClass}">${recMeta.label}</span>
                      </div>
                    `}
                  </div>

                  ${!item.isAppropriate ? `
                    <button type="button" onclick="applyRecommendedTag(${item.paragraphIndex}, '${item.recommendedTag}')" class="text-xs font-semibold text-white bg-slateAccent hover:bg-slateAccentHover px-3 py-1.5 rounded-lg shadow-sm transition">
                      추천 태그로 바로 수정
                    </button>
                  ` : ''}
                </div>
                <p class="text-xs sm:text-sm leading-relaxed text-ink/90">${escapeHtml(item.reason)}</p>
              </div>
            `;
          }).join('')}
        </div>

        <!-- Bonus Feedback for 4-Stage Summary & Question -->
        ${data.bonusFeedback && data.bonusFeedback.trim() ? `
          <div class="rounded-xl border border-indigo-200/80 bg-indigo-50/50 p-4 space-y-1.5">
            <div class="text-xs font-bold text-indigo-900">✨ 4단계 논리 요약 & 질문 보너스 피드백</div>
            <p class="text-xs sm:text-sm leading-relaxed text-indigo-950/90">${escapeHtml(data.bonusFeedback)}</p>
          </div>
        ` : ''}
      `;
    }

    // ==================== STEP 3: BLIND MODE & 4-STAGE SUMMARY ====================
    function toggleBlindMode() {
      state.blindMode = !state.blindMode;
      const pContainer = document.getElementById('paragraphsContainer');
      const btn = document.getElementById('blindModeToggle');
      const icon = document.getElementById('blindModeIcon');
      const label = document.getElementById('blindModeLabel');
      const badge = document.getElementById('blindBadgeStep2');

      if (state.blindMode) {
        pContainer.classList.remove('blind-clear');
        pContainer.classList.add('blind-blur');
        btn.className = 'inline-flex items-center gap-2 px-3.5 py-2 rounded-xl border border-amber-300 bg-amber-50 hover:bg-amber-100 text-xs sm:text-sm font-semibold text-amber-900 transition';
        icon.textContent = '🙈';
        label.textContent = '기사 가리기 켜짐';
        badge.classList.remove('hidden');
        badge.classList.add('inline-flex');
        showToast('기사를 가렸습니다. 기억을 떠올려 4단계 논리 요약을 작성해 보세요!');
      } else {
        pContainer.classList.remove('blind-blur');
        pContainer.classList.add('blind-clear');
        btn.className = 'inline-flex items-center gap-2 px-3.5 py-2 rounded-xl border border-borderWarm bg-paper hover:bg-slate-200/60 text-xs sm:text-sm font-semibold text-ink transition';
        icon.textContent = '👁️';
        label.textContent = '기사 가리기 모드';
        badge.classList.add('hidden');
        badge.classList.remove('inline-flex');
      }
    }

    function updateCharCount(num) {
      const val = document.getElementById(`summary${num}`).value;
      document.getElementById(`charCount${num}`).textContent = `${val.length}자`;
    }

    function toggleNoCounter() {
      const checked = document.getElementById('noCounterCheckbox').checked;
      const textarea = document.getElementById('summary2');
      textarea.disabled = checked;
      if (checked) {
        textarea.value = '';
        updateCharCount(2);
      }
    }

    // ==================== STEP 4: VOCABULARY & QUESTION ====================
    function addVocabRow(initialTerm = '') {
      state.vocab.push({
        id: Date.now() + Math.random(),
        term: initialTerm,
        guess: '',
        actual: ''
      });
      renderVocab();
    }

    function updateVocabField(id, field, value) {
      const row = state.vocab.find(v => v.id === id);
      if (row) row[field] = value;
    }

    function removeVocabRow(id) {
      state.vocab = state.vocab.filter(v => v.id !== id);
      if (state.vocab.length === 0) {
        state.vocab.push({ id: Date.now(), term: '', guess: '', actual: '' });
      }
      renderVocab();
    }

    function renderVocab() {
      const list = document.getElementById('vocabList');
      list.innerHTML = state.vocab.map((v) => `
        <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-start bg-paper/60 p-3 rounded-xl border border-borderWarm/80">
          <div class="sm:col-span-3">
            <label class="block text-[11px] font-semibold text-mutedText mb-1 sm:hidden">용어</label>
            <input type="text" value="${escapeAttr(v.term)}" oninput="updateVocabField(${v.id}, 'term', this.value)" placeholder="용어 (예: 좌석당 과금)" class="w-full rounded-lg border border-borderWarm bg-white px-2.5 py-2 text-xs sm:text-sm text-ink focus:outline-none focus:ring-2 focus:ring-slateAccent/30" />
          </div>
          <div class="sm:col-span-4">
            <label class="block text-[11px] font-semibold text-mutedText mb-1 sm:hidden">문맥으로 추측한 뜻</label>
            <input type="text" value="${escapeAttr(v.guess)}" oninput="updateVocabField(${v.id}, 'guess', this.value)" placeholder="문맥으로 추측한 뜻" class="w-full rounded-lg border border-borderWarm bg-white px-2.5 py-2 text-xs sm:text-sm text-ink focus:outline-none focus:ring-2 focus:ring-slateAccent/30" />
          </div>
          <div class="sm:col-span-4">
            <label class="block text-[11px] font-semibold text-mutedText mb-1 sm:hidden">나중에 찾아본 실제 뜻</label>
            <input type="text" value="${escapeAttr(v.actual)}" oninput="updateVocabField(${v.id}, 'actual', this.value)" placeholder="나중에 찾아본 실제 뜻" class="w-full rounded-lg border border-borderWarm bg-white px-2.5 py-2 text-xs sm:text-sm text-ink focus:outline-none focus:ring-2 focus:ring-slateAccent/30" />
          </div>
          <div class="sm:col-span-1 flex justify-end sm:justify-center pt-1">
            <button type="button" onclick="removeVocabRow(${v.id})" class="text-xs text-slate-400 hover:text-red-500 p-1.5 rounded-lg transition" title="삭제">
              ✕
            </button>
          </div>
        </div>
      `).join('');
    }

    // ==================== SAVE, COPY, RESET ====================
    function buildSessionObject() {
      const title = document.getElementById('articleTitle').value.trim();
      const url = document.getElementById('articleUrl').value.trim();
      const prediction = document.getElementById('predictionInput').value.trim();
      const noCounter = document.getElementById('noCounterCheckbox').checked;
      const summary = [
        document.getElementById('summary1').value.trim(),
        noCounter ? '' : document.getElementById('summary2').value.trim(),
        document.getElementById('summary3').value.trim(),
        document.getElementById('summary4').value.trim()
      ];
      const question = document.getElementById('criticalQuestion').value.trim();
      const vocab = state.vocab.filter(v => v.term.trim() || v.guess.trim() || v.actual.trim());
      const flow = state.paragraphs.filter(p => p.tag).map(p => TAG_META[p.tag].label);

      return {
        id: Date.now(),
        date: new Date().toLocaleDateString('ko-KR', { year: 'numeric', month: '2-digit', day: '2-digit' }),
        duration: formatTime(swSeconds),
        title: title || '제목 없는 기사',
        url,
        prediction,
        flow,
        summary,
        summaryVersion: 2,
        vocab,
        question
      };
    }

    function formatSessionMarkdown(session) {
      let lines = [];
      lines.push(`# [독해 훈련] ${session.title}`);
      lines.push(`- 날짜: ${session.date}${session.duration && session.duration !== '00:00' ? ` (소요 시간: ${session.duration})` : ''}`);
      if (session.url) lines.push(`- 링크: ${session.url}`);
      lines.push('');

      if (session.prediction) {
        lines.push(`## 1. 읽기 전 1분 뼈대 예측`);
        lines.push(session.prediction);
        lines.push('');
      }

      if (session.flow && session.flow.length > 0) {
        lines.push(`## 2. 글의 논리 흐름`);
        lines.push(session.flow.join(' → '));
        lines.push('');
      }

      if (session.summaryVersion === 2 || (session.summary && session.summary.length === 4)) {
        lines.push(`## 3. 4단계 논리 구조 요약`);
        lines.push(`- 배경 (상황/맥락): ${session.summary[0] || '-'}`);
        if (session.summary[1]) {
          lines.push(`- 전환 (반론/문제 제기): ${session.summary[1]}`);
        }
        lines.push(`- 근거 (핵심 사례/데이터): ${session.summary[2] || '-'}`);
        lines.push(`- 주장 (필자의 결론): ${session.summary[3] || '-'}`);
      } else {
        lines.push(`## 3. 내 언어로 3줄 요약`);
        lines.push(`1) 핵심 현상/문제: ${session.summary[0] || '-'}`);
        lines.push(`2) 원인/배경: ${session.summary[1] || '-'}`);
        lines.push(`3) 결론/전망: ${session.summary[2] || '-'}`);
      }
      lines.push('');

      if (session.vocab && session.vocab.length > 0) {
        lines.push(`## 4. 용어 문맥 추측`);
        session.vocab.forEach(v => {
          lines.push(`- **${v.term || '용어'}**: (추측) ${v.guess || '-'} / (실제) ${v.actual || '-'}`);
        });
        lines.push('');
      }

      if (session.question) {
        lines.push(`## 5. 나만의 질문`);
        lines.push(session.question);
      }

      return lines.join('\n');
    }

    function copyTextToClipboard(text) {
      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast('요약 내용이 클립보드에 복사되었습니다!');
      } catch (err) {
        showToast('복사에 실패했습니다. 직접 선택해 복사해 주세요.');
      }
      document.body.removeChild(textarea);
    }

    function copyCurrentSummary() {
      const session = buildSessionObject();
      copyTextToClipboard(formatSessionMarkdown(session));
    }

    function copyFeedbackPrompt() {
      const session = buildSessionObject();
      if (state.paragraphs.length === 0) {
        showToast('복사할 기사 본문이 없습니다. 먼저 본문을 입력해 주세요.');
        return;
      }

      let lines = [];
      if (state.step2Mode === 'highlight') {
        lines.push(`아래는 내가 공부한 국어 비문학 지문에서 핵심 주장([형광펜])과 전환([△전환])으로 표시한 내용입니다.`);
        lines.push(`핵심 문장을 제대로 짚었는지, 아니면 사례나 배경에 낚인 부분이 있는지 문단별로 피드백해 줘.`);
        lines.push('');
        lines.push(`# 지문 제목: ${session.title}`);
        lines.push('');
        state.paragraphs.forEach((p, idx) => {
          lines.push(`[문단 ${idx + 1}]`);
          const rendered = (p.sentences || []).map(s => {
            let txt = s.text;
            if (s.pivot) txt = `△ ${txt}`;
            if (s.claim) txt = `[형광펜: ${txt}]`;
            return txt;
          }).join(' ');
          lines.push(rendered || p.text);
          lines.push('');
        });
      } else {
        lines.push(`아래는 내가 읽은 기사의 문단별 본문과 내가 분류한 역할 태그입니다.`);
        lines.push(`각 문단의 역할 태그(핵심 주장 / 사례·데이터 / 반론·전환 / 배경·설명)가 적절한지 피드백해 주고, 수정이 필요한 문단이 있다면 이유와 추천 태그를 알려줘.`);
        lines.push('');
        lines.push(`# 기사 제목: ${session.title}`);
        if (session.url) lines.push(`- 링크: ${session.url}`);
        lines.push('');
        lines.push(`## 문단별 본문 및 내 태그`);
        state.paragraphs.forEach((p, idx) => {
          const tagLabel = p.tag ? TAG_META[p.tag].label : '미지정';
          lines.push(`[문단 ${idx + 1} | 내 태그: ${tagLabel}]`);
          lines.push(p.text);
          lines.push('');
        });
      }

      if (session.summary.some(Boolean)) {
        lines.push(`## 내 4단계 논리 구조 요약`);
        lines.push(`- 배경 (상황/맥락): ${session.summary[0] || '-'}`);
        if (session.summary[1]) {
          lines.push(`- 전환 (반론/문제 제기): ${session.summary[1]}`);
        }
        lines.push(`- 근거 (핵심 사례/데이터): ${session.summary[2] || '-'}`);
        lines.push(`- 주장 (필자의 결론): ${session.summary[3] || '-'}`);
        lines.push('');
      }

      if (session.question) {
        lines.push(`## 나만의 질문`);
        lines.push(session.question);
      }

      copyTextToClipboard(lines.join('\n'));
      showToast('원문과 태그가 포함된 피드백용 텍스트를 복사했습니다!');
    }

    function getArchive() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
      } catch {
        return [];
      }
    }

    function saveArchive(list) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
      updateArchiveBadge();
    }

    function saveCurrentSession() {
      const session = buildSessionObject();
      const hasContent = session.title !== '제목 없는 기사' || session.summary.some(Boolean) || session.prediction || session.question;
      if (!hasContent) {
        showToast('저장할 내용이 없습니다. 먼저 훈련을 작성해 주세요.');
        return;
      }
      const list = getArchive();
      list.unshift(session);
      saveArchive(list);
      showToast('오늘의 독해 훈련이 기록 보관함에 저장되었습니다!');
    }

    function confirmResetForm() {
      const btn = document.getElementById('resetFormBtn');
      if (!state.resetConfirmPending) {
        state.resetConfirmPending = true;
        btn.textContent = '정말 초기화할까요? (다시 클릭)';
        btn.classList.add('text-red-600', 'bg-red-50');
        setTimeout(() => {
          state.resetConfirmPending = false;
          btn.textContent = '새 글로 초기화';
          btn.classList.remove('text-red-600', 'bg-red-50');
        }, 3500);
        return;
      }
      state.resetConfirmPending = false;
      btn.textContent = '새 글로 초기화';
      btn.classList.remove('text-red-600', 'bg-red-50');

      document.getElementById('articleTitle').value = '';
      document.getElementById('articleUrl').value = '';
      document.getElementById('articleRawText').value = '';
      document.getElementById('predictionInput').value = '';
      document.getElementById('summary1').value = '';
      document.getElementById('summary2').value = '';
      document.getElementById('summary3').value = '';
      document.getElementById('summary4').value = '';
      document.getElementById('noCounterCheckbox').checked = false;
      document.getElementById('summary2').disabled = false;
      document.getElementById('criticalQuestion').value = '';
      updateCharCount(1); updateCharCount(2); updateCharCount(3); updateCharCount(4);

      state.paragraphs = [];
      state.activeFilter = 'all';
      state.vocab = [{ id: Date.now(), term: '', guess: '', actual: '' }];
      state.aiFeedback = null;
      state.aiHighlightFeedback = null;
      state.aiFeedbackFilter = 'all';
      document.getElementById('aiFeedbackResults').classList.add('hidden');
      document.getElementById('aiFeedbackError').classList.add('hidden');
      document.getElementById('ocrStatusBox').classList.add('hidden');
      document.getElementById('ocrPreviewImg').classList.add('hidden');
      if (state.blindMode) toggleBlindMode();
      resetOneMinTimer();
      resetStopwatch();

      state.articleInputOpen = true;
      document.getElementById('articleBodyContainer').classList.remove('hidden');
      document.getElementById('toggleInputBtn').textContent = '본문 입력 접기';

      renderParagraphs();
      renderVocab();
      showToast('새 글 작성을 위해 화면을 초기화했습니다.');
    }

    // ==================== ARCHIVE VIEW ====================
    function updateArchiveBadge() {
      const count = getArchive().length;
      document.getElementById('archiveCountBadge').textContent = count;
      document.getElementById('totalReadCount').textContent = count;
      const pct = Math.min(100, Math.round((count / 30) * 100));
      document.getElementById('goalPercentText').textContent = `${pct}%`;
      document.getElementById('goalProgressBar').style.width = `${pct}%`;
    }

    function toggleArchiveDetail(id) {
      const el = document.getElementById(`archive-detail-${id}`);
      if (el) el.classList.toggle('hidden');
    }

    function copyArchivedSession(id) {
      const list = getArchive();
      const item = list.find(x => x.id === id);
      if (item) copyTextToClipboard(formatSessionMarkdown(item));
    }

    function deleteArchivedSession(id) {
      if (state.deleteConfirmId !== id) {
        state.deleteConfirmId = id;
        renderArchive();
        setTimeout(() => {
          if (state.deleteConfirmId === id) {
            state.deleteConfirmId = null;
            renderArchive();
          }
        }, 3500);
        return;
      }
      state.deleteConfirmId = null;
      const list = getArchive().filter(x => x.id !== id);
      saveArchive(list);
      renderArchive();
      showToast('기록을 삭제했습니다.');
    }

    function renderArchive() {
      const container = document.getElementById('archiveList');
      const query = (document.getElementById('archiveSearchInput')?.value || '').trim().toLowerCase();
      const list = getArchive().filter(item => {
        if (!query) return true;
        const inTitle = (item.title || '').toLowerCase().includes(query);
        const inSummary = (item.summary || []).join(' ').toLowerCase().includes(query);
        return inTitle || inSummary;
      });

      if (list.length === 0) {
        container.innerHTML = `
          <div class="bg-white rounded-2xl border border-borderWarm p-10 text-center shadow-sm">
            <p class="text-sm font-semibold text-ink">저장된 독해 기록이 없습니다.</p>
            <p class="text-xs text-mutedText mt-1">오늘의 훈련을 마친 뒤 [오늘의 훈련 저장하기]를 눌러 기록을 쌓아보세요.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = list.map(item => {
        const isConfirming = state.deleteConfirmId === item.id;
        return `
          <article class="bg-white rounded-2xl border border-borderWarm p-5 shadow-sm transition hover:border-slateAccent/40">
            <div class="flex flex-wrap items-start justify-between gap-2">
              <div class="cursor-pointer flex-1" onclick="toggleArchiveDetail(${item.id})">
                <div class="flex items-center gap-2 text-xs text-mutedText mb-1">
                  <span>${escapeHtml(item.date)}</span>
                  ${item.duration && item.duration !== '00:00' ? `<span>· ⏱ ${escapeHtml(item.duration)}</span>` : ''}
                </div>
                <h3 class="text-base font-bold text-ink leading-snug">${escapeHtml(item.title)}</h3>
              </div>
              <div class="flex items-center gap-1.5">
                <button type="button" onclick="toggleArchiveDetail(${item.id})" class="text-xs font-medium text-slateAccent bg-slateAccent/10 hover:bg-slateAccent/15 px-2.5 py-1.5 rounded-lg transition">
                  상세 보기
                </button>
                <button type="button" onclick="copyArchivedSession(${item.id})" class="text-xs font-medium text-mutedText hover:text-ink border border-borderWarm px-2.5 py-1.5 rounded-lg transition">
                  복사
                </button>
                <button type="button" onclick="deleteArchivedSession(${item.id})" class="text-xs font-medium ${isConfirming ? 'text-white bg-red-600 border-red-600' : 'text-mutedText hover:text-red-600 border-borderWarm'} border px-2.5 py-1.5 rounded-lg transition">
                  ${isConfirming ? '정말 삭제?' : '삭제'}
                </button>
              </div>
            </div>

            <!-- Summary Preview -->
            ${item.summary && item.summary.some(Boolean) ? `
              <div class="mt-3 pt-3 border-t border-borderWarm/60 text-xs sm:text-sm text-ink/90 space-y-1.5">
                ${(item.summaryVersion === 2 || item.summary.length === 4) ? `
                  ${item.summary[0] ? `<p><span class="inline-block font-semibold text-slate-600 bg-slate-100 px-1.5 py-0.5 rounded text-[11px] mr-1.5">배경</span>${escapeHtml(item.summary[0])}</p>` : ''}
                  ${item.summary[1] ? `<p><span class="inline-block font-semibold text-amber-700 bg-amber-50 px-1.5 py-0.5 rounded text-[11px] mr-1.5">전환</span>${escapeHtml(item.summary[1])}</p>` : ''}
                  ${item.summary[2] ? `<p><span class="inline-block font-semibold text-emerald-700 bg-emerald-50 px-1.5 py-0.5 rounded text-[11px] mr-1.5">근거</span>${escapeHtml(item.summary[2])}</p>` : ''}
                  ${item.summary[3] ? `<p><span class="inline-block font-semibold text-blue-700 bg-blue-50 px-1.5 py-0.5 rounded text-[11px] mr-1.5">주장</span>${escapeHtml(item.summary[3])}</p>` : ''}
                ` : `
                  ${item.summary[0] ? `<p><span class="font-semibold text-slateAccent">①</span> ${escapeHtml(item.summary[0])}</p>` : ''}
                  ${item.summary[1] ? `<p><span class="font-semibold text-slateAccent">②</span> ${escapeHtml(item.summary[1])}</p>` : ''}
                  ${item.summary[2] ? `<p><span class="font-semibold text-slateAccent">③</span> ${escapeHtml(item.summary[2])}</p>` : ''}
                `}
              </div>
            ` : ''}

            <!-- Expandable Detail -->
            <div id="archive-detail-${item.id}" class="hidden mt-4 pt-4 border-t border-dashed border-borderWarm space-y-3 text-xs sm:text-sm">
              ${item.url ? `<div><span class="font-semibold text-mutedText">원문 링크:</span> <a href="${escapeAttr(item.url)}" target="_blank" rel="noopener noreferrer" class="text-slateAccent underline break-all">${escapeHtml(item.url)}</a></div>` : ''}
              ${item.prediction ? `<div><span class="font-semibold text-mutedText block mb-0.5">1분 뼈대 예측:</span><p class="bg-paper p-2.5 rounded-lg text-ink">${escapeHtml(item.prediction)}</p></div>` : ''}
              ${item.flow && item.flow.length > 0 ? `<div><span class="font-semibold text-mutedText block mb-1">글의 논리 흐름:</span><p class="text-xs text-slateAccent font-medium">${item.flow.map(escapeHtml).join(' → ')}</p></div>` : ''}
              ${item.vocab && item.vocab.length > 0 ? `
                <div>
                  <span class="font-semibold text-mutedText block mb-1">용어 노트:</span>
                  <ul class="space-y-1 bg-paper p-2.5 rounded-lg">
                    ${item.vocab.map(v => `<li><strong class="text-ink">${escapeHtml(v.term)}</strong> — 추측: ${escapeHtml(v.guess || '-')} / 실제: ${escapeHtml(v.actual || '-')}</li>`).join('')}
                  </ul>
                </div>
              ` : ''}
              ${item.question ? `<div><span class="font-semibold text-mutedText block mb-0.5">나만의 질문:</span><p class="bg-amber-50/70 border border-amber-200/70 p-2.5 rounded-lg text-ink">${escapeHtml(item.question)}</p></div>` : ''}
            </div>
          </article>
        `;
      }).join('');
    }

    // ==================== UTILITIES ====================
    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function escapeAttr(str) {
      return escapeHtml(str);
    }
  </script>
</body>
</html>
