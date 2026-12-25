<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ôn Thi Cuối Kì 1 - Toán 5 (Kết nối tri thức)</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Inter hỗ trợ tiếng Việt sắc nét -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Tone.js tạo hiệu ứng âm thanh không cần file âm thanh ngoài -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.min.js"></script>
  <script>
    // Cấu hình Tailwind cho màu sắc & Dark Mode theo class
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#eef2ff',
              100: '#e0e7ff',
              200: '#c7d2fe',
              500: '#6366f1',
              600: '#4f46e5',
              700: '#4338ca',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Tùy chỉnh bổ trợ cho phân số toán học, hiệu ứng lật thẻ và thanh cuộn */
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    /* Định dạng phân số hiển thị đẹp không cần thư viện ngoài */
    .frac {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      vertical-align: middle;
      margin: 0 0.2em;
      font-size: 0.92em;
      line-height: 1.05;
    }
    .frac > .num {
      padding: 0 0.28em 0.1em;
      border-bottom: 1.5px solid currentColor;
      font-weight: 600;
    }
    .frac > .den {
      padding: 0.1em 0.28em 0;
      font-weight: 600;
    }
    .mixed {
      display: inline-flex;
      align-items: center;
      vertical-align: middle;
      gap: 0.08em;
    }

    /* Hiệu ứng lật thẻ Flashcard 3D */
    .flip-card {
      perspective: 1000px;
    }
    .flip-card-inner {
      position: relative;
      width: 100%;
      height: 100%;
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
      transform-style: preserve-3d;
    }
    .flip-card.is-flipped .flip-card-inner {
      transform: rotateY(180deg);
    }
    .flip-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .flip-back {
      transform: rotateY(180deg);
    }

    /* Hiệu ứng xuất hiện nhẹ nhàng */
    @keyframes fadeSlideIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeSlideIn 0.28s ease-out both;
    }

    /* Pháo hoa giấy đơn giản khi đạt điểm cao */
    @keyframes confettiFall {
      0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
      100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
    }
    .confetti-piece {
      position: fixed;
      top: -12px;
      width: 10px;
      height: 10px;
      border-radius: 2px;
      pointer-events: none;
      z-index: 9999;
      animation: confettiFall linear forwards;
    }

    /* Chống cuộn ngang trên thiết bị di động */
    html, body {
      overflow-x: hidden;
    }

    /* Nút bấm nổi nhẹ khi tương tác */
    .pressable {
      transition: transform 0.12s ease, box-shadow 0.15s ease, background-color 0.15s ease, border-color 0.15s ease;
    }
    .pressable:active {
      transform: scale(0.985);
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors duration-200">

  <!-- ==================== THANH TIÊU ĐỀ & ĐIỀU HƯỚNG ==================== -->
  <header class="sticky top-0 z-40 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-200 dark:border-slate-800">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-2">
      <!-- Logo -->
      <button onclick="switchView('theory')" class="flex items-center gap-2.5 text-left group focus:outline-none">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 to-violet-600 text-white flex items-center justify-center shadow-md shadow-indigo-500/20 group-hover:scale-105 transition-transform">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
        </div>
        <div class="leading-tight">
          <div class="font-extrabold text-sm sm:text-base tracking-tight text-slate-900 dark:text-white">Toán 5 · Cuối Kì 1</div>
          <div class="text-[11px] sm:text-xs text-slate-500 dark:text-slate-400 font-medium">Kết nối tri thức · Qbooks</div>
        </div>
      </button>

      <!-- Menu trên màn hình lớn -->
      <nav class="hidden md:flex items-center gap-1 bg-slate-100 dark:bg-slate-800 p-1 rounded-xl">
        <button data-nav="theory" onclick="switchView('theory')" class="nav-btn px-3.5 py-1.5 rounded-lg text-sm font-semibold transition-all">Lý thuyết cần nhớ</button>
        <button data-nav="exams" onclick="switchView('exams')" class="nav-btn px-3.5 py-1.5 rounded-lg text-sm font-semibold transition-all">Chọn đề làm bài</button>
        <button data-nav="history" onclick="switchView('history')" class="nav-btn px-3.5 py-1.5 rounded-lg text-sm font-semibold transition-all">Thành tích</button>
      </nav>

      <!-- Các nút tiện ích: Âm thanh & Giao diện sáng/tối -->
      <div class="flex items-center gap-1.5 sm:gap-2">
        <button id="soundToggleBtn" onclick="toggleSound()" title="Bật/tắt âm thanh" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition-colors" aria-label="Bật hoặc tắt âm thanh">
          <svg id="iconSoundOn" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
          </svg>
          <svg id="iconSoundOff" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2" />
          </svg>
        </button>

        <button onclick="toggleTheme()" title="Đổi giao diện Sáng / Tối" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition-colors" aria-label="Đổi chế độ màu">
          <svg class="w-5 h-5 dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
          <svg class="w-5 h-5 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Thanh điều hướng phụ cho điện thoại -->
    <div class="md:hidden border-t border-slate-100 dark:border-slate-800 px-3 py-2 flex gap-1.5 bg-white dark:bg-slate-900">
      <button data-nav="theory" onclick="switchView('theory')" class="nav-btn flex-1 py-2 rounded-xl text-xs font-semibold text-center transition-all">Lý thuyết</button>
      <button data-nav="exams" onclick="switchView('exams')" class="nav-btn flex-1 py-2 rounded-xl text-xs font-semibold text-center transition-all">Chọn đề</button>
      <button data-nav="history" onclick="switchView('history')" class="nav-btn flex-1 py-2 rounded-xl text-xs font-semibold text-center transition-all">Thành tích</button>
    </div>
  </header>

  <!-- ==================== NỘI DUNG CHÍNH ==================== -->
  <main class="max-w-6xl mx-auto px-4 sm:px-6 py-6 pb-20">

    <!-- ########## VIEW 1: LÝ THUYẾT CẦN NHỚ ########## -->
    <section id="view-theory" class="animate-fade-in space-y-6">
      <!-- Banner giới thiệu thân thiện -->
      <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-indigo-600 via-indigo-500 to-violet-600 text-white p-6 sm:p-8 shadow-xl shadow-indigo-500/15">
        <div class="absolute -right-12 -top-12 w-56 h-56 rounded-full bg-white/10 blur-2xl"></div>
        <div class="absolute -left-10 -bottom-16 w-48 h-48 rounded-full bg-violet-300/20 blur-2xl"></div>
        <div class="relative z-10 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
          <div class="max-w-2xl space-y-3">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/20 text-xs font-semibold backdrop-blur-sm">
              📚 Hệ thống kiến thức trọng tâm · 15 đề cuối kì 1
            </span>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight leading-snug">
              Ôn vững lý thuyết trước khi làm bài thi Toán 5!
            </h1>
            <p class="text-indigo-100 text-sm sm:text-base leading-relaxed">
              Tổng hợp ngắn gọn toàn bộ công thức <strong>Số thập phân, Hỗn số, Đổi đơn vị đo lường</strong> và <strong>Hình tam giác – Hình thang – Hình tròn</strong> theo cấu trúc đề kiểm tra cuối học kì 1.
            </p>
          </div>
          <div class="flex flex-wrap sm:flex-nowrap gap-3">
            <button onclick="switchView('exams')" class="pressable flex-1 sm:flex-none px-5 py-3.5 rounded-2xl bg-white text-indigo-700 font-bold text-sm shadow-lg hover:bg-indigo-50 flex items-center justify-center gap-2 whitespace-nowrap">
              Bắt đầu làm bài
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/></svg>
            </button>
            <button onclick="startQuickRandomQuiz()" class="pressable flex-1 sm:flex-none px-5 py-3.5 rounded-2xl bg-indigo-800/40 hover:bg-indigo-800/60 border border-white/25 text-white font-semibold text-sm flex items-center justify-center gap-2 whitespace-nowrap">
              🎲 Làm đề nhanh
            </button>
          </div>
        </div>
      </div>

      <!-- 3 Tab chuyên đề lý thuyết khớp mục lục trang 4 PDF -->
      <div class="flex flex-wrap gap-2">
        <button onclick="switchTheoryTab('numbers')" data-ttab="numbers" class="theory-tab px-4 py-2.5 rounded-2xl text-sm font-bold border transition-all flex items-center gap-2">
          <span>1. Số &amp; Phép tính</span>
        </button>
        <button onclick="switchTheoryTab('measure')" data-ttab="measure" class="theory-tab px-4 py-2.5 rounded-2xl text-sm font-bold border transition-all flex items-center gap-2">
          <span>2. Đại lượng &amp; Đo lường</span>
        </button>
        <button onclick="switchTheoryTab('geometry')" data-ttab="geometry" class="theory-tab px-4 py-2.5 rounded-2xl text-sm font-bold border transition-all flex items-center gap-2">
          <span>3. Hình học (có hình vẽ)</span>
        </button>
        <button onclick="switchTheoryTab('flashcards')" data-ttab="flashcards" class="theory-tab px-4 py-2.5 rounded-2xl text-sm font-bold border transition-all flex items-center gap-2">
          <span>⚡ Thẻ nhớ công thức</span>
        </button>
      </div>

      <!-- Nội dung từng tab lý thuyết -->
      <div id="theory-content" class="animate-fade-in"></div>

      <!-- CTA ở cuối trang lý thuyết -->
      <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-6 flex flex-col sm:flex-row items-center justify-between gap-4 shadow-sm">
        <div>
          <h3 class="font-bold text-base sm:text-lg text-slate-900 dark:text-white">Em đã nắm chắc các công thức rồi chứ?</h3>
          <p class="text-sm text-slate-500 dark:text-slate-400">Trong lúc luyện tập em vẫn có thể bấm nút <strong>"Sổ tay lý thuyết"</strong> để xem lại bất cứ lúc nào.</p>
        </div>
        <button onclick="switchView('exams')" class="pressable w-full sm:w-auto px-6 py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow-md shadow-indigo-500/20 flex items-center justify-center gap-2 whitespace-nowrap">
          Vào chọn đề kiểm tra ngay 🚀
        </button>
      </div>
    </section>

    <!-- ########## VIEW 2: CHỌN ĐỀ & CHẾ ĐỘ LÀM BÀI ########## -->
    <section id="view-exams" class="hidden animate-fade-in space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4">
        <div>
          <h2 class="text-2xl font-extrabold tracking-tight text-slate-900 dark:text-white">Chọn đề luyện tập</h2>
          <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Tất cả câu hỏi đều biên soạn và kiểm tra đáp án chuẩn xác từ 15 đề kiểm tra cuối kì 1 trong sách.</p>
        </div>

        <!-- Chọn chế độ Luyện tập / Kiểm tra -->
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-1.5 rounded-2xl inline-flex shadow-sm self-start sm:self-auto">
          <button id="modePracticeBtn" onclick="setQuizMode('practice')" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all">
            💡 Luyện tập (xem giải ngay)
          </button>
          <button id="modeExamBtn" onclick="setQuizMode('exam')" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all">
            ⏱️ Kiểm tra (tính giờ)
          </button>
        </div>
      </div>

      <!-- Nhóm 5 Đề kiểm tra chuẩn cuối kì -->
      <div>
        <h3 class="text-sm font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-3 flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-indigo-500"></span>
          Bộ đề kiểm tra tổng hợp (10 câu / đề · thang điểm 10)
        </h3>
        <div id="examGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </div>

      <!-- Nhóm Luyện theo chuyên đề -->
      <div>
        <h3 class="text-sm font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-3 flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
          Luyện sâu theo từng chuyên đề
        </h3>
        <div id="topicGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- ########## VIEW 3: LÀM BÀI TRẮC NGHIỆM ########## -->
    <section id="view-quiz" class="hidden animate-fade-in space-y-4">
      <!-- Thanh trạng thái bài thi -->
      <div class="rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-4 shadow-sm space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <button onclick="confirmExitQuiz()" class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 transition-colors" title="Quay lại">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
            </button>
            <div>
              <h2 id="quizTitle" class="font-bold text-sm sm:text-base text-slate-900 dark:text-white leading-tight">Đề kiểm tra</h2>
              <p id="quizMeta" class="text-xs text-slate-500 dark:text-slate-400">Chế độ luyện tập</p>
            </div>
          </div>

          <div class="flex items-center gap-2">
            <!-- Đồng hồ -->
            <div id="timerBadge" class="hidden px-3 py-1.5 rounded-xl bg-amber-50 dark:bg-amber-950/50 border border-amber-200 dark:border-amber-800 text-amber-700 dark:text-amber-300 font-bold text-sm tabular-nums flex items-center gap-1.5">
              ⏱️ <span id="timerDisplay">20:00</span>
            </div>
            <!-- Nút mở nhanh sổ tay công thức -->
            <button onclick="openCheatSheet()" class="pressable px-3 py-2 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 border border-indigo-200 dark:border-indigo-800 text-indigo-700 dark:text-indigo-300 text-xs sm:text-sm font-bold flex items-center gap-1.5">
              📖 <span class="hidden sm:inline">Sổ tay lý thuyết</span><span class="sm:hidden">Lý thuyết</span>
            </button>
          </div>
        </div>

        <!-- Thanh tiến độ -->
        <div class="flex items-center gap-3">
          <div class="flex-1 h-2.5 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
            <div id="quizProgressBar" class="h-full bg-gradient-to-r from-indigo-500 to-violet-500 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
          <span id="quizProgressText" class="text-xs font-bold text-slate-500 dark:text-slate-400 tabular-nums whitespace-nowrap">0/10 câu</span>
        </div>
      </div>

      <!-- Khung câu hỏi + Bản đồ câu hỏi -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-start">
        <!-- Cột trái: Thẻ câu hỏi -->
        <div class="lg:col-span-8 xl:col-span-9 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-7 shadow-sm space-y-5">
          <!-- Nhãn câu hỏi -->
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2">
              <span id="qNumberBadge" class="px-3 py-1 rounded-full bg-indigo-600 text-white text-xs font-bold">Câu 1 / 10</span>
              <span id="qTopicBadge" class="px-2.5 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 text-xs font-semibold">Số &amp; phép tính</span>
              <span id="qSourceBadge" class="px-2.5 py-1 rounded-full bg-emerald-50 dark:bg-emerald-950/50 text-emerald-700 dark:text-emerald-300 text-xs font-medium">Đề cuối kì 1</span>
            </div>
            <button id="flagBtn" onclick="toggleFlagCurrent()" class="px-3 py-1.5 rounded-xl text-xs font-semibold border border-slate-200 dark:border-slate-700 text-slate-500 dark:text-slate-400 hover:bg-amber-50 dark:hover:bg-amber-950/40 transition-colors flex items-center gap-1">
              🚩 Đánh dấu xem lại
            </button>
          </div>

          <!-- Đề bài -->
          <div id="qText" class="text-base sm:text-lg font-semibold leading-relaxed text-slate-900 dark:text-white"></div>

          <!-- Hình minh họa SVG (nếu có) -->
          <div id="qDiagram" class="hidden flex justify-center p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700"></div>

          <!-- Danh sách 4 đáp án A, B, C, D -->
          <div id="qOptions" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>

          <!-- Gợi ý (trong chế độ luyện tập) -->
          <div id="hintBox" class="hidden rounded-2xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/70 p-4 text-sm text-amber-900 dark:text-amber-200 leading-relaxed"></div>

          <!-- Lời giải chi tiết (hiển thị ngay trong chế độ luyện tập khi đã chọn đáp án) -->
          <div id="explainBox" class="hidden rounded-2xl p-4 sm:p-5 text-sm leading-relaxed border"></div>

          <!-- Thanh điều hướng dưới cùng của câu hỏi -->
          <div class="pt-3 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <button id="prevBtn" onclick="goQuestion(currentIndex - 1)" class="pressable px-4 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 hover:bg-slate-50 dark:hover:bg-slate-700 text-sm font-semibold text-slate-700 dark:text-slate-200 disabled:opacity-40 disabled:pointer-events-none">
                ← Câu trước
              </button>
              <button id="hintBtn" onclick="toggleHint()" class="pressable px-3.5 py-2.5 rounded-xl border border-amber-200 dark:border-amber-800 bg-amber-50 dark:bg-amber-950/40 hover:bg-amber-100 text-amber-700 dark:text-amber-300 text-sm font-semibold">
                💡 Gợi ý
              </button>
            </div>

            <div class="flex items-center gap-2 ml-auto">
              <button id="nextBtn" onclick="goQuestion(currentIndex + 1)" class="pressable px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-bold shadow-sm">
                Câu tiếp →
              </button>
              <button id="submitQuizBtn" onclick="requestSubmitQuiz()" class="pressable px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-sm">
                Nộp bài ✓
              </button>
            </div>
          </div>
        </div>

        <!-- Cột phải: Bảng điều hướng câu hỏi -->
        <aside class="lg:col-span-4 xl:col-span-3 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 shadow-sm space-y-4 lg:sticky lg:top-24">
          <div class="flex items-center justify-between">
            <h3 class="font-bold text-sm text-slate-900 dark:text-white">Danh sách câu hỏi</h3>
            <span id="answeredCount" class="text-xs font-semibold text-slate-500">0/10</span>
          </div>
          <div id="questionNavGrid" class="grid grid-cols-5 gap-2"></div>
          <div class="text-xs text-slate-500 dark:text-slate-400 space-y-1.5 pt-2 border-t border-slate-100 dark:border-slate-800">
            <div class="flex items-center gap-2"><span class="w-3.5 h-3.5 rounded bg-indigo-600 inline-block"></span> Đang làm</div>
            <div class="flex items-center gap-2"><span class="w-3.5 h-3.5 rounded bg-slate-200 dark:bg-slate-700 inline-block"></span> Chưa chọn</div>
            <div id="legendAnswered" class="flex items-center gap-2"><span class="w-3.5 h-3.5 rounded bg-sky-500 inline-block"></span> Đã chọn</div>
            <div class="flex items-center gap-2"><span class="w-3.5 h-3.5 rounded ring-2 ring-amber-400 bg-amber-50 dark:bg-amber-950 inline-block"></span> Đánh dấu xem lại</div>
          </div>
          <button onclick="requestSubmitQuiz()" class="pressable w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow-sm">
            Hoàn thành &amp; Chấm điểm
          </button>
        </aside>
      </div>
    </section>

    <!-- ########## VIEW 4: KẾT QUẢ & XEM LẠI BÀI ########## -->
    <section id="view-result" class="hidden animate-fade-in space-y-6">
      <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-6 sm:p-8 shadow-sm">
        <div class="flex flex-col md:flex-row items-center gap-6 md:gap-10">
          <!-- Vòng tròn điểm số -->
          <div class="relative w-36 h-36 flex-shrink-0 flex items-center justify-center">
            <svg class="w-36 h-36 -rotate-90" viewBox="0 0 120 120">
              <circle cx="60" cy="60" r="52" stroke-width="10" class="fill-none stroke-slate-100 dark:stroke-slate-800" />
              <circle id="scoreRing" cx="60" cy="60" r="52" stroke-width="10" stroke-linecap="round" class="fill-none stroke-indigo-600 transition-all duration-700" stroke-dasharray="326.7" stroke-dashoffset="326.7" />
            </svg>
            <div class="absolute inset-0 flex flex-col items-center justify-center">
              <span id="resultScoreText" class="text-3xl font-extrabold text-slate-900 dark:text-white tabular-nums">0</span>
              <span class="text-xs font-semibold text-slate-400">trên 10 điểm</span>
            </div>
          </div>

          <div class="flex-1 text-center md:text-left space-y-2">
            <div id="resultBadge" class="inline-flex px-3 py-1 rounded-full bg-indigo-50 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 text-xs font-bold"></div>
            <h2 id="resultHeadline" class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white"></h2>
            <p id="resultSub" class="text-sm text-slate-500 dark:text-slate-400"></p>

            <!-- Thống kê theo số câu -->
            <div class="flex flex-wrap justify-center md:justify-start gap-3 pt-2">
              <div class="px-4 py-2 rounded-2xl bg-emerald-50 dark:bg-emerald-950/50 text-emerald-700 dark:text-emerald-300 text-sm font-bold">
                ✓ Đúng: <span id="resCorrect">0</span>
              </div>
              <div class="px-4 py-2 rounded-2xl bg-rose-50 dark:bg-rose-950/50 text-rose-700 dark:text-rose-300 text-sm font-bold">
                ✕ Sai: <span id="resWrong">0</span>
              </div>
              <div class="px-4 py-2 rounded-2xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 text-sm font-bold">
                ○ Bỏ qua: <span id="resSkip">0</span>
              </div>
              <div class="px-4 py-2 rounded-2xl bg-amber-50 dark:bg-amber-950/50 text-amber-700 dark:text-amber-300 text-sm font-bold">
                ⏱️ <span id="resTime">00:00</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Phân tích điểm mạnh / cần ôn theo chuyên đề -->
        <div class="mt-6 pt-6 border-t border-slate-100 dark:border-slate-800">
          <h3 class="text-sm font-bold text-slate-700 dark:text-slate-300 mb-3">Phân tích kết quả theo mạch kiến thức</h3>
          <div id="resultBreakdown" class="grid grid-cols-1 sm:grid-cols-3 gap-3"></div>
        </div>

        <!-- Các nút hành động sau khi nộp bài -->
        <div class="mt-6 flex flex-wrap gap-3">
          <button id="retryWrongBtn" onclick="retryWrongQuestions()" class="hidden pressable px-5 py-3 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm shadow-sm">
            🔄 Làm lại những câu sai
          </button>
          <button onclick="retakeSameQuiz()" class="pressable px-5 py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow-sm">
            Làm lại đề này
          </button>
          <button onclick="switchView('exams')" class="pressable px-5 py-3 rounded-2xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 hover:bg-slate-50 font-bold text-sm text-slate-700 dark:text-slate-200">
            Chọn đề khác
          </button>
          <button onclick="switchView('theory')" class="pressable px-5 py-3 rounded-2xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 hover:bg-slate-50 font-bold text-sm text-slate-700 dark:text-slate-200">
            📖 Ôn lại lý thuyết
          </button>
        </div>
      </div>

      <!-- Chi tiết từng câu & Lời giải -->
      <div class="space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="text-lg font-extrabold text-slate-900 dark:text-white">Xem lại đáp án &amp; Lời giải chi tiết</h3>
          <div class="inline-flex bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-1 rounded-xl text-xs font-bold">
            <button id="filterAllBtn" onclick="renderReview('all')" class="px-3 py-1.5 rounded-lg bg-indigo-600 text-white">Tất cả</button>
            <button id="filterWrongBtn" onclick="renderReview('wrong')" class="px-3 py-1.5 rounded-lg text-slate-600 dark:text-slate-300">Chỉ câu sai / bỏ qua</button>
          </div>
        </div>
        <div id="reviewList" class="space-y-4"></div>
      </div>
    </section>

    <!-- ########## VIEW 5: LỊCH SỬ / BẢNG THÀNH TÍCH ########## -->
    <section id="view-history" class="hidden animate-fade-in space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3">
        <div>
          <h2 class="text-2xl font-extrabold tracking-tight text-slate-900 dark:text-white">Bảng thành tích ôn tập</h2>
          <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Lưu tự động trên thiết bị này để em theo dõi sự tiến bộ mỗi ngày.</p>
        </div>
        <button onclick="openClearHistoryModal()" class="self-start px-3.5 py-2 rounded-xl border border-rose-200 dark:border-rose-900 text-rose-600 dark:text-rose-400 text-xs font-bold hover:bg-rose-50 dark:hover:bg-rose-950/40 transition-colors">
          Xóa lịch sử
        </button>
      </div>
      <div id="historyStats" class="grid grid-cols-2 lg:grid-cols-4 gap-4"></div>
      <div id="historyList" class="space-y-3"></div>
    </section>

  </main>

  <!-- ==================== MODAL: SỔ TAY LÝ THUYẾT NHANH KHI LÀM BÀI ==================== -->
  <div id="cheatSheetModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm" onclick="if(event.target===this) closeCheatSheet()">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl max-w-3xl w-full max-h-[88vh] flex flex-col shadow-2xl animate-fade-in">
      <div class="px-5 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
        <h3 class="font-extrabold text-base sm:text-lg text-slate-900 dark:text-white flex items-center gap-2">
          📖 Sổ tay công thức nhanh – Toán 5 HK1
        </h3>
        <button onclick="closeCheatSheet()" class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300">
          ✕
        </button>
      </div>
      <div class="p-5 overflow-y-auto space-y-4 text-sm">
        <div class="rounded-2xl bg-indigo-50/70 dark:bg-indigo-950/40 border border-indigo-100 dark:border-indigo-900 p-4 space-y-2">
          <h4 class="font-bold text-indigo-800 dark:text-indigo-300">1. Hình học (Tam giác – Hình thang – Hình tròn)</h4>
          <ul class="space-y-1.5 text-slate-700 dark:text-slate-200">
            <li>• <strong>Hình tam giác:</strong> <span class="font-semibold">S = (a × h) : 2</span> &nbsp;|&nbsp; <span class="text-xs">a = (S × 2) : h ; h = (S × 2) : a</span></li>
            <li>• <strong>Hình thang:</strong> <span class="font-semibold">S = (a + b) × h : 2</span> &nbsp;|&nbsp; <span class="text-xs">a + b = (S × 2) : h ; h = (S × 2) : (a + b)</span></li>
            <li>• <strong>Hình tròn:</strong> <span class="font-semibold">d = r × 2</span> ; <span class="font-semibold">C = d × 3,14 = r × 2 × 3,14</span> ; <span class="font-semibold">S = r × r × 3,14</span></li>
            <li>• <strong>Lưu ý:</strong> Chu vi nửa hình tròn = <em>nửa đường tròn + d</em>. Chu vi <span class="frac"><span class="num">3</span><span class="den">4</span></span> hình tròn = <em><span class="frac"><span class="num">3</span><span class="den">4</span></span> đường tròn + 2 × r</em>.</li>
          </ul>
        </div>
        <div class="rounded-2xl bg-emerald-50/70 dark:bg-emerald-950/40 border border-emerald-100 dark:border-emerald-900 p-4 space-y-2">
          <h4 class="font-bold text-emerald-800 dark:text-emerald-300">2. Bảng đổi đơn vị đo lường quan trọng</h4>
          <ul class="space-y-1.5 text-slate-700 dark:text-slate-200">
            <li>• <strong>Độ dài:</strong> 1 km = 1 000 m &nbsp;|&nbsp; 1 m = 10 dm = 100 cm = 1 000 mm</li>
            <li>• <strong>Khối lượng:</strong> 1 tấn = 10 tạ = 100 yến = 1 000 kg &nbsp;|&nbsp; 1 kg = 1 000 g</li>
            <li>• <strong>Diện tích (gấp 100 lần):</strong> 1 km² = 100 ha = 1 000 000 m² &nbsp;|&nbsp; <strong>1 ha = 10 000 m²</strong> &nbsp;|&nbsp; 1 m² = 100 dm² = 10 000 cm² &nbsp;|&nbsp; 1 cm² = 100 mm²</li>
            <li>• <strong>Dung tích &amp; Giờ:</strong> 1 l = 1 000 ml &nbsp;|&nbsp; 15 phút = 0,25 giờ ; 30 phút = 0,5 giờ ; 45 phút = 0,75 giờ</li>
          </ul>
        </div>
        <div class="rounded-2xl bg-amber-50/70 dark:bg-amber-950/40 border border-amber-100 dark:border-amber-900 p-4 space-y-2">
          <h4 class="font-bold text-amber-800 dark:text-amber-300">3. Mẹo tính nhanh số thập phân</h4>
          <ul class="space-y-1.5 text-slate-700 dark:text-slate-200">
            <li>• Nhân với <strong>10; 100; 1 000</strong> → dời dấu phẩy sang <strong>PHẢI</strong> 1; 2; 3 chữ số.</li>
            <li>• Nhân với <strong>0,1; 0,01; 0,001</strong> (hoặc chia 10; 100; 1 000) → dời dấu phẩy sang <strong>TRÁI</strong> 1; 2; 3 chữ số.</li>
            <li>• <strong>a : 0,5 = a × 2</strong> &nbsp;|&nbsp; <strong>a : 0,25 = a × 4</strong> &nbsp;|&nbsp; <strong>a : 0,2 = a × 5</strong> &nbsp;|&nbsp; <strong>a : 0,125 = a × 8</strong></li>
            <li>• Thứ tự tính: Trong ngoặc trước → Nhân, chia trước → Cộng, trừ sau.</li>
          </ul>
        </div>
      </div>
      <div class="px-5 py-3 border-t border-slate-100 dark:border-slate-800 text-right">
        <button onclick="closeCheatSheet()" class="pressable px-5 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-bold hover:bg-indigo-700">Đóng &amp; làm tiếp</button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL XÁC NHẬN (THAY THẾ alert/confirm) ==================== -->
  <div id="dialogModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4 animate-fade-in">
      <div class="space-y-1.5">
        <h3 id="dialogTitle" class="text-lg font-extrabold text-slate-900 dark:text-white">Xác nhận</h3>
        <p id="dialogMessage" class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed"></p>
      </div>
      <div class="flex justify-end gap-2 pt-2">
        <button id="dialogCancelBtn" onclick="closeDialog()" class="pressable px-4 py-2.5 rounded-xl border border-slate-200 dark:border-slate-700 text-sm font-semibold text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800">Hủy</button>
        <button id="dialogConfirmBtn" class="pressable px-5 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-bold hover:bg-indigo-700">Đồng ý</button>
      </div>
    </div>
  </div>

  <!-- ==================== THÔNG BÁO TOAST ==================== -->
  <div id="toast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-50 px-5 py-3 rounded-2xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 text-sm font-semibold shadow-xl"></div>

  <script>
    // =========================================================================
    // 1. TIỆN ÍCH HIỂN THỊ PHÂN SỐ, HỖN SỐ & HÌNH VẼ SVG HÌNH HỌC SẮC NÉT
    // =========================================================================
    const F = (n, d) => `<span class="frac"><span class="num">${n}</span><span class="den">${d}</span></span>`;
    const M = (w, n, d) => `<span class="mixed"><span class="font-bold">${w}</span>${F(n, d)}</span>`;

    /**
     * Kho hình vẽ SVG chuẩn xác tương ứng với các bài toán hình học trong PDF
     */
    const DIAGRAMS = {
      // Đề cuối kì 2 - Bài 4: Hình vuông ABED ghép tam giác vuông BEC thành hình thang ABCD
      trapezoidSquare: () => `
        <svg viewBox="0 0 320 155" class="w-full max-w-[300px] h-auto" role="img" aria-label="Hình thang ABCD gồm hình vuông ABED và tam giác vuông BEC">
          <rect x="45" y="25" width="95" height="95" fill="#c7d2fe" stroke="#312e81" stroke-width="2.5"/>
          <polygon points="140,25 140,120 235,120" fill="#fde68a" stroke="#92400e" stroke-width="2.5"/>
          <!-- Góc vuông -->
          <path d="M140 109 h11 v11" fill="none" stroke="#312e81" stroke-width="1.8"/>
          <path d="M45 109 h11 v11" fill="none" stroke="#312e81" stroke-width="1.8"/>
          <!-- Đỉnh -->
          <text x="36" y="18" class="fill-slate-800 dark:fill-slate-100" font-size="14" font-weight="700">A</text>
          <text x="135" y="18" class="fill-slate-800 dark:fill-slate-100" font-size="14" font-weight="700">B</text>
          <text x="36" y="138" class="fill-slate-800 dark:fill-slate-100" font-size="14" font-weight="700">D</text>
          <text x="135" y="138" class="fill-slate-800 dark:fill-slate-100" font-size="14" font-weight="700">E</text>
          <text x="236" y="138" class="fill-slate-800 dark:fill-slate-100" font-size="14" font-weight="700">C</text>
          <!-- Mũi tên kích thước -->
          <line x1="47" y1="145" x2="138" y2="145" stroke="#475569" stroke-width="1.5"/>
          <text x="92" y="154" text-anchor="middle" font-size="12" font-weight="700" fill="#4f46e5">3 cm</text>
          <line x1="142" y1="145" x2="233" y2="145" stroke="#475569" stroke-width="1.5"/>
          <text x="187" y="154" text-anchor="middle" font-size="12" font-weight="700" fill="#b45309">3 cm</text>
          <text x="92" y="77" text-anchor="middle" font-size="12" font-weight="600" fill="#312e81">Hình vuông</text>
        </svg>`,

      // Đề cuối kì 3 - Câu 6: Hình gồm 3/4 hình tròn bán kính 6 cm
      threeQuarterCircle: () => `
        <svg viewBox="0 0 220 185" class="w-full max-w-[220px] h-auto" role="img" aria-label="Hình 3 phần 4 hình tròn bán kính 6 cm">
          <path d="M 110 92 L 42 92 A 68 68 0 1 1 110 160 Z" fill="#a5b4fc" stroke="#312e81" stroke-width="3" stroke-linejoin="round"/>
          <circle cx="110" cy="92" r="3.5" fill="#1e1b4b"/>
          <text x="118" y="88" font-size="13" font-weight="700" fill="#1e1b4b">O</text>
          <text x="74" y="110" text-anchor="middle" font-size="12" font-weight="700" fill="#312e81">r = 6 cm</text>
          <text x="148" y="130" text-anchor="middle" font-size="12" font-weight="700" fill="#312e81">r = 6 cm</text>
          <text x="110" y="179" text-anchor="middle" font-size="11" font-weight="600" class="fill-slate-600 dark:fill-slate-300">Gồm 3/4 hình tròn (r = 6 cm)</text>
        </svg>`,

      // Đề cuối kì 5 - Bài 4: Hình tròn tâm O nội tiếp hình vuông diện tích 81 cm²
      circleInSquare: () => `
        <svg viewBox="0 0 220 190" class="w-full max-w-[210px] h-auto" role="img" aria-label="Hình tròn tâm O nội tiếp hình vuông 81 cm²">
          <rect x="45" y="20" width="130" height="130" fill="#475569" stroke="#0f172a" stroke-width="2.5"/>
          <circle cx="110" cy="85" r="65" fill="#f8fafc" stroke="#4f46e5" stroke-width="2.5"/>
          <line x1="45" y1="85" x2="175" y2="85" stroke="#4f46e5" stroke-width="1.8" stroke-dasharray="5,4"/>
          <circle cx="110" cy="85" r="3.5" fill="#4f46e5"/>
          <text x="116" y="79" font-size="14" font-weight="800" fill="#312e81">O</text>
          <text x="110" y="174" text-anchor="middle" font-size="12" font-weight="700" class="fill-slate-700 dark:fill-slate-200">S hình vuông = 81 cm²</text>
        </svg>`,

      // Đề cuối kì 6 - Câu 6: Sân vận động hình chữ nhật + 2 nửa hình tròn
      stadium: () => `
        <svg viewBox="0 0 360 160" class="w-full max-w-[350px] h-auto" role="img" aria-label="Sân vận động dài 90m, 2 nửa hình tròn bán kính 30m">
          <path d="M 90 35 A 45 45 0 0 0 90 125 Z" fill="#a7f3d0" stroke="#065f46" stroke-width="2.5"/>
          <path d="M 270 35 A 45 45 0 0 1 270 125 Z" fill="#a7f3d0" stroke="#065f46" stroke-width="2.5"/>
          <rect x="90" y="35" width="180" height="90" fill="#e0e7ff" stroke="#312e81" stroke-width="2.5"/>
          <!-- Bán kính 30m -->
          <circle cx="90" cy="80" r="3.5" fill="#065f46"/>
          <line x1="90" y1="80" x2="90" y2="35" stroke="#dc2626" stroke-width="2.2"/>
          <text x="97" y="61" font-size="12" font-weight="800" fill="#dc2626">30 m</text>
          <circle cx="270" cy="80" r="3.5" fill="#065f46"/>
          <!-- Chiều dài 90m -->
          <line x1="90" y1="22" x2="270" y2="22" stroke="#312e81" stroke-width="1.8"/>
          <line x1="90" y1="17" x2="90" y2="27" stroke="#312e81" stroke-width="1.8"/>
          <line x1="270" y1="17" x2="270" y2="27" stroke="#312e81" stroke-width="1.8"/>
          <text x="180" y="16" text-anchor="middle" font-size="13" font-weight="800" fill="#312e81">90 m</text>
          <text x="180" y="148" text-anchor="middle" font-size="11" font-weight="600" class="fill-slate-600 dark:fill-slate-300">Chiều rộng HCN = Đường kính = 60 m</text>
        </svg>`,

      // Đề cuối kì 6 - Bài 5: Hình vuông ghép tam giác vuông thành hình thang vuông
      trapezoidRightTriangle: () => `
        <svg viewBox="0 0 320 155" class="w-full max-w-[300px] h-auto" role="img" aria-label="Hình thang vuông ghép từ hình vuông và tam giác vuông 75,6 cm²">
          <rect x="45" y="20" width="105" height="105" fill="#e0e7ff" stroke="#312e81" stroke-width="2.5"/>
          <polygon points="150,20 150,125 262,125" fill="#fb7185" fill-opacity="0.7" stroke="#9f1239" stroke-width="2.5"/>
          <path d="M150 113 h12 v12" fill="none" stroke="#9f1239" stroke-width="1.8"/>
          <text x="97" y="76" text-anchor="middle" font-size="12" font-weight="700" fill="#312e81">Hình vuông</text>
          <text x="185" y="96" text-anchor="middle" font-size="13" font-weight="800" fill="#881337">75,6 cm²</text>
          <line x1="150" y1="138" x2="262" y2="138" stroke="#881337" stroke-width="1.8"/>
          <line x1="150" y1="133" x2="150" y2="143" stroke="#881337" stroke-width="1.8"/>
          <line x1="262" y1="133" x2="262" y2="143" stroke="#881337" stroke-width="1.8"/>
          <text x="206" y="152" text-anchor="middle" font-size="12" font-weight="800" fill="#881337">12,6 cm</text>
        </svg>`,

      // Đề cuối kì 7 - Bài 3: Hình bình hành ABCD chia tam giác
      parallelogramADC: () => `
        <svg viewBox="0 0 330 160" class="w-full max-w-[320px] h-auto" role="img" aria-label="Hình bình hành ABCD với đường cao AF và CE">
          <polygon points="85,28 280,28 228,125 33,125" fill="#e2e8f0" stroke="#1e293b" stroke-width="2.5"/>
          <polygon points="85,28 33,125 228,125" fill="#c7d2fe" stroke="#312e81" stroke-width="2"/>
          <polygon points="85,28 228,28 228,125" fill="#99f6e4" fill-opacity="0.7" stroke="#0f766e" stroke-width="2"/>
          <!-- Đường cao AF và CE -->
          <line x1="85" y1="28" x2="85" y2="125" stroke="#1e293b" stroke-width="1.8" stroke-dasharray="4,3"/>
          <path d="M85 115 h10 v10" fill="none" stroke="#1e293b" stroke-width="1.6"/>
          <path d="M218 28 v10 h10" fill="none" stroke="#0f766e" stroke-width="1.6"/>
          <!-- Nhãn đỉnh -->
          <text x="77" y="20" font-size="14" font-weight="700" class="fill-slate-800 dark:fill-slate-100">A</text>
          <text x="225" y="20" font-size="14" font-weight="700" class="fill-slate-800 dark:fill-slate-100">E</text>
          <text x="284" y="26" font-size="14" font-weight="700" class="fill-slate-800 dark:fill-slate-100">B</text>
          <text x="20" y="138" font-size="14" font-weight="700" class="fill-slate-800 dark:fill-slate-100">D</text>
          <text x="80" y="142" font-size="14" font-weight="700" class="fill-slate-800 dark:fill-slate-100">F</text>
          <text x="230" y="138" font-size="14" font-weight="700" class="fill-slate-800 dark:fill-slate-100">C</text>
          <text x="236" y="84" font-size="11" font-weight="700" fill="#0f766e">5,4 cm</text>
          <text x="156" y="148" text-anchor="middle" font-size="12" font-weight="800" fill="#312e81">CD = 9 cm</text>
        </svg>`,

      // Đề cuối kì 11 - Bài 4: Tam giác có chiều cao bằng đường kính hình tròn
      triangleInCircle: () => `
        <svg viewBox="0 0 260 175" class="w-full max-w-[250px] h-auto" role="img" aria-label="Tam giác có chiều cao bằng đường kính hình tròn">
          <circle cx="130" cy="75" r="55" fill="#93c5fd" stroke="#1e3a8a" stroke-width="2.5"/>
          <polygon points="130,20 40,130 220,130" fill="#fef3c7" fill-opacity="0.92" stroke="#92400e" stroke-width="2.5"/>
          <line x1="130" y1="20" x2="130" y2="130" stroke="#1e3a8a" stroke-width="2.2" stroke-dasharray="4,3"/>
          <path d="M130 120 h10 v10" fill="none" stroke="#1e3a8a" stroke-width="1.8"/>
          <circle cx="130" cy="75" r="3.5" fill="#1e3a8a"/>
          <text x="130" y="150" text-anchor="middle" font-size="12" font-weight="700" class="fill-slate-700 dark:fill-slate-200">Đáy = 40 cm · S tam giác = 600 cm²</text>
          <text x="130" y="166" text-anchor="middle" font-size="11" font-weight="600" fill="#1e40af">Chiều cao tam giác = Đường kính hình tròn</text>
        </svg>`,

      // Đề cuối kì 12 - Câu 5: Tam giác ABC trên lưới ô vuông 1 cm x 1 cm (BC=6, AH=5)
      gridTriangle: () => {
        const size = 28;
        const ox = 25, oy = 18;
        let lines = '';
        for (let i = 0; i <= 8; i++) {
          lines += `<line x1="${ox + i * size}" y1="${oy}" x2="${ox + i * size}" y2="${oy + 6 * size}" stroke="#cbd5e1" stroke-width="1" stroke-dasharray="3,2"/>`;
        }
        for (let j = 0; j <= 6; j++) {
          lines += `<line x1="${ox}" y1="${oy + j * size}" x2="${ox + 8 * size}" y2="${oy + j * size}" stroke="#cbd5e1" stroke-width="1" stroke-dasharray="3,2"/>`;
        }
        // B=(1,5), H=(3,5), C=(7,5), A=(3,0) -> BC=6 ô, AH=5 ô
        const ax = ox + 3 * size, ay = oy + 0.5 * size;
        const bx = ox + 1 * size, by = oy + 5.5 * size;
        const hx = ox + 3 * size, hy = oy + 5.5 * size;
        const cx = ox + 7 * size, cy = oy + 5.5 * size;
        return `
          <svg viewBox="0 0 285 205" class="w-full max-w-[285px] h-auto" role="img" aria-label="Tam giác ABC trên lưới ô vuông 1 cm">
            <rect x="${ox}" y="${oy}" width="${8*size}" height="${6*size}" fill="#ffffff" stroke="#94a3b8" stroke-width="1"/>
            ${lines}
            <polygon points="${ax},${oy} ${bx},${by} ${hx},${hy}" fill="#4f46e5" fill-opacity="0.72" stroke="#312e81" stroke-width="2"/>
            <polygon points="${ax},${oy} ${hx},${hy} ${cx},${cy}" fill="#c7d2fe" fill-opacity="0.85" stroke="#312e81" stroke-width="2"/>
            <line x1="${ax}" y1="${oy}" x2="${hx}" y2="${hy}" stroke="#1e1b4b" stroke-width="2.2"/>
            <text x="${ax}" y="${oy - 4}" text-anchor="middle" font-size="13" font-weight="800" fill="#1e1b4b">A</text>
            <text x="${bx - 12}" y="${by + 4}" font-size="13" font-weight="800" fill="#1e1b4b">B</text>
            <text x="${hx}" y="${hy + 16}" text-anchor="middle" font-size="13" font-weight="800" fill="#1e1b4b">H</text>
            <text x="${cx + 8}" y="${cy + 4}" font-size="13" font-weight="800" fill="#1e1b4b">C</text>
            <!-- Chú thích 1 ô = 1 cm -->
            <line x1="${ox + 7*size + 10}" y1="${oy}" x2="${ox + 7*size + 10}" y2="${oy + size}" stroke="#dc2626" stroke-width="1.8"/>
            <text x="${ox + 7*size + 14}" y="${oy + size/2 + 4}" font-size="10" font-weight="700" fill="#dc2626">1 cm</text>
            <text x="142" y="198" text-anchor="middle" font-size="11" font-weight="600" class="fill-slate-600 dark:fill-slate-300">Mỗi cạnh ô vuông dài 1 cm (BC = 6 ô, AH = 5 ô)</text>
          </svg>`;
      },

      // Đề cuối kì 13 - Câu 6: Hai hình tròn đồng tâm (vành khăn)
      annulus: () => `
        <svg viewBox="0 0 240 190" class="w-full max-w-[220px] h-auto" role="img" aria-label="Hai hình tròn đồng tâm bán kính 6,5 cm và 4,5 cm">
          <circle cx="120" cy="86" r="72" fill="#facc15" stroke="#854d0e" stroke-width="2.5"/>
          <circle cx="120" cy="86" r="48" fill="#1e293b" stroke="#0f172a" stroke-width="2"/>
          <circle cx="120" cy="86" r="3" fill="#ffffff"/>
          <text x="125" y="81" font-size="12" font-weight="700" fill="#ffffff">O</text>
          <text x="120" y="176" text-anchor="middle" font-size="11.5" font-weight="700" class="fill-slate-700 dark:fill-slate-200">R lớn = 6,5 cm · r nhỏ = 4,5 cm</text>
        </svg>`,

      // Đề cuối kì 14 - Câu 6: Biển báo cấm đi ngược chiều
      trafficSign: () => `
        <svg viewBox="0 0 220 185" class="w-full max-w-[210px] h-auto" role="img" aria-label="Biển báo hình tròn đường kính 70 cm, hình chữ nhật trắng 50 cm x 10 cm">
          <circle cx="110" cy="80" r="65" fill="#dc2626" stroke="#7f1d1d" stroke-width="3"/>
          <rect x="64" y="70" width="92" height="20" rx="2" fill="#ffffff"/>
          <text x="110" y="84" text-anchor="middle" font-size="10" font-weight="800" fill="#dc2626">50 × 10 cm</text>
          <text x="110" y="166" text-anchor="middle" font-size="11.5" font-weight="700" class="fill-slate-700 dark:fill-slate-200">Đường kính biển báo: d = 70 cm</text>
        </svg>`,

      // Đề cuối kì 13 - Bài 4: Hồ nước nửa hình tròn d = 320 m
      semiCircleLake: () => `
        <svg viewBox="0 0 260 140" class="w-full max-w-[250px] h-auto" role="img" aria-label="Hồ nước dạng nửa hình tròn đường kính 320 m">
          <path d="M 35 102 A 95 95 0 0 1 225 102 Z" fill="#38bdf8" stroke="#0369a1" stroke-width="3"/>
          <line x1="35" y1="115" x2="225" y2="115" stroke="#0f172a" stroke-width="1.8"/>
          <line x1="35" y1="109" x2="35" y2="121" stroke="#0f172a" stroke-width="1.8"/>
          <line x1="225" y1="109" x2="225" y2="121" stroke="#0f172a" stroke-width="1.8"/>
          <text x="130" y="132" text-anchor="middle" font-size="12.5" font-weight="800" fill="#0369a1">Đường kính d = 320 m</text>
        </svg>`,

      // Đề cuối kì 15 - Bài 4: Tấm bìa hình tròn cắt thành 8 miếng bằng nhau
      pie8: () => {
        const cx = 110, cy = 80, r = 64;
        const colors = ['#f87171','#fbbf24','#a3e635','#34d399','#38bdf8','#818cf8','#c084fc','#f472b6'];
        let slices = '';
        for (let i = 0; i < 8; i++) {
          const a1 = (i * 45 * Math.PI) / 180;
          const a2 = ((i + 1) * 45 * Math.PI) / 180;
          const x1 = cx + r * Math.cos(a1), y1 = cy + r * Math.sin(a1);
          const x2 = cx + r * Math.cos(a2), y2 = cy + r * Math.sin(a2);
          slices += `<path d="M ${cx} ${cy} L ${x1} ${y1} A ${r} ${r} 0 0 1 ${x2} ${y2} Z" fill="${colors[i]}" stroke="#ffffff" stroke-width="1.8"/>`;
        }
        return `
          <svg viewBox="0 0 220 175" class="w-full max-w-[210px] h-auto" role="img" aria-label="Hình tròn bán kính 130 mm chia thành 8 miếng bằng nhau">
            ${slices}
            <circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="#334155" stroke-width="2"/>
            <text x="110" y="164" text-anchor="middle" font-size="11.5" font-weight="700" class="fill-slate-700 dark:fill-slate-200">r = 130 mm · Chia 8 miếng bằng nhau</text>
          </svg>`;
      },

      // Minh họa lý thuyết: Tam giác
      theoryTriangle: () => `
        <svg viewBox="0 0 220 120" class="w-full max-w-[210px] h-auto mx-auto">
          <polygon points="105,15 25,100 195,100" fill="#e0e7ff" stroke="#4f46e5" stroke-width="2.5" stroke-linejoin="round"/>
          <line x1="105" y1="15" x2="105" y2="100" stroke="#dc2626" stroke-width="2" stroke-dasharray="5,3"/>
          <path d="M105 90 h10 v10" fill="none" stroke="#dc2626" stroke-width="1.8"/>
          <text x="113" y="64" font-size="12" font-weight="800" fill="#dc2626">h (cao)</text>
          <text x="110" y="116" text-anchor="middle" font-size="12" font-weight="800" fill="#4f46e5">a (cạnh đáy)</text>
        </svg>`,

      // Minh họa lý thuyết: Hình thang
      theoryTrapezoid: () => `
        <svg viewBox="0 0 240 125" class="w-full max-w-[230px] h-auto mx-auto">
          <polygon points="65,24 175,24 215,98 25,98" fill="#d1fae5" stroke="#059669" stroke-width="2.5" stroke-linejoin="round"/>
          <line x1="65" y1="24" x2="65" y2="98" stroke="#dc2626" stroke-width="2" stroke-dasharray="5,3"/>
          <path d="M65 88 h10 v10" fill="none" stroke="#dc2626" stroke-width="1.8"/>
          <text x="120" y="16" text-anchor="middle" font-size="12" font-weight="800" fill="#059669">a (đáy bé)</text>
          <text x="72" y="64" font-size="12" font-weight="800" fill="#dc2626">h</text>
          <text x="120" y="116" text-anchor="middle" font-size="12" font-weight="800" fill="#059669">b (đáy lớn)</text>
        </svg>`,

      // Minh họa lý thuyết: Hình tròn
      theoryCircle: () => `
        <svg viewBox="0 0 220 125" class="w-full max-w-[210px] h-auto mx-auto">
          <circle cx="110" cy="60" r="46" fill="#fef3c7" stroke="#d97706" stroke-width="2.5"/>
          <line x1="64" y1="60" x2="156" y2="60" stroke="#4f46e5" stroke-width="2.2"/>
          <line x1="110" y1="60" x2="142" y2="27" stroke="#dc2626" stroke-width="2.2"/>
          <circle cx="110" cy="60" r="3.5" fill="#1e293b"/>
          <text x="102" y="54" font-size="12" font-weight="800" fill="#1e293b">O</text>
          <text x="110" y="75" text-anchor="middle" font-size="11.5" font-weight="800" fill="#4f46e5">d (đường kính)</text>
          <text x="136" y="47" font-size="11.5" font-weight="800" fill="#dc2626">r</text>
          <text x="110" y="121" text-anchor="middle" font-size="11" font-weight="700" fill="#b45309">d = 2 × r  |  π ≈ 3,14</text>
        </svg>`
    };

    // =========================================================================
    // 2. NGÂN HÀNG 50 CÂU HỎI CHUẨN XÁC (TỪ 15 ĐỀ KIỂM TRA CUỐI KÌ 1 TRONG PDF)
    //    Mỗi câu đều đã được kiểm chứng phép tính thủ công 100%!
    // =========================================================================
    // Chủ đề: 'numbers' (Số & phép tính), 'measure' (Đo lường), 'geometry' (Hình học)
    const QUESTIONS = [
      // ----------------- ĐỀ 1 (CK 1 & CK 2) -----------------
      {
        id: 'q1', exam: 1, topic: 'numbers', source: 'Đề CK số 1 · Câu 1',
        q: 'Số thập phân <strong>12,308</strong> đọc là:',
        options: ['Mười hai phẩy ba trăm tám.', 'Mười hai phẩy ba trăm tám mươi.', 'Mười hai phẩy ba trăm linh tám.', 'Mười hai phẩy ba trăm tám mươi tám.'],
        answer: 2,
        hint: 'Đọc phần nguyên → "phẩy" → đọc phần thập phân như số tự nhiên (308 đọc là ba trăm linh tám).',
        explain: 'Phần nguyên là 12 đọc là <em>mười hai</em>. Phần thập phân là 308 đọc là <em>ba trăm linh tám</em>. Vậy đọc là <strong>Mười hai phẩy ba trăm linh tám</strong>.'
      },
      {
        id: 'q2', exam: 1, topic: 'numbers', source: 'Đề CK số 1 · Câu 2',
        q: 'Giá trị của chữ số <strong>8</strong> trong số thập phân <strong>5,148</strong> là:',
        options: [F(8, 10), F(8, 100), F(8, 1000), F(8, 10000)],
        answer: 2,
        hint: 'Đếm vị trí sau dấu phẩy: hàng phần mười (1), hàng phần trăm (4), hàng phần nghìn (8).',
        explain: 'Chữ số 8 đứng ở vị trí thứ 3 sau dấu phẩy (hàng phần nghìn), nên có giá trị là ' + F(8, 1000) + '.'
      },
      {
        id: 'q3', exam: 1, topic: 'numbers', source: 'Đề CK số 1 · Câu 3',
        q: 'Hỗn số ' + M(2, 7, 1000) + ' được viết dưới dạng số thập phân là:',
        options: ['2,07', '2,007', '2,0007', '2,7'],
        answer: 1,
        hint: 'Mẫu số là 1000 có 3 chữ số 0 nên phần thập phân có đúng 3 chữ số.',
        explain: M(2, 7, 1000) + ' = 2 + 0,007 = <strong>2,007</strong> (có 3 chữ số sau dấu phẩy vì mẫu là 1 000).'
      },
      {
        id: 'q4', exam: 1, topic: 'numbers', source: 'Đề CK số 1 · Câu 4',
        q: 'Giá trị của biểu thức ' + F(7, 11) + ' + ' + F(5, 6) + ' × ' + F(12, 15) + ' là:',
        options: [F(749, 330), F(43, 33), F(43, 11), F(34, 33)],
        answer: 1,
        hint: 'Nhớ quy tắc nhân trước, cộng sau. Rút gọn tích trước khi quy đồng.',
        explain: F(5, 6) + ' × ' + F(12, 15) + ' = ' + F(60, 90) + ' = ' + F(2, 3) + '.<br>Sau đó: ' + F(7, 11) + ' + ' + F(2, 3) + ' = ' + F(21, 33) + ' + ' + F(22, 33) + ' = <strong>' + F(43, 33) + '</strong>.'
      },
      {
        id: 'q5', exam: 1, topic: 'numbers', source: 'Đề CK số 1 · Bài 1',
        q: 'Kết quả của phép chia <strong>51,1 : 3,5</strong> là:',
        options: ['14,6', '13,6', '14,8', '15,4'],
        answer: 0,
        hint: 'Bỏ dấu phẩy ở cả số bị chia và số chia (cùng nhân 10): 511 : 35.',
        explain: '51,1 : 3,5 = 511 : 35.<br>• 51 : 35 = 1 (dư 16), hạ 1 được 161.<br>• 161 : 35 = 4 (dư 21). Thêm dấu phẩy và số 0 thành 210 : 35 = 6.<br>Kết quả là <strong>14,6</strong>.'
      },
      {
        id: 'q6', exam: 1, topic: 'measure', source: 'Đề CK số 1 · Bài 2',
        q: 'Số thích hợp điền vào chỗ trống: <strong>5 m 85 mm = ... m</strong> là:',
        options: ['5,85', '5,085', '5,0085', '58,5'],
        answer: 1,
        hint: '1 m = 1 000 mm nên 85 mm = 85/1000 m.',
        explain: '5 m 85 mm = ' + M(5, 85, 1000) + ' m = <strong>5,085 m</strong>.'
      },
      {
        id: 'q7', exam: 1, topic: 'measure', source: 'Đề CK số 1 · Câu 5',
        q: 'Một đội công nhân sửa đường trong 2 ngày. Trung bình mỗi ngày sửa được <strong>99,6 m</strong>. Ngày thứ nhất sửa được <strong>111,8 m</strong>. Hỏi ngày thứ hai đội sửa được bao nhiêu mét đường?',
        options: ['90,1 m', '89,5 m', '88,1 m', '87,4 m'],
        answer: 3,
        hint: 'Tổng số mét đường sửa trong 2 ngày = Trung bình cộng × 2.',
        explain: 'Tổng số mét đường 2 ngày: 99,6 × 2 = 199,2 (m).<br>Ngày thứ hai sửa được: 199,2 − 111,8 = <strong>87,4 m</strong>.'
      },
      {
        id: 'q8', exam: 1, topic: 'geometry', source: 'Đề CK số 1 · Bài 4',
        q: 'Một tờ bìa hình tam giác có cạnh đáy bằng <strong>2,5 dm</strong> và hơn chiều cao tương ứng <strong>0,2 dm</strong>. Diện tích tờ bìa hình tam giác đó là:',
        options: ['2,875 dm²', '5,75 dm²', '3,375 dm²', '2,675 dm²'],
        answer: 0,
        hint: 'Tìm chiều cao trước: h = 2,5 − 0,2. Sau đó áp dụng S = (a × h) : 2.',
        explain: 'Chiều cao: 2,5 − 0,2 = 2,3 (dm).<br>Diện tích: (2,5 × 2,3) : 2 = 5,75 : 2 = <strong>2,875 dm²</strong>.'
      },
      {
        id: 'q9', exam: 1, topic: 'geometry', source: 'Đề CK số 1 · Câu 6',
        q: 'Mảnh đất hình thang có hai đáy là <strong>25 m</strong> và <strong>15 m</strong>, chiều cao bằng trung bình cộng hai đáy. Giá thuê trải thảm cỏ là <strong>60 000 đồng/m²</strong>. Số tiền thuê trải thảm kín mảnh đất là:',
        options: ['24 000 000 đồng', '20 000 000 đồng', '40 000 000 đồng', '48 000 000 đồng'],
        answer: 0,
        hint: 'Bước 1: h = (25 + 15) : 2. Bước 2: Tính S hình thang. Bước 3: Nhân với 60 000.',
        explain: 'Chiều cao: (25 + 15) : 2 = 20 (m).<br>Diện tích: (25 + 15) × 20 : 2 = 400 (m²).<br>Tổng tiền: 400 × 60 000 = <strong>24 000 000 đồng</strong>.'
      },
      {
        id: 'q10', exam: 1, topic: 'numbers', source: 'Đề CK số 1 · Bài 6',
        q: 'Tổng số gạo trong hai bao là <strong>92,1 kg</strong>. Nếu chuyển <strong>0,45 kg</strong> gạo từ bao thứ nhất sang bao thứ hai thì hai bao bằng nhau. Hỏi lúc đầu <strong>bao thứ nhất</strong> có bao nhiêu ki-lô-gam gạo?',
        options: ['45,6 kg', '46,5 kg', '46,05 kg', '46,95 kg'],
        answer: 1,
        hint: 'Khi bằng nhau, mỗi bao có 92,1 : 2 kg. Bao thứ nhất lúc đầu nhiều hơn sau khi chuyển đúng 0,45 kg.',
        explain: 'Khi hai bao bằng nhau, mỗi bao có: 92,1 : 2 = 46,05 (kg).<br>Lúc đầu bao thứ nhất có: 46,05 + 0,45 = <strong>46,5 kg</strong>.'
      },

      // ----------------- ĐỀ 2 (CK 2 & CK 3) -----------------
      {
        id: 'q11', exam: 2, topic: 'numbers', source: 'Đề CK số 2 · Câu 3',
        q: 'Trong các phân số dưới đây, phân số <strong>không phải</strong> là phân số thập phân là:',
        options: [F(27, 10), F(3, 25), F(7, 100), F(23, 1000)],
        answer: 1,
        hint: 'Phân số thập phân phải có mẫu số là 10; 100; 1 000;...',
        explain: 'Phân số thập phân có mẫu số là 10, 100, 1 000,... nên ' + F(3, 25) + ' (mẫu là 25) <strong>không phải</strong> là phân số thập phân.'
      },
      {
        id: 'q12', exam: 2, topic: 'numbers', source: 'Đề CK số 2 · Câu 4',
        q: 'Cho các số thập phân: <strong>8,19 ; 7,99 ; 8,89 ; 8,9</strong>. Tổng của số lớn nhất với số nhỏ nhất là:',
        options: ['16,9', '16,79', '16,89', '16,09'],
        answer: 2,
        hint: 'Lưu ý: 8,9 = 8,90 nên lớn hơn 8,89!',
        explain: 'Số lớn nhất là 8,9 (= 8,90). Số nhỏ nhất là 7,99.<br>Tổng: 8,9 + 7,99 = <strong>16,89</strong>.'
      },
      {
        id: 'q13', exam: 2, topic: 'numbers', source: 'Đề CK số 2 · Bài 5',
        q: 'Tính nhanh giá trị biểu thức: <strong>8,34 + 9,48 + 10,63 + 11,57 + 12,72 + 13,86</strong>',
        options: ['66,6', '66,06', '64,6', '65,8'],
        answer: 0,
        hint: 'Nhóm hai số đầu – cuối với nhau: (8,34 + 13,86) + (9,48 + 12,72) + (10,63 + 11,57).',
        explain: '(8,34 + 13,86) + (9,48 + 12,72) + (10,63 + 11,57)<br>= 22,2 + 22,2 + 22,2 = 22,2 × 3 = <strong>66,6</strong>.'
      },
      {
        id: 'q14', exam: 2, topic: 'numbers', source: 'Đề CK số 2 · Câu 5',
        q: 'Một ô tô chạy giờ đầu được ' + F(2, 5) + ' quãng đường, giờ thứ hai chạy được ' + F(1, 4) + ' quãng đường, giờ thứ ba chạy được <strong>28 km</strong>. Quãng đường đó dài là:',
        options: ['70 km', '80 km', '90 km', '100 km'],
        answer: 1,
        hint: 'Tìm phân số chỉ quãng đường giờ thứ ba: 1 − (2/5 + 1/4).',
        explain: 'Hai giờ đầu đi được: ' + F(2, 5) + ' + ' + F(1, 4) + ' = ' + F(13, 20) + ' (quãng đường).<br>Giờ thứ ba ứng với: 1 − ' + F(13, 20) + ' = ' + F(7, 20) + ' (quãng đường).<br>Quãng đường dài: 28 : ' + F(7, 20) + ' = <strong>80 km</strong>.'
      },
      {
        id: 'q15', exam: 2, topic: 'measure', source: 'Đề CK số 2 · Bài 2',
        q: 'Số thích hợp điền vào chỗ trống: <strong>7 m² 6 dm² = ... m²</strong> là:',
        options: ['7,6', '7,06', '7,006', '70,6'],
        answer: 1,
        hint: '1 m² = 100 dm² nên 6 dm² = 6/100 m².',
        explain: 'Vì 1 m² = 100 dm² nên 7 m² 6 dm² = ' + M(7, 6, 100) + ' m² = <strong>7,06 m²</strong>.'
      },
      {
        id: 'q16', exam: 2, topic: 'measure', source: 'Đề CK số 3 · Câu 3',
        q: 'Số thích hợp điền vào chỗ trống: <strong>' + M(16, 7, 100) + ' ha = ... m²</strong> là:',
        options: ['1 607', '160 700', '16 070', '16 070 000'],
        answer: 1,
        hint: 'Nhớ: 1 ha = 10 000 m²!',
        explain: '16 ha = 160 000 m².<br>' + F(7, 100) + ' ha = ' + F(7, 100) + ' × 10 000 = 700 m².<br>Cộng lại: 160 000 + 700 = <strong>160 700 m²</strong>.'
      },
      {
        id: 'q17', exam: 2, topic: 'geometry', source: 'Đề CK số 2 · Câu 6',
        q: 'Một miếng bìa hình tam giác có tổng độ dài đáy và chiều cao tương ứng là <strong>42,5 dm</strong>. Chiều cao kém độ dài đáy <strong>8,5 dm</strong>. Diện tích miếng bìa là:',
        options: ['426,34 dm²', '248,43 dm²', '433,5 dm²', '216,75 dm²'],
        answer: 3,
        hint: 'Dùng bài toán Tổng – Hiệu để tìm độ dài đáy và chiều cao.',
        explain: 'Độ dài đáy: (42,5 + 8,5) : 2 = 25,5 (dm).<br>Chiều cao: 25,5 − 8,5 = 17 (dm).<br>Diện tích: (25,5 × 17) : 2 = <strong>216,75 dm²</strong>.'
      },
      {
        id: 'q18', exam: 2, topic: 'geometry', source: 'Đề CK số 2 · Bài 4',
        q: 'Quan sát hình vẽ (ABED là hình vuông cạnh 3 cm, EC = 3 cm). Diện tích của <strong>hình thang ABCD</strong> là:',
        diagram: 'trapezoidSquare',
        options: ['9 cm²', '12 cm²', '13,5 cm²', '18 cm²'],
        answer: 2,
        hint: 'ABED là hình vuông nên AB = BE = AD = 3 cm. Đáy lớn DC = 3 + 3 = 6 cm.',
        explain: 'Diện tích hình vuông ABED = 3 × 3 = 9 (cm²).<br>Diện tích tam giác BEC = (3 × 3) : 2 = 4,5 (cm²).<br>Diện tích hình thang ABCD = 9 + 4,5 = <strong>13,5 cm²</strong>.'
      },
      {
        id: 'q19', exam: 2, topic: 'geometry', source: 'Đề CK số 3 · Câu 6',
        q: 'Hình vẽ bên gồm ' + F(3, 4) + ' hình tròn bán kính <strong>6 cm</strong>. <strong>Chu vi</strong> của hình bên là:',
        diagram: 'threeQuarterCircle',
        options: ['34,26 cm', '40,26 cm', '28,26 cm', '14,13 cm'],
        answer: 1,
        hint: 'Đừng quên cộng thêm 2 đoạn thẳng bán kính tạo nên góc khuyết!',
        explain: 'Chu vi cả hình tròn: 6 × 2 × 3,14 = 37,68 (cm).<br>Độ dài phần cung ' + F(3, 4) + ' đường tròn: 37,68 × ' + F(3, 4) + ' = 28,26 (cm).<br>Chu vi hình bên: 28,26 + 6 + 6 = <strong>40,26 cm</strong>.'
      },
      {
        id: 'q20', exam: 2, topic: 'geometry', source: 'Đề CK số 3 · Bài 6',
        q: 'Một thửa ruộng hình thang có đáy lớn <strong>25,6 m</strong> và hơn đáy bé <strong>52 dm</strong>. Chiều cao bằng trung bình cộng hai đáy. Diện tích thửa ruộng là:',
        options: ['529 m²', '1 058 m²', '460 m²', '512,5 m²'],
        answer: 0,
        hint: 'Chú ý đổi 52 dm = 5,2 m trước khi tính đáy bé!',
        explain: 'Đổi: 52 dm = 5,2 m.<br>Đáy bé: 25,6 − 5,2 = 20,4 (m).<br>Chiều cao: (25,6 + 20,4) : 2 = 23 (m).<br>Diện tích: (25,6 + 20,4) × 23 : 2 = <strong>529 m²</strong>.'
      },

      // ----------------- ĐỀ 3 (CK 4, CK 5 & CK 6) -----------------
      {
        id: 'q21', exam: 3, topic: 'numbers', source: 'Đề CK số 4 · Câu 1',
        q: 'Số thập phân gồm <strong>3 chục, 4 đơn vị, 1 phần mười, 6 phần trăm, 2 phần nghìn</strong> viết là:',
        options: ['34,162', '34,612', '34,062', '34,216'],
        answer: 0,
        hint: 'Phần nguyên: 34; phần thập phân lần lượt là 1, 6, 2.',
        explain: '30 + 4 + 0,1 + 0,06 + 0,002 = <strong>34,162</strong>.'
      },
      {
        id: 'q22', exam: 3, topic: 'numbers', source: 'Đề CK số 6 · Câu 1',
        q: 'Phân số thập phân tương ứng với phân số ' + F(3, 20) + ' là:',
        options: [F(15, 10), F(150, 100), F(15, 100), F(150, 10)],
        answer: 2,
        hint: 'Nhân cả tử số và mẫu số với 5 để mẫu số thành 100.',
        explain: F(3, 20) + ' = ' + F('3 × 5', '20 × 5') + ' = <strong>' + F(15, 100) + '</strong>.'
      },
      {
        id: 'q23', exam: 3, topic: 'numbers', source: 'Đề CK số 5 · Câu 4',
        q: 'Làm tròn kết quả của phép tính <strong>298,56 : 2,5</strong> đến <strong>hàng phần mười</strong> là:',
        options: ['120', '119', '119,4', '119,42'],
        answer: 2,
        hint: 'Chia cho 2,5 tương đương nhân với 0,4 (hoặc chia 2985,6 : 25).',
        explain: '298,56 : 2,5 = 119,424.<br>Chữ số hàng phần trăm là 2 (< 5) nên giữ nguyên hàng phần mười: <strong>119,4</strong>.'
      },
      {
        id: 'q24', exam: 3, topic: 'numbers', source: 'Đề CK số 4 · Bài 4',
        q: 'Tính thuận tiện: <strong>98,7 × 3,6 − 58,7 × 3,6 + 3,6 × 14,5 + 3,6 × 45,5</strong>',
        options: ['36', '360', '3 600', '324'],
        answer: 1,
        hint: 'Đặt thừa số chung là 3,6 ra ngoài ngoặc!',
        explain: '= 3,6 × (98,7 − 58,7 + 14,5 + 45,5)<br>= 3,6 × (40 + 60) = 3,6 × 100 = <strong>360</strong>.'
      },
      {
        id: 'q25', exam: 3, topic: 'measure', source: 'Đề CK số 5 · Bài 1',
        q: 'Số thích hợp điền vào chỗ trống: <strong>1 098 ha = ... km²</strong> là:',
        options: ['109,8', '10,98', '1,098', '10 980'],
        answer: 1,
        hint: '1 km² = 100 ha → đổi từ ha sang km² ta chia cho 100.',
        explain: '1 098 ha = 1 098 : 100 = <strong>10,98 km²</strong>.'
      },
      {
        id: 'q26', exam: 3, topic: 'measure', source: 'Đề CK số 4 · Bài 5',
        q: 'Cô Thư mua <strong>6,5 kg</strong> cam hết <strong>195 000 đồng</strong>. Chị Hồng mua <strong>4 kg 500 g</strong> cam cùng loại. Chị Hồng phải trả:',
        options: ['125 000 đồng', '135 000 đồng', '145 000 đồng', '150 000 đồng'],
        answer: 1,
        hint: 'Đổi 4 kg 500 g = 4,5 kg. Tìm giá tiền 1 kg cam trước.',
        explain: 'Giá 1 kg cam: 195 000 : 6,5 = 30 000 (đồng).<br>Đổi 4 kg 500 g = 4,5 kg.<br>Số tiền chị Hồng trả: 4,5 × 30 000 = <strong>135 000 đồng</strong>.'
      },
      {
        id: 'q27', exam: 3, topic: 'geometry', source: 'Đề CK số 4 · Câu 5',
        q: 'Đường kính bánh xe đạp bằng <strong>0,75 m</strong>. Nếu bánh xe lăn trên mặt đất <strong>120 vòng</strong> thì người đi xe đạp đi được:',
        options: ['259,05 m', '141,3 m', '187,6 m', '282,6 m'],
        answer: 3,
        hint: '1 vòng bánh xe = Chu vi bánh xe = d × 3,14.',
        explain: 'Chu vi bánh xe: 0,75 × 3,14 = 2,355 (m).<br>Quãng đường 120 vòng: 2,355 × 120 = <strong>282,6 m</strong>.'
      },
      {
        id: 'q28', exam: 3, topic: 'geometry', source: 'Đề CK số 5 · Bài 4',
        q: 'Tính <strong>diện tích hình tròn tâm O</strong> biết diện tích hình vuông bên ngoài bằng <strong>81 cm²</strong>.',
        diagram: 'circleInSquare',
        options: ['63,585 cm²', '28,26 cm²', '50,24 cm²', '78,5 cm²'],
        answer: 0,
        hint: '81 = 9 × 9 nên cạnh hình vuông = đường kính hình tròn = 9 cm!',
        explain: 'Vì 9 × 9 = 81 nên cạnh hình vuông (bằng đường kính hình tròn) là 9 cm.<br>Bán kính r = 9 : 2 = 4,5 (cm).<br>Diện tích hình tròn: 4,5 × 4,5 × 3,14 = <strong>63,585 cm²</strong>.'
      },
      {
        id: 'q29', exam: 3, topic: 'geometry', source: 'Đề CK số 6 · Câu 6',
        q: 'Sân vận động có kích thước như hình vẽ (phần giữa hình chữ nhật dài 90 m, hai đầu là hai nửa hình tròn bán kính 30 m). <strong>Diện tích</strong> sân vận động là:',
        diagram: 'stadium',
        options: ['8 262 m²', '8 226 m²', '8 626 m²', '8 662 m²'],
        answer: 1,
        hint: '2 nửa hình tròn ghép lại thành 1 hình tròn r = 30 m. Chiều rộng HCN là d = 30 × 2 = 60 m.',
        explain: 'Diện tích HCN giữa: 90 × (30 × 2) = 90 × 60 = 5 400 (m²).<br>Diện tích 2 nửa hình tròn (= 1 hình tròn): 30 × 30 × 3,14 = 2 826 (m²).<br>Tổng diện tích: 5 400 + 2 826 = <strong>8 226 m²</strong>.'
      },
      {
        id: 'q30', exam: 3, topic: 'geometry', source: 'Đề CK số 6 · Bài 5',
        q: 'Hà ghép một tờ giấy hình vuông và một tam giác vuông có diện tích <strong>75,6 cm²</strong>, đáy <strong>12,6 cm</strong> thành hình thang vuông. Diện tích hình thang vuông là:',
        diagram: 'trapezoidRightTriangle',
        options: ['144 cm²', '219,6 cm²', '196,6 cm²', '229,6 cm²'],
        answer: 1,
        hint: 'Chiều cao tam giác = (S × 2) : đáy, và nó chính là cạnh của hình vuông!',
        explain: 'Chiều cao tam giác (= cạnh hình vuông): (75,6 × 2) : 12,6 = 12 (cm).<br>Diện tích hình vuông: 12 × 12 = 144 (cm²).<br>Diện tích hình thang: 144 + 75,6 = <strong>219,6 cm²</strong>.'
      },

      // ----------------- ĐỀ 4 (CK 7, CK 8 & CK 9) -----------------
      {
        id: 'q31', exam: 4, topic: 'numbers', source: 'Đề CK số 8 · Câu 1',
        q: 'Số thập phân <strong>108,354</strong> đọc là:',
        options: ['Một trăm linh tám phẩy ba trăm năm mươi', 'Một trăm linh tám phẩy ba trăm năm bốn', 'Một trăm linh tám phẩy ba trăm năm mươi tư', 'Một trăm linh tám ba trăm năm mươi tư'],
        answer: 2,
        hint: 'Số 4 đứng ở hàng cuối sau số 5 nên đọc là "tư".',
        explain: 'Số 108,354 đọc chuẩn là: <strong>Một trăm linh tám phẩy ba trăm năm mươi tư</strong>.'
      },
      {
        id: 'q32', exam: 4, topic: 'numbers', source: 'Đề CK số 9 · Câu 2',
        q: 'Làm tròn số thập phân <strong>3,6575</strong> đến <strong>hàng phần nghìn</strong> ta được:',
        options: ['3,658', '3,657', '3,66', '3,65'],
        answer: 0,
        hint: 'Chữ số hàng phần nghìn là 7; chữ số ngay sau nó là 5 (≥ 5) nên làm tròn lên!',
        explain: 'Vì chữ số ngay bên phải hàng phần nghìn là 5 (≥ 5), ta cộng thêm 1 vào 7 → <strong>3,658</strong>.'
      },
      {
        id: 'q33', exam: 4, topic: 'numbers', source: 'Đề CK số 8 · Câu 4',
        q: 'Giá trị của biểu thức <strong>5,73 + 4,27 × 8,7</strong> là:',
        options: ['87', '42,879', '42,779', '54,121'],
        answer: 1,
        hint: 'Cẩn thận bẫy! KHÔNG được cộng 5,73 + 4,27 trước, phải nhân trước!',
        explain: 'Thực hiện phép nhân trước:<br>4,27 × 8,7 = 37,149.<br>Sau đó cộng: 5,73 + 37,149 = <strong>42,879</strong>.'
      },
      {
        id: 'q34', exam: 4, topic: 'numbers', source: 'Đề CK số 9 · Bài 3',
        q: 'Tính thuận tiện: <strong>159,63 × 0,1 − 0,1 × 58,63 − 0,1</strong>',
        options: ['10', '10,1', '100', '1'],
        answer: 0,
        hint: 'Viết số hạng cuối − 0,1 thành − 0,1 × 1 rồi đặt 0,1 ra ngoài.',
        explain: '= 0,1 × (159,63 − 58,63 − 1)<br>= 0,1 × (101 − 1) = 0,1 × 100 = <strong>10</strong>.'
      },
      {
        id: 'q35', exam: 4, topic: 'measure', source: 'Đề CK số 8 · Câu 3',
        q: 'Số thập phân thích hợp điền vào chỗ trống: <strong>20 km² 5 ha = ... km²</strong> là:',
        options: ['25', '20,5', '20,05', '20,005'],
        answer: 2,
        hint: '1 km² = 100 ha → 5 ha = 5/100 km².',
        explain: '20 km² 5 ha = ' + M(20, 5, 100) + ' km² = <strong>20,05 km²</strong>.'
      },
      {
        id: 'q36', exam: 4, topic: 'measure', source: 'Đề CK số 9 · Câu 6',
        q: 'Ba xe chở gạo: Xe I và II chở <strong>32,7 tạ</strong>; xe II và III chở <strong>30,5 tạ</strong>; xe III và I chở <strong>34,6 tạ</strong>. Vậy <strong>xe I</strong> chở số gạo là:',
        options: ['18,4 tạ', '67,3 tạ', '14,8 tạ', '63,7 tạ'],
        answer: 0,
        hint: 'Cộng cả 3 tổng sẽ được 2 lần tổng gạo 3 xe! Chia 2 rồi trừ đi (II + III).',
        explain: 'Tổng gạo cả 3 xe: (32,7 + 30,5 + 34,6) : 2 = 97,8 : 2 = 48,9 (tạ).<br>Xe I chở: 48,9 − 30,5 = <strong>18,4 tạ</strong>.'
      },
      {
        id: 'q37', exam: 4, topic: 'geometry', source: 'Đề CK số 7 · Câu 5',
        q: 'Hòa cắt đôi một tờ giấy tam giác thành hai mảnh bằng nhau, mỗi mảnh có diện tích <strong>22,95 cm²</strong>. Tờ giấy ban đầu có chiều cao <strong>8,5 cm</strong>. Độ dài cạnh đáy tương ứng là:',
        options: ['10,6 cm', '10,8 cm', '10,4 cm', '10,2 cm'],
        answer: 1,
        hint: 'Tìm diện tích cả tờ giấy ban đầu trước: 22,95 × 2.',
        explain: 'Diện tích tờ giấy ban đầu: 22,95 × 2 = 45,9 (cm²).<br>Độ dài cạnh đáy: (45,9 × 2) : 8,5 = 91,8 : 8,5 = <strong>10,8 cm</strong>.'
      },
      {
        id: 'q38', exam: 4, topic: 'geometry', source: 'Đề CK số 7 · Bài 3',
        q: 'Cho hình bình hành ABCD có <strong>AE = EC = 5,4 cm</strong> và <strong>CD = 9 cm</strong> (AF ⊥ DC, CE ⊥ AB). Diện tích <strong>tam giác ADC</strong> là:',
        diagram: 'parallelogramADC',
        options: ['48,6 cm²', '24,3 cm²', '29,16 cm²', '14,58 cm²'],
        answer: 1,
        hint: 'Chiều cao ứng với đáy CD của tam giác ADC chính là EC = 5,4 cm!',
        explain: 'Vì AB // CD nên chiều cao hạ từ A xuống CD bằng CE = 5,4 cm.<br>Diện tích tam giác ADC: (9 × 5,4) : 2 = <strong>24,3 cm²</strong>.'
      },
      {
        id: 'q39', exam: 4, topic: 'geometry', source: 'Đề CK số 8 · Câu 5',
        q: 'Một hình thang có tổng độ dài hai đáy là <strong>98 cm</strong>, chiều cao bằng ' + F(1, 4) + ' tổng độ dài hai đáy. Diện tích hình thang là:',
        options: ['1 200,5 cm²', '1 840,2 cm²', '2 401 cm²', '1 502,4 cm²'],
        answer: 0,
        hint: 'Tính chiều cao h = 98 : 4 rồi thay vào công thức S = (tổng hai đáy) × h : 2.',
        explain: 'Chiều cao: 98 : 4 = 24,5 (cm).<br>Diện tích: (98 × 24,5) : 2 = 49 × 24,5 = <strong>1 200,5 cm²</strong>.'
      },
      {
        id: 'q40', exam: 4, topic: 'geometry', source: 'Đề CK số 9 · Câu 5',
        q: 'Khu vườn hình thang có diện tích <strong>123,48 m²</strong>, chiều cao <strong>9,8 m</strong>, đáy lớn <strong>14,6 m</strong>. Độ dài <strong>đáy bé</strong> là:',
        options: ['10,3 m', '10,4 m', '10,5 m', '10,6 m'],
        answer: 3,
        hint: 'Tìm tổng hai đáy trước: a + b = (S × 2) : h.',
        explain: 'Tổng độ dài hai đáy: (123,48 × 2) : 9,8 = 246,96 : 9,8 = 25,2 (m).<br>Đáy bé: 25,2 − 14,6 = <strong>10,6 m</strong>.'
      },

      // ----------------- ĐỀ 5 (CK 10, 11, 12, 13, 14 & 15) -----------------
      {
        id: 'q41', exam: 5, topic: 'numbers', source: 'Đề CK số 15 · Câu 3',
        q: 'Kết quả của phép tính <strong>23,4 × 0,001</strong> là:',
        options: ['0,234', '0,0234', '0,00234', '2 340'],
        answer: 1,
        hint: 'Nhân với 0,001 thì dời dấu phẩy sang TRÁI 3 chữ số.',
        explain: 'Dời dấu phẩy của 23,4 sang trái 3 chữ số ta được <strong>0,0234</strong>.'
      },
      {
        id: 'q42', exam: 5, topic: 'numbers', source: 'Đề CK số 13 · Câu 3',
        q: 'Hỗn số ' + M(7, 6, 125) + ' được viết dưới dạng số thập phân là:',
        options: ['7,48', '7,006', '7,6', '7,048'],
        answer: 3,
        hint: 'Nhân cả tử và mẫu của 6/125 với 8 để đưa mẫu số về 1 000.',
        explain: F(6, 125) + ' = ' + F('6 × 8', '125 × 8') + ' = ' + F(48, 1000) + ' = 0,048.<br>Vậy ' + M(7, 6, 125) + ' = <strong>7,048</strong>.'
      },
      {
        id: 'q43', exam: 5, topic: 'numbers', source: 'Đề CK số 15 · Câu 4',
        q: 'Trong số <strong>279,834</strong>, giá trị của chữ số <strong>9</strong> gấp giá trị của chữ số <strong>3</strong> số lần là:',
        options: ['30 lần', '3 lần', '300 lần', '3 000 lần'],
        answer: 2,
        hint: 'Chữ số 9 có giá trị 9; chữ số 3 có giá trị 0,03. Lấy 9 : 0,03.',
        explain: 'Giá trị của chữ số 9 là 9. Giá trị của chữ số 3 là 0,03.<br>Số lần gấp: 9 : 0,03 = 900 : 3 = <strong>300 lần</strong>.'
      },
      {
        id: 'q44', exam: 5, topic: 'numbers', source: 'Đề CK số 14 · Bài 4',
        q: 'Tính nhanh: <strong>14,45 : 0,2 + 14,45 : 0,25 + 14,45 : 0,125 + 14,45 : 0,5 + 14,45</strong>',
        options: ['144,5', '289', '274,55', '303,45'],
        answer: 1,
        hint: 'Đổi các phép chia thành phép nhân: :0,2 = ×5 ; :0,25 = ×4 ; :0,125 = ×8 ; :0,5 = ×2.',
        explain: '= 14,45 × (5 + 4 + 8 + 2 + 1)<br>= 14,45 × 20 = <strong>289</strong>.'
      },
      {
        id: 'q45', exam: 5, topic: 'measure', source: 'Đề CK số 11 · Câu 6',
        q: 'Cô Hiền có <strong>12 l</strong> sữa tươi. Cô dùng ' + F(1, 4) + ' số sữa để làm bánh và ' + F(2, 5) + ' số sữa để pha trà sữa. Cô còn lại số <strong>mi-li-lít</strong> sữa là:',
        options: ['4,2 ml', '420 ml', '4 200 ml', '4,02 ml'],
        answer: 2,
        hint: 'Tìm phân số chỉ lượng sữa còn lại, nhân với 12 rồi nhớ đổi lít → ml (× 1 000)!',
        explain: 'Phân số chỉ lượng sữa còn lại: 1 − (' + F(1, 4) + ' + ' + F(2, 5) + ') = 1 − ' + F(13, 20) + ' = ' + F(7, 20) + '.<br>Số lít còn lại: 12 × ' + F(7, 20) + ' = 4,2 (l) = <strong>4 200 ml</strong>.'
      },
      {
        id: 'q46', exam: 5, topic: 'geometry', source: 'Đề CK số 12 · Câu 5',
        q: 'Quan sát hình vẽ trên lưới ô vuông (cạnh mỗi ô 1 cm). <strong>Diện tích hình tam giác ABC</strong> là:',
        diagram: 'gridTriangle',
        options: ['7,5 cm²', '4,5 cm²', '15 cm²', '9 cm²'],
        answer: 2,
        hint: 'Đếm số ô vuông cạnh đáy BC và đường cao AH.',
        explain: 'Đáy BC = 6 ô = 6 cm. Đường cao AH = 5 ô = 5 cm.<br>Diện tích tam giác ABC: (6 × 5) : 2 = <strong>15 cm²</strong>.'
      },
      {
        id: 'q47', exam: 5, topic: 'geometry', source: 'Đề CK số 11 · Bài 4',
        q: 'Hình vẽ bên có diện tích hình tam giác bằng <strong>600 cm²</strong>, độ dài đáy là <strong>40 cm</strong>. <strong>Chu vi hình tròn</strong> là:',
        diagram: 'triangleInCircle',
        options: ['47,1 cm', '94,2 cm', '125,6 cm', '188,4 cm'],
        answer: 1,
        hint: 'Chiều cao tam giác chính là đường kính hình tròn: h = (S × 2) : đáy.',
        explain: 'Đường kính hình tròn (= chiều cao tam giác): (600 × 2) : 40 = 30 (cm).<br>Chu vi hình tròn: 30 × 3,14 = <strong>94,2 cm</strong>.'
      },
      {
        id: 'q48', exam: 5, topic: 'geometry', source: 'Đề CK số 13 · Câu 6',
        q: 'Mai vẽ hai hình tròn cùng tâm O. Bán kính hình tròn lớn <strong>6,5 cm</strong>, hình tròn nhỏ <strong>4,5 cm</strong>. Diện tích phần tô màu vàng (hình vành khăn) là:',
        diagram: 'annulus',
        options: ['68,08 cm²', '68,09 cm²', '69,08 cm²', '69,09 cm²'],
        answer: 2,
        hint: 'Diện tích phần vàng = S tròn lớn − S tròn nhỏ = (R×R − r×r) × 3,14.',
        explain: 'S lớn = 6,5 × 6,5 × 3,14 = 132,665 (cm²).<br>S nhỏ = 4,5 × 4,5 × 3,14 = 63,585 (cm²).<br>Phần tô vàng: 132,665 − 63,585 = <strong>69,08 cm²</strong>.'
      },
      {
        id: 'q49', exam: 5, topic: 'geometry', source: 'Đề CK số 14 · Câu 6',
        q: 'Biển báo hình tròn đường kính <strong>70 cm</strong>. Chính giữa sơn hình chữ nhật trắng dài <strong>50 cm</strong>, rộng <strong>10 cm</strong>. Diện tích phần sơn màu đỏ là:',
        diagram: 'trafficSign',
        options: ['3 846,5 cm²', '3 346,5 cm²', '3 345,6 cm²', '1 965 cm²'],
        answer: 1,
        hint: 'Bán kính r = 70 : 2 = 35 cm. Trừ đi diện tích hình chữ nhật trắng 50 × 10.',
        explain: 'Bán kính: 70 : 2 = 35 (cm).<br>S biển báo: 35 × 35 × 3,14 = 3 846,5 (cm²).<br>S chữ nhật trắng: 50 × 10 = 500 (cm²).<br>Phần sơn đỏ: 3 846,5 − 500 = <strong>3 346,5 cm²</strong>.'
      },
      {
        id: 'q50', exam: 5, topic: 'geometry', source: 'Đề CK số 13 · Bài 4',
        q: 'Mỗi ngày Nhung chạy <strong>1 vòng</strong> xung quanh hồ dạng <strong>nửa hình tròn</strong> đường kính <strong>320 m</strong>. Quãng đường Nhung chạy được là bao nhiêu <strong>ki-lô-mét</strong>?',
        diagram: 'semiCircleLake',
        options: ['0,5024 km', '0,8224 km', '1,3248 km', '822,4 km'],
        answer: 1,
        hint: 'Chu vi hồ nửa hình tròn = Nửa đường tròn + Đường kính! Sau đó đổi m → km.',
        explain: 'Nửa chu vi đường tròn: (320 × 3,14) : 2 = 502,4 (m).<br>1 vòng quanh hồ: 502,4 + 320 = 822,4 (m).<br>Đổi ra km: 822,4 : 1 000 = <strong>0,8224 km</strong>.'
      },

      // ----------------- CÂU HỎI MỞ RỘNG (CHO LUYỆN CHUYÊN ĐỀ & NGẪU NHIÊN) -----------------
      {
        id: 'q51', exam: 0, topic: 'measure', source: 'Đề CK số 5 · Bài 5',
        q: 'Thửa ruộng hình thang đáy lớn <strong>30 m</strong>, đáy bé <strong>12,5 m</strong>, chiều cao bằng ' + F(3, 5) + ' đáy lớn. Cứ 1 m² thu <strong>0,8 kg</strong> rau. Cả thửa ruộng thu được bao nhiêu <strong>tạ</strong> rau?',
        options: ['30,6 tạ', '3,06 tạ', '306 tạ', '2,86 tạ'],
        answer: 1,
        hint: 'Tính chiều cao = 30 × 3/5, diện tích, số kg rau rồi đổi kg → tạ (chia 100)!',
        explain: 'Chiều cao: 30 × ' + F(3, 5) + ' = 18 (m).<br>Diện tích: (30 + 12,5) × 18 : 2 = 382,5 (m²).<br>Khối lượng rau: 382,5 × 0,8 = 306 (kg) = <strong>3,06 tạ</strong>.'
      },
      {
        id: 'q52', exam: 0, topic: 'measure', source: 'Đề CK số 8 · Câu 6',
        q: 'Hồ nước hình chữ nhật dài <strong>320,5 m</strong>, rộng <strong>125,5 m</strong>. Tùng đạp xe <strong>3 vòng</strong> quanh hồ hết <strong>0,2 giờ</strong>. Trung bình mỗi phút Tùng đi được:',
        options: ['220 m', '221 m', '222 m', '223 m'],
        answer: 3,
        hint: 'Đổi 0,2 giờ = 0,2 × 60 = 12 phút!',
        explain: 'Chu vi hồ: (320,5 + 125,5) × 2 = 892 (m).<br>3 vòng: 892 × 3 = 2 676 (m).<br>Đổi 0,2 giờ = 12 phút. Mỗi phút đi: 2 676 : 12 = <strong>223 m</strong>.'
      },
      {
        id: 'q53', exam: 0, topic: 'measure', source: 'Đề CK số 12 · Bài 5',
        q: 'San lấp mảnh đất hình thang hai đáy <strong>12 m, 8 m</strong>, chiều cao <strong>6 m</strong>. Cứ 1 m² cần <strong>1,5 tấn</strong> cát; mỗi chuyến xe chở <strong>7,5 tấn</strong>. Cần số chuyến xe là:',
        options: ['10 chuyến', '12 chuyến', '15 chuyến', '16 chuyến'],
        answer: 1,
        hint: 'Tìm S hình thang → nhân 1,5 ra tổng số tấn cát → chia 7,5.',
        explain: 'Diện tích đất: (12 + 8) × 6 : 2 = 60 (m²).<br>Tổng cát cần: 60 × 1,5 = 90 (tấn).<br>Số chuyến xe: 90 : 7,5 = <strong>12 chuyến</strong>.'
      },
      {
        id: 'q54', exam: 0, topic: 'geometry', source: 'Đề CK số 15 · Bài 4',
        q: 'Quỳnh cắt tấm bìa hình tròn bán kính <strong>130 mm</strong> thành <strong>8 miếng</strong> có diện tích bằng nhau. Diện tích mỗi miếng tính theo <strong>xăng-ti-mét vuông</strong> là:',
        diagram: 'pie8',
        options: ['66,3325 cm²', '530,66 cm²', '6,63325 cm²', '68,25 cm²'],
        answer: 0,
        hint: 'Đổi 130 mm = 13 cm trước khi tính diện tích hình tròn!',
        explain: 'Đổi: 130 mm = 13 cm.<br>Diện tích cả hình tròn: 13 × 13 × 3,14 = 530,66 (cm²).<br>Diện tích mỗi miếng: 530,66 : 8 = <strong>66,3325 cm²</strong>.'
      },
      {
        id: 'q55', exam: 0, topic: 'measure', source: 'Đề CK số 6 · Bài 2',
        q: 'Số thích hợp điền vào chỗ trống: <strong>2,390 ha = ... m²</strong> là:',
        options: ['2 390', '23 900', '239 000', '239'],
        answer: 1,
        hint: '1 ha = 10 000 m² → dời dấu phẩy sang phải 4 chữ số.',
        explain: '2,390 × 10 000 = <strong>23 900 m²</strong>.'
      }
    ];

    // Danh sách 5 đề tổng hợp
    const EXAM_LIST = [
      { id: 1, title: 'Đề kiểm tra số 1', desc: 'Cơ bản – Đọc viết số thập phân, phép tính, tam giác & hình thang', color: 'from-indigo-500 to-blue-600', icon: '📘', mins: 25 },
      { id: 2, title: 'Đề kiểm tra số 2', desc: 'Phân số thập phân, đổi ha–m², chu vi 3/4 hình tròn (có hình vẽ)', color: 'from-emerald-500 to-teal-600', icon: '📗', mins: 25 },
      { id: 3, title: 'Đề kiểm tra số 3', desc: 'Tính nhanh, bánh xe đạp, sân vận động & hình ghép (có hình vẽ)', color: 'from-amber-500 to-orange-600', icon: '📙', mins: 30 },
      { id: 4, title: 'Đề kiểm tra số 4', desc: 'Làm tròn, thứ tự phép tính, hình bình hành & bài toán nâng cao', color: 'from-violet-500 to-purple-600', icon: '📕', mins: 30 },
      { id: 5, title: 'Đề kiểm tra số 5', desc: 'Tổng hợp khó – Lưới ô vuông, vành khăn, biển báo, hồ nửa tròn', color: 'from-rose-500 to-pink-600', icon: '📓', mins: 35 }
    ];

    // Flashcards ôn công thức trước khi làm
    const FLASHCARDS = [
      { front: 'Công thức tính diện tích Hình tam giác?', back: '<strong>S = (a × h) : 2</strong><br><span class="text-xs opacity-90">Độ dài đáy × chiều cao (cùng đơn vị đo) rồi chia 2.</span>' },
      { front: 'Biết diện tích S và chiều cao h của tam giác, tìm đáy a?', back: '<strong>a = (S × 2) : h</strong><br><span class="text-xs opacity-90">Đừng quên nhân S với 2 trước khi chia!</span>' },
      { front: 'Công thức tính diện tích Hình thang?', back: '<strong>S = (a + b) × h : 2</strong><br><span class="text-xs opacity-90">Tổng độ dài hai đáy × chiều cao rồi chia 2.</span>' },
      { front: 'Công thức tính Chu vi Hình tròn?', back: '<strong>C = d × 3,14 = r × 2 × 3,14</strong><br><span class="text-xs opacity-90">d là đường kính, r là bán kính.</span>' },
      { front: 'Công thức tính Diện tích Hình tròn?', back: '<strong>S = r × r × 3,14</strong><br><span class="text-xs opacity-90">Phải dùng bán kính r = d : 2.</span>' },
      { front: '1 ha bằng bao nhiêu m²? 1 km² bằng bao nhiêu ha?', back: '<strong>1 ha = 10 000 m²</strong><br><strong>1 km² = 100 ha = 1 000 000 m²</strong>' },
      { front: 'Muốn chia một số cho 0,25 hoặc 0,125 thật nhanh?', back: '<strong>a : 0,25 = a × 4</strong><br><strong>a : 0,125 = a × 8</strong><br><span class="text-xs opacity-90">Tương tự: : 0,5 = × 2 ; : 0,2 = × 5</span>' },
      { front: 'Chu vi hồ dạng nửa hình tròn đường kính d?', back: '<strong>C = (d × 3,14) : 2 + d</strong><br><span class="text-xs opacity-90">Phải cộng thêm đoạn đường kính khép kín!</span>' }
    ];

    const TOPIC_LABELS = {
      numbers: 'Số & Phép tính',
      measure: 'Đo lường',
      geometry: 'Hình học'
    };

    // =========================================================================
    // 3. TRẠNG THÁI ỨNG DỤNG (STATE) & LƯU TRỮ AN TOÀN
    // =========================================================================
    let soundEnabled = true;
    let quizMode = 'practice'; // 'practice' | 'exam'
    let activeTheoryTab = 'numbers';
    let currentQuizQuestions = [];
    let currentQuizTitle = '';
    let currentQuizKey = '';
    let currentIndex = 0;
    let userAnswers = []; // Lưu index đáp án (0-3) hoặc null
    let flagged = [];     // Lưu boolean đánh dấu xem lại
    let revealedHints = [];
    let quizSubmitted = false;
    let elapsedSeconds = 0;
    let remainingSeconds = 0;
    let timerInterval = null;
    let flippedCardSet = new Set();

    // Lưu lịch sử an toàn với try/catch
    function loadHistory() {
      try {
        const raw = localStorage.getItem('toan5_ck1_history');
        return raw ? JSON.parse(raw) : [];
      } catch (e) {
        return [];
      }
    }
    function saveHistory(items) {
      try {
        localStorage.setItem('toan5_ck1_history', JSON.stringify(items.slice(0, 40)));
      } catch (e) { /* Bỏ qua nếu bộ nhớ bị khóa */ }
    }

    // Hiệu ứng âm thanh bằng Tone.js
    let synth = null;
    function playSound(type) {
      if (!soundEnabled) return;
      try {
        if (typeof Tone === 'undefined') return;
        if (!synth) {
          synth = new Tone.PolySynth(Tone.Synth).toDestination();
          synth.volume.value = -10;
        }
        Tone.start().catch(() => {});
        const now = Tone.now();
        if (type === 'correct') {
          synth.triggerAttackRelease('C5', '16n', now);
          synth.triggerAttackRelease('E5', '16n', now + 0.08);
          synth.triggerAttackRelease('G5', '8n', now + 0.16);
        } else if (type === 'wrong') {
          synth.triggerAttackRelease('E3', '16n', now);
          synth.triggerAttackRelease('D3', '8n', now + 0.1);
        } else if (type === 'click') {
          synth.triggerAttackRelease('G4', '32n', now);
        } else if (type === 'finish') {
          ['C5', 'E5', 'G5', 'C6'].forEach((n, i) => synth.triggerAttackRelease(n, '8n', now + i * 0.11));
        }
      } catch (e) { /* An toàn nếu trình duyệt chặn audio */ }
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById('iconSoundOn').classList.toggle('hidden', !soundEnabled);
      document.getElementById('iconSoundOff').classList.toggle('hidden', soundEnabled);
      showToast(soundEnabled ? '🔊 Đã bật âm thanh' : '🔇 Đã tắt âm thanh');
    }

    function toggleTheme() {
      const isDark = document.documentElement.classList.toggle('dark');
      try { localStorage.setItem('toan5_theme', isDark ? 'dark' : 'light'); } catch (e) {}
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(el._t);
      el._t = setTimeout(() => el.classList.add('hidden'), 2200);
    }

    // Modal xác nhận tùy chỉnh thay thế confirm()
    let pendingDialogAction = null;
    function showDialog({ title, message, confirmText = 'Đồng ý', cancelText = 'Hủy', confirmClass = 'bg-indigo-600 hover:bg-indigo-700', onConfirm }) {
      document.getElementById('dialogTitle').textContent = title;
      document.getElementById('dialogMessage').textContent = message;
      const btn = document.getElementById('dialogConfirmBtn');
      btn.textContent = confirmText;
      btn.className = `pressable px-5 py-2.5 rounded-xl text-white text-sm font-bold ${confirmClass}`;
      document.getElementById('dialogCancelBtn').textContent = cancelText;
      pendingDialogAction = onConfirm;
      document.getElementById('dialogModal').classList.remove('hidden');
    }
    function closeDialog() {
      document.getElementById('dialogModal').classList.add('hidden');
      pendingDialogAction = null;
    }
    document.getElementById('dialogConfirmBtn').addEventListener('click', () => {
      const action = pendingDialogAction;
      closeDialog();
      if (action) action();
    });

    // =========================================================================
    // 4. ĐIỀU HƯỚNG GIỮA CÁC MÀN HÌNH (VIEWS)
    // =========================================================================
    function switchView(name) {
      if (name !== 'quiz') stopTimer();
      ['theory', 'exams', 'quiz', 'result', 'history'].forEach(v => {
        document.getElementById(`view-${v}`).classList.toggle('hidden', v !== name);
      });
      // Highlight tab đang chọn
      document.querySelectorAll('.nav-btn').forEach(btn => {
        const active = btn.dataset.nav === name;
        btn.className = btn.className.replace(/bg-white|dark:bg-slate-700|bg-indigo-600|text-indigo-700|text-white|shadow-sm|text-slate-600|dark:text-slate-300/g, '').trim();
        if (btn.closest('nav')) {
          btn.className = `nav-btn px-3.5 py-1.5 rounded-lg text-sm font-semibold transition-all ${active ? 'bg-white dark:bg-slate-700 text-indigo-700 dark:text-white shadow-sm' : 'text-slate-600 dark:text-slate-300 hover:text-slate-900'}`;
        } else {
          btn.className = `nav-btn flex-1 py-2 rounded-xl text-xs font-semibold text-center transition-all ${active ? 'bg-indigo-600 text-white shadow-sm' : 'text-slate-600 dark:text-slate-300 bg-slate-100 dark:bg-slate-800'}`;
        }
      });

      if (name === 'exams') renderExamCards();
      if (name === 'history') renderHistory();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // =========================================================================
    // 5. NỘI DUNG LÝ THUYẾT CẦN NHỚ (SỐ, ĐO LƯỜNG, HÌNH HỌC, FLASHCARDS)
    // =========================================================================
    function switchTheoryTab(tab) {
      activeTheoryTab = tab;
      document.querySelectorAll('.theory-tab').forEach(b => {
        const active = b.dataset.ttab === tab;
        b.className = `theory-tab px-4 py-2.5 rounded-2xl text-sm font-bold border transition-all flex items-center gap-2 ${
          active
            ? 'bg-indigo-600 text-white border-indigo-600 shadow-md shadow-indigo-500/20'
            : 'bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-800 hover:border-indigo-300'
        }`;
      });
      renderTheoryContent();
    }

    function renderTheoryContent() {
      const box = document.getElementById('theory-content');
      if (activeTheoryTab === 'numbers') {
        box.innerHTML = `
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
            <!-- Bảng cấu tạo số thập phân -->
            <div class="lg:col-span-2 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-sm space-y-4">
              <h3 class="font-extrabold text-lg text-slate-900 dark:text-white flex items-center gap-2">
                <span class="w-8 h-8 rounded-xl bg-indigo-100 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-300 flex items-center justify-center text-sm font-extrabold">A</span>
                Cấu tạo &amp; Hàng của số thập phân (Ví dụ: 328,467)
              </h3>
              <div class="overflow-x-auto">
                <table class="w-full min-w-[540px] text-center border-collapse rounded-2xl overflow-hidden text-sm">
                  <thead>
                    <tr>
                      <th colspan="3" class="bg-indigo-600 text-white py-2 px-3 font-bold">Phần nguyên</th>
                      <th class="bg-rose-500 text-white py-2 px-2 w-10 font-extrabold">,</th>
                      <th colspan="3" class="bg-violet-600 text-white py-2 px-3 font-bold">Phần thập phân</th>
                    </tr>
                    <tr class="bg-slate-100 dark:bg-slate-800 text-xs font-bold text-slate-600 dark:text-slate-300">
                      <th class="py-2 border border-slate-200 dark:border-slate-700">Hàng trăm</th>
                      <th class="py-2 border border-slate-200 dark:border-slate-700">Hàng chục</th>
                      <th class="py-2 border border-slate-200 dark:border-slate-700">Hàng đơn vị</th>
                      <th class="py-2 border border-slate-200 dark:border-slate-700 text-rose-600">,</th>
                      <th class="py-2 border border-slate-200 dark:border-slate-700">Phần mười (${F(1,10)})</th>
                      <th class="py-2 border border-slate-200 dark:border-slate-700">Phần trăm (${F(1,100)})</th>
                      <th class="py-2 border border-slate-200 dark:border-slate-700">Phần nghìn (${F(1,1000)})</th>
                    </tr>
                  </thead>
                  <tbody class="font-extrabold text-xl">
                    <tr>
                      <td class="py-3 border border-slate-200 dark:border-slate-700 text-indigo-700 dark:text-indigo-300">3</td>
                      <td class="py-3 border border-slate-200 dark:border-slate-700 text-indigo-700 dark:text-indigo-300">2</td>
                      <td class="py-3 border border-slate-200 dark:border-slate-700 text-indigo-700 dark:text-indigo-300">8</td>
                      <td class="py-3 border border-slate-200 dark:border-slate-700 text-rose-500">,</td>
                      <td class="py-3 border border-slate-200 dark:border-slate-700 text-violet-700 dark:text-violet-300">4</td>
                      <td class="py-3 border border-slate-200 dark:border-slate-700 text-violet-700 dark:text-violet-300">6</td>
                      <td class="py-3 border border-slate-200 dark:border-slate-700 text-violet-700 dark:text-violet-300">7</td>
                    </tr>
                  </tbody>
                </table>
              </div>
              <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 bg-slate-50 dark:bg-slate-800/60 p-3 rounded-xl">
                💡 <strong>Quy tắc đọc &amp; so sánh:</strong> Đọc từ trái sang phải (nguyên → "phẩy" → thập phân). Có thể thêm hoặc bớt chữ số 0 ở tận cùng bên phải phần thập phân mà giá trị không đổi (ví dụ: <strong>8,9 = 8,90</strong>).
              </p>
            </div>

            <!-- Phân số thập phân & Hỗn số -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-sm space-y-3">
              <h3 class="font-extrabold text-base sm:text-lg text-slate-900 dark:text-white flex items-center gap-2">
                <span class="w-8 h-8 rounded-xl bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-300 flex items-center justify-center text-sm font-extrabold">B</span>
                Phân số thập phân &amp; Hỗn số
              </h3>
              <ul class="space-y-2.5 text-sm text-slate-700 dark:text-slate-200 leading-relaxed">
                <li>• <strong>Phân số thập phân</strong> có mẫu là 10; 100; 1 000; ...<br><span class="text-xs text-slate-500">Ví dụ: ${F(3,20)} = ${F('3×5','20×5')} = ${F(15,100)} = 0,15 &nbsp;|&nbsp; ${F(6,125)} = ${F('6×8','125×8')} = ${F(48,1000)} = 0,048</span></li>
                <li>• <strong>Hỗn số</strong> gồm phần nguyên và phần phân số (&lt; 1):<br>${M(2,7,1000)} = 2 + 0,007 = <strong>2,007</strong> (đếm đúng số 0 ở mẫu số!).</li>
                <li>• <strong>Đổi hỗn số → phân số:</strong> ${F('nguyên × mẫu + tử', 'mẫu')}.</li>
              </ul>
            </div>

            <!-- Làm tròn số thập phân -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-sm space-y-3">
              <h3 class="font-extrabold text-base sm:text-lg text-slate-900 dark:text-white flex items-center gap-2">
                <span class="w-8 h-8 rounded-xl bg-amber-100 dark:bg-amber-950 text-amber-600 dark:text-amber-300 flex items-center justify-center text-sm font-extrabold">C</span>
                Quy tắc làm tròn số thập phân
              </h3>
              <ul class="space-y-2.5 text-sm text-slate-700 dark:text-slate-200 leading-relaxed">
                <li>• Nhìn chữ số <strong>ngay bên phải</strong> hàng cần làm tròn:</li>
                <li class="px-3 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/40 text-rose-800 dark:text-rose-200">Từ <strong>0 đến 4</strong> → <strong>Giữ nguyên</strong> chữ số hàng làm tròn. <span class="text-xs">(VD: 23,42 → 23,4)</span></li>
                <li class="px-3 py-2 rounded-xl bg-emerald-50 dark:bg-emerald-950/40 text-emerald-800 dark:text-emerald-200">Từ <strong>5 đến 9</strong> → <strong>Cộng thêm 1</strong> vào hàng làm tròn. <span class="text-xs">(VD: 3,6575 → hàng phần nghìn là 3,658)</span></li>
              </ul>
            </div>

            <!-- 4 Phép tính & Mẹo tính nhanh -->
            <div class="lg:col-span-2 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-sm space-y-4">
              <h3 class="font-extrabold text-base sm:text-lg text-slate-900 dark:text-white flex items-center gap-2">
                <span class="w-8 h-8 rounded-xl bg-violet-100 dark:bg-violet-950 text-violet-600 dark:text-violet-300 flex items-center justify-center text-sm font-extrabold">D</span>
                4 Phép tính số thập phân &amp; Mẹo tính nhẩm siêu nhanh
              </h3>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-3 text-sm">
                <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/60 space-y-1.5">
                  <div class="font-bold text-indigo-700 dark:text-indigo-300">➕➖ Cộng &amp; Trừ</div>
                  <p>Đặt tính sao cho các dấu phẩy <strong>thẳng cột nhau</strong>. Cộng/trừ như số tự nhiên rồi hạ dấu phẩy thẳng cột.</p>
                </div>
                <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/60 space-y-1.5">
                  <div class="font-bold text-indigo-700 dark:text-indigo-300">✖️➗ Nhân &amp; Chia</div>
                  <p>Nhân: nhân như STN rồi đếm tổng chữ số phần thập phân của 2 thừa số.<br>Chia: bỏ dấu phẩy ở số chia bằng cách dời phẩy số bị chia sang phải tương ứng.</p>
                </div>
                <div class="p-4 rounded-2xl bg-emerald-50 dark:bg-emerald-950/40 space-y-1.5">
                  <div class="font-bold text-emerald-700 dark:text-emerald-300">⚡ Nhân / chia với 10; 100; 1 000 và 0,1; 0,01; 0,001</div>
                  <p>• × 10; 100; 1 000 → dời phẩy sang <strong>PHẢI</strong> 1; 2; 3 chữ số.<br>• × 0,1; 0,01; 0,001 (hoặc : 10; 100; 1 000) → dời sang <strong>TRÁI</strong> 1; 2; 3 chữ số.</p>
                </div>
                <div class="p-4 rounded-2xl bg-amber-50 dark:bg-amber-950/40 space-y-1.5">
                  <div class="font-bold text-amber-700 dark:text-amber-300">🎯 Cặp số "bạn thân" tính thuận tiện</div>
                  <p><strong>a : 0,5 = a × 2</strong> &nbsp;|&nbsp; <strong>a : 0,25 = a × 4</strong><br><strong>a : 0,2 = a × 5</strong> &nbsp;|&nbsp; <strong>a : 0,125 = a × 8</strong><br><span class="text-xs">Nhớ đặt thừa số chung: a × b + a × c = a × (b + c).</span></p>
                </div>
              </div>
            </div>
          </div>`;
      } else if (activeTheoryTab === 'measure') {
        box.innerHTML = `
          <div class="space-y-4">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <!-- Diện tích -->
              <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-sm space-y-3">
                <h3 class="font-extrabold text-base sm:text-lg text-emerald-700 dark:text-emerald-400">📐 Đơn vị đo Diện tích (Mỗi bậc ×/÷ 100)</h3>
                <div class="flex flex-wrap items-center gap-1.5 text-xs sm:text-sm font-bold">
                  <span class="px-2.5 py-1.5 rounded-xl bg-emerald-600 text-white">km²</span><span>→</span>
                  <span class="px-2.5 py-1.5 rounded-xl bg-emerald-500 text-white">ha</span><span>→</span>
                  <span class="px-2.5 py-1.5 rounded-xl bg-emerald-100 dark:bg-emerald-950 text-emerald-800 dark:text-emerald-200">m²</span><span>→</span>
                  <span class="px-2.5 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800">dm²</span><span>→</span>
                  <span class="px-2.5 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800">cm²</span><span>→</span>
                  <span class="px-2.5 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800">mm²</span>
                </div>
                <ul class="text-sm space-y-1.5 text-slate-700 dark:text-slate-200 leading-relaxed">
                  <li>• <strong>1 km² = 100 ha = 1 000 000 m²</strong></li>
                  <li>• <strong>1 ha = 10 000 m²</strong> (riêng ha → m² nhân 10 000!)</li>
                  <li>• <strong>1 m² = 100 dm² = 10 000 cm²</strong></li>
                  <li>• <strong>1 cm² = 100 mm²</strong> &nbsp;→&nbsp; <em>VD: 60 mm² = 0,6 cm²</em></li>
                </ul>
              </div>

              <!-- Độ dài & Khối lượng -->
              <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 sm:p-6 shadow-sm space-y-3">
                <h3 class="font-extrabold text-base sm:text-lg text-indigo-700 dark:text-indigo-400">📏 Độ dài, Khối lượng &amp; Thời gian</h3>
                <ul class="text-sm space-y-2 text-slate-700 dark:text-slate-200 leading-relaxed">
                  <li>• <strong>Độ dài:</strong> 1 km = 1 000 m &nbsp;|&nbsp; 1 m = 10 dm = 100 cm = 1 000 mm</li>
                  <li>• <strong>Khối lượng:</strong> 1 tấn = 10 tạ = 100 yến = 1 000 kg &nbsp;|&nbsp; 1 kg = 1 000 g</li>
                  <li>• <strong>Dung tích:</strong> 1 lít (l) = 1 000 mi-li-lít (ml)</li>
                  <li>• <strong>Thời gian hay thi:</strong> 15 phút = <strong>0,25 giờ</strong> ; 30 phút = <strong>0,5 giờ</strong> ; 45 phút = <strong>0,75 giờ</strong> ; 0,2 giờ = <strong>12 phút</strong>.</li>
                </ul>
              </div>
            </div>

            <!-- Công cụ tương tác thử đổi đơn vị nhanh -->
            <div class="rounded-3xl bg-gradient-to-br from-slate-900 to-indigo-950 text-white p-5 sm:p-6 shadow-lg space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div>
                  <h3 class="font-extrabold text-base sm:text-lg">🔄 Máy đổi đơn vị tập nhanh</h3>
                  <p class="text-xs text-slate-300">Nhập số đo để tự kiểm tra kết quả khi luyện tập!</p>
                </div>
                <select id="convType" onchange="updateUnitConverter()" class="px-3 py-2 rounded-xl bg-white/15 border border-white/20 text-sm font-semibold text-white focus:outline-none">
                  <option value="ha_m2" class="text-slate-900">ha → m²</option>
                  <option value="km2_ha" class="text-slate-900">km² → ha</option>
                  <option value="m2_dm2" class="text-slate-900">m² → dm²</option>
                  <option value="tan_kg" class="text-slate-900">tấn → kg</option>
                  <option value="l_ml" class="text-slate-900">lít → ml</option>
                  <option value="gio_phut" class="text-slate-900">giờ → phút</option>
                </select>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 items-center">
                <input id="convInput" type="number" step="any" value="2.39" oninput="updateUnitConverter()" class="w-full px-4 py-3 rounded-2xl bg-white text-slate-900 font-bold text-base focus:outline-none focus:ring-4 focus:ring-indigo-400" placeholder="Nhập số..." />
                <div class="text-center text-indigo-200 font-bold text-sm" id="convFormula">× 10 000 =</div>
                <div class="px-4 py-3 rounded-2xl bg-indigo-500/30 border border-indigo-400/40 font-extrabold text-lg text-center tabular-nums" id="convOutput">23 900 m²</div>
              </div>
            </div>
          </div>`;
        updateUnitConverter();
      } else if (activeTheoryTab === 'geometry') {
        box.innerHTML = `
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <!-- Hình tam giác -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 shadow-sm flex flex-col gap-3">
              <div class="flex items-center justify-between">
                <h3 class="font-extrabold text-lg text-indigo-700 dark:text-indigo-400">Hình tam giác</h3>
                <span class="px-2.5 py-0.5 rounded-full bg-indigo-50 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 text-xs font-bold">Quan trọng</span>
              </div>
              <div class="py-2">${DIAGRAMS.theoryTriangle()}</div>
              <div class="p-3.5 rounded-2xl bg-indigo-50 dark:bg-indigo-950/50 text-indigo-900 dark:text-indigo-100 text-center space-y-1">
                <div class="font-extrabold text-base">S = (a × h) : 2</div>
                <div class="text-xs font-medium">(a và h phải cùng đơn vị đo!)</div>
              </div>
              <div class="text-xs sm:text-sm space-y-1 text-slate-600 dark:text-slate-300">
                <div>• Tìm đáy: <strong>a = (S × 2) : h</strong></div>
                <div>• Tìm chiều cao: <strong>h = (S × 2) : a</strong></div>
              </div>
            </div>

            <!-- Hình thang -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 shadow-sm flex flex-col gap-3">
              <div class="flex items-center justify-between">
                <h3 class="font-extrabold text-lg text-emerald-700 dark:text-emerald-400">Hình thang</h3>
                <span class="px-2.5 py-0.5 rounded-full bg-emerald-50 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 text-xs font-bold">Hay thi</span>
              </div>
              <div class="py-2">${DIAGRAMS.theoryTrapezoid()}</div>
              <div class="p-3.5 rounded-2xl bg-emerald-50 dark:bg-emerald-950/50 text-emerald-900 dark:text-emerald-100 text-center space-y-1">
                <div class="font-extrabold text-base">S = (a + b) × h : 2</div>
                <div class="text-xs font-medium">Hoặc: S = trung bình cộng 2 đáy × h</div>
              </div>
              <div class="text-xs sm:text-sm space-y-1 text-slate-600 dark:text-slate-300">
                <div>• Tổng 2 đáy: <strong>a + b = (S × 2) : h</strong></div>
                <div>• Chiều cao: <strong>h = (S × 2) : (a + b)</strong></div>
              </div>
            </div>

            <!-- Hình tròn -->
            <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 shadow-sm flex flex-col gap-3">
              <div class="flex items-center justify-between">
                <h3 class="font-extrabold text-lg text-amber-700 dark:text-amber-400">Hình tròn</h3>
                <span class="px-2.5 py-0.5 rounded-full bg-amber-50 dark:bg-amber-950 text-amber-700 dark:text-amber-300 text-xs font-bold">Cẩn thận bẫy</span>
              </div>
              <div class="py-2">${DIAGRAMS.theoryCircle()}</div>
              <div class="p-3.5 rounded-2xl bg-amber-50 dark:bg-amber-950/50 text-amber-900 dark:text-amber-100 text-center space-y-1">
                <div class="font-extrabold text-sm sm:text-base">C = d × 3,14 = r × 2 × 3,14</div>
                <div class="font-extrabold text-sm sm:text-base">S = r × r × 3,14</div>
              </div>
              <div class="text-xs sm:text-sm space-y-1 text-slate-600 dark:text-slate-300">
                <div>• Diện tích vành khăn = <strong>S lớn − S nhỏ</strong></div>
                <div>• Chu vi <strong>nửa</strong> hình tròn = <em>nửa đường tròn + d</em></div>
              </div>
            </div>
          </div>

          <!-- 3 Mẹo bẫy hình học thường gặp -->
          <div class="mt-4 rounded-3xl bg-rose-50 dark:bg-rose-950/30 border border-rose-200 dark:border-rose-900 p-5 space-y-2">
            <h4 class="font-extrabold text-sm sm:text-base text-rose-700 dark:text-rose-300">⚠️ 3 Lỗi sai học sinh hay mắc nhất trong đề kiểm tra cuối kì 1:</h4>
            <ul class="text-sm text-rose-900 dark:text-rose-100 space-y-1.5 list-disc pl-5">
              <li>Đề cho <strong>đường kính d</strong> nhưng tính diện tích hình tròn lại quên chia 2 để tìm <strong>bán kính r</strong>!</li>
              <li>Tính <strong>chu vi hồ nửa hình tròn</strong> hoặc <strong>${F(3,4)} hình tròn</strong> lại quên cộng thêm phần cạnh thẳng (đường kính / 2 bán kính).</li>
              <li>Các cạnh trong bài không cùng đơn vị (vd: m và dm, hoặc mm và cm) chưa đổi về cùng 1 đơn vị đã vội nhân!</li>
            </ul>
          </div>`;
      } else {
        // Flashcards lật thẻ ghi nhớ công thức
        box.innerHTML = `
          <div class="space-y-4">
            <p class="text-sm text-slate-600 dark:text-slate-300">Bấm vào từng thẻ để lật xem công thức đáp án nhé! 👆</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              ${FLASHCARDS.map((fc, idx) => `
                <button onclick="flipCard(${idx})" id="fc-${idx}" class="flip-card h-40 text-left focus:outline-none ${flippedCardSet.has(idx) ? 'is-flipped' : ''}">
                  <div class="flip-card-inner">
                    <div class="flip-face rounded-2xl bg-white dark:bg-slate-900 border-2 border-indigo-200 dark:border-indigo-800 p-4 flex flex-col justify-between shadow-sm hover:border-indigo-400">
                      <span class="text-[11px] font-bold uppercase text-indigo-500">Thẻ #${idx + 1} · Câu hỏi</span>
                      <p class="font-bold text-sm text-slate-900 dark:text-white leading-snug">${fc.front}</p>
                      <span class="text-xs text-slate-400">Chạm để xem đáp án →</span>
                    </div>
                    <div class="flip-face flip-back rounded-2xl bg-gradient-to-br from-indigo-600 to-violet-600 text-white p-4 flex flex-col justify-between shadow-md">
                      <span class="text-[11px] font-bold uppercase text-indigo-200">Đáp án</span>
                      <div class="text-sm leading-relaxed">${fc.back}</div>
                      <span class="text-xs text-indigo-200">Chạm để úp lại</span>
                    </div>
                  </div>
                </button>
              `).join('')}
            </div>
          </div>`;
      }
    }

    function flipCard(idx) {
      playSound('click');
      const el = document.getElementById(`fc-${idx}`);
      if (flippedCardSet.has(idx)) {
        flippedCardSet.delete(idx);
        el.classList.remove('is-flipped');
      } else {
        flippedCardSet.add(idx);
        el.classList.add('is-flipped');
      }
    }

    function updateUnitConverter() {
      const type = document.getElementById('convType')?.value;
      const val = parseFloat(document.getElementById('convInput')?.value);
      const outEl = document.getElementById('convOutput');
      const fmEl = document.getElementById('convFormula');
      if (!outEl || isNaN(val)) {
        if (outEl) outEl.textContent = '—';
        return;
      }
      const map = {
        ha_m2: { mult: 10000, unit: 'm²', label: '× 10 000 =' },
        km2_ha: { mult: 100, unit: 'ha', label: '× 100 =' },
        m2_dm2: { mult: 100, unit: 'dm²', label: '× 100 =' },
        tan_kg: { mult: 1000, unit: 'kg', label: '× 1 000 =' },
        l_ml: { mult: 1000, unit: 'ml', label: '× 1 000 =' },
        gio_phut: { mult: 60, unit: 'phút', label: '× 60 =' }
      };
      const cfg = map[type];
      const res = Math.round(val * cfg.mult * 1e6) / 1e6;
      fmEl.textContent = cfg.label;
      outEl.textContent = `${res.toLocaleString('vi-VN')} ${cfg.unit}`;
    }

    // =========================================================================
    // 6. CHỌN ĐỀ & CHẾ ĐỘ LÀM BÀI
    // =========================================================================
    function setQuizMode(mode) {
      quizMode = mode;
      const pBtn = document.getElementById('modePracticeBtn');
      const eBtn = document.getElementById('modeExamBtn');
      pBtn.className = `px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all ${mode === 'practice' ? 'bg-indigo-600 text-white shadow-sm' : 'text-slate-600 dark:text-slate-300'}`;
      eBtn.className = `px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all ${mode === 'exam' ? 'bg-indigo-600 text-white shadow-sm' : 'text-slate-600 dark:text-slate-300'}`;
      showToast(mode === 'practice' ? '💡 Chế độ Luyện tập: xem lời giải ngay từng câu' : '⏱️ Chế độ Kiểm tra: tính giờ, nộp bài mới chấm');
    }

    function renderExamCards() {
      const history = loadHistory();
      const bestByKey = {};
      history.forEach(h => {
        if (!bestByKey[h.key] || h.score > bestByKey[h.key]) bestByKey[h.key] = h.score;
      });

      document.getElementById('examGrid').innerHTML = EXAM_LIST.map(ex => {
        const best = bestByKey[`exam-${ex.id}`];
        return `
          <div class="group rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 shadow-sm hover:shadow-md hover:border-indigo-300 dark:hover:border-indigo-700 transition-all flex flex-col justify-between gap-4">
            <div class="space-y-2.5">
              <div class="flex items-center justify-between">
                <div class="w-11 h-11 rounded-2xl bg-gradient-to-br ${ex.color} text-white flex items-center justify-center text-xl shadow-sm">${ex.icon}</div>
                ${best !== undefined
                  ? `<span class="px-2.5 py-1 rounded-full bg-emerald-50 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-300 text-xs font-bold">Cao nhất: ${best.toFixed(1).replace('.', ',')}/10</span>`
                  : `<span class="px-2.5 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-500 text-xs font-semibold">Chưa làm</span>`}
              </div>
              <h4 class="font-extrabold text-base sm:text-lg text-slate-900 dark:text-white">${ex.title}</h4>
              <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 leading-relaxed">${ex.desc}</p>
            </div>
            <div class="flex items-center justify-between pt-3 border-t border-slate-100 dark:border-slate-800">
              <span class="text-xs font-semibold text-slate-500">10 câu · ~${ex.mins} phút</span>
              <button onclick="startExam(${ex.id})" class="pressable px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-bold">
                Làm bài →
              </button>
            </div>
          </div>`;
      }).join('');

      const countTopic = t => QUESTIONS.filter(q => q.topic === t).length;
      const topics = [
        { key: 'numbers', title: 'Số & Phép tính', desc: 'Đọc/viết, hỗn số, làm tròn, tính nhanh', count: countTopic('numbers'), icon: '🔢', cls: 'text-indigo-600 bg-indigo-50 dark:bg-indigo-950/50' },
        { key: 'measure', title: 'Đo lường & Toán đố', desc: 'km², ha, m², tạ, lít, giờ & đổi đơn vị', count: countTopic('measure'), icon: '📏', cls: 'text-emerald-600 bg-emerald-50 dark:bg-emerald-950/50' },
        { key: 'geometry', title: 'Hình học trực quan', desc: 'Tam giác, hình thang, hình tròn có hình SVG', count: countTopic('geometry'), icon: '📐', cls: 'text-amber-600 bg-amber-50 dark:bg-amber-950/50' },
        { key: 'random', title: 'Đề trộn ngẫu nhiên', desc: '12 câu trộn đều tất cả 3 chuyên đề', count: 12, icon: '🎲', cls: 'text-rose-600 bg-rose-50 dark:bg-rose-950/50' }
      ];

      document.getElementById('topicGrid').innerHTML = topics.map(t => `
        <button onclick="startTopicQuiz('${t.key}')" class="pressable text-left rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 shadow-sm hover:border-indigo-300 dark:hover:border-indigo-700 transition-all space-y-2.5 flex flex-col justify-between">
          <div class="space-y-2">
            <div class="w-10 h-10 rounded-xl ${t.cls} flex items-center justify-center text-xl">${t.icon}</div>
            <h4 class="font-bold text-sm sm:text-base text-slate-900 dark:text-white">${t.title}</h4>
            <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed">${t.desc}</p>
          </div>
          <div class="text-xs font-bold text-indigo-600 dark:text-indigo-400 pt-1">${t.count} câu →</div>
        </button>`).join('');
    }

    function shuffle(arr) {
      const a = [...arr];
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
      }
      return a;
    }

    function startExam(examId) {
      const ex = EXAM_LIST.find(e => e.id === examId);
      const qs = QUESTIONS.filter(q => q.exam === examId);
      beginQuiz(qs, `${ex.title} – Toán 5 Cuối kì 1`, `exam-${examId}`, ex.mins * 60);
    }

    function startTopicQuiz(topicKey) {
      if (topicKey === 'random') {
        startQuickRandomQuiz();
        return;
      }
      const qs = shuffle(QUESTIONS.filter(q => q.topic === topicKey)).slice(0, 12);
      beginQuiz(qs, `Chuyên đề: ${TOPIC_LABELS[topicKey]}`, `topic-${topicKey}`, qs.length * 150);
    }

    function startQuickRandomQuiz() {
      const qs = shuffle(QUESTIONS).slice(0, 12);
      beginQuiz(qs, 'Đề trộn ngẫu nhiên (12 câu)', 'random-12', 30 * 60);
    }

    // =========================================================================
    // 7. VẬN HÀNH BÀI THI TRẮC NGHIỆM
    // =========================================================================
    function beginQuiz(questions, title, key, durationSec) {
      currentQuizQuestions = questions;
      currentQuizTitle = title;
      currentQuizKey = key;
      currentIndex = 0;
      userAnswers = new Array(questions.length).fill(null);
      flagged = new Array(questions.length).fill(false);
      revealedHints = new Array(questions.length).fill(false);
      quizSubmitted = false;
      elapsedSeconds = 0;
      remainingSeconds = durationSec;

      document.getElementById('quizTitle').textContent = title;
      document.getElementById('quizMeta').textContent = quizMode === 'practice'
        ? 'Chế độ Luyện tập · Chọn đáp án để xem giải ngay'
        : 'Chế độ Kiểm tra · Tính giờ, nộp bài mới xem kết quả';

      // Đồng hồ
      const timerBadge = document.getElementById('timerBadge');
      timerBadge.classList.toggle('hidden', quizMode !== 'exam');
      stopTimer();
      timerInterval = setInterval(() => {
        elapsedSeconds++;
        if (quizMode === 'exam') {
          remainingSeconds = Math.max(0, remainingSeconds - 1);
          document.getElementById('timerDisplay').textContent = formatTime(remainingSeconds);
          if (remainingSeconds === 0) {
            stopTimer();
            showToast('⏰ Đã hết giờ làm bài! Hệ thống đang chấm điểm...');
            finalizeQuiz();
          }
        }
      }, 1000);
      if (quizMode === 'exam') {
        document.getElementById('timerDisplay').textContent = formatTime(remainingSeconds);
      }

      switchView('quiz');
      renderCurrentQuestion();
      renderQuestionNav();
    }

    function stopTimer() {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
      }
    }

    function formatTime(sec) {
      const m = Math.floor(sec / 60).toString().padStart(2, '0');
      const s = (sec % 60).toString().padStart(2, '0');
      return `${m}:${s}`;
    }

    function renderCurrentQuestion() {
      const q = currentQuizQuestions[currentIndex];
      const total = currentQuizQuestions.length;
      const letters = ['A', 'B', 'C', 'D'];

      document.getElementById('qNumberBadge').textContent = `Câu ${currentIndex + 1} / ${total}`;
      document.getElementById('qTopicBadge').textContent = TOPIC_LABELS[q.topic] || 'Toán 5';
      document.getElementById('qSourceBadge').textContent = q.source;
      document.getElementById('qText').innerHTML = q.q;

      // Đánh dấu
      const fBtn = document.getElementById('flagBtn');
      if (flagged[currentIndex]) {
        fBtn.className = 'px-3 py-1.5 rounded-xl text-xs font-bold border border-amber-400 bg-amber-50 dark:bg-amber-950/60 text-amber-700 dark:text-amber-300 flex items-center gap-1';
        fBtn.textContent = '🚩 Đã đánh dấu';
      } else {
        fBtn.className = 'px-3 py-1.5 rounded-xl text-xs font-semibold border border-slate-200 dark:border-slate-700 text-slate-500 dark:text-slate-400 hover:bg-amber-50 dark:hover:bg-amber-950/40 flex items-center gap-1';
        fBtn.textContent = '🚩 Đánh dấu xem lại';
      }

      // Hình vẽ SVG
      const diagBox = document.getElementById('qDiagram');
      if (q.diagram && DIAGRAMS[q.diagram]) {
        diagBox.innerHTML = DIAGRAMS[q.diagram]();
        diagBox.classList.remove('hidden');
      } else {
        diagBox.innerHTML = '';
        diagBox.classList.add('hidden');
      }

      // Các đáp án
      const chosen = userAnswers[currentIndex];
      const showFeedback = quizMode === 'practice' && chosen !== null;

      document.getElementById('qOptions').innerHTML = q.options.map((opt, idx) => {
        let style = 'border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800/80 hover:border-indigo-400 hover:bg-indigo-50/40 dark:hover:bg-indigo-950/30';
        let badgeStyle = 'bg-slate-100 dark:bg-slate-700 text-slate-700 dark:text-slate-200';
        let icon = '';

        if (showFeedback) {
          if (idx === q.answer) {
            style = 'border-emerald-500 bg-emerald-50 dark:bg-emerald-950/50 text-emerald-900 dark:text-emerald-100 ring-1 ring-emerald-500';
            badgeStyle = 'bg-emerald-600 text-white';
            icon = '<span class="ml-auto text-emerald-600 font-extrabold">✓</span>';
          } else if (idx === chosen && chosen !== q.answer) {
            style = 'border-rose-500 bg-rose-50 dark:bg-rose-950/50 text-rose-900 dark:text-rose-100 ring-1 ring-rose-500';
            badgeStyle = 'bg-rose-600 text-white';
            icon = '<span class="ml-auto text-rose-600 font-extrabold">✕</span>';
          } else {
            style = 'border-slate-200 dark:border-slate-800 opacity-60 bg-slate-50 dark:bg-slate-900';
          }
        } else if (idx === chosen) {
          style = 'border-indigo-600 bg-indigo-50 dark:bg-indigo-950/60 ring-2 ring-indigo-500/30';
          badgeStyle = 'bg-indigo-600 text-white';
        }

        return `
          <button onclick="selectOption(${idx})" class="pressable w-full min-h-[56px] p-3.5 rounded-2xl border-2 text-left flex items-center gap-3 transition-all ${style}" ${showFeedback ? 'disabled' : ''}>
            <span class="w-8 h-8 rounded-xl ${badgeStyle} font-extrabold text-sm flex items-center justify-center flex-shrink-0">${letters[idx]}</span>
            <span class="text-sm sm:text-base font-semibold leading-snug">${opt}</span>
            ${icon}
          </button>`;
      }).join('');

      // Gợi ý
      const hintBtn = document.getElementById('hintBtn');
      const hintBox = document.getElementById('hintBox');
      hintBtn.classList.toggle('hidden', quizMode !== 'practice');
      if (revealedHints[currentIndex] && quizMode === 'practice') {
        hintBox.innerHTML = `<strong>💡 Gợi ý:</strong> ${q.hint}`;
        hintBox.classList.remove('hidden');
      } else {
        hintBox.classList.add('hidden');
      }

      // Lời giải chi tiết (chỉ ở Practice mode khi đã trả lời)
      const expBox = document.getElementById('explainBox');
      if (showFeedback) {
        const isRight = chosen === q.answer;
        expBox.className = `rounded-2xl p-4 sm:p-5 text-sm leading-relaxed border animate-fade-in ${
          isRight
            ? 'bg-emerald-50/80 dark:bg-emerald-950/40 border-emerald-200 dark:border-emerald-800 text-emerald-900 dark:text-emerald-100'
            : 'bg-rose-50/80 dark:bg-rose-950/40 border-rose-200 dark:border-rose-800 text-rose-900 dark:text-rose-100'
        }`;
        expBox.innerHTML = `
          <div class="font-extrabold mb-1">${isRight ? '🎉 Chính xác! Giỏi lắm!' : `😢 Chưa đúng rồi! Đáp án đúng là ${letters[q.answer]}.`}</div>
          <div><strong>Lời giải:</strong> ${q.explain}</div>`;
        expBox.classList.remove('hidden');
      } else {
        expBox.classList.add('hidden');
      }

      // Nút điều hướng
      document.getElementById('prevBtn').disabled = currentIndex === 0;
      const isLast = currentIndex === total - 1;
      document.getElementById('nextBtn').classList.toggle('hidden', isLast);
      document.getElementById('submitQuizBtn').classList.toggle('hidden', !isLast);

      updateProgressUI();
      renderQuestionNav();
    }

    function selectOption(optIndex) {
      if (quizSubmitted) return;
      if (quizMode === 'practice' && userAnswers[currentIndex] !== null) return;
      userAnswers[currentIndex] = optIndex;
      if (quizMode === 'practice') {
        playSound(optIndex === currentQuizQuestions[currentIndex].answer ? 'correct' : 'wrong');
      } else {
        playSound('click');
      }
      renderCurrentQuestion();
    }

    function toggleHint() {
      revealedHints[currentIndex] = !revealedHints[currentIndex];
      renderCurrentQuestion();
    }

    function toggleFlagCurrent() {
      flagged[currentIndex] = !flagged[currentIndex];
      renderCurrentQuestion();
    }

    function goQuestion(idx) {
      if (idx < 0 || idx >= currentQuizQuestions.length) return;
      currentIndex = idx;
      renderCurrentQuestion();
    }

    function updateProgressUI() {
      const done = userAnswers.filter(a => a !== null).length;
      const total = currentQuizQuestions.length;
      const pct = Math.round((done / total) * 100);
      document.getElementById('quizProgressBar').style.width = `${pct}%`;
      document.getElementById('quizProgressText').textContent = `${done}/${total} câu`;
      document.getElementById('answeredCount').textContent = `${done}/${total}`;
    }

    function renderQuestionNav() {
      document.getElementById('questionNavGrid').innerHTML = currentQuizQuestions.map((q, idx) => {
        const chosen = userAnswers[idx];
        const isCurrent = idx === currentIndex;
        let cls = 'bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300';
        if (quizMode === 'practice' && chosen !== null) {
          cls = chosen === q.answer
            ? 'bg-emerald-500 text-white'
            : 'bg-rose-500 text-white';
        } else if (chosen !== null) {
          cls = 'bg-sky-500 text-white';
        }
        const ring = isCurrent ? 'ring-2 ring-offset-2 ring-indigo-600 dark:ring-offset-slate-900 scale-105' : (flagged[idx] ? 'ring-2 ring-amber-400' : '');
        return `<button onclick="goQuestion(${idx})" class="h-10 rounded-xl font-bold text-xs tabular-nums transition-all ${cls} ${ring}">${idx + 1}</button>`;
      }).join('');
    }

    function confirmExitQuiz() {
      const answered = userAnswers.filter(a => a !== null).length;
      if (answered === 0) {
        switchView('exams');
        return;
      }
      showDialog({
        title: 'Thoát khỏi bài làm?',
        message: `Em đang làm dở ${answered}/${currentQuizQuestions.length} câu. Nếu thoát bây giờ kết quả sẽ không được lưu.`,
        confirmText: 'Thoát',
        confirmClass: 'bg-rose-600 hover:bg-rose-700',
        onConfirm: () => switchView('exams')
      });
    }

    function requestSubmitQuiz() {
      const unanswered = userAnswers.filter(a => a === null).length;
      if (unanswered > 0) {
        showDialog({
          title: 'Nộp bài ngay?',
          message: `Vẫn còn ${unanswered} câu em chưa chọn đáp án. Em có muốn nộp bài và chấm điểm luôn không?`,
          confirmText: 'Nộp bài luôn',
          confirmClass: 'bg-emerald-600 hover:bg-emerald-700',
          onConfirm: finalizeQuiz
        });
      } else {
        finalizeQuiz();
      }
    }

    // =========================================================================
    // 8. CHẤM ĐIỂM, PHÂN TÍCH & HIỂN THỊ KẾT QUẢ
    // =========================================================================
    function finalizeQuiz() {
      stopTimer();
      quizSubmitted = true;

      let correct = 0, wrong = 0, skip = 0;
      const byTopic = { numbers: [0, 0], measure: [0, 0], geometry: [0, 0] };

      currentQuizQuestions.forEach((q, idx) => {
        if (!byTopic[q.topic]) byTopic[q.topic] = [0, 0];
        byTopic[q.topic][1]++;
        if (userAnswers[idx] === null) skip++;
        else if (userAnswers[idx] === q.answer) {
          correct++;
          byTopic[q.topic][0]++;
        } else {
          wrong++;
        }
      });

      const total = currentQuizQuestions.length;
      const score = Math.round(((correct / total) * 10) * 10) / 10;

      // Lưu lịch sử
      const hist = loadHistory();
      hist.unshift({
        key: currentQuizKey,
        title: currentQuizTitle,
        mode: quizMode,
        score,
        correct,
        total,
        time: elapsedSeconds,
        date: new Date().toLocaleString('vi-VN', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' })
      });
      saveHistory(hist);

      // Render vòng điểm
      document.getElementById('resultScoreText').textContent = score.toFixed(1).replace('.', ',');
      const circumference = 2 * Math.PI * 52;
      const offset = circumference * (1 - score / 10);
      const ring = document.getElementById('scoreRing');
      ring.setAttribute('stroke-dashoffset', offset);
      ring.className = `fill-none transition-all duration-700 ${score >= 8 ? 'stroke-emerald-500' : score >= 5 ? 'stroke-amber-500' : 'stroke-rose-500'}`;

      let badge = '', headline = '', sub = '';
      if (score >= 9) {
        badge = '🏆 Xuất sắc · Điểm cao chót vót';
        headline = 'Tuyệt vời! Nhà toán học nhí!';
        sub = 'Em đã làm chủ rất vững kiến thức cuối kì 1 Toán 5 rồi đấy.';
        spawnConfetti();
        playSound('finish');
      } else if (score >= 7) {
        badge = '🌟 Làm rất tốt';
        headline = 'Cố thêm chút nữa là đạt 9-10!';
        sub = 'Em xem lại lời giải mấy câu sai để không mắc lại lỗi nhé.';
        playSound('finish');
      } else if (score >= 5) {
        badge = '💪 Đạt yêu cầu';
        headline = 'Em đang đi đúng hướng!';
        sub = 'Hãy ôn lại phần lý thuyết các mạch kiến thức màu cam/đỏ bên dưới.';
      } else {
        badge = '📚 Cần ôn thêm';
        headline = 'Đừng nản lòng nhé, luyện lại nào!';
        sub = 'Mở mục Lý thuyết cần nhớ xem lại công thức rồi thử làm lại những câu sai.';
      }

      document.getElementById('resultBadge').textContent = badge;
      document.getElementById('resultHeadline').textContent = headline;
      document.getElementById('resultSub').textContent = sub;
      document.getElementById('resCorrect').textContent = correct;
      document.getElementById('resWrong').textContent = wrong;
      document.getElementById('resSkip').textContent = skip;
      document.getElementById('resTime').textContent = formatTime(elapsedSeconds);

      // Phân tích theo chuyên đề
      document.getElementById('resultBreakdown').innerHTML = Object.entries(byTopic)
        .filter(([, v]) => v[1] > 0)
        .map(([k, [ok, tot]]) => {
          const pct = Math.round((ok / tot) * 100);
          const color = pct >= 80 ? 'bg-emerald-500' : pct >= 50 ? 'bg-amber-500' : 'bg-rose-500';
          return `
            <div class="rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700 p-4 space-y-2">
              <div class="flex items-center justify-between text-sm font-bold">
                <span>${TOPIC_LABELS[k]}</span>
                <span class="tabular-nums">${ok}/${tot} (${pct}%)</span>
              </div>
              <div class="h-2 bg-slate-200 dark:bg-slate-700 rounded-full overflow-hidden">
                <div class="h-full ${color} rounded-full" style="width:${pct}%"></div>
              </div>
            </div>`;
        }).join('');

      document.getElementById('retryWrongBtn').classList.toggle('hidden', wrong + skip === 0);
      switchView('result');
      renderReview('all');
    }

    function renderReview(filter) {
      const fAll = document.getElementById('filterAllBtn');
      const fWrong = document.getElementById('filterWrongBtn');
      fAll.className = `px-3 py-1.5 rounded-lg ${filter === 'all' ? 'bg-indigo-600 text-white' : 'text-slate-600 dark:text-slate-300'}`;
      fWrong.className = `px-3 py-1.5 rounded-lg ${filter === 'wrong' ? 'bg-rose-600 text-white' : 'text-slate-600 dark:text-slate-300'}`;

      const letters = ['A', 'B', 'C', 'D'];
      const items = currentQuizQuestions
        .map((q, idx) => ({ q, idx, chosen: userAnswers[idx] }))
        .filter(item => filter === 'all' || item.chosen !== item.q.answer);

      if (items.length === 0) {
        document.getElementById('reviewList').innerHTML = `
          <div class="rounded-2xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800 p-6 text-center text-emerald-700 dark:text-emerald-300 font-bold">
            🎉 Em đã trả lời đúng tất cả các câu hỏi! Không có câu nào sai cả!
          </div>`;
        return;
      }

      document.getElementById('reviewList').innerHTML = items.map(({ q, idx, chosen }) => {
        const isRight = chosen === q.answer;
        const isSkip = chosen === null;
        const borderCls = isRight ? 'border-emerald-200 dark:border-emerald-800/80' : 'border-rose-200 dark:border-rose-800/80';
        const badge = isRight
          ? '<span class="px-2.5 py-0.5 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 text-xs font-bold">✓ Đúng</span>'
          : isSkip
            ? '<span class="px-2.5 py-0.5 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-300 text-xs font-bold">○ Bỏ qua</span>'
            : '<span class="px-2.5 py-0.5 rounded-full bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300 text-xs font-bold">✕ Sai</span>';

        return `
          <article class="rounded-3xl bg-white dark:bg-slate-900 border ${borderCls} p-5 shadow-sm space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <span class="font-extrabold text-sm text-indigo-600 dark:text-indigo-400">Câu ${idx + 1}</span>
                ${badge}
                <span class="text-xs text-slate-400">${TOPIC_LABELS[q.topic]} · ${q.source}</span>
              </div>
            </div>
            <div class="text-sm sm:text-base font-semibold leading-relaxed text-slate-900 dark:text-white">${q.q}</div>
            ${q.diagram && DIAGRAMS[q.diagram] ? `<div class="flex justify-center p-3 rounded-2xl bg-slate-50 dark:bg-slate-800/60">${DIAGRAMS[q.diagram]()}</div>` : ''}
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm">
              ${q.options.map((opt, oIdx) => {
                let c = 'bg-slate-50 dark:bg-slate-800/60 border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-300';
                if (oIdx === q.answer) c = 'bg-emerald-50 dark:bg-emerald-950/60 border-emerald-500 text-emerald-900 dark:text-emerald-100 font-bold';
                else if (oIdx === chosen) c = 'bg-rose-50 dark:bg-rose-950/60 border-rose-500 text-rose-900 dark:text-rose-100 font-semibold line-through';
                return `<div class="px-3.5 py-2.5 rounded-xl border ${c} flex items-center gap-2"><span class="font-extrabold">${letters[oIdx]}.</span><span>${opt}</span></div>`;
              }).join('')}
            </div>
            <div class="rounded-2xl bg-indigo-50/70 dark:bg-indigo-950/40 border border-indigo-100 dark:border-indigo-900 p-3.5 text-sm leading-relaxed text-slate-700 dark:text-slate-200">
              <strong class="text-indigo-700 dark:text-indigo-300">Lời giải chi tiết:</strong> ${q.explain}
            </div>
          </article>`;
      }).join('');
    }

    function retryWrongQuestions() {
      const wrongQs = currentQuizQuestions.filter((q, idx) => userAnswers[idx] !== q.answer);
      if (wrongQs.length === 0) return;
      quizMode = 'practice';
      beginQuiz(wrongQs, `Sửa lỗi (${wrongQs.length} câu chưa đúng)`, 'retry-wrong', wrongQs.length * 150);
    }

    function retakeSameQuiz() {
      beginQuiz(currentQuizQuestions, currentQuizTitle, currentQuizKey, currentQuizQuestions.length * 150);
    }

    // Hiệu ứng pháo hoa nhẹ bằng CSS
    function spawnConfetti() {
      const colors = ['#6366f1', '#10b981', '#f59e0b', '#ec4899', '#38bdf8'];
      for (let i = 0; i < 42; i++) {
        const piece = document.createElement('div');
        piece.className = 'confetti-piece';
        piece.style.left = `${Math.random() * 100}vw`;
        piece.style.backgroundColor = colors[i % colors.length];
        piece.style.animationDuration = `${1.8 + Math.random() * 1.8}s`;
        piece.style.animationDelay = `${Math.random() * 0.4}s`;
        document.body.appendChild(piece);
        setTimeout(() => piece.remove(), 4200);
      }
    }

    // =========================================================================
    // 9. LỊCH SỬ LÀM BÀI
    // =========================================================================
    function renderHistory() {
      const hist = loadHistory();
      const totalDone = hist.length;
      const avg = totalDone ? (hist.reduce((s, h) => s + h.score, 0) / totalDone) : 0;
      const best = totalDone ? Math.max(...hist.map(h => h.score)) : 0;
      const totalCorrect = hist.reduce((s, h) => s + h.correct, 0);

      document.getElementById('historyStats').innerHTML = [
        { label: 'Lượt làm bài', val: totalDone, cls: 'text-indigo-600' },
        { label: 'Điểm trung bình', val: avg.toFixed(1).replace('.', ','), cls: 'text-violet-600' },
        { label: 'Điểm cao nhất', val: `${best.toFixed(1).replace('.', ',')}/10`, cls: 'text-emerald-600' },
        { label: 'Tổng câu làm đúng', val: totalCorrect, cls: 'text-amber-600' }
      ].map(s => `
        <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-5 shadow-sm">
          <div class="text-xs font-semibold text-slate-500 dark:text-slate-400">${s.label}</div>
          <div class="text-2xl sm:text-3xl font-extrabold mt-1 tabular-nums ${s.cls}">${s.val}</div>
        </div>`).join('');

      if (!hist.length) {
        document.getElementById('historyList').innerHTML = `
          <div class="rounded-3xl bg-white dark:bg-slate-900 border border-dashed border-slate-300 dark:border-slate-700 p-10 text-center space-y-3">
            <div class="text-4xl">🎯</div>
            <p class="font-bold text-slate-700 dark:text-slate-200">Chưa có bài làm nào được lưu</p>
            <button onclick="switchView('exams')" class="pressable px-5 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-bold">Làm đề đầu tiên ngay!</button>
          </div>`;
        return;
      }

      document.getElementById('historyList').innerHTML = hist.map(h => {
        const badgeCls = h.score >= 8 ? 'bg-emerald-100 text-emerald-700 dark:bg-emerald-950 dark:text-emerald-300'
          : h.score >= 5 ? 'bg-amber-100 text-amber-700 dark:bg-amber-950 dark:text-amber-300'
            : 'bg-rose-100 text-rose-700 dark:bg-rose-950 dark:text-rose-300';
        return `
          <div class="rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-4 flex flex-wrap items-center justify-between gap-3 shadow-sm">
            <div class="space-y-0.5">
              <div class="font-bold text-sm sm:text-base text-slate-900 dark:text-white">${h.title}</div>
              <div class="text-xs text-slate-500 dark:text-slate-400">
                ${h.date} · ${h.mode === 'exam' ? 'Kiểm tra' : 'Luyện tập'} · Thời gian ${formatTime(h.time)} · Đúng ${h.correct}/${h.total}
              </div>
            </div>
            <span class="px-3.5 py-1.5 rounded-xl font-extrabold text-sm tabular-nums ${badgeCls}">${h.score.toFixed(1).replace('.', ',')} điểm</span>
          </div>`;
      }).join('');
    }

    function openClearHistoryModal() {
      showDialog({
        title: 'Xóa toàn bộ lịch sử?',
        message: 'Tất cả điểm số và bảng thành tích đã lưu trên máy này sẽ bị xóa vĩnh viễn.',
        confirmText: 'Xóa hết',
        confirmClass: 'bg-rose-600 hover:bg-rose-700',
        onConfirm: () => {
          try { localStorage.removeItem('toan5_ck1_history'); } catch (e) {}
          renderHistory();
          showToast('Đã xóa lịch sử làm bài');
        }
      });
    }

    // =========================================================================
    // 10. MODAL SỔ TAY LÝ THUYẾT NHANH & KHỞI TẠO
    // =========================================================================
    function openCheatSheet() {
      document.getElementById('cheatSheetModal').classList.remove('hidden');
    }
    function closeCheatSheet() {
      document.getElementById('cheatSheetModal').classList.add('hidden');
    }

    // Khởi tạo giao diện khi tải xong trang
    window.addEventListener('DOMContentLoaded', () => {
      try {
        if (localStorage.getItem('toan5_theme') === 'dark') {
          document.documentElement.classList.add('dark');
        }
      } catch (e) {}
      setQuizMode('practice');
      switchTheoryTab('numbers');
      switchView('theory');
    });
  </script>
</body>
</html>
