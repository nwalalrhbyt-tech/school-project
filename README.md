<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مدرستي على مدار اليوم | مدرسة الطالب الذكي – فرع العامرات</title>
    <!-- تحميل Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- تحميل خط Cairo و Tajawal العربي العصري -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
    <!-- مكتبة الأيقونات FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- مكتبة Tone.js للتنبيهات الصوتية اللطيفة بدون روابط خارجية -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        cairo: ['Cairo', 'sans-serif'],
                        tajawal: ['Tajawal', 'sans-serif'],
                    },
                    colors: {
                        royal: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            200: '#bfdbfe',
                            500: '#2563eb',
                            600: '#1d4ed8',
                            700: '#1e40af',
                            800: '#1e3a8a',
                            900: '#0f2557',
                        },
                        amberwarm: {
                            50: '#fffbeb',
                            100: '#fef3c7',
                            400: '#fb923c',
                            500: '#f97316',
                            600: '#ea580c',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Cairo', 'Tajawal', sans-serif;
            background: linear-gradient(135deg, #f0f5ff 0%, #e6eefc 50%, #fdf8f3 100%);
            color: #0f172a;
            overflow-x: hidden;
            user-select: none;
        }

        /* شريط الأخبار المتحرك RTL */
        @keyframes marquee-rtl {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        .ticker-wrapper {
            overflow: hidden;
            white-space: nowrap;
            position: relative;
        }

        .ticker-content {
            display: inline-flex;
            align-items: center;
            gap: 3rem;
            padding-left: 100%;
            animation: marquee-rtl var(--ticker-speed, 35s) linear infinite;
        }

        .ticker-wrapper:hover .ticker-content {
            animation-play-state: paused;
        }

        /* تأثيرات بطاقات الحصص */
        .class-card {
            transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .class-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px -5px rgba(30, 64, 175, 0.15);
        }

        /* نبض التنبيه عند اقتراب نهاية الحصة */
        @keyframes pulse-urgent {
            0%, 100% { box-shadow: 0 0 0 0 rgba(249, 115, 22, 0.5); }
            50% { box-shadow: 0 0 0 14px rgba(249, 115, 22, 0); }
        }
        .urgent-pulse {
            animation: pulse-urgent 2s infinite;
        }

        /* تخصيص شريط التمرير */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #e2e8f0;
            border-radius: 8px;
        }
        ::-webkit-scrollbar-thumb {
            background: #3b82f6;
            border-radius: 8px;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between">

    <!-- ==================== شريط التنبيهات / الرسائل المخصصة ==================== -->
    <div id="toast-container" class="fixed top-20 left-6 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ==================== 1. الترويسة العلوية الثابتة (Header) ==================== -->
    <header class="bg-gradient-to-l from-royal-900 via-royal-800 to-royal-700 text-white shadow-xl border-b-4 border-amberwarm-500 px-4 lg:px-8 py-2.5 flex flex-wrap items-center justify-between gap-3 sticky top-0 z-40">
        <!-- شعار المدرسة واسمها -->
        <div class="flex items-center gap-4">
            <div id="school-logo-box" class="w-14 h-14 lg:w-16 lg:h-16 rounded-2xl bg-white p-1.5 shadow-lg flex items-center justify-center overflow-hidden border-2 border-amberwarm-400 shrink-0">
                <!-- شعار SVG افتراضي أنيق لمدرسة الطالب الذكي -->
                <svg id="default-school-svg" viewBox="0 0 100 100" class="w-full h-full">
                    <defs>
                        <linearGradient id="logoGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#1e40af"/>
                            <stop offset="100%" stop-color="#f97316"/>
                        </linearGradient>
                    </defs>
                    <circle cx="50" cy="50" r="46" fill="#eff6ff" stroke="url(#logoGrad)" stroke-width="4"/>
                    <path d="M50 18 L82 34 L50 50 L18 34 Z" fill="#1e40af"/>
                    <path d="M30 41 V60 C30 68 70 68 70 60 V41" fill="none" stroke="#f97316" stroke-width="5" stroke-linecap="round"/>
                    <circle cx="50" cy="75" r="5" fill="#1e40af"/>
                    <path d="M78 36 V56" stroke="#f97316" stroke-width="3" stroke-linecap="round"/>
                </svg>
                <img id="custom-school-logo" src="" alt="شعار المدرسة" class="w-full h-full object-contain hidden">
            </div>
            <div>
                <div class="flex items-center gap-2">
                    <span class="bg-amberwarm-500 text-white text-xs font-bold px-2.5 py-0.5 rounded-full shadow-sm">سلطنة عُمان وزارة التعليم</span>
                    <span class="text-blue-200 text-xs lg:text-sm font-semibold">شاشة العرض المدرسية الذكية</span>
                </div>
                <h1 id="header-school-name" class="text-xl sm:text-2xl lg:text-3xl font-black tracking-tight text-white drop-shadow">
                    مدرسة الطالب الذكي – فرع العامرات
                </h1>
            </div>
        </div>

        <!-- عنوان المنظومة الوسطي -->
        <div class="hidden xl:flex items-center gap-3 bg-white/10 backdrop-blur-md px-5 py-2 rounded-2xl border border-white/20">
            <i class="fa-solid fa-tv text-amberwarm-400 text-2xl animate-pulse"></i>
            <div>
                <div class="text-xs text-blue-200">نظام البث المباشر للحصص</div>
                <div class="text-lg font-extrabold text-white">مدرستي على مدار اليوم</div>
            </div>
        </div>

        <!-- أزرار التحكم (تختفي تلقائياً في وضع Kiosk Mode) -->
        <div id="admin-controls-bar" class="flex items-center gap-2 flex-wrap">
            <!-- مؤشر وضع المحاكاة إذا كان مفعلاً -->
            <div id="sim-badge" class="hidden items-center gap-2 bg-amberwarm-500 text-white px-3 py-1.5 rounded-xl text-xs font-bold shadow">
                <i class="fa-solid fa-flask"></i>
                <span id="sim-badge-text">محاكاة نشطة</span>
                <button onclick="resetSimulation()" class="bg-white/20 hover:bg-white/30 px-1.5 py-0.5 rounded text-[11px]">إلغاء</button>
            </div>

            <!-- زر المحاكاة السريعة -->
            <button onclick="openSimModal()" title="تجربة ومحاكاة أوقات اليوم الدراسي" class="bg-white/15 hover:bg-white/25 text-white px-3 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-1.5 transition border border-white/20">
                <i class="fa-solid fa-clock-rotate-left text-amberwarm-400"></i>
                <span class="hidden sm:inline">محاكاة الوقت</span>
            </button>

            <!-- زر الصوت -->
            <button id="sound-toggle-btn" onclick="toggleSound()" title="تفعيل/كتم التنبيه الصوتي" class="bg-white/15 hover:bg-white/25 text-white px-3 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-1.5 transition border border-white/20">
                <i id="sound-icon" class="fa-solid fa-volume-high text-emerald-300"></i>
            </button>

            <!-- زر وضع العرض الصافي Kiosk -->
            <button onclick="enableKioskMode()" title="إخفاء أزرار الإدارة للعرض على شاشة المدرسة" class="bg-white/15 hover:bg-white/25 text-white px-3 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-1.5 transition border border-white/20">
                <i class="fa-solid fa-display text-sky-300"></i>
                <span class="hidden md:inline">وضع الشاشة</span>
            </button>

            <!-- زر ملء الشاشة -->
            <button onclick="toggleFullScreen()" title="ملء الشاشة" class="bg-white/15 hover:bg-white/25 text-white px-3 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-1.5 transition border border-white/20">
                <i class="fa-solid fa-expand text-amberwarm-300"></i>
                <span class="hidden md:inline">ملء الشاشة</span>
            </button>

            <!-- زر لوحة التحكم -->
            <button onclick="openAdminAuth()" class="bg-gradient-to-l from-amberwarm-500 to-amberwarm-600 hover:from-amberwarm-600 hover:to-amberwarm-500 text-white px-4 py-2 rounded-xl text-xs lg:text-sm font-extrabold flex items-center gap-2 shadow-lg transition transform hover:scale-105">
                <i class="fa-solid fa-sliders"></i>
                <span>لوحة التحكم</span>
            </button>
        </div>
    </header>

    <!-- زر خفي لإعادة إظهار الأدوات في وضع Kiosk عند النقر المزدوج على الزاوية -->
    <button id="exit-kiosk-hotspot" onclick="disableKioskMode()" title="اضغط للخروج من وضع العرض الصافي" class="hidden fixed top-2 left-2 z-50 w-10 h-10 rounded-full bg-black/20 hover:bg-royal-800 text-white/60 hover:text-white flex items-center justify-center transition">
        <i class="fa-solid fa-gear text-sm"></i>
    </button>

    <!-- ==================== 2. المحتوى الرئيسي للشاشة (Main Dashboard Grid) ==================== -->
    <main class="flex-1 p-3 lg:p-4 max-w-[1920px] w-full mx-auto grid grid-cols-1 lg:grid-cols-12 gap-3 lg:gap-4">

        <!-- العمود الأيمن (4 أعمدة من 12): الساعة + الحصة الحالية + الحصة القادمة + التميز اليومي -->
        <section class="lg:col-span-4 flex flex-col gap-3">

            <!-- بطاقة الساعة والحصة الحالية -->
            <div id="main-clock-card" class="bg-white rounded-3xl shadow-lg border border-blue-100 p-4 relative overflow-hidden">
                <div class="absolute top-0 right-0 w-32 h-32 bg-gradient-to-bl from-royal-100/70 to-transparent rounded-bl-full pointer-events-none"></div>

                <!-- الساعة والتاريخ بتوقيت سلطنة عمان -->
                <div class="flex items-center justify-between border-b border-slate-100 pb-3 mb-3">
                    <div>
                        <div class="flex items-center gap-1.5 text-royal-700 font-bold text-xs">
                            <i class="fa-solid fa-location-dot text-amberwarm-500"></i>
                            <span>توقيت سلطنة عُمان (مسقط)</span>
                        </div>
                        <div id="oman-clock" class="text-4xl xl:text-5xl font-black text-royal-900 tracking-wider mt-0.5 font-mono" dir="ltr">
                            07:35:00
                        </div>
                    </div>
                    <div class="text-left bg-royal-50 px-3 py-2 rounded-2xl border border-royal-100">
                        <div id="current-day-name" class="text-base lg:text-lg font-extrabold text-royal-800">الأحد</div>
                        <div id="gregorian-date" class="text-xs font-bold text-slate-600">12 ديسمبر 2026</div>
                        <div id="hijri-date" class="text-[11px] font-semibold text-amberwarm-600">2 رجب 1448 هـ</div>
                    </div>
                </div>

                <!-- حالة الحصة الدراسية الحالية -->
                <div id="current-period-box" class="bg-gradient-to-br from-royal-800 to-royal-600 text-white rounded-2xl p-4 shadow-md relative">
                    <div class="flex items-center justify-between mb-1">
                        <span id="period-status-badge" class="bg-amberwarm-500 text-white text-xs font-extrabold px-3 py-1 rounded-full shadow-sm">
                            الحصة الجارية الآن
                        </span>
                        <span id="period-time-range" class="text-xs lg:text-sm font-bold text-blue-100 bg-white/10 px-2.5 py-0.5 rounded-lg" dir="ltr">
                            07:35 - 08:15
                        </span>
                    </div>

                    <div class="flex items-center justify-between mt-2">
                        <div>
                            <h2 id="current-period-title" class="text-2xl xl:text-3xl font-black text-white leading-tight">
                                الحصة الأولى
                            </h2>
                            <p id="current-period-subtitle" class="text-xs lg:text-sm text-blue-100 mt-0.5">
                                سير الحصص الدراسية الصباحية
                            </p>
                        </div>

                        <!-- العداد التنازلي الكبير للمتبقي من الحصة -->
                        <div class="text-center bg-white/15 backdrop-blur-sm border border-white/25 rounded-2xl px-3.5 py-2 min-w-[115px]">
                            <div class="text-[11px] text-amberwarm-300 font-bold">المتبقي</div>
                            <div id="period-countdown" class="text-2xl xl:text-3xl font-black text-white font-mono tracking-tight" dir="ltr">
                                40:00
                            </div>
                        </div>
                    </div>

                    <!-- تنبيه اقتراب نهاية الحصة -->
                    <div id="ending-soon-alert" class="hidden mt-2.5 bg-amberwarm-500 text-white text-xs font-extrabold px-3 py-1.5 rounded-xl flex items-center justify-center gap-2 shadow">
                        <i class="fa-solid fa-bell fa-shake"></i>
                        <span id="ending-soon-text">تنبيه: اقتربت نهاية الحصة!</span>
                    </div>

                    <!-- شريط التقدم المرئي لنسبة الوقت المنقضي -->
                    <div class="mt-3">
                        <div class="flex justify-between text-[11px] font-bold text-blue-100 mb-1">
                            <span>نسبة إنجاز الحصة</span>
                            <span id="period-progress-percent">0%</span>
                        </div>
                        <div class="w-full h-2.5 bg-royal-950/50 rounded-full overflow-hidden p-0.5">
                            <div id="period-progress-bar" class="h-full bg-gradient-to-l from-amberwarm-400 to-amberwarm-500 rounded-full transition-all duration-500" style="width: 0%"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- بطاقة الحصة القادمة -->
            <div id="next-period-section" class="bg-white rounded-3xl shadow-md border-r-8 border-amberwarm-500 p-3.5 flex items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                    <div class="w-12 h-12 rounded-2xl bg-amberwarm-50 text-amberwarm-600 flex items-center justify-center text-xl shrink-0 border border-amberwarm-200">
                        <i class="fa-solid fa-hourglass-half"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="text-xs font-extrabold text-amberwarm-600 bg-amberwarm-50 px-2 py-0.5 rounded-md">الحصة القادمة</span>
                            <span id="next-period-start-time" class="text-xs font-bold text-slate-500" dir="ltr">08:15</span>
                        </div>
                        <h3 id="next-period-name" class="text-lg font-black text-royal-900 mt-0.5">الحصة الثانية</h3>
                        <p id="next-period-motivational" class="text-xs font-bold text-royal-600">
                            <i class="fa-solid fa-sparkles text-amberwarm-500 ml-1"></i>
                            استعدوا للحصة القادمة
                        </p>
                    </div>
                </div>
                <div class="bg-slate-50 border border-slate-200 rounded-2xl px-3 py-2 text-center shrink-0">
                    <div class="text-[10px] font-bold text-slate-500">تبدأ بعد</div>
                    <div id="next-period-countdown" class="text-lg font-black text-amberwarm-600 font-mono" dir="ltr">40:00</div>
                </div>
            </div>

            <!-- قسم التميز اليومي: الطالب المثالي + المعلم المثالي -->
            <div id="stars-section" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-1 xl:grid-cols-2 gap-3 flex-1">
                <!-- بطاقة الطالب المثالي -->
                <div id="star-student-card" class="bg-gradient-to-b from-white to-blue-50/70 rounded-3xl shadow-md border border-blue-100 p-3.5 flex flex-col items-center text-center justify-between relative overflow-hidden">
                    <div class="w-full flex items-center justify-between mb-1">
                        <span class="bg-royal-600 text-white text-[11px] font-extrabold px-2.5 py-0.5 rounded-full flex items-center gap-1">
                            <i class="fa-solid fa-star text-amberwarm-300"></i> نجوم مدرستي اليوم
                        </span>
                        <span id="student-grade-badge" class="bg-amberwarm-100 text-amberwarm-700 text-[11px] font-extrabold px-2 py-0.5 rounded-lg">
                            صف 1-1
                        </span>
                    </div>

                    <div class="relative my-1.5">
                        <div class="w-20 h-20 rounded-full p-1 bg-gradient-to-tr from-royal-600 to-amberwarm-500 shadow-md">
                            <img id="star-student-img" src="" alt="الطالب المثالي" class="w-full h-full object-cover rounded-full bg-white">
                        </div>
                        <div class="absolute -bottom-1 -right-1 w-7 h-7 rounded-full bg-amberwarm-500 text-white flex items-center justify-center text-xs shadow border-2 border-white">
                            <i class="fa-solid fa-trophy"></i>
                        </div>
                    </div>

                    <div>
                        <h4 id="star-student-name" class="text-base font-black text-royal-900">محمد بن سالم العامري</h4>
                        <p id="star-student-quote" class="text-[11px] font-semibold text-slate-600 mt-1 leading-relaxed line-clamp-2">
                            «نفتخر بك، فأنت قدوة في أخلاقك واجتهادك»
                        </p>
                    </div>
                </div>

                <!-- بطاقة المعلم المثالي -->
                <div id="star-teacher-card" class="bg-gradient-to-b from-white to-amberwarm-50/60 rounded-3xl shadow-md border border-amberwarm-100 p-3.5 flex flex-col items-center text-center justify-between relative overflow-hidden">
                    <div class="w-full flex items-center justify-between mb-1">
                        <span class="bg-amberwarm-500 text-white text-[11px] font-extrabold px-2.5 py-0.5 rounded-full flex items-center gap-1">
                            <i class="fa-solid fa-award"></i> المعلم المتميز اليوم
                        </span>
                        <i class="fa-solid fa-chalkboard-user text-royal-600 text-sm"></i>
                    </div>

                    <div class="relative my-1.5">
                        <div class="w-20 h-20 rounded-full p-1 bg-gradient-to-tr from-amberwarm-500 to-royal-600 shadow-md">
                            <img id="star-teacher-img" src="" alt="المعلم المتميز" class="w-full h-full object-cover rounded-full bg-white">
                        </div>
                        <div class="absolute -bottom-1 -right-1 w-7 h-7 rounded-full bg-royal-700 text-white flex items-center justify-center text-xs shadow border-2 border-white">
                            <i class="fa-solid fa-heart"></i>
                        </div>
                    </div>

                    <div>
                        <h4 id="star-teacher-name" class="text-base font-black text-royal-900">أ. ذكرى الشرادية</h4>
                        <p id="star-teacher-quote" class="text-[11px] font-semibold text-slate-600 mt-1 leading-relaxed line-clamp-2">
                            «شكراً لعطائك المتميز وجهودك المخلصة في بناء الأجيال»
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- العمود الأيسر (8 أعمدة من 12): جدول الحصص المباشر لجميع الصفوف «ماذا نتعلم الآن؟» -->
        <section id="live-classes-section" class="lg:col-span-8 bg-white rounded-3xl shadow-lg border border-blue-100 p-3.5 lg:p-4 flex flex-col">
            <!-- ترويسة القسم -->
            <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 mb-3 border-b border-slate-100">
                <div class="flex items-center gap-2.5">
                    <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-royal-700 to-royal-500 text-white flex items-center justify-center text-lg shadow">
                        <i class="fa-solid fa-graduation-cap"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h2 class="text-xl lg:text-2xl font-black text-royal-900">ماذا نتعلم الآن؟</h2>
                            <span id="live-period-pill" class="bg-royal-100 text-royal-800 text-xs font-extrabold px-2.5 py-0.5 rounded-full">
                                الحصة الأولى
                            </span>
                        </div>
                        <p class="text-xs text-slate-500 font-semibold">البث المباشر لحصص جميع الصفوف والشعب الدراسية (23 شعبة)</p>
                    </div>
                </div>

                <!-- أدوات تصفية وعرض سريعة للشاشة -->
                <div class="flex items-center gap-2 flex-wrap">
                    <!-- فلتر المرحلة -->
                    <div class="flex bg-slate-100 p-1 rounded-xl text-xs font-bold">
                        <button onclick="setGradeFilter('all')" id="filter-all" class="grade-filter-btn bg-royal-700 text-white px-2.5 py-1 rounded-lg transition">الكل (23)</button>
                        <button onclick="setGradeFilter('1')" id="filter-1" class="grade-filter-btn text-slate-600 hover:text-royal-800 px-2.5 py-1 rounded-lg transition">الأول</button>
                        <button onclick="setGradeFilter('2')" id="filter-2" class="grade-filter-btn text-slate-600 hover:text-royal-800 px-2.5 py-1 rounded-lg transition">الثاني</button>
                        <button onclick="setGradeFilter('3')" id="filter-3" class="grade-filter-btn text-slate-600 hover:text-royal-800 px-2.5 py-1 rounded-lg transition">الثالث</button>
                        <button onclick="setGradeFilter('4')" id="filter-4" class="grade-filter-btn text-slate-600 hover:text-royal-800 px-2.5 py-1 rounded-lg transition">الرابع</button>
                    </div>

                    <!-- مؤشر الوقت المتبقي الموحد -->
                    <div class="hidden sm:flex items-center gap-1.5 bg-amberwarm-50 border border-amberwarm-200 text-amberwarm-700 px-3 py-1.5 rounded-xl text-xs font-extrabold">
                        <i class="fa-regular fa-clock"></i>
                        <span>متبقي:</span>
                        <span id="grid-mini-timer" class="font-mono" dir="ltr">40:00</span>
                    </div>
                </div>
            </div>

            <!-- شبكة بطاقات جميع الصفوف الـ 23 في شاشة واحدة -->
            <div id="classes-grid-container" class="flex-1 grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 xl:grid-cols-5 gap-2.5 content-start overflow-y-auto pr-0.5">
                <!-- يتم توليد البطاقات تلقائياً عبر الجافاسكربت -->
            </div>
        </section>

    </main>

    <!-- ==================== 3. شريط الأخبار والإعلانات المتحرك أسفل الشاشة ==================== -->
    <footer id="news-ticker-footer" class="bg-royal-900 text-white border-t-4 border-amberwarm-500 h-12 flex items-center shadow-2xl z-30">
        <div class="bg-gradient-to-l from-amberwarm-600 to-amberwarm-500 h-full px-4 lg:px-6 flex items-center gap-2 font-black text-sm lg:text-base shrink-0 shadow-lg z-10">
            <i class="fa-solid fa-bullhorn animate-bounce"></i>
            <span>أخبار وإعلانات المدرسة</span>
        </div>
        <div class="ticker-wrapper flex-1 h-full flex items-center bg-royal-900/95">
            <div id="news-ticker-track" class="ticker-content text-sm lg:text-base font-bold text-blue-50">
                <!-- يتم حقن الأخبار النشطة تلقائياً -->
            </div>
        </div>
    </footer>

    <!-- ==================== نافذة محاكاة الأوقات (Simulation Modal) ==================== -->
    <div id="sim-modal" class="hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl border border-blue-100">
            <div class="flex items-center justify-between border-b pb-3 mb-4">
                <h3 class="text-xl font-black text-royal-900 flex items-center gap-2">
                    <i class="fa-solid fa-flask text-amberwarm-500"></i>
                    محاكاة أوقات اليوم الدراسي
                </h3>
                <button onclick="closeSimModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-red-100 text-slate-600 hover:text-red-600 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <p class="text-xs text-slate-600 mb-4 font-semibold">
                اختر يوماً ووقتاً لمعاينة كيف تتفاعل الشاشة الذكية والجدول المباشر تلقائياً في أي لحظة من اليوم:
            </p>

            <div class="mb-4">
                <label class="block text-xs font-bold text-slate-700 mb-1.5">اختر اليوم الدراسي:</label>
                <select id="sim-day-select" class="w-full bg-slate-50 border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold text-royal-900">
                    <option value="0">الأحد (Sunday)</option>
                    <option value="1">الإثنين (Monday)</option>
                    <option value="2">الثلاثاء (Tuesday)</option>
                    <option value="3">الأربعاء (Wednesday)</option>
                    <option value="4">الخميس (Thursday)</option>
                </select>
            </div>

            <div class="grid grid-cols-2 gap-2.5 mb-5">
                <button onclick="applySimulation('07:00:00')" class="p-2.5 rounded-xl bg-slate-100 hover:bg-royal-50 border border-slate-200 text-right transition">
                    <div class="text-xs font-black text-royal-800">قبل بداية الدوام</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">07:00 AM</div>
                </button>
                <button onclick="applySimulation('07:20:00')" class="p-2.5 rounded-xl bg-blue-50 hover:bg-blue-100 border border-blue-200 text-right transition">
                    <div class="text-xs font-black text-royal-800">الطابور الصباحي (00)</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">07:20 AM</div>
                </button>
                <button onclick="applySimulation('07:50:00')" class="p-2.5 rounded-xl bg-blue-50 hover:bg-blue-100 border border-blue-200 text-right transition">
                    <div class="text-xs font-black text-royal-800">الحصة الأولى (منتصف)</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">07:50 AM</div>
                </button>
                <button onclick="applySimulation('08:12:30')" class="p-2.5 rounded-xl bg-amberwarm-50 hover:bg-amberwarm-100 border border-amberwarm-200 text-right transition">
                    <div class="text-xs font-black text-amberwarm-700">تنبيه اقتراب نهاية الحصة</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">08:12:30 AM</div>
                </button>
                <button onclick="applySimulation('09:45:00')" class="p-2.5 rounded-xl bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-right transition">
                    <div class="text-xs font-black text-emerald-800">وقت الاستراحة (Break)</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">09:45 AM</div>
                </button>
                <button onclick="applySimulation('11:00:00')" class="p-2.5 rounded-xl bg-blue-50 hover:bg-blue-100 border border-blue-200 text-right transition">
                    <div class="text-xs font-black text-royal-800">الحصة الخامسة</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">11:00 AM</div>
                </button>
                <button onclick="applySimulation('13:05:00')" class="p-2.5 rounded-xl bg-blue-50 hover:bg-blue-100 border border-blue-200 text-right transition">
                    <div class="text-xs font-black text-royal-800">الحصة الثامنة</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">01:05 PM</div>
                </button>
                <button onclick="applySimulation('14:00:00')" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 border border-slate-300 text-right transition">
                    <div class="text-xs font-black text-slate-800">انتهى الدوام المدرسي</div>
                    <div class="text-[11px] text-slate-500" dir="ltr">02:00 PM</div>
                </button>
            </div>

            <div class="flex justify-between items-center pt-3 border-t">
                <button onclick="resetSimulation(); closeSimModal();" class="px-4 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs font-bold">
                    العودة للوقت الحقيقي (عُمان)
                </button>
                <button onclick="closeSimModal()" class="px-5 py-2 rounded-xl bg-royal-700 text-white text-xs font-bold">
                    إغلاق
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== نافذة تسجيل الدخول للوحة التحكم ==================== -->
    <div id="admin-auth-modal" class="hidden fixed inset-0 bg-slate-900/70 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-blue-100 text-center">
            <div class="w-16 h-16 rounded-2xl bg-royal-50 text-royal-700 flex items-center justify-center text-3xl mx-auto mb-3 border border-royal-100">
                <i class="fa-solid fa-lock"></i>
            </div>
            <h3 class="text-xl font-black text-royal-900">الدخول إلى لوحة التحكم الإدارية</h3>
            <p class="text-xs text-slate-500 mt-1 mb-4">يرجى إدخال رمز المرور الخاص بإدارة المدرسة (الرمز الافتراضي: <span class="font-bold text-amberwarm-600">1234</span>)</p>

            <input type="password" id="admin-password-input" placeholder="••••" onkeydown="if(event.key==='Enter') verifyAdminPassword()" class="w-full text-center text-2xl tracking-widest font-bold bg-slate-50 border-2 border-slate-200 focus:border-royal-600 rounded-2xl py-3 mb-4 outline-none">

            <div class="flex gap-2">
                <button onclick="closeAdminAuth()" class="flex-1 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">إلغاء</button>
                <button onclick="verifyAdminPassword()" class="flex-1 py-2.5 rounded-xl bg-royal-700 hover:bg-royal-800 text-white font-extrabold text-sm shadow-lg">دخول</button>
            </div>
        </div>
    </div>

    <!-- ==================== لوحة التحكم الإدارية الكاملة (Admin Dashboard Modal) ==================== -->
    <div id="admin-panel-modal" class="hidden fixed inset-0 bg-slate-900/80 backdrop-blur-md z-50 flex items-center justify-center p-2 lg:p-6">
        <div class="bg-white rounded-3xl w-full max-w-6xl h-[92vh] flex flex-col shadow-2xl overflow-hidden border border-blue-200">
            <!-- رأس لوحة التحكم -->
            <div class="bg-royal-900 text-white px-6 py-4 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-3">
                    <i class="fa-solid fa-sliders text-amberwarm-400 text-2xl"></i>
                    <div>
                        <h2 class="text-lg lg:text-xl font-black">لوحة التحكم الإدارية – مدرسة الطالب الذكي (فرع العامرات)</h2>
                        <p class="text-xs text-blue-200">جميع التعديلات تُحفظ تلقائياً في قاعدة بيانات المتصفح وتنعكس فوراً على الشاشة</p>
                    </div>
                </div>
                <button onclick="closeAdminPanel()" class="bg-white/15 hover:bg-red-500 text-white px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition">
                    <i class="fa-solid fa-xmark"></i>
                    <span>إغلاق والعودة للشاشة</span>
                </button>
            </div>

            <!-- تبويبات لوحة التحكم -->
            <div class="bg-slate-100 px-4 py-2.5 flex gap-2 overflow-x-auto border-b border-slate-200 shrink-0">
                <button onclick="switchAdminTab('tab-stars')" id="btn-tab-stars" class="admin-tab-btn bg-royal-700 text-white px-4 py-2 rounded-xl text-xs lg:text-sm font-extrabold flex items-center gap-2 shrink-0">
                    <i class="fa-solid fa-star"></i> نجوم اليوم (الطالب والمعلم)
                </button>
                <button onclick="switchAdminTab('tab-timetable')" id="btn-tab-timetable" class="admin-tab-btn bg-white text-slate-700 hover:bg-blue-50 px-4 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-2 shrink-0">
                    <i class="fa-solid fa-table"></i> الجدول المدرسي والشعب (23 شعبة)
                </button>
                <button onclick="switchAdminTab('tab-periods')" id="btn-tab-periods" class="admin-tab-btn bg-white text-slate-700 hover:bg-blue-50 px-4 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-2 shrink-0">
                    <i class="fa-solid fa-clock"></i> أوقات الحصص والاستراحة
                </button>
                <button onclick="switchAdminTab('tab-news')" id="btn-tab-news" class="admin-tab-btn bg-white text-slate-700 hover:bg-blue-50 px-4 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-2 shrink-0">
                    <i class="fa-solid fa-bullhorn"></i> شريط الأخبار والإعلانات
                </button>
                <button onclick="switchAdminTab('tab-settings')" id="btn-tab-settings" class="admin-tab-btn bg-white text-slate-700 hover:bg-blue-50 px-4 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-2 shrink-0">
                    <i class="fa-solid fa-gear"></i> الهوية والأقسام والنسخ الاحتياطي
                </button>
            </div>

            <!-- محتوى التبويبات -->
            <div class="flex-1 overflow-y-auto p-6 bg-slate-50/50">

                <!-- 1. تبويب الطالب المثالي والمعلم المثالي -->
                <div id="tab-stars" class="admin-tab-content grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- إدارة الطالب المثالي -->
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-blue-100">
                        <h3 class="text-lg font-black text-royal-900 mb-4 flex items-center gap-2 border-b pb-2">
                            <i class="fa-solid fa-user-graduate text-royal-600"></i>
                            تحديث الطالب المثالي (نجوم مدرستي اليوم)
                        </h3>
                        <div class="space-y-3">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">اسم الطالب / الطالبة</label>
                                <input type="text" id="edit-student-name" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">الصف والشعبة</label>
                                <input type="text" id="edit-student-grade" placeholder="مثال: صف 2-1" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">العبارة التحفيزية</label>
                                <textarea id="edit-student-quote" rows="2" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm"></textarea>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">رفع صورة الطالب من الجهاز</label>
                                <input type="file" accept="image/*" onchange="handleImageUpload(event, 'student')" class="w-full text-xs text-slate-600 file:ml-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-royal-50 file:text-royal-700 hover:file:bg-royal-100">
                            </div>
                            <div class="flex gap-2 pt-2">
                                <button onclick="saveStarsData()" class="flex-1 bg-royal-700 hover:bg-royal-800 text-white py-2.5 rounded-xl text-sm font-extrabold shadow">
                                    <i class="fa-solid fa-check ml-1"></i> حفظ بيانات الطالب
                                </button>
                                <button onclick="resetStarImage('student')" class="px-3 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-700 text-xs font-bold">
                                    صورة افتراضية
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- إدارة المعلم المثالي -->
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-amberwarm-100">
                        <h3 class="text-lg font-black text-royal-900 mb-4 flex items-center gap-2 border-b pb-2">
                            <i class="fa-solid fa-chalkboard-user text-amberwarm-500"></i>
                            تحديث المعلم المتميز اليوم
                        </h3>
                        <div class="space-y-3">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">اسم المعلم / المعلمة</label>
                                <input type="text" id="edit-teacher-name" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">عبارة الشكر والتقدير</label>
                                <textarea id="edit-teacher-quote" rows="2" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm"></textarea>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">رفع صورة المعلم من الجهاز</label>
                                <input type="file" accept="image/*" onchange="handleImageUpload(event, 'teacher')" class="w-full text-xs text-slate-600 file:ml-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-amberwarm-50 file:text-amberwarm-700 hover:file:bg-amberwarm-100">
                            </div>
                            <div class="flex gap-2 pt-2">
                                <button onclick="saveStarsData()" class="flex-1 bg-amberwarm-500 hover:bg-amberwarm-600 text-white py-2.5 rounded-xl text-sm font-extrabold shadow">
                                    <i class="fa-solid fa-check ml-1"></i> حفظ بيانات المعلم
                                </button>
                                <button onclick="resetStarImage('teacher')" class="px-3 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-700 text-xs font-bold">
                                    صورة افتراضية
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 2. تبويب الجدول المدرسي الأسبوعي لجميع الشعب -->
                <div id="tab-timetable" class="admin-tab-content hidden space-y-4">
                    <div class="bg-white p-4 rounded-2xl shadow-sm border border-slate-200 flex flex-wrap items-center justify-between gap-4">
                        <div class="flex items-center gap-3 flex-wrap">
                            <div>
                                <label class="block text-xs font-bold text-slate-600 mb-1">اختر الصف والشعبة:</label>
                                <select id="admin-class-select" onchange="renderAdminClassEditor()" class="bg-royal-50 border border-royal-200 rounded-xl px-4 py-2 text-sm font-extrabold text-royal-900">
                                    <!-- يتم تعبئتها تلقائياً -->
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-600 mb-1">اختر اليوم:</label>
                                <select id="admin-day-select" onchange="renderAdminClassEditor()" class="bg-amberwarm-50 border border-amberwarm-200 rounded-xl px-4 py-2 text-sm font-extrabold text-amberwarm-800">
                                    <option value="0">الأحد</option>
                                    <option value="1">الإثنين</option>
                                    <option value="2">الثلاثاء</option>
                                    <option value="3">الأربعاء</option>
                                    <option value="4">الخميس</option>
                                </select>
                            </div>
                        </div>

                        <!-- إضافة شعبة جديدة -->
                        <div class="flex items-center gap-2">
                            <input type="text" id="new-class-name" placeholder="اسم شعبة جديدة (مثال: 4-4)" class="border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold">
                            <button onclick="addNewClassSection()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1">
                                <i class="fa-solid fa-plus"></i> إضافة شعبة
                            </button>
                        </div>
                    </div>

                    <!-- محرر حصص اليوم للشعبة المختارة -->
                    <div id="admin-class-periods-editor" class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200">
                        <!-- يتم توليد الحقول تلقائياً -->
                    </div>
                </div>

                <!-- 3. تبويب أوقات الحصص -->
                <div id="tab-periods" class="admin-tab-content hidden">
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200">
                        <div class="flex items-center justify-between mb-4 border-b pb-3">
                            <div>
                                <h3 class="text-lg font-black text-royal-900">ضبط أوقات الحصص والاستراحة (بتوقيت سلطنة عُمان)</h3>
                                <p class="text-xs text-slate-500">الأوقات الحالية مضبوطة وفق الجدول الرسمي لمدرسة الطالب الذكي (7:10 ص إلى 1:25 م)</p>
                            </div>
                            <button onclick="savePeriodsConfig()" class="bg-royal-700 hover:bg-royal-800 text-white px-5 py-2.5 rounded-xl text-sm font-extrabold shadow">
                                <i class="fa-solid fa-floppy-disk ml-1"></i> حفظ الأوقات
                            </button>
                        </div>
                        <div id="admin-periods-list" class="grid grid-cols-1 md:grid-cols-2 gap-3">
                            <!-- يتم توليد أوقات الحصص تلقائياً -->
                        </div>
                    </div>
                </div>

                <!-- 4. تبويب شريط الأخبار والإعلانات -->
                <div id="tab-news" class="admin-tab-content hidden space-y-4">
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200">
                        <h3 class="text-base font-black text-royal-900 mb-3">إضافة خبر أو إعلان جديد</h3>
                        <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
                            <div class="md:col-span-6">
                                <label class="block text-xs font-bold text-slate-600 mb-1">نص الخبر أو الإعلان</label>
                                <input type="text" id="new-news-text" placeholder="اكتب الإعلان المدرسي هنا..." class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold">
                            </div>
                            <div class="md:col-span-2">
                                <label class="block text-xs font-bold text-slate-600 mb-1">التصنيف</label>
                                <select id="new-news-type" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold">
                                    <option value="announcement">إعلان هام</option>
                                    <option value="exam">مواعيد اختبارات</option>
                                    <option value="event">فعالية / مسابقة</option>
                                    <option value="value">قيمة تربوية</option>
                                </select>
                            </div>
                            <div class="md:col-span-2">
                                <label class="block text-xs font-bold text-slate-600 mb-1">تاريخ الظهور</label>
                                <input type="date" id="new-news-date" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold">
                            </div>
                            <div class="md:col-span-2 flex items-end">
                                <button onclick="addNewsItem()" class="w-full bg-amberwarm-500 hover:bg-amberwarm-600 text-white py-2 rounded-xl text-sm font-extrabold shadow">
                                    <i class="fa-solid fa-plus ml-1"></i> إضافة
                                </button>
                            </div>
                        </div>

                        <!-- التحكم بسرعة الشريط -->
                        <div class="mt-4 pt-3 border-t flex items-center gap-4">
                            <label class="text-xs font-bold text-slate-700">سرعة حركة شريط الأخبار:</label>
                            <input type="range" id="ticker-speed-range" min="15" max="70" value="38" onchange="updateTickerSpeed(this.value)" class="w-48 accent-royal-700">
                            <span id="ticker-speed-label" class="text-xs font-extrabold text-royal-700">متوسطة (38 ثانية)</span>
                        </div>
                    </div>

                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200">
                        <h3 class="text-base font-black text-royal-900 mb-3">قائمة الأخبار المسجلة</h3>
                        <div id="admin-news-list" class="space-y-2">
                            <!-- قائمة الأخبار -->
                        </div>
                    </div>
                </div>

                <!-- 5. تبويب الهوية والأقسام والنسخ الاحتياطي -->
                <div id="tab-settings" class="admin-tab-content hidden grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200 space-y-4">
                        <h3 class="text-base font-black text-royal-900 border-b pb-2">الهوية البصرية وشعار المدرسة</h3>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">اسم المدرسة في الترويسة</label>
                            <input type="text" id="setting-school-name" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">رفع شعار المدرسة (PNG/JPG)</label>
                            <input type="file" accept="image/*" onchange="handleLogoUpload(event)" class="w-full text-xs text-slate-600 file:ml-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-royal-50 file:text-royal-700">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">تغيير كلمة مرور لوحة التحكم</label>
                            <input type="text" id="setting-admin-pass" placeholder="كلمة المرور الجديدة" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold">
                        </div>
                        <button onclick="saveGeneralSettings()" class="w-full bg-royal-700 hover:bg-royal-800 text-white py-2.5 rounded-xl text-sm font-extrabold">
                            حفظ إعدادات الهوية
                        </button>
                    </div>

                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200 space-y-4">
                        <h3 class="text-base font-black text-royal-900 border-b pb-2">التحكم في إظهار الأقسام والبيانات</h3>
                        <div class="space-y-2.5">
                            <label class="flex items-center justify-between p-2.5 bg-slate-50 rounded-xl cursor-pointer">
                                <span class="text-sm font-bold text-slate-700">إظهار قسم «الحصة القادمة»</span>
                                <input type="checkbox" id="toggle-next-period" onchange="toggleSectionVisibility()" checked class="w-5 h-5 accent-royal-700">
                            </label>
                            <label class="flex items-center justify-between p-2.5 bg-slate-50 rounded-xl cursor-pointer">
                                <span class="text-sm font-bold text-slate-700">إظهار بطاقتي «الطالب المثالي والمعلم المتميز»</span>
                                <input type="checkbox" id="toggle-stars" onchange="toggleSectionVisibility()" checked class="w-5 h-5 accent-royal-700">
                            </label>
                            <label class="flex items-center justify-between p-2.5 bg-slate-50 rounded-xl cursor-pointer">
                                <span class="text-sm font-bold text-slate-700">إظهار «شريط الأخبار المتحرك»</span>
                                <input type="checkbox" id="toggle-ticker" onchange="toggleSectionVisibility()" checked class="w-5 h-5 accent-royal-700">
                            </label>
                        </div>

                        <div class="pt-3 border-t space-y-2">
                            <button onclick="enableKioskMode(); closeAdminPanel();" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white py-2.5 rounded-xl text-sm font-extrabold flex items-center justify-center gap-2">
                                <i class="fa-solid fa-tv"></i> تفعيل وضع شاشة العرض الصافي (بدون أزرار)
                            </button>
                            <button onclick="resetAllFactoryDefaults()" class="w-full bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 py-2 rounded-xl text-xs font-bold">
                                استعادة الجدول الأصلي الافتراضي للمدرسة
                            </button>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <!-- ==================== المنطق البرمجي والبيانات الفعلية لمدرسة الطالب الذكي ==================== -->
    <script>
        // 1. ترجمة المواد الدراسية وأيقوناتها
        const SUBJECT_META = {
            "Islamic": { ar: "التربية الإسلامية", icon: "fa-book-quran", color: "emerald" },
            "Islamic2": { ar: "القيم الإسلامية", icon: "fa-heart", color: "teal" },
            "Arabic": { ar: "اللغة العربية", icon: "fa-feather-pointed", color: "blue" },
            "English": { ar: "اللغة الإنجليزية", icon: "fa-language", color: "indigo" },
            "Math": { ar: "الرياضيات", icon: "fa-calculator", color: "sky" },
            "Science": { ar: "العلوم", icon: "fa-flask", color: "cyan" },
            "ICT": { ar: "تقنية المعلومات", icon: "fa-laptop-code", color: "violet" },
            "Sport": { ar: "الرياضة المدرسية", icon: "fa-futbol", color: "orange" },
            "Art": { ar: "الفنون التشكيلية", icon: "fa-palette", color: "pink" },
            "Music": { ar: "الموسيقى والقراءة", icon: "fa-music", color: "purple" },
            "Skills": { ar: "الهوية و المواطنة", icon: "fa-lightbulb", color: "amber" },
            "Free": { ar: "احتياط / لا توجد حصة", icon: "fa-mug-hot", color: "slate" }
        };

        // 2. أوقات الحصص الفعلية المستخرجة من ملف PDF الخاص بمدرسة الطالب الذكي – فرع العامرات
        const DEFAULT_PERIODS = [
            { id: "00", name: "الطابور الصباحي", shortName: "الطابور", start: "07:10", end: "07:35", isBreak: false },
            { id: "1", name: "الحصة الأولى", shortName: "الأولى", start: "07:35", end: "08:15", isBreak: false },
            { id: "2", name: "الحصة الثانية", shortName: "الثانية", start: "08:15", end: "08:55", isBreak: false },
            { id: "3", name: "الحصة الثالثة", shortName: "الثالثة", start: "08:55", end: "09:35", isBreak: false },
            { id: "Break", name: "وقت الاستراحة", shortName: "استراحة(فسحة)", start: "09:35", end: "10:05", isBreak: true },
            { id: "4", name: "الحصة الرابعة", shortName: "الرابعة", start: "10:05", end: "10:45", isBreak: false },
            { id: "5", name: "الحصة الخامسة", shortName: "الخامسة", start: "10:45", end: "11:25", isBreak: false },
            { id: "6", name: "الحصة السادسة", shortName: "السادسة", start: "11:25", end: "12:05", isBreak: false },
            { id: "7", name: "الحصة السابعة", shortName: "السابعة", start: "12:05", end: "12:45", isBreak: false },
            { id: "8", name: "الحصة الثامنة", shortName: "الثامنة", start: "12:45", end: "13:25", isBreak: false }
        ];

        // 3. الجدول الأسبوعي الفعلي الكامل لجميع الـ 23 شعبة (الأحد = 0 إلى الخميس = 4) المستخرج بدقة من ملف PDF
        // صيغة كل حصة: [رمز المادة, اسم المعلمة بالعربية]
        const DEFAULT_CLASSES = [
            {
                id: "1-1", name: "صف 1-1", grade: "1", homeroom: "أ. ذكرى الشرادية",
                schedule: {
                    0: { "1": ["Islamic", "أ. ثريا النبهانية"], "2": ["Skills", "أ. عهود"], "3": ["English", "أ. شيماء"], "4": ["Arabic", "أ. ذكرى الشرادية"], "5": ["Arabic", "أ. ذكرى الشرادية"], "6": ["Math", "أ. بسمات"], "7": ["Arabic", "أ. ذكرى الشرادية"], "8": ["Science", "أ. نوال"] },
                    1: { "1": ["Art", "أ. سلوى"], "2": ["Arabic", "أ. ذكرى الشرادية"], "3": ["Arabic", "أ. ذكرى الشرادية"], "4": ["Islamic", "أ. ثريا النبهانية"], "5": ["English", "أ. شيماء"], "6": ["English", "أ. شيماء"], "7": ["Math", "أ. بسمات"], "8": ["Math", "أ. بسمات"] },
                    2: { "1": ["Islamic", "أ. ثريا النبهانية"], "2": ["Math", "أ. بصمات"], "3": ["Math", "أ. بسمات"], "4": ["Arabic", "أ. ذكرى الشرادية"], "5": ["Arabic", "أ. ذكرى الشرادية"], "6": ["English", "أ. شيماء"], "7": ["Sport", "أ. أمنية"], "8": ["Arabic", "أ. ذكرى الشرادية"] },
                    3: { "1": ["Arabic", "أ. ذكرى الشرادية"], "2": ["Science", "أ. نوال"], "3": ["Islamic", "أ. ثريا النبهانية"], "4": ["English", "أ. شيماء"], "5": ["English", "أ. شيماء"], "6": ["Islamic2", "أ. أنوار"], "7": ["Math", "أ. بسمات"], "8": ["Music", "أ. مي رحاب"] },
                    4: { "1": ["Science", "أ. نوال"], "2": ["Sport", "أ. أمنية"], "3": ["English", "أ. شيماء"], "4": ["Math", "أ. بصمات"], "5": ["Arabic", "أ. ذكرى الشرادية"], "6": ["Arabic", "أ. ذكرى الشرادية"], "7": ["ICT", "أ. نوال"], "8": ["Islamic", "أ. ثريا النبهانية"] }
                }
            },
            {
                id: "1-2", name: "صف 1-2", grade: "1", homeroom: "أ. بسمات",
                schedule: {
                    0: { "1": ["Arabic", "أ. ذكرى الشرادية"], "2": ["Arabic", "أ. ذكرى الشرادية"], "3": ["Music", "أ. مي رحاب"], "4": ["English", "أ. شيماء"], "5": ["Math", "أ. بصمات"], "6": ["English", "أ. شيماء"], "7": ["Islamic", "أ. ثريا النبهانية"], "8": ["Skills", "أ. عهود"] },
                    1: { "1": ["Math", "أ. بصمات"], "2": ["Math", "أ. بسمات"], "3": ["Science", "أ. نهى"], "4": ["English", "أ. شيماء"], "5": ["Sport", "أ. أمنية"], "6": ["Art", "أ. سلوى"], "7": ["Arabic", "أ. ذكرى الشرادية"], "8": ["Arabic", "أ. ذكرى الشرادية"] },
                    2: { "1": ["Arabic", "أ. ذكرى الشرادية"], "2": ["Arabic", "أ. ذكرى الشرادية"], "3": ["English", "أ. شيماء"], "4": ["English", "أ. شيماء"], "5": ["ICT", "أ. نوال"], "6": ["Islamic", "أ. ثريا النبهانية"], "7": ["Islamic2", "أ. أنوار"], "8": ["Math", "أ. بسمات"] },
                    3: { "1": ["Science", "أ. نهى"], "2": ["English", "أ. شيماء"], "3": ["Math", "أ. بصمات"], "4": ["Islamic", "أ. ثريا النبهانية"], "5": ["Arabic", "أ. ذكرى الشرادية"], "6": ["Arabic", "أ. ذكرى الشرادية"], "7": ["Arabic", "أ. ذكرى الشرادية"], "8": ["Sport", "أ. أمنية"] },
                    4: { "1": ["Arabic", "أ. ذكرى الشرادية"], "2": ["Arabic", "أ. ذكرى الشرادية"], "3": ["Science", "أ. نهى"], "4": ["Arabic", "أ. ذكرى الشرادية"], "5": ["Math", "أ. بسمات"], "6": ["Math", "أ. بسمات"], "7": ["English", "أ. شيماء"], "8": ["Islamic", "أ. ثريا النبهانية"] }
                }
            },
            {
                id: "1-3", name: "صف 1-3", grade: "1", homeroom: "أ. غفران",
                schedule: {
                    0: { "1": ["Skills", "أ. عهود"], "2": ["Science", "أ. حنين"], "3": ["Math", "أ. بسمات"], "4": ["Islamic", "أ. ثريا النبهانية"], "5": ["Arabic", "أ. غفران"], "6": ["Arabic", "أ. غفران"], "7": ["English", "أ. نهال"], "8": ["Arabic", "أ. غفران"] },
                    1: { "1": ["Islamic", "أ. ثريا النبهانية"], "2": ["Math", "أ. بسمات"], "3": ["Math", "أ. بسمات"], "4": ["Arabic", "أ. غفران"], "5": ["English", "أ. نهال"], "6": ["English", "أ. نهال"], "7": ["Islamic2", "أ. أنوار"], "8": ["Science", "أ. حنين"] },
                    2: { "1": ["Art", "أ. سلوى"], "2": ["Arabic", "أ. غفران"], "3": ["Arabic", "أ. غفران"], "4": ["Islamic", "أ. ثريا النبهانية"], "5": ["Sport", "أ. أمنية"], "6": ["English", "أ. نهال"], "7": ["Arabic", "أ. غفران"], "8": ["Arabic", "أ. غفران"] },
                    3: { "1": ["English", "أ. نهال"], "2": ["Math", "أ. بسمات"], "3": ["Math", "أ. بسمات"], "4": ["Sport", "أ. أمنية"], "5": ["English", "أ. نهال"], "6": ["Arabic", "أ. غفران"], "7": ["Islamic", "أ. ثريا النبهانية"], "8": ["Music", "أ. مي رحاب"] },
                    4: { "1": ["Science", "أ. حنين"], "2": ["ICT", "أ. نوال"], "3": ["English", "أ. نهال"], "4": ["Arabic", "أ. غفران"], "5": ["Arabic", "أ. غفران"], "6": ["Math", "أ. بسمات"], "7": ["Arabic", "أ. غفران"], "8": ["English", "أ. نهال"] }
                }
            },
            {
                id: "1-4", name: "صف 1-4", grade: "1", homeroom: "أ. حنين",
                schedule: {
                    0: { "1": ["Arabic", "أ. غفران"], "2": ["Arabic", "أ. غفران"], "3": ["English", "أ. نهال"], "4": ["ICT", "أ. نوال"], "5": ["Science", "أ. حنين"], "6": ["Islamic", "أ. ثريا النبهانية"], "7": ["Math", "أ. حنين"], "8": ["Math", "أ. حنين"] },
                    1: { "1": ["Skills", "أ. عهود"], "2": ["Arabic", "أ. غفران"], "3": ["Arabic", "أ. غفران"], "4": ["Math", "أ. حنين"], "5": ["Math", "أ. حنين"], "6": ["English", "أ. نهال"], "7": ["English", "أ. نهال"], "8": ["Sport", "أ. أمنية"] },
                    2: { "1": ["Arabic", "أ. غفران"], "2": ["English", "أ. نهال"], "3": ["English", "أ. نهال"], "4": ["Islamic", "أ. ثريا النبهانية"], "5": ["Math", "أ. حنين"], "6": ["Arabic", "أ. غفران"], "7": ["Arabic", "أ. غفران"], "8": ["Art", "أ. سلوى"] },
                    3: { "1": ["Islamic", "أ. ثريا النبهانية"], "2": ["English", "أ. نهال"], "3": ["Islamic2", "أ. أنوار"], "4": ["Arabic", "أ. غفران"], "5": ["Math", "أ. حنين"], "6": ["Arabic", "أ. غفران"], "7": ["Arabic", "أ. غفران"], "8": ["Science", "أ. حنين"] },
                    4: { "1": ["Sport", "أ. أمنية"], "2": ["Science", "أ. حنين"], "3": ["Arabic", "أ. غفران"], "4": ["Arabic", "أ. غفران"], "5": ["Math", "أ. حنين"], "6": ["Islamic", "أ. ثريا النبهانية"], "7": ["English", "أ. نهال"], "8": ["Music", "أ. مي \رحاب"] }
                }
            },
            {
                id: "1-5", name: "صف 1-5", grade: "1", homeroom: "أ. ثريا النبهانية",
                schedule: {
                    0: { "1": ["Arabic", "أ. أميرة"], "2": ["Arabic", "أ. أميرة"], "3": ["Math", "أ. حنين"], "4": ["English", "أ. نهال"], "5": ["English", "أ. نهال"], "6": ["Skills", "أ. عهود"], "7": ["Sport", "أ. أمنية"], "8": ["Arabic", "أ. أميرة"] },
                    1: { "1": ["Science", "أ. حنين"], "2": ["Arabic", "أ. أميرة"], "3": ["Arabic", "أ. أميرة"], "4": ["ICT", "أ. نوال"], "5": ["Islamic", "أ. ثريا النبهانية"], "6": ["English", "أ. نهال"], "7": ["Music", "أ. مي رحاب"], "8": ["Math", "أ. حنين"] },
                    2: { "1": ["Math", "أ. حنين"], "2": ["Math", "أ. حنين"], "3": ["Sport", "أ. أمنية"], "4": ["English", "أ. نهال"], "5": ["Arabic", "أ. أميرة"], "6": ["Arabic", "أ. أميرة"], "7": ["Science", "أ. حنين"], "8": ["Islamic", "أ. ثريا النبهانية"] },
                    3: { "1": ["Math", "أ. حنين"], "2": ["Math", "أ. حنين"], "3": ["English", "أ. نهال"], "4": ["Science", "أ. حنين"], "5": ["Arabic", "أ. أميرة"], "6": ["Arabic", "أ. أميرة"], "7": ["Islamic", "أ. ثريا النبهانية"], "8": ["Arabic", "أ. أميرة"] },
                    4: { "1": ["Islamic", "أ. ثريا النبهانية"], "2": ["Arabic", "أ. أميرة"], "3": ["Arabic", "أ. أميرة"], "4": ["English", "أ. نهال"], "5": ["Art", "أ. سلوى"], "6": ["Islamic2", "أ. أنوار"], "7": ["Math", "أ. حنين"], "8": ["English", "أ. نهال"] }
                }
            },
            {
                id: "1-6", name: "صف 1-6", grade: "1", homeroom: "أ. أميرة",
                schedule: {
                    0: { "1": ["Islamic", "أ. أمل السعدية"], "2": ["Sport", "أ. إسراء"], "3": ["Math", "أ. صفاء"], "4": ["ICT", "أ. غدير"], "5": ["Arabic", "أ. أميرة"], "6": ["Arabic", "أ. أميرة"], "7": ["English", "أ. تورنيلا"], "8": ["English", "أ. تورنيلا"] },
                    1: { "1": ["Music", "أ. مي رحاب"], "2": ["Islamic", "أ. أمل السعدية"], "3": ["Math", "أ. صفاء"], "4": ["Math", "أ. صفاء"], "5": ["English", "أ. تورنيلا"], "6": ["Sport", "أ. إسراء"], "7": ["Arabic", "أ. أميرة"], "8": ["Arabic", "أ. أميرة"] },
                    2: { "1": ["Arabic", "أ. أميرة"], "2": ["Arabic", "أ. أميرة"], "3": ["Science", "أ. صفاء"], "4": ["Islamic", "أ. أمل السعدية"], "5": ["English", "أ. تورنيلا"], "6": ["Math", "أ. صفاء"], "7": ["Math", "أ. صفاء"], "8": ["Arabic", "أ. أميرة"] },
                    3: { "1": ["Arabic", "أ. أميرة"], "2": ["Arabic", "أ. أميرة"], "3": ["Art", "أ. سلوى"], "4": ["Skills", "أ. عهود"], "5": ["Math", "أ. صفاء"], "6": ["English", "أ. تورنيلا"], "7": ["Islamic2", "أ. أنوار"], "8": ["Science", "أ. صفاء"] },
                    4: { "1": ["Math", "أ. صفاء"], "2": ["Science", "أ. صفاء"], "3": ["Islamic", "أ. أمل السعدية"], "4": ["Arabic", "أ. أميرة"], "5": ["Arabic", "أ. أميرة"], "6": ["English", "أ. تورنيلا"], "7": ["Arabic", "أ. أميرة"], "8": ["English", "أ. تورنيلا"] }
                }
            },
            {
                id: "1-7", name: "صف 1-7", grade: "1", homeroom: "أ. علياء",
                schedule: {
                    0: { "1": ["ICT", "أ. غدير"], "2": ["Arabic", "أ. علياء"], "3": ["Arabic", "أ. علياء"], "4": ["English", "أ. تورنيلا"], "5": ["English", "أ. تورنيلا"], "6": ["Music", "أ. مي رحاب"], "7": ["Math", "أ. صفاء"], "8": ["Math", "أ. صفاء"] },
                    1: { "1": ["Sport", "أ. إسراء"], "2": ["English", "أ. تورنيلا"], "3": ["Skills", "أ. عهود"], "4": ["Islamic", "أ. أمل السعدية"], "5": ["Math", "أ. صفاء"], "6": ["Math", "أ. صفاء"], "7": ["Arabic", "أ. علياء"], "8": ["Arabic", "أ. علياء"] },
                    2: { "1": ["Math", "أ. صفاء"], "2": ["Arabic", "أ. علياء"], "3": ["Arabic", "أ. علياء"], "4": ["Islamic2", "أ. أنوار"], "5": ["Islamic", "أ. أمل السعدية"], "6": ["Science", "أ. بيندو"], "7": ["English", "أ. تورنيلا"], "8": ["English", "أ. تورنيلا"] },
                    3: { "1": ["Arabic", "أ. علياء"], "2": ["Arabic", "أ. علياء"], "3": ["Islamic", "أ. أمل السعدية"], "4": ["Arabic", "أ. علياء"], "5": ["Art", "أ. سلوى"], "6": ["Science", "أ. بيندو"], "7": ["Math", "أ. صفاء"], "8": ["English", "أ. تورنيلا"] },
                    4: { "1": ["Science", "أ. بيندو"], "2": ["English", "أ. تورنيلا"], "3": ["Math", "أ. صفاء"], "4": ["Arabic", "أ. علياء"], "5": ["Islamic", "أ. أمل السعدية"], "6": ["Sport", "أ. إسراء"], "7": ["Arabic", "أ. علياء"], "8": ["Arabic", "أ. علياء"] }
                }
            },
            {
                id: "1-8", name: "صف 1-8", grade: "1", homeroom: "أ. غدير",
                schedule: {
                    0: { "1": ["Math", "أ. صفاء"], "2": ["English", "أ. تورنيلا"], "3": ["Sport", "أ. إسراء"], "4": ["Arabic", "أ. علياء"], "5": ["Arabic", "أ. علياء"], "6": ["Art", "أ. سلوى"], "7": ["ICT", "أ. غدير"], "8": ["Arabic", "أ. علياء"] },
                    1: { "1": ["Math", "أ. صفاء"], "2": ["Arabic", "أ. علياء"], "3": ["Arabic", "أ. علياء"], "4": ["English", "أ. تورنيلا"], "5": ["Skills", "أ. عهود"], "6": ["Islamic", "أ. أمل السعدية"], "7": ["Science", "أ. بيندو"], "8": ["English", "أ. تورنيلا"] },
                    2: { "1": ["Islamic", "أ. أمل السعدية"], "2": ["Science", "أ. بيندو"], "3": ["English", "أ. تورنيلا"], "4": ["Math", "أ. صفاء"], "5": ["Math", "أ. صفاء"], "6": ["Arabic", "أ. علياء"], "7": ["Arabic", "أ. علياء"], "8": ["Sport", "أ. إسراء"] },
                    3: { "1": ["Arabic", "أ. علياء"], "2": ["Arabic", "أ. علياء"], "3": ["English", "أ. تورنيلا"], "4": ["Islamic2", "أ. أنوار"], "5": ["Science", "أ. بيندو"], "6": ["Islamic", "أ. أمل السعدية"], "7": ["Arabic", "أ. علياء"], "8": ["Music", "أ. مي رحاب"] },
                    4: { "1": ["Arabic", "أ. علياء"], "2": ["Arabic", "أ. علياء"], "3": ["English", "أ. تورنيلا"], "4": ["English", "أ. تورنيلا"], "5": ["Islamic", "أ. أمل السعدية"], "6": ["Math", "أ. صفاء"], "7": ["Math", "أ. صفاء"], "8": ["Science", "أ. بيندو"] }
                }
            },
            {
                id: "1-9", name: "صف 1-9", grade: "1", homeroom: "أ. أسماء أحمد",
                schedule: {
                    0: { "1": ["Arabic", "أ. أسماء أحمد"], "2": ["Arabic", "أ. أسماء أحمد"], "3": ["English", "أ. ريمي"], "4": ["Islamic", "أ. أمل السعدية"], "5": ["Math", "أ. بات"], "6": ["Math", "أ. بات"], "7": ["Music", "أ. مي رحاب"], "8": ["Arabic", "أ. أسماء أحمد"] },
                    1: { "1": ["Math", "أ. بات"], "2": ["Math", "أ. بات"], "3": ["ICT", "أ. غدير"], "4": ["Science", "أ. بات"], "5": ["English", "أ. ريمي"], "6": ["English", "أ. ريمي"], "7": ["Arabic", "أ. أسماء أحمد"], "8": ["Arabic", "أ. أسماء أحمد"] },
                    2: { "1": ["Math", "أ. بات"], "2": ["Islamic", "أ. أمل السعدية"], "3": ["English", "أ. ريمي"], "4": ["Sport", "أ. إسراء"], "5": ["Arabic", "أ. أسماء أحمد"], "6": ["Arabic", "أ. أسماء أحمد"], "7": ["Skills", "أ. عهود"], "8": ["Arabic", "أ. أسماء أحمد"] },
                    3: { "1": ["English", "أ. ريمي"], "2": ["Islamic2", "أ. أنوار"], "3": ["Islamic", "أ. أمل السعدية"], "4": ["Sport", "أ. إسراء"], "5": ["Arabic", "أ. أسماء أحمد"], "6": ["Arabic", "أ. أسماء أحمد"], "7": ["Math", "أ. بات"], "8": ["Science", "أ. بات"] },
                    4: { "1": ["Arabic", "أ. أسماء أحمد"], "2": ["Arabic", "أ. أسماء أحمد"], "3": ["Islamic", "أ. أمل السعدية"], "4": ["Math", "أ. بات"], "5": ["Art", "أ. سلوى"], "6": ["English", "أ. ريمي"], "7": ["English", "أ. ريمي"], "8": ["Science", "أ. بات"] }
                }
            },
            {
                id: "1-10", name: "صف 1-10", grade: "1", homeroom: "أ. أنوار المقيمية",
                schedule: {
                    0: { "1": ["Math", "أ. بات"], "2": ["Math", "أ. بات"], "3": ["Arabic", "أ. أسماء أحمد"], "4": ["Arabic", "أ. أسماء أحمد"], "5": ["Islamic", "أ. أمل السعدية"], "6": ["Sport", "أ. إسراء"], "7": ["Art", "أ. سلوى"], "8": ["English", "أ. ريمي"] },
                    1: { "1": ["Arabic", "أ. أسماء أحمد"], "2": ["Islamic", "أ. أمل السعدية"], "3": ["Islamic2", "أ. أنوار"], "4": ["ICT", "أ. غدير"], "5": ["English", "أ. ريمي"], "6": ["Arabic", "أ. أسماء أحمد"], "7": ["Arabic", "أ. أسماء أحمد"], "8": ["Science", "أ. بات"] },
                    2: { "1": ["Math", "أ. بات"], "2": ["Arabic", "أ. أسماء أحمد"], "3": ["Arabic", "أ. أسماء أحمد"], "4": ["English", "أ. ريمي"], "5": ["English", "أ. ريمي"], "6": ["Science", "أ. بات"], "7": ["Islamic", "أ. أمل السعدية"], "8": ["English", "أ. ريمي"] },
                    3: { "1": ["Science", "أ. بات"], "2": ["Music", "أ. مي رحاب"], "3": ["Arabic", "أ. أسماء أحمد"], "4": ["Skills", "أ. عهود"], "5": ["English", "أ. ريمي"], "6": ["Math", "أ. بات"], "7": ["Math", "أ. بات"], "8": ["Sport", "أ. إسراء"] },
                    4: { "1": ["English", "أ. ريمي"], "2": ["Math", "أ. بات"], "3": ["Arabic", "أ. أسماء أحمد"], "4": ["Islamic", "أ. أمل السعدية"], "5": ["Arabic", "أ. أسماء أحمد"], "6": ["Arabic", "أ. أسماء أحمد"], "7": ["Math", "أ. بات"], "8": ["Science", "أ. بات"] }
                }
            },
            {
                id: "2-1", name: "صف 2-1", grade: "2", homeroom: "أ. فاطمة إسماعيل",
                schedule: {
                    0: { "1": ["Arabic", "أ. فاطمة"], "2": ["Arabic", "أ. فاطمة"], "3": ["Math", "أ. رشا"], "4": ["Arabic", "أ. فاطمة"], "5": ["Math", "أ. رشا"], "6": ["Math", "أ. رشا"], "7": ["English", "أ. ريمي"], "8": ["Sport", "أ. أمنية"] },
                    1: { "1": ["Islamic2", "أ. أنوار"], "2": ["English", "أ. ريمي"], "3": ["English", "أ. ريمي"], "4": ["Art", "أ. سلوى"], "5": ["Skills", "أ. عهود"], "6": ["Math", "أ. رشا"], "7": ["Arabic", "أ. فاطمة"], "8": ["Arabic", "أ. فاطمة"] },
                    2: { "1": ["Islamic", "أ. غادة"], "2": ["Arabic", "أ. فاطمة"], "3": ["Arabic", "أ. فاطمة"], "4": ["Sport", "أ. أمنية"], "5": ["Math", "أ. رشا"], "6": ["Islamic", "أ. غادة"], "7": ["ICT", "أ. نوال"], "8": ["Science", "أ. رشا"] },
                    3: { "1": ["Math", "أ. رشا"], "2": ["Islamic", "أ. غادة"], "3": ["Science", "أ. رشا"], "4": ["Arabic", "أ. فاطمة"], "5": ["Arabic", "أ. فاطمة"], "6": ["English", "أ. ريمي"], "7": ["Music", "أ. مي رحاب"], "8": ["English", "أ. ريمي"] },
                    4: { "1": ["English", "أ. ريمي"], "2": ["Math", "أ. رشا"], "3": ["Science", "أ. رشا"], "4": ["English", "أ. ريمي"], "5": ["Science", "أ. رشا"], "6": ["Islamic", "أ. غادة"], "7": ["Arabic", "أ. فاطمة"], "8": ["Arabic", "أ. فاطمة"] }
                }
            },
            {
                id: "2-2", name: "صف 2-2", grade: "2", homeroom: "أ. ملك",
                schedule: {
                    0: { "1": ["Islamic", "أ. غادة"], "2": ["Math", "أ. نهى"], "3": ["Sport", "أ. أمنية"], "4": ["English", "أ. ملك"], "5": ["English", "أ. ملك"], "6": ["Arabic", "أ. فاطمة"], "7": ["Arabic", "أ. فاطمة"], "8": ["Science", "أ. نهى"] },
                    1: { "1": ["Islamic", "أ. غادة"], "2": ["Arabic", "أ. فاطمة"], "3": ["Arabic", "أ. فاطمة"], "4": ["Math", "أ. نهى"], "5": ["Math", "أ. نهى"], "6": ["ICT", "أ. نوال"], "7": ["English", "أ. ملك"], "8": ["Islamic2", "أ. أنوار"] },
                    2: { "1": ["Islamic", "أ. غادة"], "2": ["English", "أ. ملك"], "3": ["English", "أ. ملك"], "4": ["Art", "أ. سلوى"], "5": ["Math", "أ. نهى"], "6": ["Arabic", "أ. فاطمة"], "7": ["Arabic", "أ. فاطمة"], "8": ["Science", "أ. نهى"] },
                    3: { "1": ["Arabic", "أ. فاطمة"], "2": ["Arabic", "أ. فاطمة"], "3": ["Islamic", "أ. غادة"], "4": ["Arabic", "أ. فاطمة"], "5": ["Music", "أ. مي رحاب"], "6": ["Math", "أ. نهى"], "7": ["Math", "أ. نهى"], "8": ["English", "أ. ملك"] },
                    4: { "1": ["Arabic", "أ. فاطمة"], "2": ["Science", "أ. نهى"], "3": ["Arabic", "أ. فاطمة"], "4": ["Arabic", "أ. فاطمة"], "5": ["Math", "أ. نهى"], "6": ["English", "أ. ملك"], "7": ["Skills", "أ. عهود"], "8": ["Sport", "أ. أمنية"] }
                }
            },
            {
                id: "2-3", name: "صف 2-3", grade: "2", homeroom: "أ. نهى",
                schedule: {
                    0: { "1": ["Arabic", "أ. حنان"], "2": ["Arabic", "أ. حنان"], "3": ["Islamic", "أ. غادة"], "4": ["Math", "أ. نهى"], "5": ["Math", "أ. نهى"], "6": ["ICT", "أ. نوال"], "7": ["English", "أ. ملك"], "8": ["Science", "أ. نهى"] },
                    1: { "1": ["Art", "أ. سلوى"], "2": ["English", "أ. ملك"], "3": ["English", "أ. ملك"], "4": ["Sport", "أ. أمنية"], "5": ["Arabic", "أ. حنان"], "6": ["Arabic", "أ. حنان"], "7": ["Math", "أ. نهى"], "8": ["Science", "أ. نهى"] },
                    2: { "1": ["Arabic", "أ. حنان"], "2": ["Skills", "أ. عهود"], "3": ["Math", "أ. نهى"], "4": ["Arabic", "أ. حنان"], "5": ["Arabic", "أ. حنان"], "6": ["English", "أ. ملك"], "7": ["Science", "أ. نهى"], "8": ["Islamic", "أ. غادة"] },
                    3: { "1": ["Islamic", "أ. غادة"], "2": ["Math", "أ. نهى"], "3": ["Arabic", "أ. حنان"], "4": ["Arabic", "أ. حنان"], "5": ["English", "أ. ملك"], "6": ["Sport", "أ. أمنية"], "7": ["Islamic2", "أ. أنوار"], "8": ["Science", "أ. نهى"] },
                    4: { "1": ["Arabic", "أ. حنان"], "2": ["Arabic", "أ. حنان"], "3": ["English", "أ. ملك"], "4": ["English", "أ. ملك"], "5": ["Islamic", "أ. غادة"], "6": ["Music", "أ. مي رحاب"], "7": ["Math", "أ. نهى"], "8": ["Math", "أ. نهى"] }
                }
            },
            {
                id: "2-4", name: "صف 2-4", grade: "2", homeroom: "أ. حنان فودة",
                schedule: {
                    0: { "1": ["Math", "أ. آرثي"], "2": ["Math", "أ. آرثي"], "3": ["English", "أ. ملك"], "4": ["Skills", "أ. عهود"], "5": ["Islamic", "أ. غادة"], "6": ["Arabic", "أ. حنان"], "7": ["Arabic", "أ. حنان"], "8": ["Islamic2", "أ. أنوار"] },
                    1: { "1": ["Arabic", "أ. حنان"], "2": ["Arabic", "أ. حنان"], "3": ["English", "أ. ملك"], "4": ["Math", "أ. آرثي"], "5": ["Science", "أ. آرثي"], "6": ["Islamic", "أ. غادة"], "7": ["ICT", "أ. غدير"], "8": ["English", "أ. ملك"] },
                    2: { "1": ["Sport", "أ. إسراء"], "2": ["Islamic", "أ. غادة"], "3": ["English", "أ. ملك"], "4": ["Art", "أ. سلوى"], "5": ["Arabic", "أ. حنان"], "6": ["Arabic", "أ. حنان"], "7": ["Math", "أ. آرثي"], "8": ["Math", "أ. آرثي"] },
                    3: { "1": ["Arabic", "أ. حنان"], "2": ["English", "أ. ملك"], "3": ["English", "أ. ملك"], "4": ["Music", "أ. مي رحاب"], "5": ["Math", "أ. آرثي"], "6": ["Science", "أ. آرثي"], "7": ["Arabic", "أ. حنان"], "8": ["Arabic", "أ. حنان"] },
                    4: { "1": ["Islamic", "أ. غادة"], "2": ["English", "أ. ملك"], "3": ["Sport", "أ. إسراء"], "4": ["Science", "أ. آرثي"], "5": ["Arabic", "أ. حنان"], "6": ["Arabic", "أ. حنان"], "7": ["Math", "أ. آرثي"], "8": ["Science", "أ. آرثي"] }
                }
            },
            {
                id: "2-5", name: "صف 2-5", grade: "2", homeroom: "أ. إيمان ناجي",
                schedule: {
                    0: { "1": ["Arabic", "أ. إيمان ناجي"], "2": ["Arabic", "أ. إيمان ناجي"], "3": ["English", "أ. عروب"], "4": ["English", "أ. عروب"], "5": ["Sport", "أ. إسراء"], "6": ["Math", "أ. آرثي"], "7": ["Arabic", "أ. إيمان ناجي"], "8": ["Islamic", "أ. غادة"] },
                    1: { "1": ["Math", "أ. آرثي"], "2": ["Math", "أ. آرثي"], "3": ["Science", "أ. نجلاء"], "4": ["Arabic", "أ. إيمان ناجي"], "5": ["Islamic2", "أ. أنوار"], "6": ["ICT", "أ. غدير"], "7": ["English", "أ. عروب"], "8": ["Arabic", "أ. إيمان ناجي"] },
                    2: { "1": ["Skills", "أ. عهود"], "2": ["English", "أ. عروب"], "3": ["Arabic", "أ. إيمان ناجي"], "4": ["Arabic", "أ. إيمان ناجي"], "5": ["Music", "أ. مي رحاب"], "6": ["Islamic", "أ. غادة"], "7": ["Math", "أ. آرثي"], "8": ["Science", "أ. نجلاء"] },
                    3: { "1": ["Arabic", "أ. إيمان ناجي"], "2": ["Science", "أ. نجلاء"], "3": ["Math", "أ. آرثي"], "4": ["Islamic", "أ. غادة"], "5": ["Sport", "أ. إسراء"], "6": ["Math", "أ. آرثي"], "7": ["Arabic", "أ. إيمان ناجي"], "8": ["Arabic", "أ. إيمان ناجي"] },
                    4: { "1": ["English", "أ. عروب"], "2": ["English", "أ. عروب"], "3": ["Art", "أ. سلوى"], "4": ["Science", "أ. نجلاء"], "5": ["Islamic", "أ. غادة"], "6": ["Math", "أ. آرثي"], "7": ["Arabic", "أ. إيمان ناجي"], "8": ["Arabic", "أ. إيمان ناجي"] }
                }
            },
            {
                id: "2-6", name: "صف 2-6", grade: "2", homeroom: "أ. غادة",
                schedule: {
                    0: { "1": ["English", "أ. عروب"], "2": ["Music", "أ. مي رحاب"], "3": ["Arabic", "أ. إيمان ناجي"], "4": ["Arabic", "أ. إيمان ناجي"], "5": ["Math", "أ. آرثي"], "6": ["Islamic2", "أ. أنوار"], "7": ["Islamic", "أ. غادة"], "8": ["Arabic", "أ. إيمان ناجي"] },
                    1: { "1": ["Arabic", "أ. إيمان ناجي"], "2": ["Arabic", "أ. إيمان ناجي"], "3": ["Islamic", "أ. غادة"], "4": ["Science", "أ. نجلاء"], "5": ["English", "أ. عروب"], "6": ["Art", "أ. سلوى"], "7": ["English", "أ. عروب"], "8": ["Math", "أ. آرثي"] },
                    2: { "1": ["Skills", "أ. عهود"], "2": ["English", "أ. عروب"], "3": ["Math", "أ. آرثي"], "4": ["Arabic", "أ. إيمان ناجي"], "5": ["Arabic", "أ. إيمان ناجي"], "6": ["Sport", "أ. إسراء"], "7": ["Math", "أ. آرثي"], "8": ["Science", "أ. نجلاء"] },
                    3: { "1": ["ICT", "أ. غدير"], "2": ["Science", "أ. نجلاء"], "3": ["Math", "أ. آرثي"], "4": ["Islamic", "أ. غادة"], "5": ["English", "أ. عروب"], "6": ["Arabic", "أ. إيمان ناجي"], "7": ["Arabic", "أ. إيمان ناجي"], "8": ["Math", "أ. آرثي"] },
                    4: { "1": ["Science", "أ. نجلاء"], "2": ["Islamic", "أ. غادة"], "3": ["Math", "أ. آرثي"], "4": ["Math", "أ. آرثي"], "5": ["Arabic", "أ. إيمان ناجي"], "6": ["Arabic", "أ. إيمان ناجي"], "7": ["English", "أ. عروب"], "8": ["Sport", "أ. إسراء"] }
                }
            },
            {
                id: "3-1", name: "صف 3-1", grade: "3", homeroom: "أ. ابتسام السيد",
                schedule: {
                    0: { "1": ["Arabic", "أ. ابتسام السيد"], "2": ["Arabic", "أ. ابتسام السيد"], "3": ["Math", "أ. ريهام"], "4": ["Math", "أ. ريهام"], "5": ["Islamic2", "أ. أنوار"], "6": ["Sport", "أ. أمنية"], "7": ["English", "أ. شيماء"], "8": ["Arabic", "أ. ابتسام السيد"] },
                    1: { "1": ["Math", "أ. ريهام"], "2": ["English", "أ. شيماء"], "3": ["Sport", "أ. أمنية"], "4": ["Islamic", "أ. رحاب"], "5": ["Science", "أ. ريهام"], "6": ["Arabic", "أ. ابتسام السيد"], "7": ["Arabic", "أ. ابتسام السيد"], "8": ["English", "أ. شيماء"] },
                    2: { "1": ["English", "أ. شيماء"], "2": ["Islamic", "أ. رحاب"], "3": ["Arabic", "أ. ابتسام السيد"], "4": ["Arabic", "أ. ابتسام السيد"], "5": ["Science", "أ. ريهام"], "6": ["Skills", "أ. عهود"], "7": ["Math", "أ. ريهام"], "8": ["English", "أ. شيماء"] },
                    3: { "1": ["English", "أ. شيماء"], "2": ["Islamic", "أ. رحاب"], "3": ["Arabic", "أ. ابتسام السيد"], "4": ["Arabic", "أ. ابتسام السيد"], "5": ["Math", "أ. ريهام"], "6": ["ICT", "أ. نوال"], "7": ["ICT", "أ. نوال"], "8": ["Science", "أ. ريهام"] },
                    4: { "1": ["Music", "أ. مي رحاب"], "2": ["Arabic", "أ. ابتسام السيد"], "3": ["Arabic", "أ. ابتسام السيد"], "4": ["Math", "أ. ريهام"], "5": ["Islamic", "أ. رحاب"], "6": ["Science", "أ. ريهام"], "7": ["Art", "أ. سلوى"], "8": ["English", "أ. شيماء"] }
                }
            },
            {
                id: "3-2", name: "صف 3-2", grade: "3", homeroom: "أ. ريهام",
                schedule: {
                    0: { "1": ["Islamic", "أ. رحاب"], "2": ["Science", "أ. ريهام"], "3": ["Art", "أ. سلوى"], "4": ["Arabic", "أ. ابتسام السيد"], "5": ["Arabic", "أ. ابتسام السيد"], "6": ["English", "أ. هناء"], "7": ["English", "أ. هناء"], "8": ["Math", "أ. ريهام"] },
                    1: { "1": ["Islamic", "أ. رحاب"], "2": ["Arabic", "أ. ابتسام السيد"], "3": ["Arabic", "أ. ابتسام السيد"], "4": ["Math", "أ. ريهام"], "5": ["ICT", "أ. نوال"], "6": ["ICT", "أ. نوال"], "7": ["Islamic2", "أ. أنوار"], "8": ["English", "أ. هناء"] },
                    2: { "1": ["Music", "أ. مي رحاب"], "2": ["Science", "أ. ريهام"], "3": ["English", "أ. هناء"], "4": ["Arabic", "أ. ابتسام السيد"], "5": ["Arabic", "أ. ابتسام السيد"], "6": ["Islamic", "أ. رحاب"], "7": ["Arabic", "أ. ابتسام السيد"], "8": ["Math", "أ. ريهام"] },
                    3: { "1": ["Science", "أ. ريهام"], "2": ["English", "أ. هناء"], "3": ["Math", "أ. ريهام"], "4": ["Arabic", "أ. ابتسام السيد"], "5": ["Sport", "أ. أمنية"], "6": ["English", "أ. هناء"], "7": ["Arabic", "أ. ابتسام السيد"], "8": ["Arabic", "أ. ابتسام السيد"] },
                    4: { "1": ["Science", "أ. ريهام"], "2": ["Math", "أ. ريهام"], "3": ["Skills", "أ. عهود"], "4": ["Islamic", "أ. رحاب"], "5": ["English", "أ. هناء"], "6": ["Math", "أ. ريهام"], "7": ["Sport", "أ. أمنية"], "8": ["Arabic", "أ. ابتسام السيد"] }
                }
            },
            {
                id: "3-3", name: "صف 3-3", grade: "3", homeroom: "أ. سوسن",
                schedule: {
                    0: { "1": ["Arabic", "أ. سوسن"], "2": ["Arabic", "أ. سوسن"], "3": ["Islamic", "أ. رحاب"], "4": ["English", "أ. هناء"], "5": ["Math", "أ. بيندو"], "6": ["Math", "أ. بيندو"], "7": ["Sport", "أ. إسراء"], "8": ["Art", "أ. سلوى"] },
                    1: { "1": ["Arabic", "أ. سوسن"], "2": ["Arabic", "أ. سوسن"], "3": ["English", "أ. هناء"], "4": ["Science", "أ. بيندو"], "5": ["Sport", "أ. إسراء"], "6": ["Math", "أ. بيندو"], "7": ["Arabic", "أ. سوسن"], "8": ["Islamic", "أ. رحاب"] },
                    2: { "1": ["Arabic", "أ. سوسن"], "2": ["Arabic", "أ. سوسن"], "3": ["Math", "أ. بيندو"], "4": ["Science", "أ. بيندو"], "5": ["ICT", "أ. غدير"], "6": ["ICT", "أ. غدير"], "7": ["English", "أ. هناء"], "8": ["English", "أ. هناء"] },
                    3: { "1": ["Skills", "أ. عهود"], "2": ["Islamic", "أ. رحاب"], "3": ["Math", "أ. بيندو"], "4": ["Science", "أ. بيندو"], "5": ["Islamic2", "أ. أنوار"], "6": ["Arabic", "أ. سوسن"], "7": ["Arabic", "أ. سوسن"], "8": ["English", "أ. هناء"] },
                    4: { "1": ["Islamic", "أ. رحاب"], "2": ["English", "أ. هناء"], "3": ["Math", "أ. بيندو"], "4": ["Science", "أ. بيندو"], "5": ["Arabic", "أ. سوسن"], "6": ["Arabic", "أ. سوسن"], "7": ["Music", "أ. مي رحاب"], "8": ["English", "أ. هناء"] }
                }
            },
            {
                id: "3-4", name: "صف 3-4", grade: "3", homeroom: "أ. رحاب اللمكية",
                schedule: {
                    0: { "1": ["Math", "أ. بيندو"], "2": ["English", "أ. هناء"], "3": ["English", "أ. هناء"], "4": ["Islamic", "أ. رحاب"], "5": ["Arabic", "أ. سوسن"], "6": ["Arabic", "أ. سوسن"], "7": ["Islamic2", "أ. أنوار"], "8": ["Arabic", "أ. سوسن"] },
                    1: { "1": ["Math", "أ. بيندو"], "2": ["Math", "أ. بيندو"], "3": ["Math", "أ. بيندو"], "4": ["English", "أ. هناء"], "5": ["Arabic", "أ. سوسن"], "6": ["Sport", "أ. إسراء"], "7": ["Science", "أ. بيندو"], "8": ["Art", "أ. سلوى"] },
                    2: { "1": ["Islamic", "أ. رحاب"], "2": ["English", "أ. هناء"], "3": ["English", "أ. هناء"], "4": ["Arabic", "أ. سوسن"], "5": ["Arabic", "أ. سوسن"], "6": ["Science", "أ. بيندو"], "7": ["Music", "أ. مي رحاب"], "8": ["Science", "أ. بيندو"] },
                    3: { "1": ["Islamic", "أ. رحاب"], "2": ["Arabic", "أ. سوسن"], "3": ["Arabic", "أ. سوسن"], "4": ["Sport", "أ. إسراء"], "5": ["Arabic", "أ. سوسن"], "6": ["Science", "أ. بيندو"], "7": ["English", "أ. هناء"], "8": ["Islamic", "أ. رحاب"] },
                    4: { "1": ["Skills", "أ. عهود"], "2": ["Arabic", "أ. سوسن"], "3": ["Arabic", "أ. سوسن"], "4": ["ICT", "أ. غدير"], "5": ["ICT", "أ. غدير"], "6": ["Math", "أ. بيندو"], "7": ["English", "أ. هناء"], "8": ["Math", "أ. بيندو"] }
                }
            },
            {
                id: "4-1", name: "صف 4-1", grade: "4", homeroom: "أ. رحاب القاسمية",
                schedule: {
                    0: { "1": ["Science", "أ. سهام"], "2": ["Math", "أ. سهام"], "3": ["Arabic", "أ. نهلة"], "4": ["Arabic", "أ. نهلة"], "5": ["ICT", "أ. نوال"], "6": ["ICT", "أ. نوال"], "7": ["Islamic", "أ. نهلة"], "8": ["English", "أ. ريم"] },
                    1: { "1": ["Math", "أ. سهام"], "2": ["Sport", "أ. أمنية"], "3": ["Arabic", "أ. نهلة"], "4": ["Arabic", "أ. نهلة"], "5": ["Science", "أ. سهام"], "6": ["English", "أ. ريم"], "7": ["Art", "أ. سلوى"], "8": ["English", "أ. ريم"] },
                    2: { "1": ["Islamic", "أ. نهلة"], "2": ["Islamic2", "أ. أنوار"], "3": ["Arabic", "أ. نهلة"], "4": ["Arabic", "أ. نهلة"], "5": ["Science", "أ. سهام"], "6": ["Math", "أ. سهام"], "7": ["English", "أ. ريم"], "8": ["Skills", "أ. عهود"] },
                    3: { "1": ["Arabic", "أ. نهلة"], "2": ["Arabic", "أ. نهلة"], "3": ["Math", "أ. سهام"], "4": ["Math", "أ. سهام"], "5": ["Islamic", "أ. نهلة"], "6": ["English", "أ. ريم"], "7": ["Science", "أ. سهام"], "8": ["Music", "أ. مي رحاب"] },
                    4: { "1": ["Science", "أ. سهام"], "2": ["Math", "أ. سهام"], "3": ["English", "أ. ريم"], "4": ["English", "أ. ريم"], "5": ["Sport", "أ. أمنية"], "6": ["Islamic", "أ. نهلة"], "7": ["Arabic", "أ. نهلة"], "8": ["Arabic", "أ. نهلة"] }
                }
            },
            {
                id: "4-2", name: "صف 4-2", grade: "4", homeroom: "أ. فاطمة سعد",
                schedule: {
                    0: { "1": ["Sport", "أ. أمنية"], "2": ["Arabic", "أ. فاطمة سعد"], "3": ["Arabic", "أ. فاطمة سعد"], "4": ["Math", "أ. سهام"], "5": ["Islamic", "أ. رحاب"], "6": ["Science", "أ. سهام"], "7": ["English", "أ. ريم"], "8": ["Music", "أ. مي رحاب"] },
                    1: { "1": ["ICT", "أ. نوال"], "2": ["ICT", "أ. نوال"], "3": ["Math", "أ. سهام"], "4": ["English", "أ. ريم"], "5": ["Science", "أ. سهام"], "6": ["Arabic", "أ. فاطمة سعد"], "7": ["Arabic", "أ. فاطمة سعد"], "8": ["English", "أ. ريم"] },
                    2: { "1": ["Math", "أ. سهام"], "2": ["English", "أ. ريم"], "3": ["Science", "أ. سهام"], "4": ["Arabic", "أ. فاطمة سعد"], "5": ["Arabic", "أ. فاطمة سعد"], "6": ["Art", "أ. سلوى"], "7": ["Islamic", "أ. رحاب"], "8": ["Skills", "أ. عهود"] },
                    3: { "1": ["Islamic", "أ. رحاب"], "2": ["Math", "أ. سهام"], "3": ["Science", "أ. سهام"], "4": ["Sport", "أ. أمنية"], "5": ["English", "أ. ريم"], "6": ["Islamic2", "أ. أنوار"], "7": ["Arabic", "أ. فاطمة سعد"], "8": ["Arabic", "أ. فاطمة سعد"] },
                    4: { "1": ["Arabic", "أ. فاطمة سعد"], "2": ["Arabic", "أ. فاطمة سعد"], "3": ["Islamic", "أ. رحاب"], "4": ["Math", "أ. سهام"], "5": ["Science", "أ. سهام"], "6": ["English", "أ. ريم"], "7": ["Arabic", "أ. فاطمة سعد"], "8": ["English", "أ. ريم"] }
                }
            },
            {
                id: "4-3", name: "صف 4-3", grade: "4", homeroom: "أ. رشا سعد",
                schedule: {
                    0: { "1": ["Math", "أ. نجلاء"], "2": ["Math", "أ. نجلاء"], "3": ["English", "أ. ريم"], "4": ["English", "أ. ريم"], "5": ["Arabic", "أ. فاطمة سعد"], "6": ["Arabic", "أ. فاطمة سعد"], "7": ["Science", "أ. نجلاء"], "8": ["Sport", "أ. إسراء"] },
                    1: { "1": ["Arabic", "أ. فاطمة سعد"], "2": ["Arabic", "أ. فاطمة سعد"], "3": ["English", "أ. ريم"], "4": ["English", "أ. ريم"], "5": ["Science", "أ. نجلاء"], "6": ["Math", "أ. نجلاء"], "7": ["Islamic", "أ. رحاب"], "8": ["Art", "أ. سلوى"] },
                    2: { "1": ["Arabic", "أ. فاطمة سعد"], "2": ["Arabic", "أ. فاطمة سعد"], "3": ["Math", "أ. نجلاء"], "4": ["English", "أ. ريم"], "5": ["Islamic", "أ. رحاب"], "6": ["Science", "أ. نجلاء"], "7": ["Music", "أ. مي رحاب"], "8": ["Islamic2", "أ. أنوار"] },
                    3: { "1": ["Sport", "أ. إسراء"], "2": ["English", "أ. ريم"], "3": ["Islamic", "أ. رحاب"], "4": ["Math", "أ. نجلاء"], "5": ["Arabic", "أ. فاطمة سعد"], "6": ["Science", "أ. نجلاء"], "7": ["ICT", "أ. غدير"], "8": ["ICT", "أ. غدير"] },
                    4: { "1": ["Math", "أ. نجلاء"], "2": ["Islamic", "أ. رحاب"], "3": ["Arabic", "أ. فاطمة سعد"], "4": ["Arabic", "أ. فاطمة سعد"], "5": ["Skills", "أ. عهود"], "6": ["English", "أ. ريم"], "7": ["Science", "أ. نجلاء"], "8": ["Math", "أ. نجلاء"] }
                }
            }
        ];

        // 4. صور SVG مدمجة نظيفة للصور الافتراضية للطالب والمعلم (بدون الاعتماد على روابط خارجية قد تتعطل)
        const DEFAULT_STUDENT_AVATAR = "data:image/svg+xml;utf8," + encodeURIComponent(`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><rect width="120" height="120" rx="60" fill="#dbeafe"/><circle cx="60" cy="46" r="22" fill="#1e40af"/><path d="M24 106 C24 78 96 78 96 106" fill="#2563eb"/><path d="M38 38 Q60 16 82 38" fill="none" stroke="#f97316" stroke-width="6" stroke-linecap="round"/></svg>`);
        const DEFAULT_TEACHER_AVATAR = "data:image/svg+xml;utf8," + encodeURIComponent(`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><rect width="120" height="120" rx="60" fill="#fef3c7"/><circle cx="60" cy="46" r="22" fill="#ea580c"/><path d="M24 106 C24 78 96 78 96 106" fill="#1e3a8a"/><circle cx="60" cy="46" r="26" fill="none" stroke="#1e40af" stroke-width="3" stroke-dasharray="6 4"/></svg>`);

        // 5. الحالة الافتراضية للتطبيق
        const STORAGE_KEY = "smart_student_school_alamarat_v1";

        let appState = {
            schoolName: "مدرسة الطالب الذكي – فرع العامرات",
            schoolLogo: "",
            adminPassword: "1234",
            tickerSpeed: 38,
            visibility: {
                nextPeriod: true,
                stars: true,
                ticker: true
            },
            starStudent: {
                name: "محمد بن سالم العامري",
                grade: "صف 2-1",
                quote: "«نفتخر بك، فأنت قدوة في أخلاقك واجتهادك»",
                image: DEFAULT_STUDENT_AVATAR
            },
            starTeacher: {
                name: "أ. ذكرى الشرادية",
                quote: "«شكراً لعطائك المتميز وجهودك المخلصة في بناء الأجيال»",
                image: DEFAULT_TEACHER_AVATAR
            },
            periods: JSON.parse(JSON.stringify(DEFAULT_PERIODS)),
            classes: JSON.parse(JSON.stringify(DEFAULT_CLASSES)),
            news: [
                { id: 1, type: "announcement", text: "مرحباً بكم في مدرسة الطالب الذكي – فرع العامرات، نتمنى لجميع طلابنا يوماً دراسياً حافلاً بالعلم والتميز.", date: "" },
                { id: 2, type: "exam", text: "تنبيه: يرجى الالتزام بالحضور المبكر للطابور الصباحي الساعة 7:10 صباحاً.", date: "" },
                { id: 3, type: "value", text: "قيمة الأسبوع: الانضباط والاحترام أساس النجاح والتفوق الدراسي.", date: "" },
                { id: 4, type: "event", text: "مسابقة (نجم القراءة الذكي) مستمرة طوال الأسبوع في مركز مصادر التعلم.", date: "" }
            ]
        };

        // متغيرات التشغيل اللحظية
        let simulationState = {
            active: false,
            dayIndex: 0, // 0 = الأحد
            simulatedSeconds: 0,
            lastTickTimestamp: 0
        };
        let currentGradeFilter = "all";
        let soundEnabled = true;
        let lastAnnouncedPeriodId = null;
        let lastWarningPeriodId = null;

        // ==================== إدارة التخزين المحلي ====================
        function loadState() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    appState = { ...appState, ...parsed };
                }
            } catch (e) {
                console.error("خطأ في قراءة البيانات المحفوظة:", e);
            }
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
            } catch (e) {
                showToast("تنبيه: مساحة التخزين ممتلئة، يفضل تصغير حجم الصور المرفوعة", "error");
            }
        }

        // ==================== التنبيهات الصوتية اللطيفة (Tone.js) ====================
        function playChime(type = "period") {
            if (!soundEnabled || typeof Tone === "undefined") return;
            try {
                const synth = new Tone.PolySynth(Tone.Synth).toDestination();
                synth.volume.value = -10;
                const now = Tone.now();
                if (type === "warning") {
                    synth.triggerAttackRelease(["E5", "G5"], "8n", now);
                } else {
                    synth.triggerAttackRelease(["C5", "E5", "G5", "C6"], "8n", now);
                }
            } catch (e) {
                // تجاهل في حال عدم تفاعل المستخدم مع الصفحة بعد
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            const icon = document.getElementById("sound-icon");
            if (soundEnabled) {
                icon.className = "fa-solid fa-volume-high text-emerald-300";
                showToast("تم تفعيل التنبيهات الصوتية", "success");
                playChime("warning");
            } else {
                icon.className = "fa-solid fa-volume-xmark text-red-300";
                showToast("تم كتم التنبيهات الصوتية", "info");
            }
        }

        // ==================== حساب الوقت بتوقيت سلطنة عُمان ====================
        function getOmanTimeInfo() {
            if (simulationState.active) {
                const elapsed = Math.floor((Date.now() - simulationState.lastTickTimestamp) / 1000);
                const totalSec = (simulationState.simulatedSeconds + elapsed) % 86400;
                const h = Math.floor(totalSec / 3600);
                const m = Math.floor((totalSec % 3600) / 60);
                const s = totalSec % 60;
                const daysAr = ["الأحد", "الإثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];
                return {
                    hours: h,
                    minutes: m,
                    seconds: s,
                    totalSeconds: totalSec,
                    dayIndex: simulationState.dayIndex,
                    dayName: daysAr[simulationState.dayIndex],
                    gregorianStr: "وضع المحاكاة التجريبي",
                    hijriStr: "توقيت سلطنة عُمان"
                };
            }

            const now = new Date();
            // استخراج مكونات الوقت بتوقيت مسقط (Asia/Muscat)
            const parts = new Intl.DateTimeFormat("en-GB", {
                timeZone: "Asia/Muscat",
                hour: "2-digit",
                minute: "2-digit",
                second: "2-digit",
                weekday: "short",
                hour12: false
            }).formatToParts(now);

            const map = {};
            parts.forEach(p => map[p.type] = p.value);

            const weekdayMap = { Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6 };
            const daysAr = ["الأحد", "الإثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];
            const dayIdx = weekdayMap[map.weekday] ?? now.getDay();

            const h = parseInt(map.hour, 10);
            const m = parseInt(map.minute, 10);
            const s = parseInt(map.second, 10);

            const gregorianStr = new Intl.DateTimeFormat("ar-OM", {
                timeZone: "Asia/Muscat",
                day: "numeric",
                month: "long",
                year: "numeric"
            }).format(now);

            let hijriStr = "";
            try {
                hijriStr = new Intl.DateTimeFormat("ar-SA-u-ca-islamic", {
                    timeZone: "Asia/Muscat",
                    day: "numeric",
                    month: "long",
                    year: "numeric"
                }).format(now);
            } catch (e) {
                hijriStr = "";
            }

            return {
                hours: h,
                minutes: m,
                seconds: s,
                totalSeconds: h * 3600 + m * 60 + s,
                dayIndex: dayIdx,
                dayName: daysAr[dayIdx],
                gregorianStr,
                hijriStr
            };
        }

        function timeStrToSeconds(timeStr) {
            const [h, m] = timeStr.split(":").map(Number);
            return h * 3600 + m * 60;
        }

        function formatSecondsMMSS(sec) {
            const s = Math.max(0, Math.floor(sec));
            const mins = Math.floor(s / 60);
            const secs = s % 60;
            return `${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
        }

        function formatSecondsHHMMSS(sec) {
            const s = Math.max(0, Math.floor(sec));
            const hrs = Math.floor(s / 3600);
            const mins = Math.floor((s % 3600) / 60);
            const secs = s % 60;
            if (hrs > 0) {
                return `${String(hrs).padStart(2, "0")}:${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
            }
            return `${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
        }

        // ==================== التحديث اللحظي الرئيسي كل ثانية ====================
        function updateDashboardTick() {
            const timeInfo = getOmanTimeInfo();

            // تحديث الساعة الرقمية والتاريخ
            document.getElementById("oman-clock").textContent =
                `${String(timeInfo.hours).padStart(2, "0")}:${String(timeInfo.minutes).padStart(2, "0")}:${String(timeInfo.seconds).padStart(2, "0")}`;
            document.getElementById("current-day-name").textContent = timeInfo.dayName;
            document.getElementById("gregorian-date").textContent = timeInfo.gregorianStr;
            document.getElementById("hijri-date").textContent = timeInfo.hijriStr;

            // التحقق من عطلة نهاية الأسبوع (الجمعة 5 والسبت 6)
            const isWeekend = (timeInfo.dayIndex === 5 || timeInfo.dayIndex === 6);

            const periods = appState.periods;
            const nowSec = timeInfo.totalSeconds;

            let status = "after"; // before, active, break, after, weekend
            let activePeriod = null;
            let nextPeriod = null;

            if (isWeekend) {
                status = "weekend";
            } else if (periods.length > 0) {
                const firstStart = timeStrToSeconds(periods[0].start);
                const lastEnd = timeStrToSeconds(periods[periods.length - 1].end);

                if (nowSec < firstStart) {
                    status = "before";
                    nextPeriod = periods[0];
                } else if (nowSec >= lastEnd) {
                    status = "after";
                } else {
                    for (let i = 0; i < periods.length; i++) {
                        const pStart = timeStrToSeconds(periods[i].start);
                        const pEnd = timeStrToSeconds(periods[i].end);
                        if (nowSec >= pStart && nowSec < pEnd) {
                            activePeriod = periods[i];
                            status = periods[i].isBreak ? "break" : "active";
                            if (i + 1 < periods.length) {
                                nextPeriod = periods[i + 1];
                            }
                            break;
                        }
                    }
                }
            }

            updatePeriodUI(status, activePeriod, nextPeriod, nowSec, timeInfo.dayIndex);
        }

        function updatePeriodUI(status, activePeriod, nextPeriod, nowSec, dayIndex) {
            const periodBox = document.getElementById("current-period-box");
            const badge = document.getElementById("period-status-badge");
            const timeRange = document.getElementById("period-time-range");
            const title = document.getElementById("current-period-title");
            const subtitle = document.getElementById("current-period-subtitle");
            const countdownEl = document.getElementById("period-countdown");
            const progressBar = document.getElementById("period-progress-bar");
            const progressPct = document.getElementById("period-progress-percent");
            const endingAlert = document.getElementById("ending-soon-alert");
            const endingText = document.getElementById("ending-soon-text");
            const livePill = document.getElementById("live-period-pill");
            const gridTimer = document.getElementById("grid-mini-timer");

            // تنبيه صوتي عند تغير الحصة
            const currentStateKey = activePeriod ? activePeriod.id : status;
            if (lastAnnouncedPeriodId !== null && lastAnnouncedPeriodId !== currentStateKey) {
                playChime("period");
            }
            lastAnnouncedPeriodId = currentStateKey;

            let remainingSeconds = 0;

            if (status === "active" || status === "break") {
                const pStart = timeStrToSeconds(activePeriod.start);
                const pEnd = timeStrToSeconds(activePeriod.end);
                const totalDur = pEnd - pStart;
                const elapsed = nowSec - pStart;
                remainingSeconds = pEnd - nowSec;
                const pct = Math.min(100, Math.max(0, Math.round((elapsed / totalDur) * 100)));

                if (status === "break") {
                    periodBox.className = "bg-gradient-to-br from-emerald-700 to-teal-600 text-white rounded-2xl p-4 shadow-md relative";
                    badge.textContent = "استراحة مدرسية";
                    badge.className = "bg-amberwarm-500 text-white text-xs font-extrabold px-3 py-1 rounded-full";
                    subtitle.textContent = "وقت الراحة وتناول الإفطار الصحي";
                } else {
                    periodBox.className = "bg-gradient-to-br from-royal-800 to-royal-600 text-white rounded-2xl p-4 shadow-md relative";
                    badge.textContent = "الحصة الجارية الآن";
                    badge.className = "bg-amberwarm-500 text-white text-xs font-extrabold px-3 py-1 rounded-full";
                    subtitle.textContent = "متابعة مباشرة لجميع الفصول الدراسية";
                }

                title.textContent = activePeriod.name;
                livePill.textContent = activePeriod.name;
                timeRange.textContent = `${activePeriod.start} - ${activePeriod.end}`;
                countdownEl.textContent = formatSecondsMMSS(remainingSeconds);
                gridTimer.textContent = formatSecondsMMSS(remainingSeconds);
                progressBar.style.width = `${pct}%`;
                progressPct.textContent = `${pct}%`;

                // تنبيه اقتراب نهاية الحصة (أقل من 5 دقائق = 300 ثانية)
                if (remainingSeconds <= 300 && remainingSeconds > 5) {
                    endingAlert.classList.remove("hidden");
                    endingText.textContent = `تنبيه: متبقي أقل من ${Math.ceil(remainingSeconds / 60)} دقائق على نهاية ${activePeriod.name}`;
                    periodBox.classList.add("urgent-pulse");
                    if (lastWarningPeriodId !== activePeriod.id) {
                        playChime("warning");
                        lastWarningPeriodId = activePeriod.id;
                    }
                } else if (remainingSeconds <= 5) {
                    endingAlert.classList.remove("hidden");
                    endingText.textContent = "انتهت الحصة! نستعد للانتقال...";
                } else {
                    endingAlert.classList.add("hidden");
                    periodBox.classList.remove("urgent-pulse");
                }
            } else if (status === "before") {
                const firstStart = timeStrToSeconds(nextPeriod.start);
                remainingSeconds = firstStart - nowSec;
                periodBox.className = "bg-gradient-to-br from-sky-800 to-royal-700 text-white rounded-2xl p-4 shadow-md relative";
                badge.textContent = "صباح الخير";
                title.textContent = "قبل بداية الدوام";
                subtitle.textContent = "نتمنى لكم يوماً دراسياً موفقاً ومليئاً بالنشاط";
                livePill.textContent = "قبل بداية الدوام";
                timeRange.textContent = `يبدأ ${nextPeriod.start}`;
                countdownEl.textContent = formatSecondsHHMMSS(remainingSeconds);
                gridTimer.textContent = "--:--";
                progressBar.style.width = "0%";
                progressPct.textContent = "0%";
                endingAlert.classList.add("hidden");
            } else if (status === "weekend") {
                periodBox.className = "bg-gradient-to-br from-slate-700 to-slate-800 text-white rounded-2xl p-4 shadow-md relative";
                badge.textContent = "إجازة نهاية الأسبوع";
                title.textContent = "عطلة رسمية سعيدة";
                subtitle.textContent = "نلقاكم يوم الأحد بكل نشاط وحيوية";
                livePill.textContent = "عطلة نهاية الأسبوع";
                timeRange.textContent = "الجمعة والسبت";
                countdownEl.textContent = "00:00";
                gridTimer.textContent = "--:--";
                progressBar.style.width = "100%";
                progressPct.textContent = "100%";
                endingAlert.classList.add("hidden");
            } else {
                periodBox.className = "bg-gradient-to-br from-slate-800 to-royal-900 text-white rounded-2xl p-4 shadow-md relative";
                badge.textContent = "نهاية اليوم الدراسي";
                title.textContent = "انتهى الدوام المدرسي";
                subtitle.textContent = "شكراً لجهودكم، نتمنى لكم عودة آمنة للمنزل";
                livePill.textContent = "انتهى الدوام";
                timeRange.textContent = "13:25 م";
                countdownEl.textContent = "00:00";
                gridTimer.textContent = "00:00";
                progressBar.style.width = "100%";
                progressPct.textContent = "100%";
                endingAlert.classList.add("hidden");
            }

            // تحديث قسم الحصة القادمة
            const nextNameEl = document.getElementById("next-period-name");
            const nextStartEl = document.getElementById("next-period-start-time");
            const nextCountEl = document.getElementById("next-period-countdown");
            const nextMotivEl = document.getElementById("next-period-motivational");

            if (nextPeriod) {
                const nStart = timeStrToSeconds(nextPeriod.start);
                const diff = Math.max(0, nStart - nowSec);
                nextNameEl.textContent = nextPeriod.name;
                nextStartEl.textContent = `الساعة ${nextPeriod.start}`;
                nextCountEl.textContent = formatSecondsHHMMSS(diff);
                nextMotivEl.innerHTML = nextPeriod.isBreak
                    ? `<i class="fa-solid fa-apple-whole text-emerald-500 ml-1"></i> اقترب موعد الاستراحة`
                    : `<i class="fa-solid fa-sparkles text-amberwarm-500 ml-1"></i> استعدوا للحصة القادمة`;
            } else {
                nextNameEl.textContent = "لا توجد حصص قادمة";
                nextStartEl.textContent = "--:--";
                nextCountEl.textContent = "--:--";
                nextMotivEl.innerHTML = `<i class="fa-solid fa-house-chimney text-royal-500 ml-1"></i> ختام اليوم الدراسي`;
            }

            // تحديث شبكة جميع الصفوف الـ 23
            renderLiveClassesGrid(status, activePeriod, dayIndex, remainingSeconds);
        }

        // ==================== رسم شبكة جميع الصفوف الـ 23 في شاشة واحدة ====================
        function setGradeFilter(grade) {
            currentGradeFilter = grade;
            document.querySelectorAll(".grade-filter-btn").forEach(btn => {
                btn.className = "grade-filter-btn text-slate-600 hover:text-royal-800 px-2.5 py-1 rounded-lg transition";
            });
            const activeBtn = document.getElementById(`filter-${grade}`);
            if (activeBtn) {
                activeBtn.className = "grade-filter-btn bg-royal-700 text-white px-2.5 py-1 rounded-lg transition shadow-sm";
            }
            updateDashboardTick();
        }

        function renderLiveClassesGrid(status, activePeriod, dayIndex, remainingSeconds) {
            const container = document.getElementById("classes-grid-container");
            const filteredClasses = currentGradeFilter === "all"
                ? appState.classes
                : appState.classes.filter(c => c.grade === currentGradeFilter);

            // ضبط عدد الأعمدة تلقائياً حسب عدد البطاقات المعروضة لضمان ظهورها جميعاً في شاشة واحدة بدون تمرير
            if (filteredClasses.length <= 6) {
                container.className = "flex-1 grid grid-cols-2 sm:grid-cols-3 gap-3 content-stretch";
            } else if (filteredClasses.length <= 12) {
                container.className = "flex-1 grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5 content-stretch";
            } else {
                container.className = "flex-1 grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 xl:grid-cols-5 gap-2 content-stretch";
            }

            const html = filteredClasses.map(cls => {
                if (status === "break") {
                    return `
                        <div class="class-card bg-emerald-50/80 border border-emerald-200 rounded-2xl p-2.5 flex flex-col justify-between">
                            <div class="flex items-center justify-between">
                                <span class="bg-emerald-600 text-white text-xs font-black px-2 py-0.5 rounded-lg">${cls.name}</span>
                                <span class="text-[11px] font-bold text-emerald-700">استراحة</span>
                            </div>
                            <div class="my-1 flex items-center gap-2 text-emerald-800">
                                <i class="fa-solid fa-mug-hot text-amberwarm-500"></i>
                                <span class="text-xs font-extrabold">استراحة الطلاب</span>
                            </div>
                            <div class="text-[10px] text-emerald-600 font-semibold truncate">${cls.homeroom || ""}</div>
                        </div>
                    `;
                }

                if (status !== "active" || !activePeriod) {
                    return `
                        <div class="class-card bg-slate-50 border border-slate-200/80 rounded-2xl p-2.5 flex flex-col justify-between opacity-85">
                            <div class="flex items-center justify-between">
                                <span class="bg-slate-600 text-white text-xs font-black px-2 py-0.5 rounded-lg">${cls.name}</span>
                                <span class="text-[10px] font-bold text-slate-400">خارج التوقيت</span>
                            </div>
                            <div class="my-1 text-xs font-bold text-slate-500 flex items-center gap-1.5">
                                <i class="fa-regular fa-clock text-slate-400"></i>
                                <span>لا توجد حصة الآن</span>
                            </div>
                            <div class="text-[10px] text-slate-400 font-semibold truncate">${cls.homeroom || ""}</div>
                        </div>
                    `;
                }

                // حالة الطابور الصباحي (الحصة 00)
                if (activePeriod.id === "00") {
                    return `
                        <div class="class-card bg-gradient-to-br from-blue-50 to-white border border-blue-200 rounded-2xl p-2.5 flex flex-col justify-between shadow-sm">
                            <div class="flex items-center justify-between">
                                <span class="bg-royal-700 text-white text-xs font-black px-2 py-0.5 rounded-lg">${cls.name}</span>
                                <span class="bg-amberwarm-100 text-amberwarm-700 text-[10px] font-extrabold px-1.5 py-0.5 rounded">الطابور</span>
                            </div>
                            <div class="my-1 flex items-center gap-1.5 text-royal-900">
                                <i class="fa-solid fa-flag text-amberwarm-500 text-xs"></i>
                                <span class="text-xs font-extrabold">الطابور الصباحي</span>
                            </div>
                            <div class="flex items-center justify-between text-[11px] pt-1 border-t border-blue-100">
                                <span class="font-bold text-amberwarm-600 truncate">${cls.homeroom || "مربية الصف"}</span>
                            </div>
                        </div>
                    `;
                }

                // حصة دراسية عادية (1 إلى 8)
                const daySchedule = cls.schedule?.[dayIndex] || {};
                const lesson = daySchedule[activePeriod.id];
                const subjKey = lesson ? lesson[0] : "Free";
                const teacherName = lesson ? lesson[1] : "—";
                const meta = SUBJECT_META[subjKey] || { ar: subjKey, icon: "fa-book", color: "blue" };

                return `
                    <div class="class-card bg-gradient-to-br from-white via-blue-50/40 to-blue-100/40 border border-blue-200 hover:border-royal-500 rounded-2xl p-2.5 flex flex-col justify-between shadow-sm">
                        <div class="flex items-center justify-between gap-1">
                            <span class="bg-royal-700 text-white text-xs font-black px-2 py-0.5 rounded-lg shadow-xs">${cls.name}</span>
                            <span class="bg-amberwarm-500/15 text-amberwarm-700 text-[10px] font-extrabold px-1.5 py-0.5 rounded-md">
                                ح ${activePeriod.id}
                            </span>
                        </div>

                        <div class="my-1 flex items-center gap-1.5">
                            <div class="w-6 h-6 rounded-lg bg-royal-100 text-royal-700 flex items-center justify-center text-xs shrink-0">
                                <i class="fa-solid ${meta.icon}"></i>
                            </div>
                            <span class="text-xs xl:text-sm font-black text-royal-950 truncate" title="${meta.ar}">
                                ${meta.ar}
                            </span>
                        </div>

                        <div class="flex items-center justify-between text-[11px] pt-1 border-t border-blue-100/80 gap-1">
                            <span class="font-extrabold text-amberwarm-600 truncate flex items-center gap-1" title="${teacherName}">
                                <i class="fa-solid fa-user-tie text-[9px] opacity-75"></i>
                                ${teacherName}
                            </span>
                            <span class="font-mono text-[10px] font-bold text-royal-600 shrink-0" dir="ltr">
                                ${formatSecondsMMSS(remainingSeconds)}
                            </span>
                        </div>
                    </div>
                `;
            }).join("");

            container.innerHTML = html;
        }

        // ==================== تحديث العناصر الثابتة (الشعار، النجوم، الأخبار، الرؤية) ====================
        function renderStaticUI() {
            // اسم المدرسة والشعار
            document.getElementById("header-school-name").textContent = appState.schoolName;
            const customLogo = document.getElementById("custom-school-logo");
            const defaultSvg = document.getElementById("default-school-svg");
            if (appState.schoolLogo) {
                customLogo.src = appState.schoolLogo;
                customLogo.classList.remove("hidden");
                defaultSvg.classList.add("hidden");
            } else {
                customLogo.classList.add("hidden");
                defaultSvg.classList.remove("hidden");
            }

            // الطالب المثالي
            document.getElementById("star-student-name").textContent = appState.starStudent.name;
            document.getElementById("student-grade-badge").textContent = appState.starStudent.grade;
            document.getElementById("star-student-quote").textContent = appState.starStudent.quote;
            document.getElementById("star-student-img").src = appState.starStudent.image || DEFAULT_STUDENT_AVATAR;

            // المعلم المثالي
            document.getElementById("star-teacher-name").textContent = appState.starTeacher.name;
            document.getElementById("star-teacher-quote").textContent = appState.starTeacher.quote;
            document.getElementById("star-teacher-img").src = appState.starTeacher.image || DEFAULT_TEACHER_AVATAR;

            // إظهار/إخفاء الأقسام
            document.getElementById("next-period-section").classList.toggle("hidden", !appState.visibility.nextPeriod);
            document.getElementById("stars-section").classList.toggle("hidden", !appState.visibility.stars);
            document.getElementById("news-ticker-footer").classList.toggle("hidden", !appState.visibility.ticker);

            // شريط الأخبار المتحرك
            renderNewsTicker();
        }

        function renderNewsTicker() {
            const track = document.getElementById("news-ticker-track");
            track.style.setProperty("--ticker-speed", `${appState.tickerSpeed}s`);

            // تصفية الأخبار حسب التاريخ (إذا تم تحديد تاريخ معين يظهر في ذلك اليوم، وإلا يظهر دائماً)
            const todayIso = new Date().toISOString().split("T")[0];
            const activeNews = appState.news.filter(item => !item.date || item.date === todayIso);

            const typeIcons = {
                announcement: { icon: "fa-circle-info", color: "text-amberwarm-400" },
                exam: { icon: "fa-file-pen", color: "text-rose-400" },
                event: { icon: "fa-trophy", color: "text-emerald-400" },
                value: { icon: "fa-star", color: "text-sky-300" }
            };

            if (activeNews.length === 0) {
                track.innerHTML = `<span>مرحباً بكم في ${appState.schoolName} – نتمنى لكم يوماً سعيداً</span>`;
                return;
            }

            track.innerHTML = activeNews.map(n => {
                const meta = typeIcons[n.type] || typeIcons.announcement;
                return `
                    <span class="inline-flex items-center gap-2">
                        <i class="fa-solid ${meta.icon} ${meta.color}"></i>
                        <span>${n.text}</span>
                        <span class="text-amberwarm-500 mx-4">◆</span>
                    </span>
                `;
            }).join("");
        }

        // ==================== وضع المحاكاة (Simulation) ====================
        function openSimModal() {
            const info = getOmanTimeInfo();
            const daySel = document.getElementById("sim-day-select");
            if (info.dayIndex <= 4) daySel.value = String(info.dayIndex);
            document.getElementById("sim-modal").classList.remove("hidden");
        }

        function closeSimModal() {
            document.getElementById("sim-modal").classList.add("hidden");
        }

        function applySimulation(timeStr) {
            const [h, m, s] = timeStr.split(":").map(Number);
            const dayIdx = parseInt(document.getElementById("sim-day-select").value, 10);
            const daysAr = ["الأحد", "الإثنين", "الثلاثاء", "الأربعاء", "الخميس"];

            simulationState = {
                active: true,
                dayIndex: dayIdx,
                simulatedSeconds: h * 3600 + m * 60 + (s || 0),
                lastTickTimestamp: Date.now()
            };

            const badge = document.getElementById("sim-badge");
            badge.classList.remove("hidden");
            badge.classList.add("flex");
            document.getElementById("sim-badge-text").textContent = `محاكاة: ${daysAr[dayIdx]} ${timeStr.slice(0, 5)}`;

            closeSimModal();
            updateDashboardTick();
            showToast(`تم تفعيل محاكاة يوم ${daysAr[dayIdx]} الساعة ${timeStr.slice(0, 5)}`, "info");
        }

        function resetSimulation() {
            simulationState.active = false;
            const badge = document.getElementById("sim-badge");
            badge.classList.add("hidden");
            badge.classList.remove("flex");
            updateDashboardTick();
            showToast("تمت العودة للتوقيت المباشر لسلطنة عُمان", "success");
        }

        // ==================== ملء الشاشة ووضع Kiosk Mode ====================
        function toggleFullScreen() {
            if (!document.fullscreenElement) {
                document.documentElement.requestFullscreen().catch(() => {
                    showToast("اضغط F11 لتفعيل وضع ملء الشاشة", "info");
                });
            } else {
                document.exitFullscreen().catch(() => {});
            }
        }

        function enableKioskMode() {
            document.getElementById("admin-controls-bar").classList.add("hidden");
            document.getElementById("exit-kiosk-hotspot").classList.remove("hidden");
            showToast("تم تفعيل وضع شاشة العرض الصافي (اضغط على الترس أعلى اليسار للعودة)", "info");
        }

        function disableKioskMode() {
            document.getElementById("admin-controls-bar").classList.remove("hidden");
            document.getElementById("exit-kiosk-hotspot").classList.add("hidden");
        }

        // ==================== لوحة التحكم الإدارية ====================
        function openAdminAuth() {
            document.getElementById("admin-password-input").value = "";
            document.getElementById("admin-auth-modal").classList.remove("hidden");
            setTimeout(() => document.getElementById("admin-password-input").focus(), 100);
        }

        function closeAdminAuth() {
            document.getElementById("admin-auth-modal").classList.add("hidden");
        }

        function verifyAdminPassword() {
            const val = document.getElementById("admin-password-input").value;
            if (val === appState.adminPassword) {
                closeAdminAuth();
                openAdminPanel();
            } else {
                showToast("كلمة المرور غير صحيحة! (الافتراضية: 1234)", "error");
            }
        }

        function openAdminPanel() {
            populateAdminForms();
            document.getElementById("admin-panel-modal").classList.remove("hidden");
        }

        function closeAdminPanel() {
            document.getElementById("admin-panel-modal").classList.add("hidden");
            renderStaticUI();
            updateDashboardTick();
        }

        function switchAdminTab(tabId) {
            document.querySelectorAll(".admin-tab-content").forEach(el => el.classList.add("hidden"));
            document.querySelectorAll(".admin-tab-btn").forEach(btn => {
                btn.className = "admin-tab-btn bg-white text-slate-700 hover:bg-blue-50 px-4 py-2 rounded-xl text-xs lg:text-sm font-bold flex items-center gap-2 shrink-0";
            });
            document.getElementById(tabId).classList.remove("hidden");
            const activeBtn = document.getElementById(`btn-${tabId}`);
            if (activeBtn) {
                activeBtn.className = "admin-tab-btn bg-royal-700 text-white px-4 py-2 rounded-xl text-xs lg:text-sm font-extrabold flex items-center gap-2 shrink-0 shadow";
            }
        }

        function populateAdminForms() {
            // نجوم اليوم
            document.getElementById("edit-student-name").value = appState.starStudent.name;
            document.getElementById("edit-student-grade").value = appState.starStudent.grade;
            document.getElementById("edit-student-quote").value = appState.starStudent.quote;

            document.getElementById("edit-teacher-name").value = appState.starTeacher.name;
            document.getElementById("edit-teacher-quote").value = appState.starTeacher.quote;

            // قائمة الشعب في محرر الجدول
            const classSelect = document.getElementById("admin-class-select");
            classSelect.innerHTML = appState.classes.map(c => `<option value="${c.id}">${c.name} (${c.homeroom || ""})</option>`).join("");
            renderAdminClassEditor();

            // قائمة أوقات الحصص
            renderAdminPeriodsEditor();

            // قائمة الأخبار
            renderAdminNewsList();
            document.getElementById("ticker-speed-range").value = appState.tickerSpeed;
            document.getElementById("ticker-speed-label").textContent = `${appState.tickerSpeed} ثانية`;

            // الإعدادات العامة
            document.getElementById("setting-school-name").value = appState.schoolName;
            document.getElementById("setting-admin-pass").value = appState.adminPassword;
            document.getElementById("toggle-next-period").checked = appState.visibility.nextPeriod;
            document.getElementById("toggle-stars").checked = appState.visibility.stars;
            document.getElementById("toggle-ticker").checked = appState.visibility.ticker;
        }

        // حفظ نجوم اليوم + معالجة رفع الصور وضغطها تلقائياً
        function handleImageUpload(event, target) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement("canvas");
                    const maxDim = 250;
                    let w = img.width, h = img.height;
                    if (w > h) { if (w > maxDim) { h *= maxDim / w; w = maxDim; } }
                    else { if (h > maxDim) { w *= maxDim / h; h = maxDim; } }
                    canvas.width = w;
                    canvas.height = h;
                    canvas.getContext("2d").drawImage(img, 0, 0, w, h);
                    const dataUrl = canvas.toDataURL("image/jpeg", 0.85);
                    if (target === "student") appState.starStudent.image = dataUrl;
                    else appState.starTeacher.image = dataUrl;
                    saveState();
                    renderStaticUI();
                    showToast("تم رفع الصورة وحفظها بنجاح", "success");
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function resetStarImage(target) {
            if (target === "student") appState.starStudent.image = DEFAULT_STUDENT_AVATAR;
            else appState.starTeacher.image = DEFAULT_TEACHER_AVATAR;
            saveState();
            renderStaticUI();
            showToast("تمت استعادة الصورة الافتراضية", "info");
        }

        function saveStarsData() {
            appState.starStudent.name = document.getElementById("edit-student-name").value.trim() || "طالب متميز";
            appState.starStudent.grade = document.getElementById("edit-student-grade").value.trim() || "صف 1-1";
            appState.starStudent.quote = document.getElementById("edit-student-quote").value.trim();

            appState.starTeacher.name = document.getElementById("edit-teacher-name").value.trim() || "معلم متميز";
            appState.starTeacher.quote = document.getElementById("edit-teacher-quote").value.trim();

            saveState();
            renderStaticUI();
            showToast("تم حفظ بيانات الطالب والمعلم المتميز بنجاح!", "success");
        }

        // محرر الجدول الأسبوعي للشعبة
        function renderAdminClassEditor() {
            const classId = document.getElementById("admin-class-select").value;
            const dayIdx = parseInt(document.getElementById("admin-day-select").value, 10);
            const cls = appState.classes.find(c => c.id === classId);
            if (!cls) return;

            const container = document.getElementById("admin-class-periods-editor");
            const studyPeriods = appState.periods.filter(p => !p.isBreak && p.id !== "00");

            const subjectOptions = Object.keys(SUBJECT_META).map(key =>
                `<option value="${key}">${SUBJECT_META[key].ar}</option>`
            ).join("");

            container.innerHTML = `
                <div class="flex items-center justify-between mb-4 pb-2 border-b">
                    <h4 class="font-black text-royal-900">تعديل حصص ${cls.name}</h4>
                    <button onclick="saveClassScheduleChanges('${cls.id}', ${dayIdx})" class="bg-royal-700 hover:bg-royal-800 text-white px-5 py-2 rounded-xl text-xs font-extrabold shadow">
                        <i class="fa-solid fa-floppy-disk ml-1"></i> حفظ جدول هذا اليوم
                    </button>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                    ${studyPeriods.map(p => {
                        const currentLesson = cls.schedule?.[dayIdx]?.[p.id] || ["Free", ""];
                        return `
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-200">
                                <div class="flex justify-between text-xs font-extrabold text-royal-800 mb-2">
                                    <span>${p.name}</span>
                                    <span class="text-slate-400" dir="ltr">${p.start}</span>
                                </div>
                                <select id="subj-${p.id}" class="w-full bg-white border border-slate-300 rounded-lg px-2 py-1.5 text-xs font-bold mb-2">
                                    ${subjectOptions.replace(`value="${currentLesson[0]}"`, `value="${currentLesson[0]}" selected`)}
                                </select>
                                <input type="text" id="teach-${p.id}" value="${currentLesson[1]}" placeholder="اسم المعلمة..." class="w-full bg-white border border-slate-300 rounded-lg px-2 py-1.5 text-xs font-bold text-amberwarm-700">
                            </div>
                        `;
                    }).join("")}
                </div>
            `;
        }

        function saveClassScheduleChanges(classId, dayIdx) {
            const cls = appState.classes.find(c => c.id === classId);
            if (!cls) return;
            if (!cls.schedule[dayIdx]) cls.schedule[dayIdx] = {};

            const studyPeriods = appState.periods.filter(p => !p.isBreak && p.id !== "00");
            studyPeriods.forEach(p => {
                const subj = document.getElementById(`subj-${p.id}`).value;
                const teach = document.getElementById(`teach-${p.id}`).value.trim();
                cls.schedule[dayIdx][p.id] = [subj, teach];
            });

            saveState();
            updateDashboardTick();
            showToast(`تم تحديث جدول ${cls.name} بنجاح`, "success");
        }

        function addNewClassSection() {
            const name = document.getElementById("new-class-name").value.trim();
            if (!name) return;
            const gradeMatch = name.match(/[1-4]/);
            const grade = gradeMatch ? gradeMatch[0] : "1";
            const newId = "c-" + Date.now();
            appState.classes.push({
                id: newId,
                name: name.startsWith("صف") ? name : `صف ${name}`,
                grade,
                homeroom: "معلمة الصف",
                schedule: { 0: {}, 1: {}, 2: {}, 3: {}, 4: {} }
            });
            document.getElementById("new-class-name").value = "";
            saveState();
            populateAdminForms();
            showToast(`تمت إضافة ${name} بنجاح`, "success");
        }

        // محرر أوقات الحصص
        function renderAdminPeriodsEditor() {
            const container = document.getElementById("admin-periods-list");
            container.innerHTML = appState.periods.map((p, idx) => `
                <div class="flex items-center justify-between gap-2 bg-slate-50 p-3 rounded-xl border border-slate-200">
                    <input type="text" id="pname-${idx}" value="${p.name}" class="font-bold text-xs text-royal-900 bg-white border border-slate-300 rounded-lg px-2 py-1.5 w-36">
                    <div class="flex items-center gap-1.5" dir="ltr">
                        <input type="time" id="pstart-${idx}" value="${p.start}" class="text-xs font-bold bg-white border border-slate-300 rounded-lg px-2 py-1">
                        <span class="text-slate-400">→</span>
                        <input type="time" id="pend-${idx}" value="${p.end}" class="text-xs font-bold bg-white border border-slate-300 rounded-lg px-2 py-1">
                    </div>
                </div>
            `).join("");
        }

        function savePeriodsConfig() {
            appState.periods.forEach((p, idx) => {
                p.name = document.getElementById(`pname-${idx}`).value.trim() || p.name;
                p.start = document.getElementById(`pstart-${idx}`).value || p.start;
                p.end = document.getElementById(`pend-${idx}`).value || p.end;
            });
            saveState();
            updateDashboardTick();
            showToast("تم حفظ أوقات الحصص بنجاح", "success");
        }

        // إدارة الأخبار
        function renderAdminNewsList() {
            const list = document.getElementById("admin-news-list");
            list.innerHTML = appState.news.map(item => `
                <div class="flex items-center justify-between gap-3 bg-slate-50 p-3 rounded-xl border border-slate-200">
                    <div class="flex-1">
                        <p class="text-sm font-bold text-slate-800">${item.text}</p>
                        <span class="text-[11px] text-slate-500">${item.date ? `يظهر بتاريخ: ${item.date}` : "يظهر يومياً"}</span>
                    </div>
                    <button onclick="deleteNewsItem(${item.id})" class="w-8 h-8 rounded-lg bg-red-50 hover:bg-red-500 text-red-600 hover:text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-trash-can text-xs"></i>
                    </button>
                </div>
            `).join("");
        }

        function addNewsItem() {
            const text = document.getElementById("new-news-text").value.trim();
            const type = document.getElementById("new-news-type").value;
            const date = document.getElementById("new-news-date").value;
            if (!text) return;

            appState.news.unshift({ id: Date.now(), text, type, date });
            document.getElementById("new-news-text").value = "";
            saveState();
            renderAdminNewsList();
            renderNewsTicker();
            showToast("تمت إضافة الخبر لشريط الإعلانات", "success");
        }

        function deleteNewsItem(id) {
            appState.news = appState.news.filter(n => n.id !== id);
            saveState();
            renderAdminNewsList();
            renderNewsTicker();
        }

        function updateTickerSpeed(val) {
            appState.tickerSpeed = parseInt(val, 10);
            document.getElementById("ticker-speed-label").textContent = `${val} ثانية`;
            saveState();
            renderNewsTicker();
        }

        // الهوية والإعدادات العامة
        function handleLogoUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                appState.schoolLogo = e.target.result;
                saveState();
                renderStaticUI();
                showToast("تم تحديث شعار المدرسة بنجاح", "success");
            };
            reader.readAsDataURL(file);
        }

        function saveGeneralSettings() {
            appState.schoolName = document.getElementById("setting-school-name").value.trim() || appState.schoolName;
            const newPass = document.getElementById("setting-admin-pass").value.trim();
            if (newPass) appState.adminPassword = newPass;
            saveState();
            renderStaticUI();
            showToast("تم حفظ إعدادات المدرسة", "success");
        }

        function toggleSectionVisibility() {
            appState.visibility.nextPeriod = document.getElementById("toggle-next-period").checked;
            appState.visibility.stars = document.getElementById("toggle-stars").checked;
            appState.visibility.ticker = document.getElementById("toggle-ticker").checked;
            saveState();
            renderStaticUI();
        }

        function resetAllFactoryDefaults() {
            localStorage.removeItem(STORAGE_KEY);
            location.reload();
        }

        // ==================== إشعارات الواجهة (Toast) ====================
        function showToast(message, type = "info") {
            const container = document.getElementById("toast-container");
            const colors = {
                success: "bg-emerald-600 text-white",
                error: "bg-red-600 text-white",
                info: "bg-royal-800 text-white"
            };
            const toast = document.createElement("div");
            toast.className = `${colors[type] || colors.info} px-4 py-2.5 rounded-2xl shadow-xl text-xs font-extrabold flex items-center gap-2 transition-all duration-300 transform translate-y-0`;
            toast.innerHTML = `<i class="fa-solid fa-circle-info"></i><span>${message}</span>`;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = "0";
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        // ==================== تهيئة وتشغيل النظام ====================
        window.addEventListener("DOMContentLoaded", () => {
            loadState();

            // دعم رابط Kiosk المباشر عبر ?kiosk=1
            const urlParams = new URLSearchParams(window.location.search);
            if (urlParams.get("kiosk") === "1") {
                enableKioskMode();
            }

            renderStaticUI();
            updateDashboardTick();
            setInterval(updateDashboardTick, 1000);
        });
    </script>
</body>
</html>
