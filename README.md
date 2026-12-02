<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ôn Tập Trắc Nghiệm Giữa Kỳ (73 Câu - Chương 1 đến Chương 9)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }
    .option-card {
      transition: transform 0.14s ease, background-color 0.16s ease, border-color 0.16s ease, box-shadow 0.16s ease;
    }
    .option-card:active {
      transform: scale(0.992);
    }
    /* Custom scrollbar for horizontal chapter filter on mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col">
  <!-- Top Sticky Header -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-5xl mx-auto px-3 sm:px-6 py-3">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
        <!-- Title & Badge -->
        <div class="flex items-center justify-between gap-2">
          <div>
            <div class="flex items-center gap-2">
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-100 text-indigo-700">
                Đề GK • 73 Câu
              </span>
              <span id="modeBadge" class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-100 text-emerald-700">
                Chấm ngay khi chọn
              </span>
            </div>
            <h1 class="text-base sm:text-xl font-bold text-slate-900 mt-0.5">
              Ôn Tập Trắc Nghiệm Kỹ Thuật &amp; Kỹ Năng
            </h1>
          </div>
          <button
            id="mobileResetBtn"
            type="button"
            onclick="resetQuiz()"
            class="md:hidden inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200"
            title="Làm lại"
          >
            <span>Làm lại</span>
          </button>
        </div>

        <!-- Mode Switcher & Action Buttons -->
        <div class="flex flex-wrap items-center gap-2">
          <!-- Mode Toggle -->
          <div class="inline-flex rounded-xl bg-slate-100 p-1 border border-slate-200" role="group" aria-label="Chế độ làm bài">
            <button
              id="modeInstantBtn"
              type="button"
              onclick="setMode('instant')"
              class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition bg-indigo-600 text-white shadow-sm"
            >
              Chấm ngay khi chọn
            </button>
            <button
              id="modeSubmitBtn"
              type="button"
              onclick="setMode('submit')"
              class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900"
            >
              Nộp bài chấm điểm cuối
            </button>
          </div>

          <button
            type="button"
            onclick="shuffleAll()"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 transition"
          >
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
            </svg>
            <span>Trộn ngẫu nhiên</span>
          </button>

          <button
            type="button"
            onclick="resetQuiz()"
            class="hidden md:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 transition"
          >
            <span>Làm lại</span>
          </button>
        </div>
      </div>

      <!-- Chapter Filter Bar -->
      <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5" id="chapterFilterBar">
        <!-- Populated via JS -->
      </div>

      <!-- Progress Bar Row -->
      <div class="mt-2.5 flex items-center gap-3">
        <div class="flex-1 h-2.5 bg-slate-200 rounded-full overflow-hidden">
          <div id="progressBar" class="h-full bg-indigo-600 rounded-full transition-all duration-300" style="width: 0%;"></div>
        </div>
        <span id="progressText" class="text-xs sm:text-sm font-semibold text-slate-700 whitespace-nowrap">
          Đã làm: 0 / 73 câu
        </span>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-3 sm:px-6 py-5 sm:py-7 space-y-5">
    <!-- Toast / Notice Banner (replaces native alert/confirm) -->
    <div id="noticeBanner" class="hidden rounded-2xl border px-4 py-3 text-sm font-medium flex items-center justify-between gap-3">
      <span id="noticeText"></span>
      <button type="button" onclick="hideNotice()" class="text-xs font-bold underline opacity-80 hover:opacity-100">Đóng</button>
    </div>

    <!-- Score Summary Card (Shown after Submit in "Nộp bài chấm điểm cuối" mode, or live summary bar) -->
    <section id="resultSummaryCard" class="hidden rounded-2xl bg-white border border-indigo-200 shadow-md p-5 sm:p-6">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div>
          <span class="inline-block px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wide bg-indigo-50 text-indigo-700">
            Kết quả bài làm
          </span>
          <h2 id="scoreHeadline" class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">
            0 / 0 câu đúng (0%)
          </h2>
          <p id="scoreSubtext" class="text-sm text-slate-600 mt-1">
            Điểm hệ 10: <strong id="scoreTenScale" class="text-indigo-700">0.00</strong> • Đúng: <strong id="correctCountText" class="text-emerald-600">0</strong> • Sai: <strong id="wrongCountText" class="text-rose-600">0</strong> • Chưa làm: <strong id="unansweredCountText" class="text-slate-600">0</strong>
          </p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button
            type="button"
            onclick="filterWrongOnly()"
            class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 transition"
          >
            Xem câu sai / chưa làm
          </button>
          <button
            type="button"
            onclick="showAllInCurrentChapter()"
            class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 transition"
          >
            Hiện tất cả câu
          </button>
          <button
            type="button"
            onclick="resetQuiz()"
            class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm transition"
          >
            Làm bài mới
          </button>
        </div>
      </div>
    </section>

    <!-- Live Stats Strip for Instant Mode -->
    <div id="instantStatsStrip" class="flex flex-wrap items-center justify-between gap-2 bg-white rounded-2xl border border-slate-200 px-4 py-3 text-xs sm:text-sm shadow-xs">
      <div class="flex flex-wrap items-center gap-3 sm:gap-5">
        <span>Đúng: <strong id="liveCorrect" class="text-emerald-600 font-bold">0</strong></span>
        <span>Sai: <strong id="liveWrong" class="text-rose-600 font-bold">0</strong></span>
        <span>Độ chính xác: <strong id="liveAccuracy" class="text-indigo-600 font-bold">0%</strong></span>
      </div>
      <div class="text-slate-500">
        Đang hiển thị: <strong id="visibleCountText" class="text-slate-700">73</strong> câu
      </div>
    </div>

    <!-- Questions Container -->
    <div id="questionsList" class="space-y-4 sm:space-y-5">
      <!-- Rendered dynamically by JavaScript -->
    </div>

    <!-- Bottom Submit Action Area (For "Nộp bài chấm điểm cuối" mode) -->
    <div id="submitFooterBox" class="hidden sticky bottom-3 z-20 rounded-2xl bg-slate-900/95 text-white backdrop-blur px-4 sm:px-6 py-4 shadow-xl border border-slate-700 flex flex-col sm:flex-row items-center justify-between gap-3">
      <div class="text-center sm:text-left">
        <p class="text-sm font-semibold">Sẵn sàng kiểm tra kết quả?</p>
        <p id="footerAnsweredInfo" class="text-xs text-slate-300">Bạn đã trả lời 0 câu hỏi.</p>
      </div>
      <div class="flex items-center gap-2.5 w-full sm:w-auto justify-center">
        <button
          type="button"
          onclick="resetQuiz()"
          class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-600 transition"
        >
          Xóa lựa chọn
        </button>
        <button
          id="submitExamBtn"
          type="button"
          onclick="submitExam()"
          class="flex-1 sm:flex-initial px-6 py-2.5 rounded-xl text-sm font-bold bg-emerald-500 hover:bg-emerald-600 text-slate-950 shadow-md transition"
        >
          Nộp bài chấm điểm
        </button>
      </div>
    </div>
  </main>

  <!-- Footer -->
  <footer class="border-t border-slate-200 bg-white py-5 px-4 text-center text-xs text-slate-500">
    <p>Bộ câu hỏi ôn tập giữa kỳ (73 câu • Chương 1 – Chương 9) • Hỗ trợ học tập trên điện thoại &amp; máy tính.</p>
  </footer>

  <script>
    /**
     * Full dataset of 73 multiple-choice questions from Chapters 1 to 9
     * based on the uploaded exam file (đề gk.docx).
     * Each question has:
     * - uid: unique internal id
     * - chapter: 1..9
     * - origNum: original question number in the document
     * - q: question prompt
     * - options: { A, B, C, D }
     * - answer: 'A' | 'B' | 'C' | 'D'
     * - explain: detailed explanation aligned with the document
     */
    const RAW_QUESTIONS = [
      // ==================== CHƯƠNG 1 (25 câu) ====================
      {
        uid: "c1_90", chapter: 1, origNum: "Câu 90",
        q: "Theo ABET (Ủy ban Kiểm định Kỹ thuật và Công nghệ), kỹ thuật được định nghĩa là gì?",
        options: {
          A: "Là nghệ thuật sử dụng vật liệu tự nhiên và nguồn lực tự nhiên vì lợi ích của nhân loại.",
          B: "Là nghề nghiệp, trong đó các tri thức được thông qua học tập, trải nghiệm và thực hành những môn học về khoa học tự nhiên và toán học, được áp dụng để phát triển những phương pháp sử dụng hiệu quả các nguyên vật liệu và nguồn lực từ tự nhiên mang lại lợi ích cho con người.",
          C: "Là một chuỗi hoạt động liên tục, nối tiếp, đổi mới bằng cách đứng trên vai những người đi trước.",
          D: "Là công nghệ sản xuất tập trung vào việc tạo ra các kết cấu công trình xây dựng."
        },
        answer: "B",
        explain: "Theo định nghĩa của ABET trong giáo trình, kỹ thuật là nghề nghiệp vận dụng tri thức khoa học tự nhiên và toán học (thông qua học tập, trải nghiệm và thực hành) để phát triển các phương pháp sử dụng hiệu quả nguyên vật liệu và nguồn lực tự nhiên phục vụ lợi ích con người."
      },
      {
        uid: "c1_91", chapter: 1, origNum: "Câu 91",
        q: "Trong thời kỳ văn hóa tiền sử, con người chủ yếu phát triển công cụ và kỹ thuật dựa trên phương pháp nào?",
        options: {
          A: "Thử sai và trực giác.",
          B: "Mô hình toán học và mô phỏng máy tính.",
          C: "Nghiên cứu thực nghiệm có hệ thống.",
          D: "Ứng dụng các nguyên lý khoa học hiện đại."
        },
        answer: "A",
        explain: "Ở thời kỳ văn hóa tiền sử, con người chưa có lý thuyết khoa học hay mô hình hóa hiện đại, nên công cụ và kỹ thuật chủ yếu hình thành qua quá trình thử sai (trial and error) và trực giác."
      },
      {
        uid: "c1_96", chapter: 1, origNum: "Câu 96",
        q: "Hệ thống dẫn nước của thành phố Aspendos thời La Mã sử dụng những tháp đá hình vòng cung với mục đích chủ yếu nào theo phân tích trong giáo trình?",
        options: {
          A: "Làm tăng áp suất nước bằng cách thu hẹp đường ống.",
          B: "Chia hệ thống dẫn nước thành những chặng ngắn hơn nhằm giảm lượng bùn lắng.",
          C: "Ngăn nước chảy ngược về nguồn cung cấp.",
          D: "Tăng nhiệt độ của nước trước khi đưa vào bồn chứa."
        },
        answer: "B",
        explain: "Theo phân tích trong giáo trình, hệ thống dẫn nước ở Aspendos sử dụng các tháp đá vòng cung để chia chặng dẫn nước hợp lý, hỗ trợ kiểm soát dòng chảy và giảm lượng bùn lắng."
      },
      {
        uid: "c1_98", chapter: 1, origNum: "Câu 98",
        q: "Vào năm 1950 đến năm 1975, sự kiện quan trọng nào về không gian đã diễn ra vào năm 1957?",
        options: {
          A: "Máy tính được giới thiệu ra thị trường",
          B: "Vệ tinh truyền thông đầu tiên Telstar được đưa vào không gian",
          C: "Liên Xô lần đầu tiên phóng vệ tinh nhân tạo Sputnik 1 vào không gian",
          D: "Hoa Kỳ hoàn thành việc đưa người lên mặt trăng lần đầu tiên"
        },
        answer: "C",
        explain: "Liên Xô phóng vệ tinh nhân tạo Sputnik 1 vào năm 1957. (Lưu ý: Telstar phóng năm 1962; tàu Apollo 11 đưa người lên Mặt Trăng năm 1969)."
      },
      {
        uid: "c1_100", chapter: 1, origNum: "Câu 100",
        q: "Một nhà phát minh muốn tạo ra sản phẩm có khả năng ghi nhận các thông số chất độc mà công nhân tiếp xúc trong quá trình lao động, sau đó sử dụng thiết bị quang học để kiểm tra nhanh. Theo nội dung giáo trình, nhà khoa học Việt Nam nào có phát minh tiêu biểu gắn với ý tưởng này?",
        options: {
          A: "GS.VS. Trần Đại Nghĩa.",
          B: "Johannes Gutenberg.",
          C: "GS.TS. Võ Đình Tuấn.",
          D: "Leonardo da Vinci."
        },
        answer: "C",
        explain: "GS.TS. Võ Đình Tuấn nổi tiếng với các công trình cảm biến sinh học/hóa học và thiết bị quang học phân tích nhanh, phục vụ giám sát phơi nhiễm độc chất và y sinh."
      },
      {
        uid: "c1_103", chapter: 1, origNum: "Câu 103",
        q: "Mô hình khối lập phương của Giáo sư Jane Daniels và Richard Grace biểu diễn vị trí người kỹ sư gồm ba cạnh đại diện cho:",
        options: {
          A: "Lý thuyết, Thực hành và Đạo đức",
          B: "Lương bổng, Kinh nghiệm và Bằng cấp",
          C: "Ngành kỹ thuật, Chức năng công việc và Các ngành công nghiệp",
          D: "Thiết kế, Chế tạo và Bảo trì"
        },
        answer: "C",
        explain: "Mô hình khối lập phương của Daniels & Grace xác định vị trí kỹ sư thông qua 3 trục/cạnh: (1) Ngành kỹ thuật (Engineering discipline), (2) Chức năng công việc (Job function), và (3) Ngành công nghiệp (Industry sector)."
      },
      {
        uid: "c1_104", chapter: 1, origNum: "Câu 104",
        q: "Chức năng nào của kỹ thuật gắn liền mật thiết nhất với các chức năng của khoa học tự nhiên?",
        options: {
          A: "Vận hành và bảo trì",
          B: "Bán hàng",
          C: "Nghiên cứu",
          D: "Chế tạo"
        },
        answer: "C",
        explain: "Chức năng Nghiên cứu (Research) trong kỹ thuật gắn bó chặt chẽ nhất với khoa học tự nhiên vì tập trung khám phá tri thức, quy luật và giải pháp mới."
      },
      {
        uid: "c1_105", chapter: 1, origNum: "Câu 105",
        q: "Kỹ sư làm công tác nghiên cứu tại các trung tâm, viện nghiên cứu thường đòi hỏi học vị nào?",
        options: {
          A: "Chứng chỉ nghề bậc 3",
          B: "Bằng cử nhân đại cương",
          C: "Thạc sĩ hay tiến sĩ",
          D: "Bằng quản trị kinh doanh MBA"
        },
        answer: "C",
        explain: "Công tác nghiên cứu chuyên sâu tại các viện/trung tâm nghiên cứu thường yêu cầu trình độ sau đại học như Thạc sĩ hoặc Tiến sĩ."
      },
      {
        uid: "c1_108", chapter: 1, origNum: "Câu 108",
        q: "Điểm khác biệt giữa kỹ thuật hóa học hiện đại so với truyền thống là sự mở rộng sang",
        options: {
          A: "Chế tạo khung gầm xe tải hạng nặng",
          B: "Công nghệ nano, các tế bào nhiên liệu và kỹ thuật y sinh",
          C: "Thi công đường hầm xuyên núi",
          D: "Lập trình vi điều khiển 8-bit"
        },
        answer: "B",
        explain: "Kỹ thuật hóa học hiện đại mở rộng vượt ra ngoài công nghiệp hóa chất truyền thống sang các lĩnh vực mới như công nghệ nano, tế bào nhiên liệu, vật liệu tiên tiến và kỹ thuật y sinh."
      },
      {
        uid: "c1_109", chapter: 1, origNum: "Câu 109",
        q: "Ngành kỹ thuật nào được xem là nhánh lớn nhất trong các ngành kỹ thuật liên quan đến thông tin, điều khiển và năng lượng?",
        options: {
          A: "Kỹ thuật mỏ",
          B: "Kỹ thuật dệt may",
          C: "Kỹ thuật điện",
          D: "Kỹ thuật hạt nhân"
        },
        answer: "C",
        explain: "Kỹ thuật điện (Electrical Engineering) là nhánh lớn nhất trong các ngành kỹ thuật liên quan tới năng lượng điện, điều khiển và thông tin."
      },
      {
        uid: "c1_110", chapter: 1, origNum: "Câu 110",
        q: "Kỹ thuật công nghiệp được định nghĩa là ngành tối ưu hóa hệ thống tích hợp gồm những yếu tố nào?",
        options: {
          A: "Gồm máy móc và nhiên liệu đốt",
          B: "Con người, thiết bị, kiến thức, năng lượng, vật liệu và công nghệ",
          C: "Phần mềm ứng dụng và mạng internet",
          D: "Bê tông, cốt thép và bản vẽ kiến trúc"
        },
        answer: "B",
        explain: "Kỹ thuật công nghiệp (Industrial Engineering) tối ưu hóa các hệ thống tích hợp bao gồm con người, thiết bị, kiến thức, năng lượng, vật liệu và công nghệ."
      },
      {
        uid: "c1_112", chapter: 1, origNum: "Câu 112",
        q: "Theo định nghĩa của vị trí của \"Kỹ thuật công nghệ\" (Engineering Technology) nằm ở đâu trong phổ nghề nghiệp?",
        options: {
          A: "Cao hơn hẳn kỹ sư nghiên cứu lý thuyết",
          B: "Nằm trong phạm vi giữa một thợ thủ công và một kỹ sư",
          C: "Hoàn toàn tách biệt và không liên quan đến hoạt động kỹ thuật",
          D: "Đồng nhất với công việc của nhân viên hành chính văn phòng"
        },
        answer: "B",
        explain: "Kỹ thuật công nghệ (Engineering Technology) nằm ở khoảng giữa người thợ thủ công/kỹ thuật viên và kỹ sư, chú trọng nhiều hơn vào ứng dụng, triển khai, vận hành và công nghệ thực tiễn."
      },
      {
        uid: "c1_113", chapter: 1, origNum: "Câu 113",
        q: "Tại sao các kỹ sư chế tạo (Manufacturing engineers) lại thường xuyên sử dụng những phương pháp thống kê?",
        options: {
          A: "Để tính lương thưởng cuối năm cho bộ phận kế toán",
          B: "Để xác định độ chính xác của một quá trình sản xuất, đảm bảo sản phẩm không bị lỗi và đáp ứng yêu cầu của khách hàng",
          C: "Để dự đoán giá cổ phiếu của công ty trên sàn chứng khoán",
          D: "Để đếm số lượng xe tải ra vào cổng nhà máy"
        },
        answer: "B",
        explain: "Kỹ sư chế tạo dùng phương pháp thống kê (như kiểm soát quá trình thống kê - SPC) để đánh giá độ ổn định, độ chính xác của dây chuyền và giảm thiểu phế phẩm/lỗi sản phẩm."
      },
      {
        uid: "c1_114", chapter: 1, origNum: "Câu 114",
        q: "Ngành Kỹ thuật điện lần đầu tiên trở nên quan trọng và hình thành nghề nghiệp liên quan vào thời điểm nào?",
        options: {
          A: "Thế kỷ 15 khi la bàn được sử dụng rộng rãi",
          B: "Cuối thế kỷ 19 sau khi điện báo, điện thoại và năng lượng điện được sử dụng và thương mại hóa",
          C: "Cuối thế kỷ 20 khi mạng Internet toàn cầu ra đời",
          D: "Đầu thế kỷ 21 khi trí tuệ nhân tạo phát triển"
        },
        answer: "B",
        explain: "Ngành kỹ thuật điện phát triển mạnh mẽ và định hình nghề nghiệp rõ rệt vào cuối thế kỷ 19 khi điện báo, điện thoại, đèn điện và hệ thống phát/truyền tải điện được thương mại hóa."
      },
      {
        uid: "c1_115", chapter: 1, origNum: "Câu 115",
        q: "Kỹ thuật có mối quan hệ như thế nào với các khoa học tự nhiên (như toán học, vật lý, hóa học,...)?",
        options: {
          A: "Kỹ thuật hoàn toàn độc lập và không liên quan gì đến các khoa học tự nhiên.",
          B: "Khoa học tự nhiên kìm hãm sự phát triển của kỹ thuật.",
          C: "Kỹ thuật có quan hệ mật thiết, đồng thời lôi kéo, thúc đẩy các khoa học tự nhiên phát triển nhằm đáp ứng nhu cầu của kỹ thuật.",
          D: "Các khoa học tự nhiên chỉ phục vụ cho nghiên cứu lý thuyết thuần túy, không ứng dụng vào kỹ thuật."
        },
        answer: "C",
        explain: "Kỹ thuật vừa dựa trên nền tảng khoa học tự nhiên và toán học, vừa đặt ra bài toán thực tiễn thúc đẩy khoa học tự nhiên phát triển."
      },
      {
        uid: "c1_116", chapter: 1, origNum: "Câu 116",
        q: "Toàn cầu hóa kỹ thuật được phát triển ban đầu từ thời gian nào và được duy trì bởi ai?",
        options: {
          A: "Từ thế kỷ XIX, được duy trì bởi các quốc gia độc lập.",
          B: "Từ sau Chiến tranh lạnh, được duy trì bởi các tổ chức phi chính phủ.",
          C: "Từ thế kỷ XXI, được duy trì bởi các tổ chức tài chính quốc tế.",
          D: "Từ đầu Chiến tranh thế giới thứ hai, được duy trì bởi các tập đoàn đa quốc gia."
        },
        answer: "D",
        explain: "Theo giáo trình, toàn cầu hóa kỹ thuật khởi phát từ đầu Thế chiến II và được thúc đẩy, duy trì mạnh mẽ bởi các tập đoàn đa quốc gia (multinational corporations)."
      },
      {
        uid: "c1_119", chapter: 1, origNum: "Câu 119",
        q: "Yếu tố nào sau đây là một trong những thay đổi lớn của bản đồ thế giới và các liên minh chính trị từ sau năm 1990?",
        options: {
          A: "Sự sụp đổ hoàn toàn của hệ thống kinh tế toàn cầu.",
          B: "Sự ra đời của các quốc gia từ sự tan rã của Liên bang Xô viết cũ và Tiệp Khắc.",
          C: "Sự biến mất hoàn toàn của các tập đoàn đa quốc gia.",
          D: "Sự cô lập tuyệt đối về kinh tế giữa các nước châu Âu và châu Á."
        },
        answer: "B",
        explain: "Sau năm 1990, sự tan rã của Liên Xô và Tiệp Khắc đã làm thay đổi bản đồ chính trị thế giới và hình thành nhiều quốc gia độc lập mới."
      },
      {
        uid: "c1_122", chapter: 1, origNum: "Câu 122",
        q: "Tổ chức Thương mại Thế giới (WTO) được thành lập vào ngày tháng năm nào?",
        options: {
          A: "01/01/1980",
          B: "01/01/1995",
          C: "11/01/2007",
          D: "28/07/1995"
        },
        answer: "B",
        explain: "WTO chính thức ra đời ngày 01/01/1995. (Lưu ý: 11/01/2007 là ngày Việt Nam trở thành thành viên chính thức của WTO; 28/07/1995 là ngày Việt Nam gia nhập ASEAN)."
      },
      {
        uid: "c1_123", chapter: 1, origNum: "Câu 123",
        q: "Hai nguyên tắc quan trọng nhất trong thực tiễn hoạt động của ASEAN là gì?",
        options: {
          A: "Cạnh tranh tự do và hội nhập toàn diện.",
          B: "Liên minh quân sự và đồng tiền chung.",
          C: "\"Đồng thuận\" và \"Không can thiệp\".",
          D: "Tự do di cư và bãi bỏ biên giới hoàn toàn."
        },
        answer: "C",
        explain: "Trong thực tiễn hoạt động của ASEAN, nguyên tắc \"Đồng thuận\" (consensus) và \"Không can thiệp vào công việc nội bộ của nhau\" (non-interference) giữ vai trò cốt lõi."
      },
      {
        uid: "c1_124", chapter: 1, origNum: "Câu 124",
        q: "Theo thực tế tuyển dụng và nghiên cứu, kiến thức chuyên môn và kỹ năng mềm đóng góp tỷ lệ khoảng bao nhiêu đối với thành công của một người?",
        options: {
          A: "75% chuyên môn và 25% kỹ năng mềm.",
          B: "50% chuyên môn và 50% kỹ năng mềm.",
          C: "25% chuyên môn và 75% kỹ năng mềm.",
          D: "100% chuyên môn và 0% kỹ năng mềm."
        },
        answer: "C",
        explain: "Theo nội dung giáo trình, yếu tố chuyên môn chiếm khoảng 25%, trong khi kỹ năng mềm và thái độ/phẩm chất đóng góp khoảng 75% vào thành công nghề nghiệp."
      },
      {
        uid: "c1_129", chapter: 1, origNum: "Câu 129",
        q: "Các công ty tư vấn kỹ thuật toàn cầu (như Accenture) đóng vai trò gì đối với các doanh nghiệp sản xuất và công nghiệp?",
        options: {
          A: "Trực tiếp thu mua và bán lẻ hàng hóa ra thị trường tiêu dùng",
          B: "Cung cấp các giải pháp chuyên sâu về chiến lược kỹ thuật, quản lý kinh doanh và giải quyết các vấn đề kỹ thuật phức tạp",
          C: "Quản lý và thu thuế thay cho chính phủ các nước",
          D: "Cung cấp lao động phổ thông cho các công trường xây dựng"
        },
        answer: "B",
        explain: "Các hãng tư vấn kỹ thuật và quản trị toàn cầu hỗ trợ doanh nghiệp hoạch định chiến lược kỹ thuật, tối ưu vận hành và xử lý bài toán phức tạp."
      },
      {
        uid: "c1_153", chapter: 1, origNum: "Câu 153",
        q: "Trong nhà máy, một chuyên viên sử dụng máy móc và công nghệ hiện có để tối ưu quy trình sản xuất. Vai trò này gần với mô tả nào trong giáo trình?",
        options: {
          A: "Nhà sử học",
          B: "Nhà thiết kế thời trang",
          C: "Nhà công nghệ",
          D: "Nhân viên bán lẻ"
        },
        answer: "C",
        explain: "Nhà công nghệ (technologist) tập trung vận dụng, cải tiến và tối ưu hóa máy móc, công nghệ sẵn có trong sản xuất và vận hành thực tế."
      },
      {
        uid: "c1_155", chapter: 1, origNum: "Câu 155",
        q: "Một ý tưởng được phát hiện trong phòng thí nghiệm cần được thử tính khả thi và hoàn thiện thành sản phẩm cụ thể trước khi sản xuất. Công việc này thuộc chức năng nào?",
        options: {
          A: "Tư vấn khách hàng",
          B: "Phát triển",
          C: "Kế toán",
          D: "Bán hàng"
        },
        answer: "B",
        explain: "Chức năng Phát triển (Development) biến ý tưởng/nghiên cứu ban đầu thành mẫu thử, kiểm chứng tính khả thi và hoàn thiện sản phẩm trước khi đưa vào sản xuất đại trà."
      },
      {
        uid: "c1_156", chapter: 1, origNum: "Câu 156",
        q: "Trước khi chế tạo một chi tiết máy, kỹ sư dùng mô hình toán học để tính ứng suất và nhiệt độ làm việc. Đây là hoạt động nào?",
        options: {
          A: "Truyền thông",
          B: "Phân tích kỹ thuật",
          C: "Hỗ trợ khách hàng",
          D: "Quản lý bán hàng"
        },
        answer: "B",
        explain: "Dùng mô hình toán học/mô phỏng để tính toán ứng suất, biến dạng, nhiệt độ... là Phân tích kỹ thuật (Analysis); còn lập bản vẽ, chọn kích thước và vật liệu là Thiết kế (Design)."
      },
      {
        uid: "c1_176", chapter: 1, origNum: "Câu 176",
        q: "Một doanh nghiệp trong khu vực được hưởng lợi từ việc giảm thuế quan trong nội khối ASEAN. Cơ chế nào được nhắc đến?",
        options: {
          A: "FTA song phương ngoài khu vực",
          B: "APEC",
          C: "AFTA",
          D: "WTO"
        },
        answer: "C",
        explain: "AFTA (ASEAN Free Trade Area) là Khu vực Mậu dịch Tự do ASEAN, thúc đẩy cắt giảm thuế quan và rào cản thương mại nội khối."
      },

      // ==================== CHƯƠNG 2 (25 câu) ====================
      {
        uid: "c2_4", chapter: 2, origNum: "Câu 4",
        q: "Theo kết quả nghiên cứu về 16 khó khăn thường gặp của sinh viên trên thế giới, khó khăn nào đứng hàng đầu?",
        options: {
          A: "Thiếu tài liệu học tập.",
          B: "Trí nhớ kém, thích trì hoãn công việc, lười biếng và dễ bị xao lãng.",
          C: "Giảng viên dạy không hay.",
          D: "Học phí quá cao."
        },
        answer: "B",
        explain: "Trong danh sách 16 khó khăn thường gặp của sinh viên, nhóm vấn đề về trí nhớ, trì hoãn, thiếu kỷ luật/lười biếng và xao lãng đứng đầu."
      },
      {
        uid: "c2_7", chapter: 2, origNum: "Câu 7",
        q: "Mức độ ghi nhớ trung bình sau 2 tuần nếu sinh viên chỉ \"ĐỌC\" tài liệu theo Tháp học tập Edgar Dale là bao nhiêu?",
        options: {
          A: "10%.",
          B: "20%.",
          C: "50%.",
          D: "90%."
        },
        answer: "A",
        explain: "Theo Tháp học tập trong giáo trình, chỉ đọc tài liệu giúp ghi nhớ trung bình khoảng 10% sau 2 tuần."
      },
      {
        uid: "c2_8", chapter: 2, origNum: "Câu 8",
        q: "Mức độ ghi nhớ trung bình sau 2 tuần nếu sinh viên \"NGHE\" giảng theo Tháp học tập Edgar Dale là bao nhiêu?",
        options: {
          A: "10%.",
          B: "20%.",
          C: "30%.",
          D: "70%."
        },
        answer: "B",
        explain: "Mức ghi nhớ trong giáo trình: Đọc 10% – Nghe 20% – Nhìn 30% – Nghe & nhìn 50% – Thảo luận/viết 70% – Thực hành/dạy lại 90%."
      },
      {
        uid: "c2_12", chapter: 2, origNum: "Câu 12",
        q: "Các chữ cái trong tên phương pháp A.S.P.I.R.E đại diện cho các từ nào?",
        options: {
          A: "Attitude, Select, Put together, Inspect, Reconsider, Evaluate.",
          B: "Action, Study, Practice, Inspect, Read, Examination.",
          C: "Aim, Schedule, Prepare, Inform, Review, Excel.",
          D: "Ability, Skill, Passion, Interest, Result, Effort."
        },
        answer: "A",
        explain: "A.S.P.I.R.E gồm: Attitude (Thái độ), Select (Chọn lọc), Put together (Tổng hợp), Inspect (Kiểm tra/Hỏi lại), Reconsider (Xem xét lại), Evaluate (Đánh giá)."
      },
      {
        uid: "c2_14", chapter: 2, origNum: "Câu 14",
        q: "Phương pháp đọc hiệu quả SQ3R (hoặc SQRRR) do ai giới thiệu vào năm 1946?",
        options: {
          A: "Tony Buzan.",
          B: "Francis Pleasant Robinson.",
          C: "Edgar Dale.",
          D: "J.R Hayes."
        },
        answer: "B",
        explain: "Francis Pleasant Robinson giới thiệu phương pháp đọc SQ3R (Survey – Question – Read – Recite – Review) năm 1946. J.R. Hayes đề xuất A.S.P.I.R.E (1989); Tony Buzan phát triển sơ đồ tư duy hiện đại."
      },
      {
        uid: "c2_17", chapter: 2, origNum: "Câu 17",
        q: "Tỷ lệ tập trung thông tin từ khóa trong phương pháp đọc hiệu quả là bao nhiêu?",
        options: {
          A: "50% từ khóa chứa 50% nội dung.",
          B: "20% từ khóa giúp nắm bắt 80% thông tin cốt lõi.",
          C: "10% từ khóa giúp nắm bắt 100% thông tin.",
          D: "80% từ khóa chỉ chứa 20% thông tin."
        },
        answer: "B",
        explain: "Áp dụng nguyên lý Pareto (80/20) khi đọc hiểu: khoảng 20% từ khóa/ý chính giúp nắm bắt tới 80% nội dung cốt lõi của tài liệu."
      },
      {
        uid: "c2_18", chapter: 2, origNum: "Câu 18",
        q: "Theo nghiên cứu, nếu không tiến hành \"Thuật lại\" (Recite) hoặc ôn tập sau khi đọc, con người có xu hướng quên bao nhiêu phần trăm nội dung sau 2 tuần?",
        options: {
          A: "20%.",
          B: "50%.",
          C: "80%.",
          D: "100%."
        },
        answer: "C",
        explain: "Nếu không thuật lại/ôn tập sau khi đọc, tỷ lệ quên sau 2 tuần có thể lên tới khoảng 80%; nếu thực hiện bước Recite thì tỷ lệ quên giảm mạnh xuống còn khoảng 20%."
      },
      {
        uid: "c2_22", chapter: 2, origNum: "Câu 22",
        q: "Có bao nhiêu loại sơ đồ tư duy phổ biến được đề cập để hỗ trợ học tập?",
        options: {
          A: "2 loại (theo bài học và theo tuần).",
          B: "3 loại (theo đề cương, theo chương, và theo đoạn văn).",
          C: "4 loại (tròn, vuông, tam giác, hình cây).",
          D: "5 loại khác nhau."
        },
        answer: "B",
        explain: "Giáo trình đề cập 3 loại sơ đồ tư duy phổ biến trong học tập: theo đề cương, theo chương và theo đoạn văn."
      },
      {
        uid: "c2_26", chapter: 2, origNum: "Câu 26",
        q: "Công thức \"5W3H\" dùng trong đặt câu hỏi và lắng nghe bao gồm những từ nghi vấn nào?",
        options: {
          A: "What, Where, When, Who, Why - How, How long, How many.",
          B: "Which, Whom, Whose, Whatever, Whenever - Hard, High, Huge.",
          C: "What, Why, Well, Work, Win - Help, Hope, Hear.",
          D: "Who, When, Where, Way, World - History, Home, Health."
        },
        answer: "A",
        explain: "5W3H gồm What, Where, When, Who, Why kết hợp với How, How long, How many giúp đặt câu hỏi toàn diện và lắng nghe chủ động."
      },
      {
        uid: "c2_28", chapter: 2, origNum: "Câu 28",
        q: "Phương pháp học theo nhóm đạt hiệu quả cao nhất khi số lượng thành viên trong nhóm khoảng bao nhiêu người?",
        options: {
          A: "2 đến 3 người.",
          B: "5 đến 8 người.",
          C: "10 đến 15 người.",
          D: "Trên 20 người."
        },
        answer: "B",
        explain: "Quy mô nhóm học tập hiệu quả nhất thường khoảng 5 đến 8 người để vừa đa dạng góc nhìn vừa dễ trao đổi, tương tác."
      },
      {
        uid: "c2_30", chapter: 2, origNum: "Câu 30",
        q: "Kỹ thuật \"Sáu chiếc mũ tư duy\" (Six Thinking Hats) do ai đề xướng nhằm giải quyết xung đột và phát huy ý tưởng nhóm?",
        options: {
          A: "Francis Robinson.",
          B: "Edward de Bono.",
          C: "J.R Hayes.",
          D: "Tony Buzan."
        },
        answer: "B",
        explain: "Phương pháp Sáu chiếc mũ tư duy do Tiến sĩ Edward de Bono đề xuất nhằm tách bạch các góc nhìn tư duy và giảm tranh cãi đối đầu."
      },
      {
        uid: "c2_35", chapter: 2, origNum: "Câu 35",
        q: "Khi lập kế hoạch thời gian cho cả năm, sinh viên nên ưu tiên phân bổ thời gian như thế nào giữa các nhóm việc?",
        options: {
          A: "Dành 100% thời gian cho UT1.",
          B: "Dành khoảng 20% cho UT1 và 60% cho UT2.",
          C: "Dành 50% cho UT3 và 50% cho UT4.",
          D: "Chia đều 25% cho mỗi nhóm UT1, UT2, UT3, UT4."
        },
        answer: "B",
        explain: "Theo định hướng quản lý thời gian trong giáo trình, sinh viên nên dành khoảng 20% cho việc khẩn cấp & quan trọng (UT1) và khoảng 60% cho việc quan trọng nhưng chưa khẩn cấp (UT2) để chủ động phòng ngừa khủng hoảng."
      },
      {
        uid: "c2_37", chapter: 2, origNum: "Câu 37",
        q: "Khi rèn luyện kỷ luật bản thân, sinh viên nên lên kế hoạch thực hiện một nhiệm vụ nhỏ vào thời điểm nào trong ngày và trong thời gian bao lâu?",
        options: {
          A: "Mọi lúc khi rảnh rỗi, kéo dài 2 tiếng.",
          B: "Đầu giờ sáng hoặc trước khi đi ngủ, thời gian thực hiện không nên dài quá 15 phút.",
          C: "Nửa đêm, kéo dài 1 tiếng.",
          D: "Giờ nghỉ trưa, kéo dài 45 phút."
        },
        answer: "B",
        explain: "Bắt đầu rèn kỷ luật với một việc nhỏ vào đầu sáng hoặc trước khi đi ngủ, giới hạn khoảng ≤ 15 phút giúp dễ duy trì và tạo đà thành công."
      },
      {
        uid: "c2_38", chapter: 2, origNum: "Câu 38",
        q: "Thời gian tối thiểu để duy trì một thói quen hoặc thời khóa biểu mới nhằm biến nó thành kỷ luật tự giác là bao lâu?",
        options: {
          A: "3 ngày.",
          B: "1 tuần.",
          C: "Ít nhất 1 tháng (30 ngày).",
          D: "1 năm."
        },
        answer: "C",
        explain: "Cần duy trì đều đặn tối thiểu khoảng 1 tháng (30 ngày) để thói quen/lịch trình mới dần trở thành nếp sống tự giác."
      },
      {
        uid: "c2_40", chapter: 2, origNum: "Câu 40",
        q: "Theo mô hình Sức mạnh của niềm tin (Hình 2.4 trong giáo trình), sự khác biệt giữa người thành công và kẻ thất bại là gì?",
        options: {
          A: "Người thành công có niềm tin tận dụng được 99% khả năng của bản thân, trong khi kẻ thất bại có niềm tin khiến 0% khả năng được tận dụng.",
          B: "Người thành công thông minh bẩm sinh hơn kẻ thất bại.",
          C: "Kẻ thất bại không bao giờ đi học.",
          D: "Người thành công không bao giờ gặp khó khăn."
        },
        answer: "A",
        explain: "Mô hình Sức mạnh của niềm tin nhấn mạnh tác động cực lớn của niềm tin tích cực/tiêu cực đến mức độ phát huy năng lực cá nhân."
      },
      {
        uid: "c2_41", chapter: 2, origNum: "Câu 41",
        q: "Chỉ số PQ trong các chỉ số phát triển cá nhân viết tắt cho từ gì?",
        options: {
          A: "Professional Quotient (Chỉ số chuyên nghiệp).",
          B: "Passion Quotient (Chỉ số đam mê).",
          C: "Personality Quotient (Chỉ số tính cách).",
          D: "Performance Quotient (Chỉ số hiệu suất)."
        },
        answer: "B",
        explain: "PQ là Passion Quotient (Chỉ số đam mê), bên cạnh EQ (cảm xúc), AQ (vượt khó)..."
      },
      {
        uid: "c2_48", chapter: 2, origNum: "Câu 48",
        q: "Theo tài liệu, vì sao các con số khó ghi nhớ hơn từ ngữ và cách khắc phục được nêu là gì?",
        options: {
          A: "Vì số quá dài; cần chép lại liên tục",
          B: "Vì số trừu tượng, khó hình dung; có thể gán một chữ cái dễ hình dung cho mỗi chữ số",
          C: "Vì số không thể đọc thành tiếng; cần thu âm",
          D: "Vì số luôn không có quy luật; cần học theo nhóm"
        },
        answer: "B",
        explain: "Con số mang tính trừu tượng cao nên khó tạo hình ảnh trực quan; gán chữ cái/hình ảnh gắn với từng chữ số giúp biến chúng thành dữ liệu dễ nhớ hơn."
      },
      {
        uid: "c2_60", chapter: 2, origNum: "Câu 60",
        q: "Sau khi đã tạo một câu chuyện hình ảnh để ghi nhớ từ khóa, bước củng cố nào được nêu trong các lựa chọn của tài liệu?",
        options: {
          A: "Không xem lại câu chuyện",
          B: "Đổi câu chuyện mỗi lần ôn mà không cần liên hệ",
          C: "Ôn lại các hình ảnh của câu chuyện ít nhất ba lần",
          D: "Chỉ chép lại các từ khóa"
        },
        answer: "C",
        explain: "Sau khi tạo câu chuyện hình ảnh, cần ôn lại các hình ảnh đó ít nhất ba lần để củng cố liên kết trí nhớ."
      },
      {
        uid: "c2_94", chapter: 2, origNum: "Câu 94",
        q: "Quy trình 3 bước chuyển từ 'Lý thuyết sang Thực hành' bao gồm những nội dung nào?",
        options: {
          A: "Học thuộc lòng -> Làm bài tập -> Đi thi",
          B: "Xác định dạng câu hỏi thường gặp, xác định kỹ năng tư duy tương ứng và áp dụng phương pháp đạt điểm tối đa",
          C: "Đọc sách -> Thảo luận -> Đánh giá",
          D: "Nghe giảng -> Ghi chép -> Thực hành"
        },
        answer: "B",
        explain: "Quy trình 3 bước chuyển từ lý thuyết sang thực hành gồm: (1) nhận diện dạng câu hỏi thường gặp, (2) xác định kỹ năng tư duy cần dùng, và (3) áp dụng phương pháp làm bài đạt điểm tối đa."
      },
      {
        uid: "c2_112", chapter: 2, origNum: "Câu 112",
        q: "Bước chữ 'I' (Inspect) trong phương pháp A.S.P.I.R.E khuyên sinh viên nên làm gì?",
        options: {
          A: "Chủ động hỏi giảng viên hoặc bạn bè những phần chưa hiểu",
          B: "Tự kiểm tra lại toàn bộ kiến thức trước kỳ thi",
          C: "In tài liệu ra giấy",
          D: "Ghi chép lại toàn bộ bài giảng"
        },
        answer: "A",
        explain: "Trong A.S.P.I.R.E, bước Inspect (Kiểm tra/Rà soát) khuyến khích chủ động đặt câu hỏi với giảng viên hoặc bạn học về những chỗ còn vướng mắc."
      },
      {
        uid: "c2_128", chapter: 2, origNum: "Câu 128",
        q: "Theo số liệu nghiên cứu về quá trình thông tin trong đời sống hàng ngày, hoạt động giao tiếp nào chiếm tỷ lệ thời gian cao nhất?",
        options: {
          A: "Viết (9%)",
          B: "Đọc (16%)",
          C: "Nói (30%)",
          D: "Nghe (45%)"
        },
        answer: "D",
        explain: "Tỷ lệ thời gian giao tiếp thông tin thường ngày: Nghe chiếm cao nhất (~45%), tiếp đến là Nói (~30%), Đọc (~16%) và Viết (~9%)."
      },
      {
        uid: "c2_130", chapter: 2, origNum: "Câu 130",
        q: "Giáo sư Steven Pinker (Đại học Harvard) nhận định như thế nào về bí quyết học giỏi?",
        options: {
          A: "Có nhiều con đường tắt để dẫn đến thành công học tập",
          B: "Không có bí quyết gì cả, nếu muốn biết nhiều thì phải đọc thật nhiều sách",
          C: "Chỉ cần tập trung nghe giảng trên lớp là đủ",
          D: "Trí thông minh là do bẩm sinh, không thể rèn luyện"
        },
        answer: "B",
        explain: "GS. Steven Pinker nhấn mạnh không có mẹo/đường tắt thần kỳ nào thay thế việc đọc nhiều sách và tích lũy tri thức bền bỉ."
      },
      {
        uid: "c2_143", chapter: 2, origNum: "Câu 143",
        q: "Cuộc khảo sát nổi tiếng tại Đại học Yale (Mỹ) năm 1980 cho thấy tỷ lệ sinh viên có mục tiêu viết rõ ràng trên giấy và kế hoạch thực hiện là bao nhiêu %?",
        options: {
          A: "84%",
          B: "13%",
          C: "3%",
          D: "50%"
        },
        answer: "C",
        explain: "Theo khảo sát được trích dẫn: 84% không có mục tiêu cụ thể, 13% có mục tiêu nhưng không viết ra giấy, và chỉ 3% viết mục tiêu rõ ràng kèm kế hoạch."
      },
      {
        uid: "c2_144", chapter: 2, origNum: "Câu 144",
        q: "Kết quả theo dõi sau 15 năm từ cuộc khảo sát của Đại học Yale cho thấy nhóm 3% sinh viên có mục tiêu viết ra giấy có mức thu nhập như thế nào so với 97% còn lại?",
        options: {
          A: "Thu nhập tương đương nhau",
          B: "Thu nhập cao gấp 2 lần",
          C: "Thu nhập cao gấp 5 lần",
          D: "Thu nhập cao gấp 10 lần tổng thu nhập của 97% sinh viên còn lại"
        },
        answer: "D",
        explain: "Theo nội dung được nêu trong tài liệu, sau 15 năm, nhóm 3% có mục tiêu viết rõ ràng trên giấy đạt tổng thu nhập cao gấp 10 lần tổng thu nhập của 97% còn lại."
      },
      {
        uid: "c2_158", chapter: 2, origNum: "Câu 158",
        q: "Phương pháp 'Mười phút mỗi ngày để kết hợp tất cả với nhau' khuyên sinh viên nên rèn luyện thói quen đọc sách với mục tiêu tốc độ nào?",
        options: {
          A: "10 trang trong một phút",
          B: "50 trang trong một phút",
          C: "Cố gắng đạt mục tiêu 100 trang trong một phút",
          D: "5 trang trong một phút"
        },
        answer: "C",
        explain: "Theo phương pháp rèn đọc được nêu trong tài liệu, mục tiêu tốc độ phấn đấu là 100 trang trong một phút."
      },

      // ==================== CHƯƠNG 3 (17 câu) ====================
      {
        uid: "c3_52", chapter: 3, origNum: "Câu 52",
        q: "PERT là viết tắt của cụm từ nào?",
        options: {
          A: "Programme Evaluation and Review Technique",
          B: "Project Evaluation and Report Tool",
          C: "Program Engineering and Review Table",
          D: "Planning Evaluation and Resource Technique"
        },
        answer: "A",
        explain: "PERT là viết tắt của Programme Evaluation and Review Technique (Kỹ thuật đánh giá và rà soát chương trình)."
      },
      {
        uid: "c3_53", chapter: 3, origNum: "Câu 53",
        q: "Sơ đồ PERT được phát triển bởi đơn vị nào để quản lý các dự án tên lửa Polaris?",
        options: {
          A: "Henry Gantt",
          B: "Hải quân Mỹ",
          C: "Không quân Mỹ",
          D: "Công ty Microsoft"
        },
        answer: "B",
        explain: "PERT được phát triển bởi Hải quân Hoa Kỳ (cùng các đơn vị tư vấn) vào cuối thập niên 1950 phục vụ chương trình tên lửa đạn đạo Polaris."
      },
      {
        uid: "c3_56", chapter: 3, origNum: "Câu 56",
        q: "Bước 3 trong các bước lập kế hoạch cho dự án là gì?",
        options: {
          A: "Tổ chức các công việc trong dự án",
          B: "Xác định các cột mốc cho dự án",
          C: "Lập danh sách các công việc cho dự án",
          D: "Xác định thời gian cho từng công việc"
        },
        answer: "B",
        explain: "Trình tự 5 bước lập kế hoạch dự án trong giáo trình: Bước 1: Thông tin chung → Bước 2: Danh sách công việc → Bước 3: Xác định các cột mốc → Bước 4: Thời gian từng công việc → Bước 5: Tổ chức công việc."
      },
      {
        uid: "c3_57", chapter: 3, origNum: "Câu 57",
        q: "Bước 4 trong các bước lập kế hoạch cho dự án là gì?",
        options: {
          A: "Thiết lập các thông tin chung của dự án",
          B: "Xác định các cột mốc cho dự án",
          C: "Tổ chức các công việc trong dự án",
          D: "Xác định thời gian cho từng công việc của dự án"
        },
        answer: "D",
        explain: "Sau khi lập danh sách công việc và các cột mốc, Bước 4 là ước lượng/xác định thời gian cho từng công việc."
      },
      {
        uid: "c3_58", chapter: 3, origNum: "Câu 58",
        q: "Bước 5 trong các bước lập kế hoạch cho dự án là gì?",
        options: {
          A: "Tổ chức các công việc trong dự án",
          B: "Xác định các cột mốc cho dự án",
          C: "Lập danh sách các công việc cho dự án",
          D: "Xác định thời gian cho từng công việc"
        },
        answer: "A",
        explain: "Bước 5 là tổ chức, sắp xếp trình tự phụ thuộc và phân bổ công việc trong dự án."
      },
      {
        uid: "c3_64", chapter: 3, origNum: "Câu 64",
        q: "Khi vẽ bằng tay một biểu đồ PERT, mỗi công việc được đại diện bởi hình nào?",
        options: {
          A: "Hình tròn",
          B: "Mũi tên",
          C: "Hình tam giác",
          D: "Khung hình chữ nhật có mô tả công việc ngắn gọn"
        },
        answer: "D",
        explain: "Khi vẽ biểu đồ PERT theo hướng dẫn trong giáo trình, mỗi công việc được thể hiện bằng khung chữ nhật ghi mô tả ngắn gọn, nối với nhau bằng mũi tên biểu diễn quan hệ trước – sau."
      },
      {
        uid: "c3_80", chapter: 3, origNum: "Câu 80",
        q: "Phát biểu nào đúng về các công việc KHÔNG nằm trên đường găng?",
        options: {
          A: "Luôn làm kéo dài thời gian của dự án",
          B: "Không thể thay đổi thứ tự thực hiện",
          C: "Chậm trễ bất kỳ lúc nào cũng làm toàn bộ dự án chậm theo",
          D: "Có thể được sắp xếp lại mà có thể không làm thay đổi thời điểm kết thúc dự án"
        },
        answer: "D",
        explain: "Công việc không nằm trên đường găng có thời gian dự trữ (float/slack), nên có thể điều chỉnh/sắp xếp lại trong giới hạn dự trữ mà có thể không làm trễ hạn hoàn thành dự án."
      },
      {
        uid: "c3_81", chapter: 3, origNum: "Câu 81",
        q: "Sơ đồ Gantt phù hợp nhất với loại dự án nào?",
        options: {
          A: "Dự án phức tạp, khắt khe về khung thời gian",
          B: "Dự án có rất nhiều công việc phụ thuộc nhau",
          C: "Dự án đơn giản, thời gian thực hiện ngắn và không quá khắt khe về khung dự án",
          D: "Mọi loại dự án"
        },
        answer: "C",
        explain: "Biểu đồ Gantt trực quan, dễ theo dõi tiến độ theo trục thời gian, đặc biệt phù hợp với dự án đơn giản, ngắn hạn và ít ràng buộc phụ thuộc phức tạp."
      },
      {
        uid: "c3_85", chapter: 3, origNum: "Câu 85",
        q: "Để tránh vỡ kế hoạch, lời khuyên khi đặt hàng là nên làm gì?",
        options: {
          A: "Đặt hàng để nhận hàng sớm hơn một ngày so với thời gian cần dùng",
          B: "Đặt hàng để nhận hàng sớm hơn ba ngày",
          C: "Đặt hàng để nhận hàng sớm hơn một tuần so với thời gian cần dùng",
          D: "Đặt hàng để nhận hàng sớm hơn một tháng"
        },
        answer: "C",
        explain: "Lời khuyên trong tài liệu là đặt mua vật tư/thiết bị để nhận sớm hơn khoảng một tuần so với thời điểm cần sử dụng nhằm dự phòng rủi ro giao trễ."
      },
      {
        uid: "c3_91", chapter: 3, origNum: "Câu 91",
        q: "Theo ví dụ về công việc bị ràng buộc thời gian, công việc thiết kế phải hoàn thành trước ngày 01/05/2014 vì sau ngày đó kỹ sư trưởng đi công tác. Nếu không kịp hoàn thành thì phải đợi bao lâu để kỹ sư trưởng duyệt?",
        options: {
          A: "1 tháng",
          B: "2 tháng",
          C: "6 tháng",
          D: "3 tháng"
        },
        answer: "B",
        explain: "Theo ví dụ ràng buộc thời gian trong tài liệu, nếu lỡ mốc duyệt trước 01/05/2014 thì phải chờ 2 tháng mới được kỹ sư trưởng phê duyệt."
      },
      {
        uid: "c3_92", chapter: 3, origNum: "Câu 92",
        q: "Gia công chi tiết phụ thuộc vào việc hoàn thành thiết kế và mua nguyên liệu, còn việc chuẩn bị máy công cụ để gia công không phụ thuộc vào thiết kế. Nếu công việc thiết kế bị chậm trễ thì điều gì xảy ra?",
        options: {
          A: "Gia công chi tiết chậm theo, kéo theo chậm trễ trong lắp ráp và toàn bộ dự án, còn việc chuẩn bị máy công cụ không bị ảnh hưởng",
          B: "Việc chuẩn bị máy công cụ cũng bị chậm theo",
          C: "Gia công chi tiết không bị ảnh hưởng",
          D: "Dự án sẽ được rút ngắn thời gian"
        },
        answer: "A",
        explain: "Vì gia công phụ thuộc thiết kế nên thiết kế trễ sẽ làm gia công và các bước sau (lắp ráp, kết thúc dự án) trễ theo; còn chuẩn bị máy không phụ thuộc thiết kế nên không bị ảnh hưởng trực tiếp."
      },
      {
        uid: "c3_93", chapter: 3, origNum: "Câu 93",
        q: "Một dự án có hai nhánh công việc: nhánh 1 có tổng thời gian 5 ngày, nhánh 2 có tổng thời gian 8 ngày. Muốn rút ngắn thời gian của dự án thì nên làm gì?",
        options: {
          A: "Giảm thời gian các công việc trên nhánh 1",
          B: " Tăng thêm thời gian cho nhánh 2",
          C: "Giảm thời gian các công việc trên nhánh 2 (đường găng)",
          D: "Bỏ bớt các cột mốc"
        },
        answer: "C",
        explain: "Nhánh 2 dài 8 ngày là đường găng (nhánh dài nhất), quyết định thời gian hoàn thành dự án; muốn rút ngắn tổng thời gian dự án cần giảm thời gian trên nhánh 2."
      },
      {
        uid: "c3_94", chapter: 3, origNum: "Câu 94",
        q: "Khi cần bố trí lại nguồn lực trong quá trình thực hiện dự án, những công việc nào cần được quan tâm đặc biệt?",
        options: {
          A: "Công việc nằm ngoài đường găng vì không thể thay đổi",
          B: "Công việc nằm trên đường găng đồng thời không thể rút ngắn thời gian",
          C: "Công việc có thời gian ngắn nhất",
          D: " Tất cả các công việc đều như nhau"
        },
        answer: "B",
        explain: "Các công việc trên đường găng và không thể rút ngắn thêm là điểm nghẽn nhạy cảm nhất, cần ưu tiên phân bổ nguồn lực hợp lý để tránh kéo dài dự án."
      },
      {
        uid: "c3_140", chapter: 3, origNum: "Câu 140",
        q: "Sơ đồ Gantt do ai phát triển và vào thời gian nào?",
        options: {
          A: "Henry Gantt, năm 1910",
          B: "Henry Gantt, những năm 1950",
          C: "Hải quân Mỹ, năm 1910",
          D: "Microsoft, năm 2010"
        },
        answer: "A",
        explain: "Biểu đồ Gantt do Henry L. Gantt phát triển vào khoảng năm 1910 để trực quan hóa lịch trình và tiến độ công việc."
      },
      {
        uid: "c3_142", chapter: 3, origNum: "Câu 142",
        q: "Công việc nào sau đây là công việc bị ràng buộc về thời gian bắt đầu hoặc kết thúc?",
        options: {
          A: "Bắt đầu ngay khi \"Đi dây âm tường\" hoàn thành",
          B: "Không được bắt đầu sớm hơn 12/10 vì vật tư chưa về",
          C: "Cần 5 ngày làm việc với 2 thợ điện",
          D: "Có độ ưu tiên cao hơn các công việc khác"
        },
        answer: "B",
        explain: "\"Không được bắt đầu sớm hơn 12/10\" là ràng buộc ngày tháng cụ thể (Start No Earlier Than); còn \"bắt đầu ngay khi việc trước xong\" là phụ thuộc thứ tự (FS)."
      },
      {
        uid: "c3_152", chapter: 3, origNum: "Câu 152",
        q: "Hậu quả tiêu cực nào xảy ra nếu dồn toàn bộ việc lập tài liệu vào thời điểm cuối dự án (đặc biệt là đồ án sinh viên)?",
        options: {
          A: "Ngân sách tài chính của dự án bị vượt mức dự toán ban đầu.",
          B: "Khối lượng công việc bị dồn đống, thông tin kém chi tiết/rõ ràng và thường trùng với thời gian thi học kỳ.",
          C: "Đường găng của dự án bị kéo dài thêm một cách tự động.",
          D: "Sơ đồ PERT và Gantt bị sai lệch kết quả tự động trên phần mềm."
        },
        answer: "B",
        explain: "Dồn viết báo cáo/tài liệu về cuối kỳ khiến khối lượng việc quá tải, thiếu chi tiết chính xác và dễ chồng chéo với lịch thi học kỳ."
      },
      {
        uid: "c3_162", chapter: 3, origNum: "Câu 162",
        q: "Thuật ngữ \"Thời gian dự trữ tự do\" (Free Float) của một công việc độc lập được định nghĩa là gì?",
        options: {
          A: "Khoảng thời gian thành viên được tự do nghỉ ngơi mà vẫn tính công.",
          B: "Khoảng thời gian một công việc có thể bị chậm trễ mà không làm ảnh hưởng đến thời điểm bắt đầu sớm nhất của công việc kế tiếp ngay sau nó.",
          C: "Tổng số tiền nhóm được tiêu xài tự do không cần hóa đơn.",
          D: "Thời gian trễ hạn tối đa mà giảng viên cho phép trước khi hủy bài."
        },
        answer: "B",
        explain: "Free Float (thời gian dự trữ tự do) là khoảng trễ tối đa của một công việc mà không đẩy lùi thời điểm bắt đầu sớm nhất (ES) của bất kỳ công việc kế tiếp nào."
      },
      {
        uid: "c3_163", chapter: 3, origNum: "Câu 163",
        q: "Trong quản lý tiến độ nhóm, hành động \"Gối đầu công việc\" (Fast Tracking) được hiểu là gì?",
        options: {
          A: "Cho phép các công việc vốn dĩ làm tuần tự được thực hiện song song một phần để rút ngắn thời gian dự án.",
          B: "Việc nhóm quyết định đi ngủ sớm để lấy sức làm việc vào ngày hôm sau.",
          C: "Việc tăng gấp đôi số lượng nhân sự vào một công việc không quan trọng.",
          D: "Việc hủy bỏ các mốc kiểm tra chất lượng để chạy đua với thời gian."
        },
        answer: "A",
        explain: "Fast Tracking (gối đầu công việc) cho phép các công việc bình thường làm nối tiếp được triển khai chồng lấn/song song một phần nhằm rút ngắn tiến độ."
      },
      {
        uid: "c3_164", chapter: 3, origNum: "Câu 164",
        q: "Khi xảy ra xung đột về mặt thời gian giữa 2 thành viên cùng sử dụng chung một tài nguyên (ví dụ: chung một máy tính cấu hình cao để dựng clip), giải pháp điều phối nào của nhóm là khoa học nhất?",
        options: {
          A: "Nhóm trưởng tịch thu tài nguyên và tự mình thực hiện.",
          B: "Ưu tiên cấp phát tài nguyên cho công việc nằm trên \"đường găng\" trước, công việc còn lại sẽ tận dụng thời gian dự trữ (Float) để làm sau.",
          C: "Để hai thành viên tự tranh giành, ai mạnh hơn thì được dùng.",
          D: "Hủy bỏ cả hai công việc để tránh làm mất lòng nhau."
        },
        answer: "B",
        explain: "Ưu tiên tài nguyên cho việc nằm trên đường găng giúp bảo toàn tiến độ chung của dự án, còn việc có float có thể linh hoạt bố trí sau."
      },
      {
        uid: "c3_165", chapter: 3, origNum: "Câu 165",
        q: "Khi áp dụng chu trình PDCA vào kiểm soát chất lượng dự án nhóm, hành động \"Chuẩn hóa quy trình làm việc tốt thành quy định chung cho các tuần tiếp theo\" thuộc bước nào?",
        options: {
          A: "Plan (Lập kế hoạch)",
          B: "Do (Thực hiện)",
          C: "Check (Kiểm tra)",
          D: "Act (Hành động cải tiến/Chuẩn hóa)"
        },
        answer: "D",
        explain: "Bước Act trong PDCA chuẩn hóa các thực hành hiệu quả thành quy trình chuẩn hoặc điều chỉnh quy trình để áp dụng cho các chu kỳ tiếp theo."
      },
      {
        uid: "c3_166", chapter: 3, origNum: "Câu 166",
        q: "Kỹ thuật \"Nén tiến độ\" (Crashing) trong quản lý dự án nhóm khác với \"Gối đầu công việc\" (Fast Tracking) ở điểm nào?",
        options: {
          A: "Cắt bỏ hoàn toàn một số công việc không cần thiết để kịp hạn nộp.",
          B: "Bổ sung thêm nguồn lực (nhân lực, kinh phí, thiết bị) vào các công việc trên đường găng để rút ngắn thời gian thực hiện.",
          C: "Cho phép nhóm dời thời hạn kết thúc dự án vô thời hạn.",
          D: "Yêu cầu thành viên làm việc ngoài giờ mà không tăng thêm nguồn lực hỗ trợ."
        },
        answer: "B",
        explain: "Crashing (nén tiến độ) tăng cường nguồn lực (nhân lực, thiết bị, chi phí) cho các công việc trên đường găng; còn Fast Tracking làm song song các công việc vốn tuần tự."
      },
      {
        uid: "c3_167", chapter: 3, origNum: "Câu 167",
        q: "Hiện tượng \"Phình phạm vi\" (Scope Creep) trong quá trình thực hiện dự án được hiểu là gì?",
        options: {
          A: "Dự án hoàn thành sớm hơn nhiều so với khung thời gian dự kiến ban đầu.",
          B: "Quy mô hoặc yêu cầu công việc liên tục phát sinh thêm ngoài kế hoạch mà không có sự kiểm soát hay điều chỉnh về thời gian và tài nguyên.",
          C: "Việc ngân sách thực tế sử dụng ít hơn so với dự trù ban đầu.",
          D: "Việc cắt giảm số lượng thành viên tham gia để tiết kiệm chi phí vận hành."
        },
        answer: "B",
        explain: "Scope creep (phình phạm vi) xảy ra khi yêu cầu/hạng mục liên tục thêm mới mà không điều chỉnh tương ứng về tiến độ, chi phí và nguồn lực."
      },
      {
        uid: "c3_169", chapter: 3, origNum: "Câu 169",
        q: "Trong phần mềm Microsoft Project, khi một tài nguyên bị gắn cờ \"Overallocated\" (Phân bổ vượt mức), điều đó cảnh báo điều gì?",
        options: {
          A: "Tài nguyên đó đã bị xóa hoàn toàn khỏi cơ sở dữ liệu của dự án.",
          B: "Công việc được phân bổ đang vượt quá ngân sách tài chính cho phép.",
          C: "Thành viên hoặc trang thiết bị đó bị xếp lịch vượt quá năng lực làm việc tối đa trong một khoảng thời gian nhất định (ví dụ: bị giao 2 việc cùng lúc).",
          D: "Dự án đã hoàn thành vượt tiến độ đề ra."
        },
        answer: "C",
        explain: "Overallocated cảnh báo nguồn lực (người hoặc thiết bị) đang bị gán khối lượng/thời gian vượt quá sức chứa/năng lực làm việc tối đa trong cùng khung thời gian."
      },
      {
        uid: "c3_171", chapter: 3, origNum: "Câu 171",
        q: "Trong lập kế hoạch tiến độ, mối quan hệ phụ thuộc phổ biến nhất là \"Finish-to-Start\" (FS). Mối quan hệ này có ý nghĩa gì?",
        options: {
          A: "Công việc sau chỉ được phép bắt đầu khi công việc trước đã hoàn thành.",
          B: "Hai công việc bắt buộc phải bắt đầu cùng một lúc.",
          C: "Công việc sau phải kết thúc trước khi công việc trước bắt đầu.",
          D: "Hai công việc bắt buộc phải hoàn thành vào cùng một ngày."
        },
        answer: "A",
        explain: "Quan hệ Finish-to-Start (FS) nghĩa là công việc đứng sau chỉ có thể bắt đầu sau khi công việc đứng trước kết thúc."
      },
      {
        uid: "c3_172", chapter: 3, origNum: "Câu 172",
        q: "Khái niệm \"Baseline\" (Đường cơ sở / Kế hoạch cơ sở) trong phần mềm quản lý dự án dùng để làm gì?",
        options: {
          A: "Dùng để xóa các công việc đã hoàn thành ra khỏi biểu đồ.",
          B: "Làm mốc chuẩn ban đầu đã được duyệt để so sánh, theo dõi sự chênh lệch về tiến độ và chi phí thực tế.",
          C: "Tự động tăng ngân sách của dự án khi gặp khó khăn.",
          D: "Lưu trữ thông tin cá nhân của các thành viên trong nhóm."
        },
        answer: "B",
        explain: "Baseline là bản kế hoạch gốc được phê duyệt làm chuẩn đối chiếu với tiến độ, thời gian và chi phí thực tế trong suốt dự án."
      },
      {
        uid: "c3_173", chapter: 3, origNum: "Câu 173",
        q: "Khi lập kế hoạch, sau khi \"Sơn tường\" xong phải chờ 1 ngày cho sơn khô rồi mới \"Lắp ổ điện\". Khoảng thời gian 1 ngày chờ đợi này được gọi là gì?",
        options: {
          A: "Lead time (Thời gian bắt đầu sớm).",
          B: "Lag time (Độ trễ / Thời gian trễ).",
          C: "Free Float (Thời gian rảnh rỗi).",
          D: "Buffer cost (Chi phí dự phòng)."
        },
        answer: "B",
        explain: "Lag time là khoảng thời gian chờ/trễ bắt buộc giữa hai công việc; còn Lead time là khoảng thời gian công việc sau có thể bắt đầu sớm hơn trước khi việc trước hoàn tất."
      },
      {
        uid: "c3_176", chapter: 3, origNum: "Câu 176",
        q: "Trong ma trận phân định trách nhiệm RACI, chữ cái R (Responsible) đại diện cho ai?",
        options: {
          A: "Người chỉ đứng ra giải trình và nhận lỗi khi dự án thất bại.",
          B: "Người trực tiếp bắt tay vào thực hiện để hoàn thành công việc được giao.",
          C: "Người bên ngoài dự án chỉ nhận thông báo khi công việc đã xong.",
          D: "Người có quyền duyệt chi tiền cho dự án."
        },
        answer: "B",
        explain: "Trong RACI: R (Responsible) là người trực tiếp thực hiện; A (Accountable) là người chịu trách nhiệm cuối cùng/phê duyệt; C (Consulted) là người được tham vấn; I (Informed) là người được thông báo."
      },

      // ==================== CHƯƠNG 4 (4 câu) ====================
      {
        uid: "c4_1", chapter: 4, origNum: "Câu 1",
        q: "Nguyên nhân kỹ thuật cốt lõi dẫn đến việc tàu thăm dò sao Hỏa Mars Climate Orbiter (1999) của NASA đi lệch quỹ đạo và bị phá hủy là gì?",
        options: {
          A: "Lỗi thuật toán điều khiển phản lực khi hạ cánh xuống khí quyển sao Hỏa.",
          B: "Sự không đồng nhất hệ đơn vị đo lường giữa hai nhóm kỹ sư (dùng lbf⋅s thay vì N⋅s).",
          C: "Hỏng cảm biến nhiệt độ khiến động cơ chính ngừng hoạt động sớm.",
          D: "Vật liệu vỏ tàu không chịu được áp suất khí quyển tầng cao."
        },
        answer: "B",
        explain: "Nhóm thiết kế tại Lockheed Martin tính xung lực bằng đơn vị hệ Anh (lbf⋅s), trong khi nhóm điều hướng tại NASA/JPL sử dụng hệ SI (N⋅s), gây sai lệch lớn khiến tàu đi sai quỹ đạo."
      },
      {
        uid: "c4_2", chapter: 4, origNum: "Câu 2",
        q: "Sự cố sập cầu treo Tacoma Narrows (1940) để lại bài học kinh điển nào trong thiết kế kết cấu kỹ thuật?",
        options: {
          A: "Thép kết cấu bị giòn gãy do nhiệt độ môi trường giảm đột ngột.",
          B: "Bỏ qua hiện tượng cộng hưởng và tự kích thích khí đàn hồi (aeroelastic flutter) do gió ngang.",
          C: "Tải trọng phương tiện lưu thông vượt quá hệ số an toàn cho phép.",
          D: "Móng trụ cầu bị xói mòn bởi dòng chảy ngầm dưới lòng sông."
        },
        answer: "B",
        explain: "Dầm đặc dạng chữ H có độ cứng xoắn thấp kết hợp tác động khí động học của gió ngang đã gây ra dao động xoắn tự kích thích/cộng hưởng dẫn đến sập cầu."
      },
      {
        uid: "c4_3", chapter: 4, origNum: "Câu 3",
        q: "Trong công cụ lập kế hoạch và phân tích thiết kế FRDPARRC, hai chữ cái R đại diện cho những yếu tố nào?",
        options: {
          A: "Research (Nghiên cứu) và Results (Kết quả).",
          B: "References (Tham khảo) và Risks (Rủi ro).",
          C: "Requirements (Yêu cầu) và Reliability (Độ tin cậy).",
          D: "Resources (Nguồn lực) và Review (Đánh giá)."
        },
        answer: "B",
        explain: "FRDPARRC gồm: Functional Requirements (Yêu cầu chức năng), Design Parameters (Tham số thiết kế), Analysis (Phân tích), References (Tham khảo), Risks (Rủi ro) và Countermeasures (Biện pháp khắc phục)."
      },
      {
        uid: "c4_4", chapter: 4, origNum: "Câu 4",
        q: "Trong kỹ thuật sáng tạo ý tưởng 6-3-5 (Brainwriting), nếu một nhóm thực hiện đúng quy trình chuẩn thì tổng số ý tưởng tối đa thu được sau một phiên là bao nhiêu?",
        options: {
          A: "18 ý tưởng.",
          B: "30 ý tưởng.",
          C: "90 ý tưởng.",
          D: "108 ý tưởng."
        },
        answer: "D",
        explain: "6 người, mỗi người viết 3 ý tưởng mỗi lượt và chuyển vòng qua 6 lượt: 6 × 3 × 6 = 108 ý tưởng tối đa."
      },

      // ==================== CHƯƠNG 5 (5 câu) ====================
      {
        uid: "c5_5", chapter: 5, origNum: "Câu 5",
        q: "Theo quy tắc trình bày chuẩn của hệ đơn vị quốc tế SI, cách viết nào sau đây là chính xác?",
        options: {
          A: "50 Newton, ký hiệu là 50 N.",
          B: "50 newton, ký hiệu là 50 n.",
          C: "50 newton, ký hiệu là 50 N.",
          D: "50 Newtons, ký hiệu là 50 Ns."
        },
        answer: "C",
        explain: "Trong quy tắc SI, tên đầy đủ của đơn vị viết chữ thường (newton, watt, pascal — trừ độ Celsius), ký hiệu viết hoa chữ đầu nếu đặt theo tên nhà khoa học (N, W, Pa) và không thêm 's' số nhiều."
      },
      {
        uid: "c5_6", chapter: 5, origNum: "Câu 6",
        q: "Nhóm đơn vị nào dưới đây chỉ bao gồm các đơn vị cơ bản trong hệ SI?",
        options: {
          A: "m, kg, s, A, K, mol, cd.",
          B: "m, kg, s, V, K, mol, cd.",
          C: "m, N, s, A, K, mol, lm.",
          D: "m, kg, s, C, K, mol, cd."
        },
        answer: "A",
        explain: "7 đơn vị cơ bản của hệ SI gồm mét (m), kilôgam (kg), giây (s), ampe (A), kelvin (K), mol (mol) và candela (cd). V, N, C, lm là đơn vị dẫn xuất."
      },
      {
        uid: "c5_7", chapter: 5, origNum: "Câu 7",
        q: "Áp suất tiêu chuẩn của một lốp xe ô tô là 35 psi (lbf/in²). Biết 1 psi ≈ 6,895 kPa, giá trị áp suất này trong hệ SI xấp xỉ bằng bao nhiêu?",
        options: {
          A: "5,08 kPa.",
          B: "241,3 kPa.",
          C: "24,13 kPa.",
          D: "2.413 kPa."
        },
        answer: "B",
        explain: "35 × 6,895 = 241,325 kPa ≈ 241,3 kPa."
      },
      {
        uid: "c5_8", chapter: 5, origNum: "Câu 8",
        q: "Một lò xo kỹ thuật có độ cứng k = 2,5 kN/m bị nén một đoạn Δx = 40 mm. Lực đàn hồi F và thế năng đàn hồi W tích trữ trong lò xo lần lượt là:",
        options: {
          A: "F = 100 N; W = 2 J.",
          B: "F = 100 N; W = 4 J.",
          C: "F = 10 N; W = 0,2 J.",
          D: "F = 100 kN; W = 2.000 J."
        },
        answer: "A",
        explain: "Đổi k = 2.500 N/m, Δx = 0,04 m. Lực đàn hồi F = k·Δx = 2.500 × 0,04 = 100 N; thế năng đàn hồi W = 0,5 · k · Δx² = 0,5 × 2.500 × (0,04)² = 2 J."
      },
      {
        uid: "c5_9", chapter: 5, origNum: "Câu 9",
        q: "Một thiết bị thăm dò có khối lượng 60 kg trên Trái Đất (g ≈ 9,81 m/s²) được đưa lên Mặt Trăng (g_MT ≈ 1,62 m/s²). Khối lượng và trọng lượng của thiết bị trên Mặt Trăng lần lượt là:",
        options: {
          A: "9,9 kg và 97,2 N.",
          B: "60 kg và 588,6 N.",
          C: "60 kg và 97,2 N.",
          D: "60 kg và 9,9 kgf."
        },
        answer: "C",
        explain: "Khối lượng m = 60 kg không đổi theo vị trí; trọng lượng P = m · g_MT = 60 × 1,62 = 97,2 N."
      },

      // ==================== CHƯƠNG 6 (4 câu) ====================
      {
        uid: "c6_10", chapter: 6, origNum: "Câu 10",
        q: "Theo mô hình 5 giai đoạn phát triển nhóm của Bruce Tuckman (Forming – Storming – Norming – Performing – Adjourning), giai đoạn nào tiềm ẩn nguy cơ xung đột cá nhân cao nhất và dễ khiến nhóm tan rã nếu thiếu điều phối?",
        options: {
          A: "Forming (Hình thành).",
          B: "Storming (Sóng gió).",
          C: "Norming (Ổn định).",
          D: "Performing (Hoạt động hiệu quả)."
        },
        answer: "B",
        explain: "Giai đoạn Storming (Sóng gió) xuất hiện nhiều bất đồng quan điểm, va chạm cách làm việc và tranh luận vai trò nên dễ xung đột nhất nếu không được điều phối tốt."
      },
      {
        uid: "c6_11", chapter: 6, origNum: "Câu 11",
        q: "Bản chất của hiệu ứng hiệp đồng (Synergy) trong làm việc nhóm hiệu quả được diễn đạt chính xác nhất là gì?",
        options: {
          A: "Phân chia đều khối lượng công việc để giảm áp lực cho từng cá nhân (1 + 1 = 2).",
          B: "Giá trị và hiệu quả tạo ra từ sự phối hợp nhóm lớn hơn tổng nỗ lực riêng lẻ của từng cá nhân (1 + 1 > 2).",
          C: "Một vài thành viên xuất sắc gánh vác phần việc của các thành viên thụ động còn lại.",
          D: "Loại bỏ hoàn toàn mọi bất đồng quan điểm ngay từ buổi họp đầu tiên."
        },
        answer: "B",
        explain: "Hiệp đồng (Synergy) tạo ra giá trị tổng hợp vượt trội hơn tổng các nỗ lực đơn lẻ (1 + 1 > 2) nhờ phối hợp và bổ trợ thế mạnh."
      },
      {
        uid: "c6_12", chapter: 6, origNum: "Câu 12",
        q: "Trong mô hình 5 phong cách giải quyết xung đột của Thomas–Kilmann, phong cách nào đòi hỏi mức độ quyết đoán cao đi kèm mức độ hợp tác cao để đạt trạng thái Win – Win (Cùng thắng)?",
        options: {
          A: "Thỏa hiệp (Compromising).",
          B: "Nhượng bộ (Accommodating).",
          C: "Hợp tác (Collaborating).",
          D: "Né tránh (Avoiding)."
        },
        answer: "C",
        explain: "Collaborating (Hợp tác) kết hợp quyết đoán và hợp tác cao để tìm giải pháp đáp ứng tốt lợi ích cốt lõi của các bên (Win – Win)."
      },
      {
        uid: "c6_13", chapter: 6, origNum: "Câu 13",
        q: "Trong chu trình cải tiến liên tục PDCA (Deming), bước Act (A) có nhiệm vụ gì?",
        options: {
          A: "Bắt đầu triển khai thử nghiệm kế hoạch ở quy mô nhỏ.",
          B: "Đo lường và so sánh kết quả thực tế với mục tiêu ban đầu.",
          C: "Chuẩn hóa giải pháp thành công hoặc điều chỉnh khắc phục sai lệch để bắt đầu chu trình mới.",
          D: "Xác định mục tiêu và phân bổ nguồn lực dự án."
        },
        answer: "C",
        explain: "Bước Act chuẩn hóa cách làm hiệu quả thành tiêu chuẩn mới hoặc thực hiện hành động khắc phục/cải tiến cho chu trình PDCA tiếp theo."
      },

      // ==================== CHƯƠNG 7 (4 câu) ====================
      {
        uid: "c7_14", chapter: 7, origNum: "Câu 14",
        q: "Đặc điểm tư duy nào chi phối xuyên suốt mỗi bước trong mô hình giải quyết vấn đề sáng tạo 6 bước của Osborn–Parnes?",
        options: {
          A: "Chỉ sử dụng tư duy hội tụ từ đầu đến cuối để tiết kiệm thời gian.",
          B: "Sử dụng tư duy phân kỳ ở 3 bước đầu và tư duy hội tụ ở 3 bước sau.",
          C: "Luôn mở đầu mỗi bước bằng tư duy phân kỳ (mở rộng lựa chọn) và kết thúc bước đó bằng tư duy hội tụ (sàng lọc, quyết định).",
          D: "Chỉ áp dụng tư duy phân kỳ ở bước tìm kiếm ý tưởng (Idea-finding)."
        },
        answer: "C",
        explain: "Trong mô hình Osborn–Parnes, từng bước đều vận hành theo nhịp mở rộng (tư duy phân kỳ) rồi thu hẹp/chọn lọc (tư duy hội tụ)."
      },
      {
        uid: "c7_15", chapter: 7, origNum: "Câu 15",
        q: "Khi sử dụng phương pháp Sáu chiếc mũ tư duy (Six Thinking Hats) trong cuộc họp kỹ thuật, việc yêu cầu cả nhóm cùng đội mũ Đen và sau đó chuyển sang mũ Xanh dương có ý nghĩa gì?",
        options: {
          A: "Mũ Đen để tìm ý tưởng đột phá; mũ Xanh dương để bày tỏ cảm xúc cá nhân.",
          B: "Mũ Đen để phân tích rủi ro, điểm yếu logic; mũ Xanh dương để điều phối quy trình họp và tổng kết quyết định.",
          C: "Mũ Đen để thu thập dữ liệu khách quan; mũ Xanh dương để nhìn nhận mặt tích cực.",
          D: "Mũ Đen để phê phán cá nhân đề xuất ý tưởng; mũ Xanh dương để biểu quyết."
        },
        answer: "B",
        explain: "Mũ Đen đánh giá rủi ro, hạn chế và điểm yếu logic; Mũ Xanh dương điều phối tiến trình, kiểm soát kỷ luật mũ và đúc kết kết luận."
      },
      {
        uid: "c7_16", chapter: 7, origNum: "Câu 16",
        q: "Công cụ nào trong quản lý chất lượng và giải quyết vấn đề chuyên dùng để chuyển đổi trực tiếp \"Tiếng nói của khách hàng\" (WHATs) thành các đặc tính kỹ thuật thiết kế (HOWs) thông qua ma trận tương quan?",
        options: {
          A: "Biểu đồ xương cá (Ishikawa Diagram).",
          B: "Biểu đồ Pareto (Quy tắc 80/20).",
          C: "Ngôi nhà chất lượng (QFD – Quality Function Deployment).",
          D: "Lưu đồ tiến trình (Flowchart)."
        },
        answer: "C",
        explain: "QFD (Triển khai chức năng chất lượng) dùng ma trận Ngôi nhà chất lượng để ánh xạ nhu cầu khách hàng (WHATs) sang thông số/đặc tính kỹ thuật (HOWs)."
      },
      {
        uid: "c7_17", chapter: 7, origNum: "Câu 17",
        q: "Trong quản lý dự án kỹ thuật bằng sơ đồ mạng PERT/CPM, phát biểu nào sau đây định nghĩa chính xác về đường găng (Critical Path)?",
        options: {
          A: "Là chuỗi công việc có tổng thời gian thực hiện ngắn nhất từ đầu đến cuối dự án.",
          B: "Là chuỗi công việc nối tiếp nhau có tổng thời gian thực hiện dài nhất, quyết định thời gian hoàn thành sớm nhất của toàn dự án.",
          C: "Là tập hợp các công việc có thời gian dự trữ (float/slack) lớn nhất.",
          D: "Là các công việc ít quan trọng nhất có thể trì hoãn mà không ảnh hưởng tiến độ chung."
        },
        answer: "B",
        explain: "Đường găng là chuỗi công việc nối tiếp có tổng thời gian dài nhất qua mạng dự án, quyết định tổng thời gian hoàn thành dự án."
      },

      // ==================== CHƯƠNG 8 (4 câu) ====================
      {
        uid: "c8_18", chapter: 8, origNum: "Câu 18",
        q: "Trong 8 thước đo của giao tiếp kỹ thuật xuất sắc, việc thiết kế hệ thống tiêu đề phân cấp rõ ràng, mục lục chi tiết, bảng biểu và danh sách đánh dấu đầu dòng nhằm phục vụ trực tiếp cho tiêu chí nào?",
        options: {
          A: "Tính ngắn gọn (Conciseness).",
          B: "Tính dễ truy cập (Accessibility).",
          C: "Tính trung thực (Honesty).",
          D: "Tính đúng đắn (Correctness)."
        },
        answer: "B",
        explain: "Tính dễ truy cập (Accessibility) giúp người đọc nhanh chóng tìm thấy và tra cứu thông tin cần thiết nhờ cấu trúc tiêu đề, mục lục, bảng biểu và bullet hợp lý."
      },
      {
        uid: "c8_19", chapter: 8, origNum: "Câu 19",
        q: "Điểm khác biệt cơ bản nhất về phạm vi sử dụng giữa Bản ghi nhớ (Memo) và Thư tín thương mại/kỹ thuật (Business Letter) là gì?",
        options: {
          A: "Memo chỉ dùng để gửi qua đường bưu điện, còn Letter chỉ gửi qua email.",
          B: "Memo dùng để giao tiếp chính thức nội bộ trong cùng một tổ chức, còn Letter dùng để giao tiếp chính thức với cá nhân/tổ chức bên ngoài.",
          C: "Memo không cần tiêu đề chủ đề (Subject), còn Letter bắt buộc phải có.",
          D: "Memo dài hơn báo cáo kỹ thuật, còn Letter luôn ngắn dưới 1 trang."
        },
        answer: "B",
        explain: "Memo dùng cho giao tiếp chính thức nội bộ trong tổ chức, còn Business Letter dùng cho giao tiếp chính thức với đối tác, khách hàng hoặc tổ chức bên ngoài."
      },
      {
        uid: "c8_20", chapter: 8, origNum: "Câu 20",
        q: "Quy tắc 10 – 20 – 30 của Guy Kawasaki trong thuyết trình kỹ thuật và gọi vốn dự án quy định điều gì?",
        options: {
          A: "10 người nghe, 20 câu hỏi phản biện, 30 giây trả lời mỗi câu.",
          B: "Tối đa 10 slide, trình bày trong tối đa 20 phút, cỡ chữ tối thiểu 30 pt.",
          C: "10 phút chuẩn bị, tối đa 20 slide, không quá 30 từ trên mỗi slide.",
          D: "Tối thiểu 10 biểu đồ, tối đa 20 phút trình bày, cỡ chữ tiêu đề 30 pt."
        },
        answer: "B",
        explain: "Quy tắc 10–20–30 của Guy Kawasaki khuyến nghị: tối đa 10 slide, thuyết trình trong tối đa 20 phút và cỡ chữ tối thiểu 30 pt."
      },
      {
        uid: "c8_21", chapter: 8, origNum: "Câu 21",
        q: "Trình tự chuẩn của quy trình 5 bước biên soạn tài liệu kỹ thuật là gì?",
        options: {
          A: "Viết nháp → Lập kế hoạch → Nghiên cứu → Tổ chức → Hiệu đính.",
          B: "Lập kế hoạch → Nghiên cứu → Tổ chức → Viết nháp → Hiệu đính.",
          C: "Nghiên cứu → Viết nháp → Lập kế hoạch → Hiệu đính → Tổ chức.",
          D: "Tổ chức → Lập kế hoạch → Viết nháp → Nghiên cứu → Hiệu đính."
        },
        answer: "B",
        explain: "Quy trình 5 bước soạn tài liệu kỹ thuật: Lập kế hoạch (Planning) → Nghiên cứu (Researching) → Tổ chức (Organizing) → Viết nháp (Drafting) → Hiệu đính (Revising/Editing)."
      },

      // ==================== CHƯƠNG 9 (4 câu) ====================
      {
        uid: "c9_22", chapter: 9, origNum: "Câu 22",
        q: "Nghi thức trao Chiếc nhẫn sắt kỹ sư (Iron Ring) bắt nguồn từ bài học đạo đức của thảm họa kỹ thuật nào trong lịch sử?",
        options: {
          A: "Sự cố nổ nhà máy hạt nhân Chernobyl (1986).",
          B: "Sự cố sập cầu Québec tại Canada (1907).",
          C: "Sự cố chìm tàu Titanic (1912).",
          D: "Sự cố rò rỉ khí độc tại Bhopal, Ấn Độ (1984)."
        },
        answer: "B",
        explain: "Nghi thức Iron Ring bắt đầu ở Canada năm 1925 để nhắc nhở kỹ sư về trách nhiệm an toàn công cộng sau thảm họa sập cầu Québec năm 1907."
      },
      {
        uid: "c9_23", chapter: 9, origNum: "Câu 23",
        q: "Trong thảm họa tàu con thoi Challenger (1986), kỹ sư Roger Boisjoly đã cảnh báo ban lãnh đạo điều gì trước khi tàu rời bệ phóng?",
        options: {
          A: "Hệ thống máy tính dẫn đường bị nhiễu tín hiệu radar.",
          B: "Bình nhiên liệu ngoài bị rò rỉ hydro lỏng ở van nạp.",
          C: "Gioăng cao su chữ O (O-ring) ở tên lửa đẩy nhiên liệu rắn mất tính đàn hồi ở nhiệt độ thấp dưới 0°C.",
          D: "Gió tầng cao vượt quá giới hạn chịu tải của cánh tàu con thoi."
        },
        answer: "C",
        explain: "Roger Boisjoly cảnh báo vòng đệm chữ O (O-ring) ở tên lửa đẩy nhiên liệu rắn kém đàn hồi khi nhiệt độ thấp, tiềm ẩn nguy cơ rò rỉ khí nóng nhưng bị bỏ qua vì áp lực phóng tàu."
      },
      {
        uid: "c9_24", chapter: 9, origNum: "Câu 24",
        q: "Khi một kỹ sư được giao thẩm định hồ sơ đấu thầu của một công ty mà người thân của kỹ sư đó đang nắm giữ cổ phần chi phối, hành động nào tuân thủ đúng bộ quy tắc đạo đức nghề nghiệp (ASME/IEEE)?",
        options: {
          A: "Tiếp tục thẩm định một cách khách quan và giữ bí mật thông tin gia đình để tránh dị nghị.",
          B: "Tự động loại hồ sơ của công ty người thân để chứng minh sự liêm chính của bản thân.",
          C: "Công khai minh bạch mối quan hệ xung đột lợi ích với cấp trên/khách hàng và rút lui khỏi hội đồng thẩm định.",
          D: "Nhờ đồng nghiệp ký tên thay trên biên bản thẩm định nhưng vẫn trực tiếp chấm điểm."
        },
        answer: "C",
        explain: "Khi có xung đột lợi ích (Conflict of Interest), kỹ sư cần minh bạch khai báo và tránh tham gia ra quyết định/thẩm định để đảm bảo tính khách quan."
      },
      {
        uid: "c9_25", chapter: 9, origNum: "Câu 25",
        q: "Nhận định nào phản ánh đúng nhất mối quan hệ giữa Pháp luật và Đạo đức nghề nghiệp kỹ thuật?",
        options: {
          A: "Mọi hành động hợp pháp đều mặc nhiên phù hợp với đạo đức nghề nghiệp.",
          B: "Đạo đức nghề nghiệp chỉ áp dụng cho những lĩnh vực chưa có văn bản pháp luật điều chỉnh.",
          C: "Pháp luật đặt ra mức chuẩn bắt buộc tối thiểu, còn đạo đức nghề nghiệp đòi hỏi chuẩn mực trách nhiệm và lương tâm cao hơn vì lợi ích cộng đồng.",
          D: "Khi pháp luật và đạo đức nghề nghiệp mâu thuẫn, kỹ sư luôn được phép đặt lợi ích kinh tế của doanh nghiệp lên trước."
        },
        answer: "C",
        explain: "Pháp luật quy định giới hạn tối thiểu bắt buộc, còn đạo đức nghề nghiệp yêu cầu người kỹ sư giữ trách nhiệm cao hơn đối với an toàn, sức khỏe và phúc lợi cộng đồng."
      }
    ];

    // ==================== APPLICATION STATE ====================
    let quizItems = []; // Current ordered list of question objects with shuffled option keys
    let userAnswers = {}; // { [uid]: 'A' | 'B' | 'C' | 'D' }
    let mode = 'instant'; // 'instant' | 'submit'
    let selectedChapter = 'all'; // 'all' | 1..9
    let isSubmitted = false; // For 'submit' mode
    let filterMode = 'all'; // 'all' | 'wrong_or_unanswered'

    /**
     * Clone and initialize option order for each question
     */
    function initQuizItems(shuffleOptions = false) {
      quizItems = RAW_QUESTIONS.map((item) => {
        const keys = ['A', 'B', 'C', 'D'];
        const orderedKeys = shuffleOptions ? shuffleArray([...keys]) : keys;
        // Map displayed label (A, B, C, D) -> original option key ('A'..'D')
        const displayMap = {};
        const letters = ['A', 'B', 'C', 'D'];
        letters.forEach((dispLetter, idx) => {
          displayMap[dispLetter] = orderedKeys[idx];
        });
        return {
          ...item,
          displayMap
        };
      });
    }

    /**
     * Fisher-Yates shuffle helper
     */
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    /**
     * Get the original option key ('A'..'D') that corresponds to a displayed letter ('A'..'D')
     */
    function getOriginalKey(qItem, displayedLetter) {
      return qItem.displayMap ? qItem.displayMap[displayedLetter] : displayedLetter;
    }

    /**
     * Get the displayed letter ('A'..'D') that corresponds to the true answer
     */
    function getDisplayedCorrectLetter(qItem) {
      const letters = ['A', 'B', 'C', 'D'];
      for (const l of letters) {
        if (getOriginalKey(qItem, l) === qItem.answer) {
          return l;
        }
      }
      return qItem.answer;
    }

    /**
     * Show non-blocking notice banner
     */
    function showNotice(msg, type = 'info') {
      const banner = document.getElementById('noticeBanner');
      const text = document.getElementById('noticeText');
      banner.className = 'rounded-2xl border px-4 py-3 text-sm font-medium flex items-center justify-between gap-3 ' + (
        type === 'warn'
          ? 'bg-amber-50 border-amber-200 text-amber-900'
          : type === 'success'
            ? 'bg-emerald-50 border-emerald-200 text-emerald-900'
            : 'bg-indigo-50 border-indigo-200 text-indigo-900'
      );
      text.textContent = msg;
      banner.classList.remove('hidden');
    }

    function hideNotice() {
      document.getElementById('noticeBanner').classList.add('hidden');
    }

    /**
     * Switch quiz mode: 'instant' or 'submit'
     */
    function setMode(newMode) {
      mode = newMode;
      isSubmitted = false;
      filterMode = 'all';

      const instantBtn = document.getElementById('modeInstantBtn');
      const submitBtn = document.getElementById('modeSubmitBtn');
      const modeBadge = document.getElementById('modeBadge');
      const summaryCard = document.getElementById('resultSummaryCard');
      const submitFooter = document.getElementById('submitFooterBox');
      const instantStrip = document.getElementById('instantStatsStrip');

      summaryCard.classList.add('hidden');

      if (mode === 'instant') {
        instantBtn.className = 'px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition bg-indigo-600 text-white shadow-sm';
        submitBtn.className = 'px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900';
        modeBadge.className = 'inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-100 text-emerald-700';
        modeBadge.textContent = 'Chấm ngay khi chọn';
        submitFooter.classList.add('hidden');
        instantStrip.classList.remove('hidden');
      } else {
        submitBtn.className = 'px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition bg-indigo-600 text-white shadow-sm';
        instantBtn.className = 'px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900';
        modeBadge.className = 'inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-amber-100 text-amber-800';
        modeBadge.textContent = 'Nộp bài chấm điểm cuối';
        submitFooter.classList.remove('hidden');
        instantStrip.classList.add('hidden');
      }

      renderAll();
    }

    /**
     * Select chapter filter
     */
    function selectChapter(chap) {
      selectedChapter = chap;
      filterMode = 'all';
      if (!isSubmitted) {
        document.getElementById('resultSummaryCard').classList.add('hidden');
      }
      renderChapterFilterBar();
      renderQuestions();
      updateProgressAndStats();
    }

    /**
     * Shuffle both question order and option order (A/B/C/D)
     */
    function shuffleAll() {
      quizItems = shuffleArray(quizItems).map((item) => {
        const keys = ['A', 'B', 'C', 'D'];
        const orderedKeys = shuffleArray(keys);
        const displayMap = {};
        keys.forEach((dispLetter, idx) => {
          displayMap[dispLetter] = orderedKeys[idx];
        });
        return { ...item, displayMap };
      });
      userAnswers = {};
      isSubmitted = false;
      filterMode = 'all';
      document.getElementById('resultSummaryCard').classList.add('hidden');
      renderQuestions();
      updateProgressAndStats();
      showNotice('Đã trộn ngẫu nhiên thứ tự câu hỏi và các đáp án A, B, C, D. Bạn có thể bắt đầu làm lại!', 'info');
    }

    /**
     * Reset all answers and states
     */
    function resetQuiz() {
      userAnswers = {};
      isSubmitted = false;
      filterMode = 'all';
      document.getElementById('resultSummaryCard').classList.add('hidden');
      renderQuestions();
      updateProgressAndStats();
      showNotice('Đã làm mới toàn bộ lựa chọn. Chúc bạn ôn tập hiệu quả!', 'success');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    /**
     * Handle user clicking an option card
     */
    function handleSelectOption(uid, displayedLetter) {
      if (mode === 'submit' && isSubmitted) {
        return; // Lock changes after final submission
      }
      const qItem = quizItems.find((q) => q.uid === uid);
      if (!qItem) return;

      const origKey = getOriginalKey(qItem, displayedLetter);
      userAnswers[uid] = origKey;

      renderSingleQuestion(uid);
      updateProgressAndStats();
    }

    /**
     * Submit exam in "Nộp bài chấm điểm cuối" mode
     */
    function submitExam() {
      const targetList = getChapterQuestions();
      const total = targetList.length;
      let correct = 0;
      let wrong = 0;
      let unanswered = 0;

      targetList.forEach((q) => {
        const chosen = userAnswers[q.uid];
        if (!chosen) {
          unanswered++;
        } else if (chosen === q.answer) {
          correct++;
        } else {
          wrong++;
        }
      });

      isSubmitted = true;
      const answered = total - unanswered;
      const pct = total > 0 ? Math.round((correct / total) * 100) : 0;
      const score10 = total > 0 ? ((correct / total) * 10).toFixed(2) : '0.00';

      document.getElementById('scoreHeadline').textContent = `${correct} / ${total} câu đúng (${pct}%)`;
      document.getElementById('scoreTenScale').textContent = score10;
      document.getElementById('correctCountText').textContent = correct;
      document.getElementById('wrongCountText').textContent = wrong;
      document.getElementById('unansweredCountText').textContent = unanswered;

      const summaryCard = document.getElementById('resultSummaryCard');
      summaryCard.classList.remove('hidden');
      renderQuestions();
      summaryCard.scrollIntoView({ behavior: 'smooth', block: 'start' });

      if (answered < total) {
        showNotice(`Bạn đã nộp bài với ${answered}/${total} câu đã trả lời. Xem lời giải thích chi tiết bên dưới từng câu nhé!`, 'warn');
      } else {
        showNotice(`Đã chấm xong toàn bộ ${total} câu! Đạt ${score10} điểm (${pct}%).`, 'success');
      }
    }

    function filterWrongOnly() {
      filterMode = 'wrong_or_unanswered';
      renderQuestions();
      updateProgressAndStats();
    }

    function showAllInCurrentChapter() {
      filterMode = 'all';
      renderQuestions();
      updateProgressAndStats();
    }

    function getChapterQuestions() {
      if (selectedChapter === 'all') return quizItems;
      return quizItems.filter((q) => q.chapter === selectedChapter);
    }

    function getDisplayedQuestions() {
      const base = getChapterQuestions();
      if (filterMode === 'wrong_or_unanswered') {
        return base.filter((q) => {
          const chosen = userAnswers[q.uid];
          return !chosen || chosen !== q.answer;
        });
      }
      return base;
    }

    /**
     * Render chapter filter buttons
     */
    function renderChapterFilterBar() {
      const bar = document.getElementById('chapterFilterBar');
      const chapters = ['all', 1, 2, 3, 4, 5, 6, 7, 8, 9];

      bar.innerHTML = chapters.map((ch) => {
        const active = selectedChapter === ch;
        const count = ch === 'all'
          ? quizItems.length
          : quizItems.filter((q) => q.chapter === ch).length;
        const label = ch === 'all' ? `Tất cả (${count})` : `Chương ${ch} (${count})`;
        return `
          <button
            type="button"
            onclick="selectChapter(${ch === 'all' ? "'all'" : ch})"
            class="shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold transition border ${
              active
                ? 'bg-slate-900 text-white border-slate-900 shadow-xs'
                : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-100 hover:text-slate-900'
            }"
          >
            ${label}
          </button>
        `;
      }).join('');
    }

    /**
     * Build HTML for a single question card
     */
    function buildQuestionCardHTML(qItem, indexNumber) {
      const chosenOrigKey = userAnswers[qItem.uid] || null;
      const showFeedback = (mode === 'instant' && chosenOrigKey !== null) || (mode === 'submit' && isSubmitted);
      const isCorrect = chosenOrigKey !== null && chosenOrigKey === qItem.answer;
      const dispCorrectLetter = getDisplayedCorrectLetter(qItem);

      let cardBorderClass = 'border-slate-200';
      let statusBadge = `<span class="text-xs font-medium text-slate-400">Chưa chọn</span>`;

      if (mode === 'instant' && chosenOrigKey !== null) {
        if (isCorrect) {
          cardBorderClass = 'border-emerald-300 ring-1 ring-emerald-200';
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-700">✓ Chính xác</span>`;
        } else {
          cardBorderClass = 'border-rose-300 ring-1 ring-rose-200';
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-100 text-rose-700">✕ Chưa đúng</span>`;
        }
      } else if (mode === 'submit' && isSubmitted) {
        if (!chosenOrigKey) {
          cardBorderClass = 'border-amber-300';
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800">! Chưa làm</span>`;
        } else if (isCorrect) {
          cardBorderClass = 'border-emerald-300';
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-700">✓ Đúng</span>`;
        } else {
          cardBorderClass = 'border-rose-300';
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-100 text-rose-700">✕ Sai</span>`;
        }
      } else if (chosenOrigKey !== null) {
        cardBorderClass = 'border-indigo-300';
        statusBadge = `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700">Đã chọn</span>`;
      }

      const letters = ['A', 'B', 'C', 'D'];
      const optionsHTML = letters.map((dispLetter) => {
        const origKey = getOriginalKey(qItem, dispLetter);
        const optionText = qItem.options[origKey];
        const isSelected = chosenOrigKey === origKey;
        const isThisCorrect = origKey === qItem.answer;

        let optStyle = 'bg-white border-slate-200 hover:border-indigo-300 hover:bg-indigo-50/40 text-slate-800';
        let badgeStyle = 'bg-slate-100 text-slate-700 border-slate-300';
        let indicatorIcon = '';

        if (showFeedback) {
          if (isThisCorrect) {
            optStyle = 'bg-emerald-50 border-emerald-500 text-emerald-950 font-medium shadow-2xs';
            badgeStyle = 'bg-emerald-600 text-white border-emerald-600';
            indicatorIcon = `<span class="ml-auto shrink-0 text-xs font-bold text-emerald-700 bg-emerald-100 px-2 py-0.5 rounded-md">Đáp án đúng</span>`;
          } else if (isSelected && !isThisCorrect) {
            optStyle = 'bg-rose-50 border-rose-500 text-rose-950 font-medium';
            badgeStyle = 'bg-rose-600 text-white border-rose-600';
            indicatorIcon = `<span class="ml-auto shrink-0 text-xs font-bold text-rose-700 bg-rose-100 px-2 py-0.5 rounded-md">Bạn chọn</span>`;
          } else {
            optStyle = 'bg-slate-50/70 border-slate-200 text-slate-500 opacity-85';
          }
        } else if (isSelected) {
          optStyle = 'bg-indigo-50 border-indigo-600 text-indigo-950 font-medium ring-1 ring-indigo-500';
          badgeStyle = 'bg-indigo-600 text-white border-indigo-600';
          indicatorIcon = `<span class="ml-auto shrink-0 text-xs font-bold text-indigo-700 bg-indigo-100 px-2 py-0.5 rounded-md">Đã chọn</span>`;
        }

        const disabledAttr = (mode === 'submit' && isSubmitted) ? 'disabled aria-disabled="true"' : '';

        return `
          <button
            type="button"
            ${disabledAttr}
            onclick="handleSelectOption('${qItem.uid}', '${dispLetter}')"
            class="option-card w-full text-left flex items-start gap-3 p-3.5 sm:p-4 rounded-xl border ${optStyle} ${(mode === 'submit' && isSubmitted) ? 'cursor-default' : 'cursor-pointer'}"
          >
            <span class="shrink-0 w-7 h-7 sm:w-8 sm:h-8 rounded-lg border text-xs sm:text-sm font-bold flex items-center justify-center mt-0.5 ${badgeStyle}">
              ${dispLetter}
            </span>
            <span class="flex-1 text-sm sm:text-[15px] leading-relaxed">${escapeHTML(optionText)}</span>
            ${indicatorIcon}
          </button>
        `;
      }).join('');

      let explainHTML = '';
      if (showFeedback) {
        const boxTone = isCorrect
          ? 'bg-emerald-50/90 border-emerald-200 text-emerald-950'
          : 'bg-amber-50/90 border-amber-200 text-amber-950';
        explainHTML = `
          <div class="mt-4 rounded-xl border p-3.5 sm:p-4 ${boxTone}">
            <div class="flex flex-wrap items-center gap-2 text-xs sm:text-sm font-bold mb-1">
              <span>Đáp án đúng: ${dispCorrectLetter}</span>
              <span class="text-slate-400">•</span>
              <span class="font-semibold text-slate-600">Giải thích chi tiết</span>
            </div>
            <p class="text-xs sm:text-sm leading-relaxed opacity-95">
              ${escapeHTML(qItem.explain)}
            </p>
          </div>
        `;
      }

      return `
        <article id="card_${qItem.uid}" class="bg-white rounded-2xl border ${cardBorderClass} p-4 sm:p-6 shadow-xs transition">
          <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-100">
            <div class="flex flex-wrap items-center gap-2">
              <span class="inline-flex items-center px-2.5 py-1 rounded-lg text-xs font-extrabold bg-slate-900 text-white">
                Câu ${indexNumber}
              </span>
              <span class="inline-flex items-center px-2.5 py-1 rounded-lg text-xs font-semibold bg-indigo-50 text-indigo-700">
                Chương ${qItem.chapter}
              </span>
              <span class="text-xs text-slate-400 font-medium">
                (${escapeHTML(qItem.origNum)} trong file)
              </span>
            </div>
            ${statusBadge}
          </div>

          <h2 class="mt-3.5 text-[15px] sm:text-base font-bold text-slate-900 leading-snug">
            ${escapeHTML(qItem.q)}
          </h2>

          <div class="mt-4 space-y-2.5">
            ${optionsHTML}
          </div>

          ${explainHTML}
        </article>
      `;
    }

    /**
     * Render all displayed questions
     */
    function renderQuestions() {
      const container = document.getElementById('questionsList');
      const list = getDisplayedQuestions();

      if (list.length === 0) {
        container.innerHTML = `
          <div class="bg-white rounded-2xl border border-slate-200 p-8 text-center">
            <p class="text-base font-bold text-slate-800">Không có câu hỏi nào khớp với bộ lọc hiện tại.</p>
            <p class="text-sm text-slate-500 mt-1">Bạn có thể bấm "Hiện tất cả câu" hoặc chọn chương khác để tiếp tục ôn tập.</p>
            <button
              type="button"
              onclick="showAllInCurrentChapter()"
              class="mt-4 px-4 py-2 rounded-xl text-sm font-semibold bg-indigo-600 text-white hover:bg-indigo-700 transition"
            >
              Hiện tất cả câu
            </button>
          </div>
        `;
        return;
      }

      container.innerHTML = list.map((qItem, idx) => buildQuestionCardHTML(qItem, idx + 1)).join('');
    }

    /**
     * Re-render a single question card in-place for smooth interaction
     */
    function renderSingleQuestion(uid) {
      const cardEl = document.getElementById(`card_${uid}`);
      const list = getDisplayedQuestions();
      const idx = list.findIndex((q) => q.uid === uid);
      if (!cardEl || idx === -1) {
        renderQuestions();
        return;
      }
      const tempDiv = document.createElement('div');
      tempDiv.innerHTML = buildQuestionCardHTML(list[idx], idx + 1);
      const newCard = tempDiv.firstElementChild;
      cardEl.replaceWith(newCard);
    }

    /**
     * Update progress bar, answered counters, and live accuracy stats
     */
    function updateProgressAndStats() {
      const chapterList = getChapterQuestions();
      const displayedList = getDisplayedQuestions();
      const totalInChapter = chapterList.length;

      let answeredCount = 0;
      let correctCount = 0;
      let wrongCount = 0;

      chapterList.forEach((q) => {
        const chosen = userAnswers[q.uid];
        if (chosen) {
          answeredCount++;
          if (chosen === q.answer) {
            correctCount++;
          } else {
            wrongCount++;
          }
        }
      });

      const pctProgress = totalInChapter > 0 ? Math.round((answeredCount / totalInChapter) * 100) : 0;
      document.getElementById('progressBar').style.width = `${pctProgress}%`;
      document.getElementById('progressText').textContent = `Đã làm: ${answeredCount} / ${totalInChapter} câu`;

      document.getElementById('liveCorrect').textContent = correctCount;
      document.getElementById('liveWrong').textContent = wrongCount;
      const acc = answeredCount > 0 ? Math.round((correctCount / answeredCount) * 100) : 0;
      document.getElementById('liveAccuracy').textContent = `${acc}%`;
      document.getElementById('visibleCountText').textContent = displayedList.length;

      const footerInfo = document.getElementById('footerAnsweredInfo');
      if (footerInfo) {
        footerInfo.textContent = `Bạn đã trả lời ${answeredCount} / ${totalInChapter} câu hỏi trong phạm vi đang chọn.`;
      }
    }

    function renderAll() {
      renderChapterFilterBar();
      renderQuestions();
      updateProgressAndStats();
    }

    function escapeHTML(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // Boot app
    window.addEventListener('DOMContentLoaded', () => {
      initQuizItems(false);
      renderAll();
    });
  </script>
</body>
</html>
