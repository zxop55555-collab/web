<!DOCTYPE html>
<html lang="ar" dir="rtl" class="">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أُفق | إدارة وتأسيس المشاريع ونقاط البيع</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            cairo: ['Cairo', 'sans-serif'],
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Cairo', sans-serif;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up {
      animation: fadeUp 0.22s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-200 selection:bg-indigo-600 selection:text-white">

  <!-- الإشعارات العلوية -->
  <div id="toast-container" class="fixed top-20 left-4 right-4 sm:left-auto sm:right-6 z-50 flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- الشريط العلوي -->
  <header class="sticky top-0 z-40 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-200 dark:border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <button type="button" onclick="handleLogoClick()" class="flex items-center gap-2.5 text-right group">
        <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-black text-lg shadow-sm group-hover:bg-indigo-700 transition">
          أ
        </div>
        <div>
          <span class="font-black text-lg tracking-tight block leading-none">أُفق</span>
          <span id="header-role-badge" class="text-[11px] text-slate-500 dark:text-slate-400 font-semibold">إدارة المشاريع ونقاط البيع</span>
        </div>
      </button>

      <div class="flex items-center gap-2 sm:gap-3">
        <select id="project-switcher" onchange="switchActiveProject(this.value)" class="hidden bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500">
        </select>

        <button type="button" id="theme-toggle-btn" onclick="toggleTheme()" aria-label="تبديل الوضع الليلي" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200 transition flex items-center gap-1.5 text-xs font-bold">
          <span id="theme-icon">🌙</span>
          <span id="theme-label" class="hidden sm:inline">ليلي</span>
        </button>

        <button type="button" id="header-auth-btn" onclick="handleHeaderAuthClick()" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-extrabold shadow-sm transition">
          تسجيل الدخول
        </button>

        <button type="button" id="header-logout-btn" onclick="logoutSession()" class="hidden px-3 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 dark:bg-rose-950/50 dark:hover:bg-rose-900/50 text-rose-600 dark:text-rose-400 border border-rose-200 dark:border-rose-800 text-xs sm:text-sm font-bold transition">
          خروج
        </button>
      </div>
    </div>
  </header>

  <!-- المحتوى الرئيسي -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 py-8 pb-28">

    <!-- 1. شاشة الترحيب واختيار أو كتابة المشروع -->
    <section id="view-welcome" class="view-section max-w-3xl mx-auto animate-fade-up">
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-6 sm:p-10 shadow-sm">
        <h1 class="text-2xl sm:text-4xl font-black text-slate-900 dark:text-white mb-3">
          مرحباً بك في منصة أُفق
        </h1>
        <div class="bg-slate-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80 rounded-2xl p-4 mb-8">
          <h2 class="text-sm font-extrabold text-indigo-600 dark:text-indigo-400 mb-1">من نحن</h2>
          <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
            منصة أُفق تساعدك على بدء مشروعك وتنظيم مبيعاته، أرباحه، مصروفاته، مخزونه، وحسابات الكاشير في لوحة تحكم واضحة ومباشرة.
          </p>
        </div>

        <div class="mb-4">
          <p class="text-xs font-extrabold text-slate-500 dark:text-slate-400 mb-2.5">مشاريع مقترحة (اضغط لاختيار مشروع سريع):</p>
          <div id="suggested-projects-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5"></div>
        </div>

        <form onsubmit="handleProjectIdeaSubmit(event)" class="space-y-4">
          <div>
            <label for="project-idea-input" class="block text-sm font-extrabold mb-2 text-slate-700 dark:text-slate-200">
              اكتب فكرة مشروعك أو اسم المشروع الذي تريد إنشاؤه
            </label>
            <input
              type="text"
              id="project-idea-input"
              placeholder="مثال: مقهى مختص، مطعم برجر، متجر عطور، مغسلة سيارات..."
              class="w-full px-4 py-3.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500"
              required
            />
          </div>
          <button type="submit" class="w-full py-3.5 px-6 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm sm:text-base shadow-sm transition">
            اعتماد المشروع والمتابعة
          </button>
        </form>

        <div id="welcome-selected-summary" class="hidden mt-6 p-4 rounded-2xl bg-indigo-50 dark:bg-indigo-950/40 border border-indigo-200 dark:border-indigo-800">
          <p id="welcome-selected-title" class="font-black text-sm text-indigo-900 dark:text-indigo-200"></p>
          <p id="welcome-selected-desc" class="text-xs text-indigo-700 dark:text-indigo-300 mt-1"></p>
        </div>
      </div>
    </section>

    <!-- 2. شاشة تسجيل الدخول / إنشاء الحساب -->
    <section id="view-auth" class="view-section hidden max-w-md mx-auto animate-fade-up">
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-6 sm:p-8 shadow-sm">
        <div class="grid grid-cols-2 gap-2 p-1 rounded-2xl bg-slate-100 dark:bg-slate-800 mb-6">
          <button type="button" id="tab-owner-login" onclick="setAuthRoleTab('owner')" class="py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-white dark:bg-slate-900 text-indigo-600 dark:text-indigo-400 shadow-sm transition">
            حساب المالك
          </button>
          <button type="button" id="tab-cashier-login" onclick="setAuthRoleTab('cashier')" class="py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 dark:text-slate-300 transition">
            دخول الكاشير
          </button>
        </div>

        <div id="owner-auth-panel">
          <h2 id="auth-title" class="text-xl font-black mb-1">تسجيل دخول المالك</h2>
          <p id="auth-subtitle" class="text-xs text-slate-500 dark:text-slate-400 mb-6">أدخل بريدك الإلكتروني وكلمة المرور للوصول إلى مساحتك المستقلة</p>

          <form onsubmit="handleOwnerAuthSubmit(event)" class="space-y-4">
            <div id="owner-name-field" class="hidden">
              <label for="owner-name-input" class="block text-xs font-extrabold mb-1.5">الاسم الكامل</label>
              <input type="text" id="owner-name-input" placeholder="مثال: أحمد المنصور" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>

            <div>
              <label for="owner-email-input" class="block text-xs font-extrabold mb-1.5">البريد الإلكتروني</label>
              <input type="email" id="owner-email-input" required placeholder="name@example.com" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>

            <div>
              <label for="owner-password-input" class="block text-xs font-extrabold mb-1.5">كلمة المرور</label>
              <input type="password" id="owner-password-input" required placeholder="••••••••" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>

            <button type="submit" id="auth-submit-btn" class="w-full py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm shadow-sm transition">
              تسجيل الدخول
            </button>
          </form>

          <div class="mt-5 pt-4 border-t border-slate-100 dark:border-slate-800 flex items-center justify-between text-xs">
            <span id="auth-toggle-prompt" class="text-slate-500 dark:text-slate-400">ليس لديك حساب مالك؟</span>
            <button type="button" id="auth-toggle-btn" onclick="toggleOwnerRegisterMode()" class="font-extrabold text-indigo-600 dark:text-indigo-400 hover:underline">
              إنشاء حساب جديد
            </button>
          </div>
        </div>

        <div id="cashier-auth-panel" class="hidden">
          <h2 class="text-xl font-black mb-1">دخول موظف الكاشير</h2>
          <p class="text-xs text-slate-500 dark:text-slate-400 mb-6">دخول مباشر إلى شاشة المبيعات والمنيو المخصصة لمشروعك</p>

          <form onsubmit="handleCashierLoginSubmit(event)" class="space-y-4">
            <div>
              <label for="cashier-user-input" class="block text-xs font-extrabold mb-1.5">اسم مستخدم الكاشير</label>
              <input type="text" id="cashier-user-input" required placeholder="مثال: cashier1" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
            <div>
              <label for="cashier-pin-input" class="block text-xs font-extrabold mb-1.5">كلمة المرور / الرمز</label>
              <input type="password" id="cashier-pin-input" required placeholder="••••" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
            <button type="submit" class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shadow-sm transition">
              دخول نقطة البيع
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- 3. شاشة الاشتراكات والدفع واستبدال الرمز -->
    <section id="view-payment" class="view-section hidden max-w-4xl mx-auto animate-fade-up">
      <div class="text-center mb-8">
        <h2 class="text-2xl sm:text-3xl font-black mb-2">اختر باقة الاشتراك</h2>
        <p class="text-sm text-slate-500 dark:text-slate-400">فعّل اشتراك مشروعك للوصول الكامل إلى لوحة التحكم ونقاط البيع</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mb-8">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-6 flex flex-col justify-between shadow-sm">
          <div>
            <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">شهري</span>
            <div class="mt-4 mb-2">
              <span class="text-3xl font-black">250</span>
              <span class="text-sm font-bold text-slate-500">ر.س / شهر</span>
            </div>
            <p class="text-xs text-slate-500 dark:text-slate-400 mb-6">إدارة المشاريع، المنيو، المخزون الرئيسي والاستهلاكي، وحسابات الكاشير.</p>
          </div>
          <button type="button" onclick="selectPlanForCheckout('الاشتراك الشهري', 250)" class="w-full py-3 rounded-2xl bg-slate-900 dark:bg-indigo-600 hover:bg-slate-800 dark:hover:bg-indigo-700 text-white font-extrabold text-sm transition">
            اختيار الشهري
          </button>
        </div>

        <div class="bg-white dark:bg-slate-900 border-2 border-indigo-600 rounded-3xl p-6 flex flex-col justify-between shadow-md">
          <div>
            <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-400">سنوي</span>
            <div class="mt-4 mb-2">
              <span class="text-3xl font-black">2,500</span>
              <span class="text-sm font-bold text-slate-500">ر.س / سنة</span>
            </div>
            <p class="text-xs text-slate-500 dark:text-slate-400 mb-6">توفير سنوي مع كافة أدوات التحليل والمبيعات والموظفين.</p>
          </div>
          <button type="button" onclick="selectPlanForCheckout('الاشتراك السنوي', 2500)" class="w-full py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm transition">
            اختيار السنوي
          </button>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-6 flex flex-col justify-between shadow-sm">
          <div>
            <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-amber-50 dark:bg-amber-950/50 text-amber-700 dark:text-amber-400">مدى الحياة</span>
            <div class="mt-4 mb-2">
              <span class="text-3xl font-black">9,999</span>
              <span class="text-sm font-bold text-slate-500">ر.س لمرة واحدة</span>
            </div>
            <p class="text-xs text-slate-500 dark:text-slate-400 mb-6">وصول دائم للمنصة ومشاريعك دون تجديد دوري.</p>
          </div>
          <button type="button" onclick="selectPlanForCheckout('باقة مدى الحياة', 9999)" class="w-full py-3 rounded-2xl bg-slate-900 dark:bg-indigo-600 hover:bg-slate-800 dark:hover:bg-indigo-700 text-white font-extrabold text-sm transition">
            اختيار مدى الحياة
          </button>
        </div>
      </div>

      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-6 mb-8">
        <h3 class="text-sm font-black mb-3">استبدال رمز</h3>
        <div class="flex flex-col sm:flex-row gap-3">
          <input type="text" id="redeem-code-input" placeholder="أدخل الرمز هنا" class="flex-1 px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          <button type="button" onclick="handleRedeemCode()" class="px-6 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm transition">
            تفعيل الرمز
          </button>
        </div>
      </div>

      <div id="checkout-gateway-box" class="hidden bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-6 sm:p-8 shadow-sm animate-fade-up">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-6 border-b border-slate-100 dark:border-slate-800">
          <div>
            <span class="text-xs text-slate-500 dark:text-slate-400">الباقة المختارة:</span>
            <h3 id="checkout-selected-plan-name" class="text-lg font-black"></h3>
          </div>
          <div class="text-left">
            <span class="text-xs text-slate-500 dark:text-slate-400 block">المبلغ المستحق</span>
            <span id="checkout-selected-plan-price" class="text-xl font-black text-indigo-600 dark:text-indigo-400"></span>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6">
          <button type="button" id="pay-method-apple" onclick="selectPaymentMethod('apple')" class="py-3.5 px-4 rounded-2xl border-2 border-slate-900 dark:border-white bg-slate-900 text-white dark:bg-white dark:text-slate-900 font-extrabold text-sm flex items-center justify-center gap-2 transition">
            <span>Apple Pay</span>
          </button>
          <button type="button" id="pay-method-bank" onclick="selectPaymentMethod('bank')" class="py-3.5 px-4 rounded-2xl border-2 border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-200 font-bold text-sm flex items-center justify-center gap-2 transition">
            <span>دفع بنكي / مدى</span>
          </button>
        </div>

        <div id="apple-pay-panel" class="space-y-4">
          <p class="text-xs text-slate-500 dark:text-slate-400">إتمام الدفع الفوري عبر Apple Pay.</p>
          <button type="button" onclick="completePlanPayment('Apple Pay')" class="w-full py-3.5 rounded-2xl bg-slate-900 hover:bg-black text-white font-extrabold text-sm transition">
            تأكيد الدفع عبر Apple Pay
          </button>
        </div>

        <div id="bank-pay-panel" class="hidden space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <input type="text" placeholder="رقم البطاقة البنكية" class="px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input type="text" placeholder="اسم حامل البطاقة" class="px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <button type="button" onclick="completePlanPayment('الدفع البنكي')" class="w-full py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm transition">
            إتمام الدفع البنكي
          </button>
        </div>
      </div>
    </section>

    <!-- 4. لوحة تحكم المالك -->
    <section id="view-owner-dashboard" class="view-section hidden animate-fade-up">
      <div class="flex flex-wrap items-center justify-between gap-4 mb-5">
        <div>
          <h1 id="dashboard-project-title" class="text-2xl sm:text-3xl font-black">لوحة تحكم المشروع</h1>
          <p id="dashboard-plan-status" class="text-xs text-slate-500 dark:text-slate-400 mt-1"></p>
        </div>
        <button type="button" onclick="switchView('cashier-pos')" class="px-4 py-2.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-extrabold transition">
          معاينة واجهة الكاشير
        </button>
      </div>

      <!-- التاريخ الهجري والميلادي واسم الشهر والعداد التنازلي للشهر الجديد -->
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-4 sm:p-5 mb-6 shadow-sm">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4 items-center">
          <div class="space-y-1">
            <p id="dashboard-gregorian-date" class="text-xs sm:text-sm font-extrabold text-slate-800 dark:text-slate-100"></p>
            <p id="dashboard-hijri-date" class="text-xs font-bold text-indigo-600 dark:text-indigo-400"></p>
          </div>

          <div class="text-center lg:border-x border-slate-100 dark:border-slate-800 px-2">
            <span class="text-[11px] font-bold text-slate-500 dark:text-slate-400 block">الشهر الميلادي الحالي</span>
            <span id="dashboard-gregorian-month-name" class="text-base sm:text-lg font-black text-slate-900 dark:text-white"></span>
          </div>

          <div class="flex flex-col items-center lg:items-end">
            <span class="text-[11px] font-bold text-slate-500 dark:text-slate-400 mb-1.5">المتبقي على الشهر الميلادي الجديد</span>
            <div class="grid grid-cols-4 gap-2 text-center" dir="ltr">
              <div class="bg-slate-100 dark:bg-slate-800 rounded-xl px-2.5 py-1.5 min-w-14">
                <span id="cd-days" class="block text-sm font-black text-indigo-600 dark:text-indigo-400">00</span>
                <span class="text-[10px] font-bold text-slate-500">يوم</span>
              </div>
              <div class="bg-slate-100 dark:bg-slate-800 rounded-xl px-2.5 py-1.5 min-w-14">
                <span id="cd-hours" class="block text-sm font-black text-indigo-600 dark:text-indigo-400">00</span>
                <span class="text-[10px] font-bold text-slate-500">ساعة</span>
              </div>
              <div class="bg-slate-100 dark:bg-slate-800 rounded-xl px-2.5 py-1.5 min-w-14">
                <span id="cd-minutes" class="block text-sm font-black text-indigo-600 dark:text-indigo-400">00</span>
                <span class="text-[10px] font-bold text-slate-500">دقيقة</span>
              </div>
              <div class="bg-slate-100 dark:bg-slate-800 rounded-xl px-2.5 py-1.5 min-w-14">
                <span id="cd-seconds" class="block text-sm font-black text-emerald-600 dark:text-emerald-400">00</span>
                <span class="text-[10px] font-bold text-slate-500">ثانية</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- المربعات التفاعلية -->
      <div id="dashboard-boxes-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5"></div>

      <!-- مربع كبير لتكلفة المشروع والمبلغ الذي تم تعويضه -->
      <div id="project-recovery-banner" class="mt-6 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-6 sm:p-8 shadow-sm"></div>
    </section>

    <!-- 5. واجهة الكاشير -->
    <section id="view-cashier-pos" class="view-section hidden animate-fade-up">
      <div class="mb-6 flex flex-wrap items-center justify-between gap-3">
        <div>
          <h1 class="text-2xl sm:text-3xl font-black">نقطة البيع والمشتريات</h1>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">البيع من المنيو مع خصم تلقائي من المخزون الرئيسي (كمية الشهر) والمخزون الاستهلاكي</p>
        </div>
        <div class="px-3.5 py-2 rounded-2xl bg-indigo-50 dark:bg-indigo-950/50 text-indigo-700 dark:text-indigo-300 text-xs font-extrabold">
          مبيعات اليوم: <span id="cashier-today-sales">0 ر.س</span>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div class="lg:col-span-2 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-5 sm:p-6">
          <div class="mb-4">
            <input type="text" id="cashier-search-input" oninput="renderCashierMenuItems()" placeholder="ابحث عن صنف في المنيو..." class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div id="cashier-menu-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5"></div>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-5 sm:p-6 flex flex-col justify-between">
          <div>
            <h2 class="text-lg font-black mb-4 pb-3 border-b border-slate-100 dark:border-slate-800">طلب العميل الحالي</h2>
            <div id="cashier-cart-list" class="space-y-2.5 max-h-80 overflow-y-auto mb-4">
              <p class="text-xs text-slate-400 text-center py-8">لم تتم إضافة منتجات بعد</p>
            </div>
          </div>

          <div class="pt-4 border-t border-slate-100 dark:border-slate-800 space-y-3">
            <div class="flex items-center justify-between text-base font-black">
              <span>الإجمالي</span>
              <span id="cashier-cart-total" class="text-indigo-600 dark:text-indigo-400">0 ر.س</span>
            </div>
            <button type="button" onclick="checkoutCashierOrder()" class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shadow-sm transition">
              إتمام الدفع وخصم المخزون
            </button>
            <button type="button" onclick="clearCashierCart()" class="w-full py-2.5 rounded-2xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 font-bold text-xs transition">
              تفريغ الطلب
            </button>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- نافذة تفاصيل المربعات -->
  <div id="box-detail-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl w-full max-w-2xl max-h-[88vh] overflow-y-auto p-6 shadow-2xl animate-fade-up">
      <div class="flex items-center justify-between pb-4 mb-5 border-b border-slate-100 dark:border-slate-800">
        <h3 id="box-modal-title" class="text-xl font-black"></h3>
        <button type="button" onclick="closeBoxModal()" class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 flex items-center justify-center font-black text-lg hover:bg-slate-200 dark:hover:bg-slate-700">×</button>
      </div>
      <div id="box-modal-body" class="space-y-4 text-sm"></div>
    </div>
  </div>

  <!-- دائرة مساعد AI الثابتة أسفل اليسار -->
  <div id="floating-ai-widget" class="hidden fixed bottom-5 left-5 z-40">
    <div id="ai-chat-popover" class="hidden mb-3 w-80 sm:w-96 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl shadow-2xl overflow-hidden animate-fade-up">
      <div class="bg-indigo-600 text-white px-4 py-3 flex items-center justify-between">
        <span class="font-extrabold text-sm">مساعد أُفق الذكي</span>
        <button type="button" onclick="toggleAiPopover()" class="text-white/80 hover:text-white font-black text-lg leading-none">×</button>
      </div>
      <div id="ai-messages-list" class="p-4 space-y-2.5 max-h-72 overflow-y-auto text-xs"></div>
      <form onsubmit="handleFloatingAiSend(event)" class="p-3 border-t border-slate-100 dark:border-slate-800 flex gap-2">
        <input type="text" id="ai-chat-input" placeholder="اسأل عن الأرباح، المخزون، الهدف..." class="flex-1 px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        <button type="submit" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold">إرسال</button>
      </form>
    </div>

    <button type="button" onclick="toggleAiPopover()" aria-label="مساعد الذكاء الاصطناعي" class="w-14 h-14 rounded-full bg-indigo-600 hover:bg-indigo-700 text-white font-black text-sm shadow-xl flex items-center justify-center border-2 border-white dark:border-slate-800 transition">
      AI
    </button>
  </div>

  <script>
    const STORAGE_KEY = 'ufuq_platform_isolated_v3';

    const SUGGESTED_PROJECTS = [
      { title: 'مقهى مختص', summary: 'تقديم قهوة مختصة ومشروبات يومية وإدارة المخزون والمنيو.', monthlyGoal: 0, initialSales: 0, initialExpenses: 0 },
      { title: 'مطعم برجر', summary: 'إدارة وجبات البرجر والبطاطس والمشروبات مع متابعة المبيعات اليومية.', monthlyGoal: 0, initialSales: 0, initialExpenses: 0 },
      { title: 'متجر عطور', summary: 'بيع العطور والعود والهدايا ومتابعة الجرد والمخزون.', monthlyGoal: 0, initialSales: 0, initialExpenses: 0 },
      { title: 'مغسلة سيارات', summary: 'خدمات غسيل وتلميع السيارات ومتابعة الإيرادات والموظفين.', monthlyGoal: 0, initialSales: 0, initialExpenses: 0 },
      { title: 'مخبز وحلويات', summary: 'إنتاج المخبوزات والحلويات اليومية ومتابعة الطلبات والمخزون.', monthlyGoal: 0, initialSales: 0, initialExpenses: 0 },
      { title: 'متجر إلكتروني', summary: 'إدارة المنتجات والطلبات والمبيعات والأرباح الشهرية.', monthlyGoal: 0, initialSales: 0, initialExpenses: 0 }
    ];

    let appState = {
      theme: 'light',
      registeredOwners: [],
      projectsByOwner: {},
      activeProjectByOwner: {},
      session: null,
      pendingIdea: null,
      cashierCart: []
    };

    let isOwnerRegisterMode = false;
    let selectedCheckoutPlan = { name: 'الاشتراك الشهري', price: 250 };
    let monthCountdownInterval = null;

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const colors = {
        success: 'bg-emerald-600 text-white',
        error: 'bg-rose-600 text-white',
        info: 'bg-slate-900 dark:bg-indigo-600 text-white'
      };
      const el = document.createElement('div');
      el.className = `px-4 py-3 rounded-2xl shadow-lg text-xs sm:text-sm font-extrabold animate-fade-up pointer-events-auto ${colors[type] || colors.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => el.remove(), 260);
      }, 3000);
    }

    function saveAppState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        console.error('فشل حفظ الحالة:', e);
      }
    }

    function normalizeProjectStructure(proj) {
      if (!proj || typeof proj !== 'object') return proj;
      if (!Array.isArray(proj.mainInventory)) proj.mainInventory = [];
      if (!Array.isArray(proj.consumableInventory)) proj.consumableInventory = [];
      if (!Array.isArray(proj.menu)) proj.menu = [];
      if (!Array.isArray(proj.employees)) proj.employees = [];
      if (!Array.isArray(proj.transactions)) proj.transactions = [];
      return proj;
    }

    function loadAppState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          appState = {
            ...appState,
            ...parsed,
            registeredOwners: Array.isArray(parsed.registeredOwners) ? parsed.registeredOwners : [],
            projectsByOwner: (parsed.projectsByOwner && typeof parsed.projectsByOwner === 'object') ? parsed.projectsByOwner : {},
            activeProjectByOwner: (parsed.activeProjectByOwner && typeof parsed.activeProjectByOwner === 'object') ? parsed.activeProjectByOwner : {},
            cashierCart: Array.isArray(parsed.cashierCart) ? parsed.cashierCart : []
          };
          for (const projList of Object.values(appState.projectsByOwner)) {
            if (Array.isArray(projList)) {
              projList.forEach(normalizeProjectStructure);
            }
          }
        }
      } catch (e) {
        console.error('فشل قراءة الحالة:', e);
      }
      applyTheme();
    }

    function applyTheme() {
      const htmlEl = document.documentElement;
      const iconEl = document.getElementById('theme-icon');
      const labelEl = document.getElementById('theme-label');
      if (appState.theme === 'dark') {
        htmlEl.classList.add('dark');
        if (iconEl) iconEl.textContent = '☀️';
        if (labelEl) labelEl.textContent = 'نهاري';
      } else {
        htmlEl.classList.remove('dark');
        if (iconEl) iconEl.textContent = '🌙';
        if (labelEl) labelEl.textContent = 'ليلي';
      }
    }

    function toggleTheme() {
      appState.theme = appState.theme === 'dark' ? 'light' : 'dark';
      applyTheme();
      saveAppState();
    }

    function formatCurrency(num) {
      return Number(num || 0).toLocaleString('ar-SA', { maximumFractionDigits: 2 }) + ' ر.س';
    }

    function formatNumber(num) {
      return Number(num || 0).toLocaleString('ar-SA', { maximumFractionDigits: 2 });
    }

    function getCurrentOwner() {
      if (!appState.session || appState.session.role !== 'owner' || !appState.session.ownerEmail) return null;
      const email = appState.session.ownerEmail.toLowerCase();
      return appState.registeredOwners.find(o => o.email.toLowerCase() === email) || null;
    }

    function getCurrentOwnerEmail() {
      if (!appState.session) return null;
      return (appState.session.ownerEmail || '').toLowerCase() || null;
    }

    function getOwnerProjects(ownerEmail = getCurrentOwnerEmail()) {
      if (!ownerEmail) return [];
      const key = ownerEmail.toLowerCase();
      if (!Array.isArray(appState.projectsByOwner[key])) {
        appState.projectsByOwner[key] = [];
      }
      appState.projectsByOwner[key].forEach(normalizeProjectStructure);
      return appState.projectsByOwner[key];
    }

    // المخزون الرئيسي: يمثل الكمية المستهدفة / المخططة للبيع في هذا الشهر (مثل 1000 كوب قهوة)
    // ولا ينربط بالمبيعات أو الأرباح أو المصروفات؛ بل يرتبط بالمنيو والمخزون الاستهلاكي فقط.
    function createDefaultProject(title, customData = {}) {
      return normalizeProjectStructure({
        id: 'proj_' + Date.now() + '_' + Math.floor(Math.random() * 10000),
        name: title,
        summary: customData.summary || `مشروع ${title} بإدارة متكاملة للمبيعات والمصاريف والمخزون.`,
        projectCost: Number(customData.projectCost || 0),
        recoveredAmount: Number(customData.recoveredAmount || 0),
        monthlyGoal: Number(customData.monthlyGoal || 0),
        sales: Number(customData.initialSales || 0),
        expenses: Number(customData.initialExpenses || 0),
        mainInventory: [],
        consumableInventory: [],
        menu: [],
        employees: [],
        transactions: []
      });
    }

    function getActiveProject() {
      const ownerEmail = getCurrentOwnerEmail();
      if (!ownerEmail) return null;

      if (appState.session && appState.session.role === 'cashier' && appState.session.projectId) {
        const list = getOwnerProjects(ownerEmail);
        return list.find(p => p.id === appState.session.projectId) || list[0] || null;
      }

      const list = getOwnerProjects(ownerEmail);
      if (!list.length) return null;
      const activeId = appState.activeProjectByOwner[ownerEmail];
      return list.find(p => p.id === activeId) || list[0];
    }

    function renderSuggestedProjects() {
      const grid = document.getElementById('suggested-projects-grid');
      if (!grid) return;
      grid.innerHTML = SUGGESTED_PROJECTS.map((item, idx) => `
        <button type="button" onclick="selectSuggestedProject(${idx})" class="p-3 rounded-2xl bg-slate-50 hover:bg-indigo-50 dark:bg-slate-800 dark:hover:bg-indigo-950/50 border border-slate-200 dark:border-slate-700 hover:border-indigo-400 text-right transition">
          <span class="font-extrabold text-xs sm:text-sm block text-slate-800 dark:text-slate-100">${item.title}</span>
          <span class="text-[11px] text-slate-500 dark:text-slate-400 line-clamp-1 mt-0.5">${item.summary}</span>
        </button>
      `).join('');
    }

    function selectSuggestedProject(idx) {
      const item = SUGGESTED_PROJECTS[idx];
      if (!item) return;
      const input = document.getElementById('project-idea-input');
      if (input) input.value = item.title;
      appState.pendingIdea = { ...item };
      updateWelcomeSummary(item.title, item.summary);
      saveAppState();
      showToast(`تم اختيار "${item.title}"`, 'info');
    }

    function updateWelcomeSummary(title, desc) {
      const box = document.getElementById('welcome-selected-summary');
      const titleEl = document.getElementById('welcome-selected-title');
      const descEl = document.getElementById('welcome-selected-desc');
      if (box && titleEl && descEl) {
        box.classList.remove('hidden');
        titleEl.textContent = `المشروع المختار: ${title}`;
        descEl.textContent = desc || '';
      }
    }

    function handleProjectIdeaSubmit(event) {
      event.preventDefault();
      const input = document.getElementById('project-idea-input');
      const title = (input ? input.value : '').trim();
      if (!title) return;

      const matched = SUGGESTED_PROJECTS.find(s => s.title === title);
      appState.pendingIdea = {
        title,
        summary: matched ? matched.summary : `مشروع ${title} بإدارة متكاملة في منصة أُفق.`,
        monthlyGoal: 0,
        initialSales: 0,
        initialExpenses: 0
      };

      const owner = getCurrentOwner();
      if (owner && owner.subscriptionActive) {
        const ownerEmail = owner.email.toLowerCase();
        const newProj = createDefaultProject(title, appState.pendingIdea);
        const projects = getOwnerProjects(ownerEmail);
        projects.push(newProj);
        appState.activeProjectByOwner[ownerEmail] = newProj.id;
        appState.pendingIdea = null;
        saveAppState();
        switchView('owner-dashboard');
        showToast(`تم اعتماد المشروع "${title}" لحسابك`, 'success');
        return;
      }

      updateWelcomeSummary(title, appState.pendingIdea.summary);
      saveAppState();
      setAuthRoleTab('owner');
      switchView('auth');
      showToast('تم اعتماد اسم المشروع، سجل دخولك أو أنشئ حسابك للمتابعة', 'info');
    }

    function handleLogoClick() {
      if (appState.session && appState.session.role === 'cashier') {
        switchView('cashier-pos');
        return;
      }
      const owner = getCurrentOwner();
      if (owner && owner.subscriptionActive) {
        switchView('owner-dashboard');
        return;
      }
      switchView('welcome');
    }

    function handleHeaderAuthClick() {
      const owner = getCurrentOwner();
      if (owner) {
        switchView(owner.subscriptionActive ? 'owner-dashboard' : 'payment');
        return;
      }
      if (appState.session && appState.session.role === 'cashier') {
        switchView('cashier-pos');
        return;
      }
      setAuthRoleTab('owner');
      switchView('auth');
    }

    function setAuthRoleTab(role) {
      const ownerTab = document.getElementById('tab-owner-login');
      const cashierTab = document.getElementById('tab-cashier-login');
      const ownerPanel = document.getElementById('owner-auth-panel');
      const cashierPanel = document.getElementById('cashier-auth-panel');

      if (role === 'owner') {
        ownerTab.className = 'py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-white dark:bg-slate-900 text-indigo-600 dark:text-indigo-400 shadow-sm transition';
        cashierTab.className = 'py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 dark:text-slate-300 transition';
        ownerPanel.classList.remove('hidden');
        cashierPanel.classList.add('hidden');
      } else {
        cashierTab.className = 'py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-white dark:bg-slate-900 text-emerald-600 dark:text-emerald-400 shadow-sm transition';
        ownerTab.className = 'py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 dark:text-slate-300 transition';
        cashierPanel.classList.remove('hidden');
        ownerPanel.classList.add('hidden');
      }
    }

    function toggleOwnerRegisterMode() {
      isOwnerRegisterMode = !isOwnerRegisterMode;
      const titleEl = document.getElementById('auth-title');
      const subEl = document.getElementById('auth-subtitle');
      const nameField = document.getElementById('owner-name-field');
      const submitBtn = document.getElementById('auth-submit-btn');
      const promptEl = document.getElementById('auth-toggle-prompt');
      const toggleBtn = document.getElementById('auth-toggle-btn');

      if (isOwnerRegisterMode) {
        titleEl.textContent = 'إنشاء حساب مالك جديد';
        subEl.textContent = 'سيتم إنشاء مساحة مستقلة خاصة بحسابك ومشاريعك فقط';
        nameField.classList.remove('hidden');
        submitBtn.textContent = 'إنشاء الحساب';
        promptEl.textContent = 'لديك حساب مالك بالفعل؟';
        toggleBtn.textContent = 'تسجيل الدخول';
      } else {
        titleEl.textContent = 'تسجيل دخول المالك';
        subEl.textContent = 'أدخل بريدك الإلكتروني وكلمة المرور للوصول إلى مساحتك المستقلة';
        nameField.classList.add('hidden');
        submitBtn.textContent = 'تسجيل الدخول';
        promptEl.textContent = 'ليس لديك حساب مالك؟';
        toggleBtn.textContent = 'إنشاء حساب جديد';
      }
    }

    function ensureOwnerProjectFromPendingOrDefault(ownerObj) {
      const ownerEmail = ownerObj.email.toLowerCase();
      const projects = getOwnerProjects(ownerEmail);

      if (appState.pendingIdea && appState.pendingIdea.title) {
        const existingByName = projects.find(p => p.name === appState.pendingIdea.title);
        if (existingByName) {
          appState.activeProjectByOwner[ownerEmail] = existingByName.id;
        } else {
          const created = createDefaultProject(appState.pendingIdea.title, appState.pendingIdea);
          projects.push(created);
          appState.activeProjectByOwner[ownerEmail] = created.id;
        }
        appState.pendingIdea = null;
      } else if (!projects.length) {
        const defaultName = (ownerObj.name && ownerObj.name.trim()) ? `مشروع ${ownerObj.name.trim()}` : 'مشروع أُفق';
        const created = createDefaultProject(defaultName);
        projects.push(created);
        appState.activeProjectByOwner[ownerEmail] = created.id;
      } else if (!appState.activeProjectByOwner[ownerEmail]) {
        appState.activeProjectByOwner[ownerEmail] = projects[0].id;
      }
    }

    function handleOwnerAuthSubmit(event) {
      event.preventDefault();
      const nameVal = (document.getElementById('owner-name-input').value || '').trim();
      const emailVal = (document.getElementById('owner-email-input').value || '').trim().toLowerCase();
      const passVal = (document.getElementById('owner-password-input').value || '').trim();

      if (!emailVal || !passVal) {
        showToast('يرجى إدخال البريد الإلكتروني وكلمة المرور', 'error');
        return;
      }

      if (isOwnerRegisterMode) {
        const alreadyExists = appState.registeredOwners.some(o => o.email.toLowerCase() === emailVal);
        if (alreadyExists) {
          showToast('هذا البريد الإلكتروني مسجل مسبقاً، يرجى تسجيل الدخول', 'error');
          return;
        }

        const newOwner = {
          name: nameVal || emailVal.split('@')[0],
          email: emailVal,
          password: passVal,
          subscriptionActive: false,
          planName: null
        };
        appState.registeredOwners.push(newOwner);
        appState.projectsByOwner[emailVal] = [];
        appState.cashierCart = [];
        appState.session = { role: 'owner', ownerEmail: emailVal };

        ensureOwnerProjectFromPendingOrDefault(newOwner);
        saveAppState();
        event.target.reset();
        switchView('payment');
        showToast(`تم إنشاء حساب ${newOwner.name} بمساحة مستقلة`, 'success');
        return;
      }

      const foundOwner = appState.registeredOwners.find(
        o => o.email.toLowerCase() === emailVal && o.password === passVal
      );

      if (!foundOwner) {
        showToast('بيانات الدخول غير صحيحة أو الحساب غير مسجل', 'error');
        return;
      }

      const ownerEmail = foundOwner.email.toLowerCase();
      appState.cashierCart = [];
      appState.session = { role: 'owner', ownerEmail };
      ensureOwnerProjectFromPendingOrDefault(foundOwner);
      saveAppState();
      event.target.reset();

      if (foundOwner.subscriptionActive) {
        switchView('owner-dashboard');
        showToast(`مرحباً بك ${foundOwner.name}`, 'success');
      } else {
        switchView('payment');
        showToast('يرجى إتمام الاشتراك لتفعيل لوحة التحكم', 'info');
      }
    }

    function handleCashierLoginSubmit(event) {
      event.preventDefault();
      const userVal = (document.getElementById('cashier-user-input').value || '').trim().toLowerCase();
      const pinVal = (document.getElementById('cashier-pin-input').value || '').trim();

      let matchedEmployee = null;
      let matchedProject = null;
      let matchedOwnerEmail = null;

      for (const [ownerEmail, projects] of Object.entries(appState.projectsByOwner || {})) {
        for (const proj of (projects || [])) {
          const emp = (proj.employees || []).find(
            e => e.role === 'كاشير' &&
                 (String(e.username || e.name || '').toLowerCase() === userVal) &&
                 String(e.pin || '') === pinVal
          );
          if (emp) {
            matchedEmployee = emp;
            matchedProject = proj;
            matchedOwnerEmail = ownerEmail;
            break;
          }
        }
        if (matchedEmployee) break;
      }

      if (!matchedEmployee || !matchedProject || !matchedOwnerEmail) {
        showToast('بيانات الكاشير غير صحيحة أو الحساب غير مضاف', 'error');
        return;
      }

      appState.cashierCart = [];
      appState.session = {
        role: 'cashier',
        ownerEmail: matchedOwnerEmail,
        projectId: matchedProject.id,
        name: matchedEmployee.name,
        username: matchedEmployee.username || matchedEmployee.name
      };
      saveAppState();
      event.target.reset();
      switchView('cashier-pos');
      showToast(`تم دخول الكاشير: ${matchedEmployee.name}`, 'success');
    }

    function logoutSession() {
      appState.session = null;
      appState.cashierCart = [];
      saveAppState();
      switchView('welcome');
      showToast('تم تسجيل الخروج بنجاح', 'info');
    }

    function selectPlanForCheckout(name, price) {
      selectedCheckoutPlan = { name, price };
      document.getElementById('checkout-selected-plan-name').textContent = name;
      document.getElementById('checkout-selected-plan-price').textContent = formatCurrency(price);
      document.getElementById('checkout-gateway-box').classList.remove('hidden');
      selectPaymentMethod('apple');
    }

    function selectPaymentMethod(method) {
      const appleBtn = document.getElementById('pay-method-apple');
      const bankBtn = document.getElementById('pay-method-bank');
      const applePanel = document.getElementById('apple-pay-panel');
      const bankPanel = document.getElementById('bank-pay-panel');

      if (method === 'apple') {
        appleBtn.className = 'py-3.5 px-4 rounded-2xl border-2 border-slate-900 dark:border-white bg-slate-900 text-white dark:bg-white dark:text-slate-900 font-extrabold text-sm flex items-center justify-center gap-2 transition';
        bankBtn.className = 'py-3.5 px-4 rounded-2xl border-2 border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-200 font-bold text-sm flex items-center justify-center gap-2 transition';
        applePanel.classList.remove('hidden');
        bankPanel.classList.add('hidden');
      } else {
        bankBtn.className = 'py-3.5 px-4 rounded-2xl border-2 border-indigo-600 bg-indigo-600 text-white font-extrabold text-sm flex items-center justify-center gap-2 transition';
        appleBtn.className = 'py-3.5 px-4 rounded-2xl border-2 border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-200 font-bold text-sm flex items-center justify-center gap-2 transition';
        bankPanel.classList.remove('hidden');
        applePanel.classList.add('hidden');
      }
    }

    function activateOwnerSubscription(planLabel) {
      const owner = getCurrentOwner();
      if (!owner) return;
      owner.subscriptionActive = true;
      owner.planName = planLabel;
      ensureOwnerProjectFromPendingOrDefault(owner);
      saveAppState();
      switchView('owner-dashboard');
      showToast(`تم تفعيل ${planLabel} بنجاح`, 'success');
    }

    function completePlanPayment(methodName) {
      activateOwnerSubscription(`${selectedCheckoutPlan.name} (${methodName})`);
    }

    function handleRedeemCode() {
      const input = document.getElementById('redeem-code-input');
      const code = (input ? input.value : '').trim();
      if (!code) {
        showToast('يرجى إدخال الرمز أولاً', 'error');
        return;
      }
      if (code === '1278') {
        const owner = getCurrentOwner();
        if (!owner) {
          setAuthRoleTab('owner');
          switchView('auth');
          showToast('سجل دخولك أولاً لتفعيل الرمز على حسابك', 'info');
          return;
        }
        activateOwnerSubscription('اشتراك مدى الحياة');
        return;
      }
      showToast('الرمز غير صالح', 'error');
    }

    function switchView(viewName) {
      document.querySelectorAll('.view-section').forEach(sec => sec.classList.add('hidden'));
      const target = document.getElementById(`view-${viewName}`);
      if (target) target.classList.remove('hidden');

      updateHeaderAndChrome();

      if (viewName === 'welcome') {
        renderSuggestedProjects();
      } else if (viewName === 'owner-dashboard') {
        renderOwnerDashboard();
      } else if (viewName === 'cashier-pos') {
        renderCashierMenuItems();
        renderCashierCart();
      }
    }

    function updateHeaderAndChrome() {
      const badgeEl = document.getElementById('header-role-badge');
      const authBtn = document.getElementById('header-auth-btn');
      const logoutBtn = document.getElementById('header-logout-btn');
      const switcher = document.getElementById('project-switcher');
      const aiWidget = document.getElementById('floating-ai-widget');

      if (!appState.session) {
        badgeEl.textContent = 'إدارة المشاريع ونقاط البيع';
        authBtn.textContent = 'تسجيل الدخول';
        authBtn.classList.remove('hidden');
        logoutBtn.classList.add('hidden');
        switcher.classList.add('hidden');
        aiWidget.classList.add('hidden');
        return;
      }

      logoutBtn.classList.remove('hidden');

      if (appState.session.role === 'cashier') {
        badgeEl.textContent = `الكاشير: ${appState.session.name}`;
        authBtn.classList.add('hidden');
        switcher.classList.add('hidden');
        aiWidget.classList.add('hidden');
        return;
      }

      const owner = getCurrentOwner();
      badgeEl.textContent = `المالك: ${owner ? owner.name : ''}`;
      authBtn.textContent = owner && owner.subscriptionActive ? 'لوحة التحكم' : 'الاشتراك';
      authBtn.classList.remove('hidden');
      aiWidget.classList.remove('hidden');

      const ownerProjects = getOwnerProjects();
      const activeProj = getActiveProject();
      if (ownerProjects.length > 0 && owner && owner.subscriptionActive && activeProj) {
        switcher.classList.remove('hidden');
        switcher.innerHTML = ownerProjects.map(p =>
          `<option value="${p.id}" ${p.id === activeProj.id ? 'selected' : ''}>${p.name}</option>`
        ).join('');
      } else {
        switcher.classList.add('hidden');
      }
    }

    function switchActiveProject(projectId) {
      const ownerEmail = getCurrentOwnerEmail();
      if (!ownerEmail) return;
      appState.activeProjectByOwner[ownerEmail] = projectId;
      appState.cashierCart = [];
      saveAppState();
      renderOwnerDashboard();
      showToast('تم تبديل المشروع النشط', 'info');
    }

    function renderOwnerDashboard() {
      const proj = getActiveProject();
      const owner = getCurrentOwner();
      if (!proj) return;

      document.getElementById('dashboard-project-title').textContent = proj.name;
      document.getElementById('dashboard-plan-status').textContent =
        `المالك: ${owner ? owner.name : ''} • الباقة: ${owner && owner.planName ? owner.planName : 'مفعّل'} • ${proj.summary}`;

      const sales = Number(proj.sales || 0);
      const expenses = Number(proj.expenses || 0);
      const profits = sales - expenses;
      const goal = Number(proj.monthlyGoal || 0);
      const net = profits;

      const mainInvTotalQty = (proj.mainInventory || []).reduce((sum, item) => sum + Number(item.qty || 0), 0);
      const consumableInvTotalQty = (proj.consumableInventory || []).reduce((sum, item) => sum + Number(item.qty || 0), 0);
      const menuCount = (proj.menu || []).length;
      const employeesCount = (proj.employees || []).length;
      const currentMonthLabel = new Intl.DateTimeFormat('ar-SA', { month: 'long', year: 'numeric' }).format(new Date());

      const cards = [
        { key: 'sales', title: 'المبيعات', value: formatCurrency(sales), desc: 'إجمالي مبيعات المشروع وتفاصيل العمليات', accent: 'text-slate-900 dark:text-white' },
        { key: 'profits', title: 'الأرباح', value: formatCurrency(profits), desc: 'صافي الربح بعد خصم المصروفات', accent: 'text-emerald-600 dark:text-emerald-400' },
        { key: 'expenses', title: 'المصروفات', value: formatCurrency(expenses), desc: 'إدارة وتسجيل مصروفات المشروع', accent: 'text-rose-600 dark:text-rose-400' },
        { key: 'goal', title: 'الهدف الشهري', value: formatCurrency(goal), desc: 'تحديد ومتابعة الهدف الشهري للمشروع', accent: 'text-indigo-600 dark:text-indigo-400' },
        { key: 'net', title: 'الصافي', value: formatCurrency(net), desc: 'الرصيد الصافي الحالي للمشروع', accent: 'text-slate-900 dark:text-white' },
        { key: 'month-profit-extract', title: 'استخراج أرباح الشهر', value: formatCurrency(Math.max(0, profits)), desc: `شهر ${currentMonthLabel} — اضغط لاستخراج الأرباح`, accent: 'text-emerald-600 dark:text-emerald-400' },
        { key: 'main-inventory', title: 'المخزون الرئيسي', value: `${formatNumber(mainInvTotalQty)} وحدة`, desc: 'العدد المستهدف بيعه هذا الشهر (مربوط بالمنيو والاستهلاكي)', accent: 'text-indigo-600 dark:text-indigo-400' },
        { key: 'consumable-inventory', title: 'المخزون الاستهلاكي', value: `${formatNumber(consumableInvTotalQty)} وحدة`, desc: 'المواد الخام والمستلزمات المرتبطة بالمنيو', accent: 'text-amber-600 dark:text-amber-400' },
        { key: 'menu', title: 'المنيو والمنتجات', value: `${menuCount} صنف`, desc: 'ربط أصناف المنيو بالمخزون الرئيسي والمنيو/الاستهلاكي', accent: 'text-slate-900 dark:text-white' },
        { key: 'employees', title: 'الموظفين والكاشير', value: `${employeesCount} موظف`, desc: 'إدارة حسابات الكاشير والموظفين', accent: 'text-slate-900 dark:text-white' },
        { key: 'new-project', title: 'إنشاء مشروع جديد', value: '+ مشروع', desc: 'إضافة مشروع آخر ضمن حسابك', accent: 'text-indigo-600 dark:text-indigo-400' }
      ];

      const grid = document.getElementById('dashboard-boxes-grid');
      grid.innerHTML = cards.map(c => `
        <button type="button" onclick="openBoxModal('${c.key}')" class="bg-white dark:bg-slate-900 hover:border-indigo-500 border border-slate-200 dark:border-slate-800 rounded-3xl p-5 text-right shadow-sm transition flex flex-col justify-between gap-3">
          <div class="flex items-center justify-between gap-2">
            <span class="text-sm font-extrabold text-slate-600 dark:text-slate-300">${c.title}</span>
            <span class="text-xs font-bold text-indigo-600 dark:text-indigo-400">تفاصيل ←</span>
          </div>
          <div class="text-2xl sm:text-3xl font-black ${c.accent}">${c.value}</div>
          <p class="text-xs text-slate-500 dark:text-slate-400">${c.desc}</p>
        </button>
      `).join('');

      renderProjectRecoveryBanner(proj);
      updateDateAndMonthCountdown();
    }

    function renderProjectRecoveryBanner(proj) {
      const banner = document.getElementById('project-recovery-banner');
      if (!banner || !proj) return;

      const projectCost = Number(proj.projectCost || 0);
      const recovered = Number(proj.recoveredAmount || 0);
      const remaining = Math.max(0, projectCost - recovered);
      const percent = projectCost > 0 ? Math.min(100, Math.round((recovered / projectCost) * 100)) : 0;

      banner.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
          <div>
            <span class="text-xs font-extrabold text-indigo-600 dark:text-indigo-400 block mb-1">متابعة رأس المال والاسترداد</span>
            <h2 class="text-xl sm:text-2xl font-black text-slate-900 dark:text-white">تكلفة المشروع والمبلغ الذي تم تعويضه</h2>
          </div>
          <button type="button" onclick="openBoxModal('project-cost-recovery')" class="px-4 py-2.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-extrabold transition">
            تحديث التكلفة والتعويض
          </button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-6">
          <div class="p-4 sm:p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700/70">
            <span class="text-xs font-bold text-slate-500 dark:text-slate-400 block mb-1">تكلفة المشروع</span>
            <span class="text-2xl sm:text-3xl font-black text-slate-900 dark:text-white">${formatCurrency(projectCost)}</span>
          </div>

          <div class="p-4 sm:p-5 rounded-2xl bg-emerald-50 dark:bg-emerald-950/30 border border-emerald-200 dark:border-emerald-800/70">
            <span class="text-xs font-bold text-emerald-700 dark:text-emerald-300 block mb-1">المبلغ الذي تم تعويضه</span>
            <span class="text-2xl sm:text-3xl font-black text-emerald-600 dark:text-emerald-400">${formatCurrency(recovered)}</span>
          </div>

          <div class="p-4 sm:p-5 rounded-2xl bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800/70">
            <span class="text-xs font-bold text-amber-700 dark:text-amber-300 block mb-1">المتبقي للتعويض</span>
            <span class="text-2xl sm:text-3xl font-black text-amber-600 dark:text-amber-400">${formatCurrency(remaining)}</span>
          </div>
        </div>

        <div>
          <div class="flex items-center justify-between text-xs font-extrabold mb-2">
            <span class="text-slate-600 dark:text-slate-300">نسبة تعويض تكلفة المشروع</span>
            <span class="text-indigo-600 dark:text-indigo-400">${percent}%</span>
          </div>
          <div class="w-full h-3.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
            <div class="h-full bg-emerald-500 transition-all duration-300" style="width: ${percent}%"></div>
          </div>
        </div>
      `;
    }

    function openBoxModal(boxKey) {
      const proj = getActiveProject();
      if (!proj) return;

      const modal = document.getElementById('box-detail-modal');
      const titleEl = document.getElementById('box-modal-title');
      const bodyEl = document.getElementById('box-modal-body');

      if (boxKey === 'project-cost-recovery') {
        titleEl.textContent = 'تكلفة المشروع والمبلغ المعوض';
        bodyEl.innerHTML = `
          <form onsubmit="saveProjectCostAndRecovery(event)" class="space-y-4">
            <div>
              <label for="project-cost-input" class="block text-xs font-extrabold mb-1.5">إجمالي تكلفة المشروع (ر.س)</label>
              <input type="number" id="project-cost-input" required min="0" step="1" value="${Number(proj.projectCost || 0)}" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            </div>
            <div>
              <label for="project-recovered-input" class="block text-xs font-extrabold mb-1.5">المبلغ الذي تم تعويضه حتى الآن (ر.س)</label>
              <input type="number" id="project-recovered-input" required min="0" step="1" value="${Number(proj.recoveredAmount || 0)}" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            </div>
            <button type="submit" class="w-full py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-extrabold transition">
              حفظ البيانات
            </button>
          </form>
        `;
      } else if (boxKey === 'month-profit-extract') {
        const now = new Date();
        const monthName = new Intl.DateTimeFormat('ar-SA', { month: 'long' }).format(now);
        const yearNum = now.getFullYear();
        const currentProfit = Math.max(0, Number(proj.sales || 0) - Number(proj.expenses || 0));
        titleEl.textContent = `استخراج أرباح شهر ${monthName} ${yearNum}`;
        bodyEl.innerHTML = `
          <div class="p-4 rounded-2xl bg-emerald-50 dark:bg-emerald-950/30 border border-emerald-200 dark:border-emerald-800 space-y-2">
            <p class="text-xs font-bold text-emerald-700 dark:text-emerald-300">الشهر الميلادي الحالي: ${monthName} ${yearNum}</p>
            <p class="text-2xl font-black text-emerald-600 dark:text-emerald-400">${formatCurrency(currentProfit)}</p>
          </div>
          <button type="button" onclick="confirmExtractMonthProfit('${monthName} ${yearNum}', ${currentProfit})" class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-extrabold transition">
            تأكيد استخراج أرباح الشهر
          </button>
        `;
      } else if (boxKey === 'expenses') {
        titleEl.textContent = 'المصروفات';
        bodyEl.innerHTML = `
          <form onsubmit="addExpenseItem(event)" class="space-y-3">
            <input type="text" id="expense-desc-input" required placeholder="وصف المصروف (مثال: إيجار، فواتير)" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold" />
            <input type="number" id="expense-amount-input" required min="1" step="0.5" placeholder="المبلغ (ر.س)" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            <button type="submit" class="w-full py-3 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-extrabold">إضافة مصروف</button>
          </form>
          <div class="pt-3 border-t border-slate-100 dark:border-slate-800 space-y-2">
            ${(proj.transactions || []).filter(t => t.type === 'expense').map(t => `
              <div class="flex items-center justify-between p-3 rounded-2xl bg-slate-50 dark:bg-slate-800">
                <span class="font-bold text-xs">${t.label}</span>
                <span class="font-black text-rose-600 dark:text-rose-400 text-xs">${formatCurrency(t.amount)}</span>
              </div>
            `).join('') || '<p class="text-xs text-slate-400 text-center py-3">لا توجد مصروفات مسجلة</p>'}
          </div>
        `;
      } else if (boxKey === 'goal') {
        titleEl.textContent = 'الهدف الشهري';
        bodyEl.innerHTML = `
          <form onsubmit="saveMonthlyGoal(event)" class="space-y-4">
            <label for="monthly-goal-input" class="block text-xs font-extrabold">الهدف الشهري (ر.س)</label>
            <input type="number" id="monthly-goal-input" required min="0" step="1" value="${Number(proj.monthlyGoal || 0)}" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            <button type="submit" class="w-full py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-extrabold">حفظ الهدف الشهري</button>
          </form>
        `;
      } else if (boxKey === 'main-inventory') {
        titleEl.textContent = 'المخزون الرئيسي (كمية البيع المستهدفة للشهر)';
        bodyEl.innerHTML = `
          <div class="p-3.5 rounded-2xl bg-indigo-50 dark:bg-indigo-950/30 border border-indigo-200 dark:border-indigo-800 text-xs text-indigo-900 dark:text-indigo-200 leading-relaxed">
            <strong>آلية الربط:</strong> يمثل المخزون الرئيسي العدد المخطط بيعه خلال هذا الشهر (مثل: <strong>1000 كوب قهوة</strong>). لا يؤثر هذا المخزون على المبيعات أو الأرباح أو المصروفات، ويرتبط مباشرة بالمنيو والمخزون الاستهلاكي عند البيع.
          </div>
          <form onsubmit="addMainInventoryItem(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <input type="text" id="main-inv-name-input" required placeholder="الصنف المستهدف (مثال: كوب قهوة)" class="sm:col-span-2 px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold" />
            <input type="number" id="main-inv-qty-input" required min="1" step="1" placeholder="العدد للشهر (مثل 1000)" class="px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            <button type="submit" class="sm:col-span-3 py-2.5 px-4 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-extrabold">إضافة / تحديث كمية الشهر</button>
          </form>
          <div class="pt-3 border-t border-slate-100 dark:border-slate-800 space-y-2">
            ${(proj.mainInventory || []).map(item => `
              <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-2xl bg-slate-50 dark:bg-slate-800">
                <div>
                  <span class="font-extrabold text-xs block">${item.name}</span>
                  <span class="text-[11px] text-slate-500">المخطط للشهر: ${formatNumber(item.monthlyTarget || item.qty)} • المتبقي: ${formatNumber(item.qty)}</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="px-2.5 py-1 rounded-xl text-xs font-black ${Number(item.qty) > 0 ? 'bg-indigo-100 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300' : 'bg-rose-100 text-rose-700'}">
                    المتبقي: ${formatNumber(item.qty)}
                  </span>
                  <button type="button" onclick="deleteMainInventoryItem(${item.id})" class="px-2.5 py-1 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600 text-xs font-bold">حذف</button>
                </div>
              </div>
            `).join('') || '<p class="text-xs text-slate-400 text-center py-3">لم تُضف كميات شهرية في المخزون الرئيسي بعد</p>'}
          </div>
        `;
      } else if (boxKey === 'consumable-inventory') {
        titleEl.textContent = 'المخزون الاستهلاكي (المواد الخام والمستلزمات)';
        bodyEl.innerHTML = `
          <p class="text-xs text-slate-500 dark:text-slate-400">أضف المواد الخام والمستلزمات هنا لربطها بالمنيو بحيث تنقص تلقائياً عند بيع المنتج.</p>
          <form onsubmit="addConsumableInventoryItem(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <input type="text" id="cons-inv-name-input" required placeholder="اسم المادة (مثال: بن قهوة، حليب، سكر)" class="sm:col-span-2 px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold" />
            <input type="number" id="cons-inv-qty-input" required min="0.1" step="0.1" placeholder="الكمية المتوفرة" class="px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            <button type="submit" class="py-2.5 px-4 rounded-2xl bg-amber-600 hover:bg-amber-700 text-white text-sm font-extrabold">إضافة مادة</button>
          </form>
          <div class="pt-3 border-t border-slate-100 dark:border-slate-800 space-y-2">
            ${(proj.consumableInventory || []).map(item => `
              <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-2xl bg-slate-50 dark:bg-slate-800">
                <div>
                  <span class="font-extrabold text-xs block">${item.name}</span>

                </div>
                <div class="flex items-center gap-2">
                  <span class="px-2.5 py-1 rounded-xl text-xs font-black bg-amber-100 dark:bg-amber-950/60 text-amber-800 dark:text-amber-300">
                    الكمية: ${formatNumber(item.qty)}
                  </span>
                  <button type="button" onclick="deleteConsumableInventoryItem(${item.id})" class="px-2.5 py-1 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600 text-xs font-bold">حذف</button>
                </div>
              </div>
            `).join('') || '<p class="text-xs text-slate-400 text-center py-3">المخزون الاستهلاكي فارغ حالياً</p>'}
          </div>
        `;
      } else if (boxKey === 'menu') {
        titleEl.textContent = 'المنيو والمنتجات (مرتبط بالمخزون الرئيسي والاستهلاكي)';
        const consumables = proj.consumableInventory || [];
        const mainStocks = proj.mainInventory || [];
        bodyEl.innerHTML = `
          <form onsubmit="addMenuItem(event)" class="space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <input type="text" id="menu-name-input" required placeholder="اسم الصنف في المنيو (مثال: قهوة سوداء)" class="px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold" />
              <input type="number" id="menu-price-input" required min="0" step="0.5" placeholder="سعر البيع (ر.س)" class="px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            </div>

            <!-- ربط الصنف بالمخزون الرئيسي (كمية الشهر مثل 1000 كوب قهوة) -->
            <div class="p-3.5 rounded-2xl bg-indigo-50/70 dark:bg-indigo-950/25 border border-indigo-200/80 dark:border-indigo-800/60 space-y-2">
              <p class="text-xs font-extrabold text-indigo-900 dark:text-indigo-200">
                ربط بالمخزون الرئيسي (كمية الشهر):
              </p>
              ${mainStocks.length ? `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                  <select id="menu-main-stock-id" class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-xs font-bold">
                    <option value="">— بدون ربط بالمخزون الرئيسي —</option>
                    ${mainStocks.map(ms => `<option value="${ms.id}">${ms.name} (متبقي: ${formatNumber(ms.qty)})</option>`).join('')}
                  </select>
                  <input type="number" id="menu-main-stock-qty" min="1" step="1" value="1" placeholder="عدد الوحدات لكل بيع (مثل 1)" class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-xs font-bold" />
                </div>
              ` : '<p class="text-xs text-slate-500">أضف كمية شهرية في "المخزون الرئيسي" أولاً (مثل 1000 كوب قهوة) لربطها بالمنيو.</p>'}
            </div>

            <!-- ربط الصنف بالمخزون الاستهلاكي -->
            <div class="p-3.5 rounded-2xl bg-amber-50/70 dark:bg-amber-950/20 border border-amber-200/80 dark:border-amber-800/60">
              <p class="text-xs font-extrabold text-amber-900 dark:text-amber-300 mb-2">
                اختر المواد التي ستنقص من المخزون الاستهلاكي عند بيع هذا المنتج:
              </p>
              ${consumables.length ? `
                <div class="space-y-2 max-h-44 overflow-y-auto">
                  ${consumables.map(c => `
                    <div class="flex items-center justify-between gap-2 p-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">
                      <label class="flex items-center gap-2 text-xs font-bold cursor-pointer flex-1">
                        <input type="checkbox" class="cons-link-check rounded text-indigo-600" data-id="${c.id}" />
                        <span>${c.name}</span>
                        <span class="text-[10px] text-slate-400">(متوفر: ${c.qty})</span>
                      </label>
                      <input type="number" min="0.01" step="0.01" placeholder="الكمية" class="cons-link-qty w-24 px-2.5 py-1.5 rounded-lg bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-xs font-bold text-center" data-id="${c.id}" />
                    </div>
                  `).join('')}
                </div>
              ` : '<p class="text-xs text-slate-500">أضف مواد في "المخزون الاستهلاكي" أولاً لربطها بالمنتجات.</p>'}
            </div>

            <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-extrabold">
              حفظ المنتج في المنيو
            </button>
          </form>

          <div class="pt-3 border-t border-slate-100 dark:border-slate-800 space-y-2">
            ${(proj.menu || []).map(item => {
              const linkedMain = mainStocks.find(ms => ms.id === item.mainStockId);
              const mainLinkText = linkedMain ? `المخزون الرئيسي: ${linkedMain.name} (-${item.mainStockQty || 1})` : '';
              const recipeText = (item.recipe || []).map(r => {
                const mat = consumables.find(c => c.id === r.consumableId);
                return mat ? `${mat.name} (-${r.qty})` : '';
              }).filter(Boolean).join(' • ');
              const linkSummary = [mainLinkText, recipeText].filter(Boolean).join(' | ');
              return `
                <div class="flex items-center justify-between p-3 rounded-2xl bg-slate-50 dark:bg-slate-800">
                  <div>
                    <span class="font-extrabold text-xs block">${item.name}</span>
                    ${linkSummary ? `<span class="text-[11px] text-indigo-700 dark:text-indigo-300 block mt-0.5">${linkSummary}</span>` : ''}
                  </div>
                  <div class="flex items-center gap-2">
                    <span class="font-black text-emerald-600 dark:text-emerald-400 text-xs">${formatCurrency(item.price)}</span>
                    <button type="button" onclick="deleteMenuItem(${item.id})" class="px-2 py-1 rounded-lg bg-rose-50 text-rose-600 text-xs font-bold">حذف</button>
                  </div>
                </div>
              `;
            }).join('') || '<p class="text-xs text-slate-400 text-center py-3">لا توجد أصناف في المنيو بعد</p>'}
          </div>
        `;
      } else if (boxKey === 'employees') {
        titleEl.textContent = 'الموظفين وحسابات الكاشير';
        bodyEl.innerHTML = `
          <form onsubmit="addEmployeeAccount(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <input type="text" id="emp-name-input" required placeholder="اسم الموظف" class="px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold" />
            <input type="text" id="emp-user-input" required placeholder="اسم مستخدم الكاشير" class="px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold" />
            <input type="text" id="emp-pin-input" required placeholder="رمز / كلمة مرور" class="px-4 py-2.5 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold" />
            <button type="submit" class="sm:col-span-3 py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-extrabold">إضافة حساب كاشير</button>
          </form>
          <div class="pt-3 border-t border-slate-100 dark:border-slate-800 space-y-2">
            ${(proj.employees || []).map(emp => `
              <div class="flex items-center justify-between p-3 rounded-2xl bg-slate-50 dark:bg-slate-800">
                <div>
                  <span class="font-extrabold text-xs block">${emp.name}</span>
                  <span class="text-[11px] text-slate-500">المستخدم: ${emp.username}</span>
                </div>
                <span class="text-xs font-bold text-indigo-600 dark:text-indigo-400">${emp.role}</span>
              </div>
            `).join('') || '<p class="text-xs text-slate-400 text-center py-3">لم تتم إضافة موظفين بعد</p>'}
          </div>
        `;
      } else if (boxKey === 'new-project') {
        titleEl.textContent = 'إنشاء مشروع جديد';
        bodyEl.innerHTML = `
          <form onsubmit="createProjectFromDashboard(event)" class="space-y-4">
            <div>
              <label for="new-proj-name-input" class="block text-xs font-extrabold mb-1.5">اسم المشروع الجديد</label>
              <input type="text" id="new-proj-name-input" required placeholder="مثال: فرع ثانٍ أو متجر جديد" class="w-full px-4 py-3 rounded-2xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-semibold" />
            </div>
            <button type="submit" class="w-full py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-extrabold">إنشاء واعتماد المشروع</button>
          </form>
        `;
      } else {
        const labels = { sales: 'سجل المبيعات', profits: 'تفاصيل الأرباح', net: 'الصافي العام' };
        titleEl.textContent = labels[boxKey] || 'التفاصيل';
        bodyEl.innerHTML = `
          <div class="grid grid-cols-2 gap-3">
            <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800">
              <span class="text-xs text-slate-500 block">إجمالي المبيعات</span>
              <span class="text-lg font-black">${formatCurrency(proj.sales)}</span>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800">
              <span class="text-xs text-slate-500 block">الصافي الحالي</span>
              <span class="text-lg font-black text-emerald-600 dark:text-emerald-400">${formatCurrency(Number(proj.sales || 0) - Number(proj.expenses || 0))}</span>
            </div>
          </div>
          <div class="space-y-2 max-h-60 overflow-y-auto">
            ${(proj.transactions || []).map(t => `
              <div class="flex items-center justify-between p-3 rounded-2xl bg-slate-50 dark:bg-slate-800 text-xs">
                <span class="font-bold">${t.label}</span>
                <span class="font-black ${t.type === 'sale' ? 'text-emerald-600 dark:text-emerald-400' : 'text-rose-600 dark:text-rose-400'}">${formatCurrency(t.amount)}</span>
              </div>
            `).join('') || '<p class="text-xs text-slate-400 text-center py-4">لا توجد عمليات بعد</p>'}
          </div>
        `;
      }

      modal.classList.remove('hidden');
    }

    function confirmExtractMonthProfit(monthLabel, amount) {
      showToast(`تم استخراج أرباح شهر ${monthLabel}: ${formatCurrency(amount)}`, 'success');
      closeBoxModal();
    }

    function saveProjectCostAndRecovery(event) {
      event.preventDefault();
      const proj = getActiveProject();
      if (!proj) return;
      proj.projectCost = Math.max(0, Number(document.getElementById('project-cost-input').value) || 0);
      proj.recoveredAmount = Math.max(0, Number(document.getElementById('project-recovered-input').value) || 0);
      saveAppState();
      renderOwnerDashboard();
      closeBoxModal();
      showToast('تم تحديث تكلفة المشروع والمبلغ المعوض', 'success');
    }

    function addExpenseItem(event) {
      event.preventDefault();
      const proj = getActiveProject();
      if (!proj) return;
      const label = document.getElementById('expense-desc-input').value.trim();
      const amount = Math.max(0, Number(document.getElementById('expense-amount-input').value) || 0);
      if (!label || amount <= 0) return;
      proj.expenses = Number(proj.expenses || 0) + amount;
      proj.transactions.unshift({ id: Date.now(), type: 'expense', label, amount });
      saveAppState();
      renderOwnerDashboard();
      openBoxModal('expenses');
      showToast('تم تسجيل المصروف', 'success');
    }

    function saveMonthlyGoal(event) {
      event.preventDefault();
      const proj = getActiveProject();
      if (!proj) return;
      proj.monthlyGoal = Math.max(0, Number(document.getElementById('monthly-goal-input').value) || 0);
      saveAppState();
      renderOwnerDashboard();
      closeBoxModal();
      showToast('تم حفظ الهدف الشهري', 'success');
    }

    // المخزون الرئيسي: كمية البيع المستهدفة للشهر (مثل 1000 كوب قهوة) — لا يرتبط بالمبيعات أو الأرباح أو المصروفات
    function addMainInventoryItem(event) {
      event.preventDefault();
      const proj = getActiveProject();
      if (!proj) return;
      const name = document.getElementById('main-inv-name-input').value.trim();
      const qty = Math.max(1, Number(document.getElementById('main-inv-qty-input').value) || 1);
      if (!name) return;

      const existing = (proj.mainInventory || []).find(i => i.name.toLowerCase() === name.toLowerCase());
      if (existing) {
        existing.monthlyTarget = qty;
        existing.qty = qty;
      } else {
        proj.mainInventory.push({
          id: Date.now(),
          name,
          monthlyTarget: qty,
          qty
        });
      }

      saveAppState();
      renderOwnerDashboard();
      openBoxModal('main-inventory');
      showToast(`تم تحديد كمية الشهر في المخزون الرئيسي (${formatNumber(qty)}) دون ربطها بالأرباح`, 'success');
    }

    function deleteMainInventoryItem(itemId) {
      const proj = getActiveProject();
      if (!proj) return;
      proj.mainInventory = (proj.mainInventory || []).filter(i => i.id !== itemId);
      saveAppState();
      renderOwnerDashboard();
      openBoxModal('main-inventory');
    }

    function addConsumableInventoryItem(event) {
      event.preventDefault();
      const proj = getActiveProject();
      if (!proj) return;
      const name = document.getElementById('cons-inv-name-input').value.trim();
      const qty = Math.max(0.1, Number(document.getElementById('cons-inv-qty-input').value) || 1);
      if (!name) return;

      proj.consumableInventory.push({ id: Date.now(), name, qty });
      saveAppState();
      renderOwnerDashboard();
      openBoxModal('consumable-inventory');
      showToast('تمت إضافة المادة للمخزون الاستهلاكي', 'success');
    }

    function deleteConsumableInventoryItem(itemId) {
      const proj = getActiveProject();
      if (!proj) return;
      proj.consumableInventory = (proj.consumableInventory || []).filter(i => i.id !== itemId);
      saveAppState();
      renderOwnerDashboard();
      openBoxModal('consumable-inventory');
    }

    function addMenuItem(event) {
      event.preventDefault();
      const proj = getActiveProject();
      if (!proj) return;
      const name = document.getElementById('menu-name-input').value.trim();
      const price = Math.max(0, Number(document.getElementById('menu-price-input').value) || 0);
      if (!name) return;

      const mainSel = document.getElementById('menu-main-stock-id');
      const mainQtyInput = document.getElementById('menu-main-stock-qty');
      const mainStockId = (mainSel && mainSel.value) ? Number(mainSel.value) : null;
      const mainStockQty = mainStockId ? Math.max(1, Number(mainQtyInput && mainQtyInput.value) || 1) : 0;

      const recipe = [];
      const checks = document.querySelectorAll('.cons-link-check');
      for (const chk of checks) {
        if (chk.checked) {
          const consId = Number(chk.getAttribute('data-id'));
          const qtyInput = document.querySelector(`.cons-link-qty[data-id="${consId}"]`);
          const qty = Number(qtyInput ? qtyInput.value : 0) || 0;
          if (qty <= 0) {
            showToast('يرجى تحديد الكمية للمادة المختارة من المخزون الاستهلاكي', 'error');
            return;
          }
          recipe.push({ consumableId: consId, qty });
        }
      }

      proj.menu.push({
        id: Date.now(),
        name,
        price,
        mainStockId,
        mainStockQty,
        recipe
      });
      saveAppState();
      renderOwnerDashboard();
      openBoxModal('menu');
      showToast('تمت إضافة المنتج وربطه بالمخزون', 'success');
    }

    function deleteMenuItem(itemId) {
      const proj = getActiveProject();
      if (!proj) return;
      proj.menu = (proj.menu || []).filter(i => i.id !== itemId);
      saveAppState();
      renderOwnerDashboard();
      openBoxModal('menu');
    }

    function addEmployeeAccount(event) {
      event.preventDefault();
      const proj = getActiveProject();
      if (!proj) return;
      const name = document.getElementById('emp-name-input').value.trim();
      const username = document.getElementById('emp-user-input').value.trim();
      const pin = document.getElementById('emp-pin-input').value.trim();
      if (!name || !username || !pin) return;
      proj.employees.push({ id: Date.now(), name, username, pin, role: 'كاشير' });
      saveAppState();
      renderOwnerDashboard();
      openBoxModal('employees');
      showToast('تمت إضافة حساب الكاشير', 'success');
    }

    function createProjectFromDashboard(event) {
      event.preventDefault();
      const ownerEmail = getCurrentOwnerEmail();
      if (!ownerEmail) return;
      const name = document.getElementById('new-proj-name-input').value.trim();
      if (!name) return;
      const created = createDefaultProject(name);
      const projects = getOwnerProjects(ownerEmail);
      projects.push(created);
      appState.activeProjectByOwner[ownerEmail] = created.id;
      saveAppState();
      updateHeaderAndChrome();
      renderOwnerDashboard();
      closeBoxModal();
      showToast(`تم إنشاء مشروع "${name}"`, 'success');
    }

    function renderCashierMenuItems() {
      const proj = getActiveProject();
      const grid = document.getElementById('cashier-menu-grid');
      const todaySalesEl = document.getElementById('cashier-today-sales');
      if (!grid) return;

      if (todaySalesEl) {
        todaySalesEl.textContent = formatCurrency(proj ? proj.sales : 0);
      }

      if (!proj) {
        grid.innerHTML = '<p class="col-span-full text-xs text-slate-400 text-center py-10">لا يوجد مشروع نشط</p>';
        return;
      }

      const q = ((document.getElementById('cashier-search-input') || {}).value || '').trim().toLowerCase();
      const menuItems = (proj.menu || []).filter(m => !q || m.name.toLowerCase().includes(q));

      if (!menuItems.length) {
        grid.innerHTML = '<p class="col-span-full text-xs text-slate-400 text-center py-10">لا توجد أصناف في المنيو حالياً</p>';
        return;
      }

      grid.innerHTML = menuItems.map(item => {
        const linkedMain = item.mainStockId ? (proj.mainInventory || []).find(s => s.id === item.mainStockId) : null;
        const mainInfo = linkedMain ? `مخزون رئيسي: ${formatNumber(linkedMain.qty)} متبقي` : '';
        const consInfo = (item.recipe && item.recipe.length) ? 'مرتبط بالاستهلاكي' : '';
        const meta = [mainInfo, consInfo].filter(Boolean).join(' • ') || 'منيو';

        return `
          <button type="button" onclick="addItemToCashierCart(${item.id})" class="p-4 rounded-2xl bg-slate-50 hover:bg-indigo-50 dark:bg-slate-800 dark:hover:bg-indigo-950/40 border border-slate-200 dark:border-slate-700 text-right transition flex items-center justify-between gap-2">
            <div>
              <span class="font-extrabold text-sm block">${item.name}</span>
              <span class="text-[11px] text-slate-500 dark:text-slate-400">${meta}</span>
            </div>
            <span class="font-black text-sm text-indigo-600 dark:text-indigo-400">${formatCurrency(item.price)}</span>
          </button>
        `;
      }).join('');
    }

    function addItemToCashierCart(menuItemId) {
      const proj = getActiveProject();
      if (!proj) return;
      const menuItem = (proj.menu || []).find(m => m.id === menuItemId);
      if (!menuItem) return;

      const existing = appState.cashierCart.find(c => c.id === menuItemId);
      const nextQty = (existing ? existing.qty : 0) + 1;

      if (menuItem.mainStockId) {
        const mainItem = (proj.mainInventory || []).find(s => s.id === menuItem.mainStockId);
        const neededMain = Number(menuItem.mainStockQty || 1) * nextQty;
        if (!mainItem || Number(mainItem.qty || 0) < neededMain) {
          showToast(`الكمية المتبقية في المخزون الرئيسي (${mainItem ? mainItem.name : ''}) غير كافية`, 'error');
          return;
        }
      }

      for (const req of (menuItem.recipe || [])) {
        const mat = (proj.consumableInventory || []).find(c => c.id === req.consumableId);
        const neededTotal = Number(req.qty || 0) * nextQty;
        if (!mat || Number(mat.qty || 0) < neededTotal) {
          showToast(`كمية "${mat ? mat.name : 'المادة'}" في المخزون الاستهلاكي غير كافية`, 'error');
          return;
        }
      }

      if (existing) {
        existing.qty += 1;
      } else {
        appState.cashierCart.push({
          id: menuItem.id,
          name: menuItem.name,
          price: Number(menuItem.price || 0),
          qty: 1
        });
      }

      saveAppState();
      renderCashierCart();
    }

    function renderCashierCart() {
      const listEl = document.getElementById('cashier-cart-list');
      const totalEl = document.getElementById('cashier-cart-total');
      if (!listEl || !totalEl) return;

      if (!appState.cashierCart.length) {
        listEl.innerHTML = '<p class="text-xs text-slate-400 text-center py-8">لم تتم إضافة منتجات بعد</p>';
        totalEl.textContent = formatCurrency(0);
        return;
      }

      const total = appState.cashierCart.reduce((sum, item) => sum + (Number(item.price || 0) * Number(item.qty || 1)), 0);
      listEl.innerHTML = appState.cashierCart.map(item => `
        <div class="flex items-center justify-between p-3 rounded-2xl bg-slate-50 dark:bg-slate-800 text-xs">
          <div>
            <span class="font-extrabold block">${item.name}</span>
            <span class="text-slate-500">الكمية: ${item.qty}</span>
          </div>
          <span class="font-black text-indigo-600 dark:text-indigo-400">${formatCurrency(item.price * item.qty)}</span>
        </div>
      `).join('');
      totalEl.textContent = formatCurrency(total);
    }

    function clearCashierCart() {
      appState.cashierCart = [];
      saveAppState();
      renderCashierCart();
    }

    function checkoutCashierOrder() {
      const proj = getActiveProject();
      if (!proj) return;
      if (!appState.cashierCart.length) {
        showToast('السلة فارغة', 'error');
        return;
      }

      for (const cartItem of appState.cashierCart) {
        const menuItem = (proj.menu || []).find(m => m.id === cartItem.id);
        if (!menuItem) continue;

        if (menuItem.mainStockId) {
          const mainItem = (proj.mainInventory || []).find(s => s.id === menuItem.mainStockId);
          if (mainItem) {
            const deductMain = Number(menuItem.mainStockQty || 1) * Number(cartItem.qty || 1);
            mainItem.qty = Math.max(0, Number(mainItem.qty || 0) - deductMain);
          }
        }

        if (Array.isArray(menuItem.recipe)) {
          for (const req of menuItem.recipe) {
            const mat = (proj.consumableInventory || []).find(c => c.id === req.consumableId);
            if (mat) {
              const deductCons = Number(req.qty || 0) * Number(cartItem.qty || 1);
              mat.qty = Math.max(0, Number((Number(mat.qty || 0) - deductCons).toFixed(2)));
            }
          }
        }
      }

      const total = appState.cashierCart.reduce((sum, item) => sum + (Number(item.price || 0) * Number(item.qty || 1)), 0);
      const summaryLabel = appState.cashierCart.map(i => `${i.name} ×${i.qty}`).join('، ');
      proj.sales = Number(proj.sales || 0) + total;
      proj.transactions.unshift({ id: Date.now(), type: 'sale', label: `بيع كاشير: ${summaryLabel}`, amount: total });
      appState.cashierCart = [];
      saveAppState();
      renderCashierCart();
      renderCashierMenuItems();
      showToast(`تم إتمام البيع (${formatCurrency(total)}) وخصم المخزون المرتبط`, 'success');
    }

    function toggleAiPopover() {
      const pop = document.getElementById('ai-chat-popover');
      if (!pop) return;
      pop.classList.toggle('hidden');
      const list = document.getElementById('ai-messages-list');
      if (list && !list.children.length) {
        list.innerHTML = '<div class="p-3 rounded-2xl bg-indigo-50 dark:bg-indigo-950/40 text-indigo-900 dark:text-indigo-200 font-semibold">أهلاً بك في مساعد أُفق الذكي. اسألني عن مبيعاتك أو أرباحك أو المخزون الرئيسي والاستهلاكي.</div>';
      }
    }

    function handleFloatingAiSend(event) {
      event.preventDefault();
      const input = document.getElementById('ai-chat-input');
      const list = document.getElementById('ai-messages-list');
      const q = (input ? input.value : '').trim();
      if (!q || !list) return;

      const proj = getActiveProject();
      const sales = Number(proj && proj.sales || 0);
      const expenses = Number(proj && proj.expenses || 0);
      const profit = sales - expenses;
      const mainCount = (proj && proj.mainInventory || []).reduce((s, i) => s + Number(i.qty || 0), 0);
      const consCount = (proj && proj.consumableInventory || []).reduce((s, i) => s + Number(i.qty || 0), 0);

      list.innerHTML += `<div class="p-2.5 rounded-2xl bg-slate-100 dark:bg-slate-800 font-bold text-right">${q}</div>`;
      list.innerHTML += `<div class="p-2.5 rounded-2xl bg-indigo-50 dark:bg-indigo-950/40 text-indigo-900 dark:text-indigo-200 font-semibold text-right">المبيعات: ${formatCurrency(sales)}، المصروفات: ${formatCurrency(expenses)}، الصافي: ${formatCurrency(profit)} • المخزون الرئيسي (كمية الشهر): ${formatNumber(mainCount)} وحدة، المخزون الاستهلاكي: ${formatNumber(consCount)} وحدة.</div>`;
      input.value = '';
      list.scrollTop = list.scrollHeight;
    }

    function updateDateAndMonthCountdown() {
      const now = new Date();
      const gregDateEl = document.getElementById('dashboard-gregorian-date');
      const hijriDateEl = document.getElementById('dashboard-hijri-date');
      const monthNameEl = document.getElementById('dashboard-gregorian-month-name');

      if (gregDateEl) {
        gregDateEl.textContent = 'الميلادي: ' + new Intl.DateTimeFormat('ar-SA', {
          weekday: 'long',
          year: 'numeric',
          month: 'long',
          day: 'numeric',
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit'
        }).format(now);
      }

      if (hijriDateEl) {
        hijriDateEl.textContent = 'الهجري: ' + new Intl.DateTimeFormat('ar-SA-u-ca-islamic', {
          weekday: 'long',
          year: 'numeric',
          month: 'long',
          day: 'numeric',
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit'
        }).format(now);
      }

      if (monthNameEl) {
        monthNameEl.textContent = new Intl.DateTimeFormat('ar-SA', { month: 'long' }).format(now);
      }

      const nextMonthStart = new Date(now.getFullYear(), now.getMonth() + 1, 1, 0, 0, 0);
      const diffMs = Math.max(0, nextMonthStart.getTime() - now.getTime());
      const totalSeconds = Math.floor(diffMs / 1000);
      const days = Math.floor(totalSeconds / 86400);
      const hours = Math.floor((totalSeconds % 86400) / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;

      const dEl = document.getElementById('cd-days');
      const hEl = document.getElementById('cd-hours');
      const mEl = document.getElementById('cd-minutes');
      const sEl = document.getElementById('cd-seconds');

      if (dEl) dEl.textContent = String(days).padStart(2, '0');
      if (hEl) hEl.textContent = String(hours).padStart(2, '0');
      if (mEl) mEl.textContent = String(minutes).padStart(2, '0');
      if (sEl) sEl.textContent = String(seconds).padStart(2, '0');
    }

    function closeBoxModal() {
      const modal = document.getElementById('box-detail-modal');
      if (modal) modal.classList.add('hidden');
    }

    window.addEventListener('DOMContentLoaded', () => {
      try {
        loadAppState();
        renderSuggestedProjects();
        updateHeaderAndChrome();
        updateDateAndMonthCountdown();
        if (monthCountdownInterval) clearInterval(monthCountdownInterval);
        monthCountdownInterval = setInterval(updateDateAndMonthCountdown, 1000);

        if (appState.session) {
          if (appState.session.role === 'cashier') {
            switchView('cashier-pos');
          } else {
            const owner = getCurrentOwner();
            if (owner) {
              switchView(owner.subscriptionActive ? 'owner-dashboard' : 'payment');
            }
          }
        }
      } catch (e) {
        console.error('خطأ أثناء تشغيل التطبيق:', e);
      }
    });
  </script>
</body>
</html>
