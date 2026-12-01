# naronaru.github.io[soel_web.html](https://github.com/user-attachments/files/35667862/soel_web.html)
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>レンカチ | 株式会社SOELの香り選べる自販機型ハンカチレンタル</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Inter"', '"Noto Sans JP"', 'sans-serif'],
          },
          colors: {
            teal: {
              50: '#F0FDFA',
              100: '#CCFBF1',
              200: '#99F6E4',
              500: '#14B8A6',
              600: '#0D9488',
              700: '#0F766E',
              800: '#115E59',
              900: '#134E4A',
            },
            navy: {
              800: '#1E293B',
              900: '#0F172A',
              950: '#020617',
            }
          }
        }
      }
    }
  </script>
  <style>
    @keyframes scanLine {
      0% { top: 10%; opacity: 0.45; }
      50% { top: 85%; opacity: 1; }
      100% { top: 10%; opacity: 0.45; }
    }
    .animate-scan {
      animation: scanLine 2.1s ease-in-out infinite;
    }
    @keyframes popIn {
      0% { transform: translateY(10px) scale(0.97); opacity: 0; }
      100% { transform: translateY(0) scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popIn 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-runnable-track {
      height: 8px;
      border-radius: 999px;
      background: #E2E8F0;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      margin-top: -6px;
      background-color: #0D9488;
      height: 20px;
      width: 20px;
      border-radius: 50%;
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.25);
    }
  </style>
</head>
<body class="bg-slate-50 text-navy-900 antialiased selection:bg-teal-100 selection:text-teal-900">

  <!-- ===================================================================== -->
  <!-- 最上部固定バー：モード切替（紹介LP ⇔ スマホアプリ）＋ 会員メニュー        -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-2">
      <!-- ブランドロゴ：レンカチ（株式会社SOEL） -->
      <div class="flex items-center gap-2.5 shrink-0 cursor-pointer" onclick="switchGlobalMode('web')">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-teal-600 to-navy-900 text-white flex items-center justify-center shadow-sm">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6a2 2 0 012-2h12a2 2 0 012 2v12a2 2 0 01-2 2H6a2 2 0 01-2-2V6z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 10h16M10 4v16" stroke-dasharray="2.5 2.5" />
          </svg>
        </div>
        <div>
          <span class="font-extrabold text-lg tracking-tight text-navy-900 block leading-none">レンカチ</span>
          <span class="text-slate-500 font-semibold block mt-0.5 text-xs">運営：株式会社SOEL</span>
        </div>
      </div>

      <!-- モード切替スイッチ -->
      <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200/90">
        <button id="btn-mode-web" onclick="switchGlobalMode('web')"
          class="flex items-center gap-1.5 px-2.5 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-teal-700 shadow-xs">
          <span>🌐</span>
          <span>サービス紹介サイト（LP）</span>
        </button>
        <button id="btn-mode-app" onclick="switchGlobalMode('app')"
          class="flex items-center gap-1.5 px-2.5 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-navy-900">
          <span>📱</span>
          <span>スマホアプリ体験</span>
        </button>
      </div>

      <!-- 会員認証エリア -->
      <div id="global-auth-area" class="flex items-center gap-2 shrink-0">
        <!-- JSで描画 -->
      </div>
    </div>
  </header>

  <!-- トースト通知エリア -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-[100] flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- ===================================================================== -->
  <!-- 会員登録 / ログイン モーダル                                            -->
  <!-- ===================================================================== -->
  <div id="auth-modal" class="hidden fixed inset-0 z-[90] bg-navy-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl border border-slate-200 animate-pop space-y-5 max-h-[92vh] overflow-y-auto no-scrollbar">
      <div class="flex items-center justify-between">
        <div>
          <span class="text-xs font-bold text-teal-600">株式会社SOEL 公式サービス</span>
          <h3 id="auth-modal-title" class="text-xl font-extrabold text-navy-900 mt-0.5">レンカチ 新規会員登録</h3>
        </div>
        <button onclick="closeAuthModal()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600 font-bold">✕</button>
      </div>

      <!-- タブ切替 -->
      <div class="grid grid-cols-2 bg-slate-100 p-1 rounded-xl">
        <button id="auth-tab-register" onclick="switchAuthTab('register')"
          class="py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-teal-700 shadow-xs transition">
          新規会員登録
        </button>
        <button id="auth-tab-login" onclick="switchAuthTab('login')"
          class="py-2 rounded-lg text-xs sm:text-sm font-bold text-slate-600 hover:text-navy-900 transition">
          ログイン
        </button>
      </div>

      <!-- 新規会員登録フォーム -->
      <form id="form-register" onsubmit="handleRegisterSubmit(event)" class="space-y-3.5">
        <div>
          <label class="text-xs font-bold text-slate-700 block mb-1">お名前</label>
          <input type="text" id="reg-name" required placeholder="例：中野 太郎"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500">
        </div>
        <div>
          <label class="text-xs font-bold text-slate-700 block mb-1">メールアドレス</label>
          <input type="email" id="reg-email" required placeholder="nakano@example.com"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500">
        </div>
        <div>
          <label class="text-xs font-bold text-slate-700 block mb-1">パスワード（6文字以上）</label>
          <input type="password" id="reg-password" required minlength="6" placeholder="••••••••"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500">
        </div>
        <div>
          <label class="text-xs font-bold text-slate-700 block mb-1">初期利用プラン選択</label>
          <select id="reg-plan" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-teal-500">
            <option value="sub">サブスク年額前払い（月550円×12ヶ月＝6,600円）</option>
            <option value="payg">都度利用（基礎200円＋紛失補償1,000円＝1,200円前払い）</option>
          </select>
        </div>
        <div>
          <label class="text-xs font-bold text-slate-700 block mb-1">お気に入りの香り</label>
          <select id="reg-scent" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white focus:outline-none focus:ring-2 focus:ring-teal-500">
            <option value="soap">🫧 フレッシュ・ソープ（清潔感のある石けんの香り）</option>
            <option value="citrus">🍋 シトラス・ブリーズ（気分リフレッシュする柑橘の香り）</option>
            <option value="hinoki">🌲 ヒノキ＆ウッディ（心を落ち着かせる森の香り）</option>
            <option value="linen">🤍 ホワイト・リネン（洗い立ての柔らかな香り）</option>
            <option value="unscented">💧 無香料・ピュア（香りなし・食事前やビジネス・試験向け）</option>
          </select>
        </div>
        <button type="submit"
          class="w-full py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm shadow-md transition">
          会員登録してレンカチを始める
        </button>
      </form>

      <!-- ログインフォーム -->
      <form id="form-login" onsubmit="handleLoginSubmit(event)" class="hidden space-y-3.5">
        <div>
          <label class="text-xs font-bold text-slate-700 block mb-1">メールアドレス</label>
          <input type="email" id="login-email" required placeholder="nakano@example.com"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500">
        </div>
        <div>
          <label class="text-xs font-bold text-slate-700 block mb-1">パスワード</label>
          <input type="password" id="login-password" required placeholder="••••••••"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500">
        </div>
        <button type="submit"
          class="w-full py-3 rounded-xl bg-navy-900 hover:bg-navy-800 text-white font-bold text-sm shadow-md transition">
          ログインする
        </button>
      </form>

      <!-- ワンクリックデモログイン -->
      <div class="pt-3 border-t border-slate-200 text-center space-y-2">
        <p class="text-xs text-slate-500">テスト用に1クリックで会員体験できます：</p>
        <button type="button" onclick="quickDemoLogin()"
          class="w-full py-2.5 px-4 rounded-xl bg-teal-50 hover:bg-teal-100 text-teal-900 text-xs font-extrabold border border-teal-200 transition">
          ⚡ デモ会員で即ログイン（SOEL 太郎 / サブスク会員）
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 1. サービス紹介Webサイト（LP）                                          -->
  <!-- ===================================================================== -->
  <main id="view-web" class="block">
    <!-- ヒーローセクション -->
    <section class="relative overflow-hidden bg-gradient-to-br from-white via-teal-50/40 to-slate-100 pt-12 pb-20 lg:pt-20 lg:pb-28 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <!-- 左カラム：キャッチコピー＆CTA -->
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-navy-900 text-white text-xs font-bold shadow-xs">
              <span class="w-2 h-2 rounded-full bg-teal-400 animate-pulse"></span>
              <span>株式会社SOEL 運営｜香り選べる自販機型ハンカチレンタル</span>
            </div>
            <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-navy-900 tracking-tight leading-[1.2]">
              ハンカチを忘れても、<br>
              <span class="text-teal-600">好みの香りの1枚</span>を<br>
              自販機QRでサッとレンタル。
            </h1>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl">
              「レンカチ」は、駅・商業施設・キャンパスに設置された専用自販機にスマホQRをかざすだけで、専門クリーニング＆天然アロマ仕上げの清潔なハンカチを借りられる新しいシェアリングサービスです。
            </p>
            <div class="flex flex-col sm:flex-row gap-3.5 pt-2">
              <button onclick="openAuthModal('register')"
                class="px-6 py-3.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-base shadow-md hover:shadow-lg transition flex items-center justify-center gap-2">
                <span>無料会員登録して始める</span>
                <span>→</span>
              </button>
              <button onclick="switchGlobalMode('app')"
                class="px-6 py-3.5 rounded-xl bg-navy-900 hover:bg-navy-800 text-white font-bold text-base shadow-md transition flex items-center justify-center gap-2">
                <span>📱 スマホアプリ体験を開く</span>
              </button>
            </div>
            <!-- ハイライト指標 -->
            <div class="grid grid-cols-3 gap-4 pt-5 border-t border-slate-200 max-w-lg">
              <div>
                <p class="text-xs font-semibold text-slate-500">選べる香り</p>
                <p class="text-xl sm:text-2xl font-extrabold text-navy-900">全5<span class="text-xs font-semibold text-slate-600 ml-0.5">種類</span></p>
              </div>
              <div>
                <p class="text-xs font-semibold text-slate-500">年額サブスク</p>
                <p class="text-xl sm:text-2xl font-extrabold text-teal-600">月550<span class="text-xs font-semibold text-slate-600 ml-0.5">円相当</span></p>
              </div>
              <div>
                <p class="text-xs font-semibold text-slate-500">都度利用実質</p>
                <p class="text-xl sm:text-2xl font-extrabold text-navy-900">200<span class="text-xs font-semibold text-slate-600 ml-0.5">円/回</span></p>
              </div>
            </div>
          </div>

          <!-- 右カラム：自販機型レンタル機ビジュアル -->
          <div class="lg:col-span-5 flex justify-center">
            <div class="w-full max-w-sm bg-white rounded-3xl p-6 shadow-xl border border-slate-200">
              <div class="flex items-center justify-between mb-4">
                <span class="text-xs font-extrabold tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full border border-teal-200">RENKACHI SMART VENDER</span>
                <span class="text-xs font-bold text-slate-500">株式会社SOEL</span>
              </div>
              <!-- 自販機イラスト -->
              <div class="bg-slate-100 rounded-2xl p-5 border border-slate-200 flex flex-col items-center">
                <div class="w-60 bg-navy-900 rounded-2xl p-4 shadow-lg border-4 border-navy-800 text-white">
                  <div class="flex items-center justify-between border-b border-slate-700 pb-2 mb-3">
                    <span class="text-xs font-extrabold tracking-widest text-teal-300">レンカチ</span>
                    <span class="text-xs text-slate-400">SOEL Inc.</span>
                  </div>
                  <!-- 5種の香り陳列棚 -->
                  <div class="bg-navy-950/90 rounded-xl p-2.5 mb-3 border border-slate-700 space-y-2">
                    <div class="grid grid-cols-3 gap-1.5">
                      <div class="h-12 rounded-lg bg-sky-100 flex flex-col items-center justify-center">
                        <span class="text-sm">🫧</span>
                        <span class="text-navy-900 font-extrabold text-xs">ソープ</span>
                      </div>
                      <div class="h-12 rounded-lg bg-amber-100 flex flex-col items-center justify-center">
                        <span class="text-sm">🍋</span>
                        <span class="text-navy-900 font-extrabold text-xs">シトラス</span>
                      </div>
                      <div class="h-12 rounded-lg bg-emerald-100 flex flex-col items-center justify-center">
                        <span class="text-sm">🌲</span>
                        <span class="text-navy-900 font-extrabold text-xs">ヒノキ</span>
                      </div>
                    </div>
                    <div class="grid grid-cols-2 gap-1.5">
                      <div class="h-10 rounded-lg bg-orange-50 flex items-center justify-center gap-1">
                        <span class="text-sm">🤍</span>
                        <span class="text-navy-900 font-extrabold text-xs">リネン</span>
                      </div>
                      <div class="h-10 rounded-lg bg-slate-200 flex items-center justify-center gap-1">
                        <span class="text-sm">💧</span>
                        <span class="text-navy-900 font-extrabold text-xs">無香料</span>
                      </div>
                    </div>
                  </div>
                  <!-- QRスキャン部 -->
                  <div class="bg-white text-navy-900 rounded-xl p-2.5 flex items-center justify-between mb-3">
                    <div>
                      <p class="text-xs font-extrabold">QRコード読取</p>
                      <p class="text-xs text-slate-500">アプリで香りを選択</p>
                    </div>
                    <div class="w-10 h-10 bg-navy-900 rounded-lg p-1.5 flex items-center justify-center">
                      <svg class="w-full h-full text-teal-400" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M3 3h8v8H3V3zm2 2v4h4V5H5zm8-2h8v8h-8V3zm2 2v4h4V5h-4zM3 13h8v8H3v-8zm2 2v4h4v-4H5zm13-2h3v2h-3v-2zm-3 2h2v2h-2v-2zm3 2h3v4h-5v-2h2v-2zm-3 2h2v2h-2v-2z"/>
                      </svg>
                    </div>
                  </div>
                  <!-- 取り出し口・返却口 -->
                  <div class="grid grid-cols-2 gap-2 text-center">
                    <div class="bg-navy-950 rounded-lg p-2 border border-slate-700">
                      <span class="text-xs text-slate-300 block">取り出し口</span>
                      <div class="h-2.5 bg-slate-800 rounded mt-1"></div>
                    </div>
                    <div class="bg-teal-900/70 rounded-lg p-2 border border-teal-600">
                      <span class="text-xs text-teal-200 block">返却投入口</span>
                      <div class="h-2.5 bg-teal-600 rounded mt-1"></div>
                    </div>
                  </div>
                </div>
              </div>
              <p class="text-xs text-slate-500 text-center mt-4 font-medium">
                洗濯不要・使用後は全国の「レンカチ」自販機どこでも返却可能
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 5つの香りラインナップ紹介セクション -->
    <section class="py-16 sm:py-20 bg-white border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto mb-12">
          <span class="text-xs font-extrabold tracking-wider uppercase text-teal-600">5 FRAGRANCE LINEUP</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-navy-900 mt-2">気分やシーンで選べる「5つの香り」</h2>
          <p class="text-sm sm:text-base text-slate-600 mt-3">
            株式会社SOEL独自の衛生クリーニング＆天然アロマ加工により、清潔感と心地よい香りをお届けします。食事前や試験・商談向けの「無香料」もご用意しています。
          </p>
        </div>

        <div id="lp-scents-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-5">
          <!-- JSで5種類の香りカードを描画 -->
        </div>
      </div>
    </section>

    <!-- 料金プラン＆返金ロジック・シミュレーター -->
    <section id="pricing-section" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto mb-14">
          <span class="text-xs font-extrabold tracking-wider uppercase text-teal-600">PRICING & REFUND SYSTEM</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-navy-900 mt-2">安心・明瞭な2つの料金プランと自動返金システム</h2>
          <p class="text-sm sm:text-base text-slate-600 mt-3">
            途中解約時の日割・月割返金や、都度利用時の補償デポジット自動返金まで、すべてアプリ内で透明に管理されます。
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-stretch">
          <!-- サブスクリプションプラン（550円×12ヶ月＝6,600円前払い＋途中解約シミュレーター） -->
          <div class="bg-white rounded-3xl p-7 sm:p-9 border-2 border-teal-600 shadow-lg flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 mb-4">
                <span class="px-3 py-1 rounded-full bg-teal-600 text-white text-xs font-bold">毎日使う方におすすめ</span>
                <span class="text-xs font-bold text-teal-800 bg-teal-50 px-3 py-1 rounded-lg border border-teal-200">全5種の香り借り放題</span>
              </div>
              <h3 class="text-2xl font-extrabold text-navy-900">サブスクリプションプラン</h3>
              <p class="text-sm text-slate-600 mt-1">月額550円 × 12ヶ月分（6,600円）を最初にお支払いいただく年額プランです。</p>

              <div class="mt-6 p-5 rounded-2xl bg-teal-50/70 border border-teal-200">
                <span class="text-xs font-bold text-teal-800 block">初回一括前払い額（12ヶ月分）：</span>
                <div class="flex items-baseline gap-2 mt-1">
                  <span class="text-3xl sm:text-4xl font-extrabold text-navy-900">6,600</span>
                  <span class="text-base font-bold text-slate-700">円（税込）</span>
                  <span class="text-xs font-semibold text-teal-700 ml-1">※月額 550円 × 12ヶ月</span>
                </div>
              </div>

              <!-- インタラクティブ途中解約返金シミュレーター -->
              <div class="mt-7 pt-6 border-t border-slate-200">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-sm font-extrabold text-navy-900">📊 途中解約時の返金シミュレーター</span>
                  <span class="text-xs font-bold text-teal-700 bg-teal-50 px-2 py-0.5 rounded">違約金 0円</span>
                </div>
                <p class="text-xs text-slate-600 mb-4 leading-relaxed">
                  年の途中で解約された場合でも、<strong>「6,600円 −（550円 × ご利用月数）」の残額を全額返金</strong>いたします。スライダーを動かして試算できます。
                </p>

                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200">
                  <div class="flex justify-between items-center mb-2">
                    <label for="lp-months-slider" class="text-xs font-bold text-slate-700">経過利用月数を選択：</label>
                    <span id="lp-months-display" class="text-sm font-extrabold text-teal-700 bg-white px-3 py-1 rounded-lg border border-teal-200 shadow-2xs">4ヶ月利用</span>
                  </div>
                  <input id="lp-months-slider" type="range" min="1" max="12" value="4" class="w-full my-2" oninput="updateLpSubSimulator(this.value)">
                  <div class="flex justify-between text-xs text-slate-500 font-medium mb-4">
                    <span>1ヶ月</span>
                    <span>6ヶ月</span>
                    <span>12ヶ月（満了）</span>
                  </div>

                  <div class="grid grid-cols-2 gap-3 pt-3 border-t border-slate-200">
                    <div class="bg-white p-3 rounded-xl border border-slate-200">
                      <span class="text-xs text-slate-500 block">ご利用期間分の精算額</span>
                      <span id="lp-used-amount" class="text-lg font-extrabold text-navy-900">2,200円</span>
                      <span id="lp-used-formula" class="text-xs text-slate-500 block">550円 × 4ヶ月</span>
                    </div>
                    <div class="bg-emerald-50 p-3 rounded-xl border border-emerald-200">
                      <span class="text-xs text-emerald-800 font-bold block">お客様への返金額</span>
                      <span id="lp-refund-amount" class="text-lg font-extrabold text-emerald-700">4,400円</span>
                      <span class="text-xs text-emerald-700 block">6,600円 − 利用分</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-7">
              <button onclick="openRegisterWithPlan('sub')"
                class="w-full py-3.5 px-5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm sm:text-base transition shadow-sm">
                サブスクプラン（6,600円前払い）で新規登録
              </button>
            </div>
          </div>

          <!-- 都度利用プラン（基礎200円＋紛失補償1,000円＝1,200円前払い） -->
          <div class="bg-white rounded-3xl p-7 sm:p-9 border border-slate-200 shadow-sm flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 mb-4">
                <span class="px-3 py-1 rounded-full bg-navy-900 text-white text-xs font-bold">忘れた時だけ使いたい方に</span>
                <span class="text-xs font-bold text-amber-800 bg-amber-50 px-3 py-1 rounded-lg border border-amber-200">補償額1,000円返金制</span>
              </div>
              <h3 class="text-2xl font-extrabold text-navy-900">都度利用プラン（1回レンタル）</h3>
              <p class="text-sm text-slate-600 mt-1">月額固定費なし。レンタル時に基礎料金と紛失時補償額を前払いする仕組みです。</p>

              <div class="mt-6 p-5 rounded-2xl bg-slate-50 border border-slate-200">
                <div class="flex items-baseline justify-between">
                  <span class="text-xs sm:text-sm font-bold text-slate-700">レンタル開始時の前払い合計：</span>
                  <div class="flex items-baseline gap-1">
                    <span class="text-3xl sm:text-4xl font-extrabold text-navy-900">1,200</span>
                    <span class="text-base font-bold text-slate-700">円</span>
                  </div>
                </div>
                <div class="mt-3 pt-3 border-t border-slate-200 space-y-1.5 text-xs sm:text-sm">
                  <div class="flex justify-between text-slate-700">
                    <span>・レンタル基礎料金</span>
                    <span class="font-bold">200円</span>
                  </div>
                  <div class="flex justify-between text-amber-800">
                    <span>・紛失時罰金の補償額（デポジット）</span>
                    <span class="font-bold">1,000円</span>
                  </div>
                </div>
              </div>

              <div class="mt-7 pt-6 border-t border-slate-200">
                <h4 class="text-sm font-extrabold text-navy-900 mb-3">返却完了で補償額 1,000円 が自動返金</h4>
                <div class="space-y-3">
                  <div class="flex items-center gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                    <div class="w-9 h-9 rounded-lg bg-navy-900 text-white text-xs font-extrabold flex items-center justify-center shrink-0">貸出</div>
                    <div class="text-xs sm:text-sm">
                      <p class="font-bold text-navy-900">QR読取＆香り選択時に 1,200円 を決済</p>
                      <p class="text-slate-500 text-xs">基礎料金200円 ＋ 紛失時補償デポジット1,000円</p>
                    </div>
                  </div>
                  <div class="flex justify-center text-slate-400 text-sm font-bold">↓ 返却ボックスへ投入</div>
                  <div class="flex items-center gap-3 p-3.5 rounded-xl bg-emerald-50 border border-emerald-200">
                    <div class="w-9 h-9 rounded-lg bg-emerald-600 text-white text-xs font-extrabold flex items-center justify-center shrink-0">返却</div>
                    <div class="text-xs sm:text-sm">
                      <p class="font-extrabold text-emerald-900">返却完了と同時に 1,000円 を即時返金！</p>
                      <p class="text-emerald-800 text-xs">実質のご負担は基礎料金 <strong>200円のみ</strong>（※紛失時のみ1,000円を充当）</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-7">
              <button onclick="openRegisterWithPlan('payg')"
                class="w-full py-3.5 px-5 rounded-xl bg-navy-900 hover:bg-navy-800 text-white font-bold text-sm sm:text-base transition shadow-sm">
                都度利用プラン（実質200円/回）で新規登録
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 貸し出しスポット（設置場所）一覧 -->
    <section class="py-16 sm:py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-10 gap-4">
          <div>
            <span class="text-xs font-extrabold tracking-wider uppercase text-teal-600">RENTAL STATIONS</span>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-navy-900 mt-1">主な貸し出しスポット・設置自販機</h2>
            <p class="text-xs sm:text-sm text-slate-600 mt-1">各スポットの「この場所で借りる」から、そのままアプリのQRスキャン画面へ移動できます。</p>
          </div>
          <button onclick="switchGlobalMode('app'); switchAppTab('spots');"
            class="text-sm font-bold text-teal-600 hover:text-teal-700 flex items-center gap-1">
            <span>アプリで香り別の在庫を検索する →</span>
          </button>
        </div>

        <div id="lp-spots-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
          <!-- JSで「東京CPA会計学院 東京中野校」を先頭に描画 -->
        </div>
      </div>
    </section>

    <!-- フッター（株式会社SOEL） -->
    <footer class="bg-navy-950 text-slate-400 py-14">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-6 pb-8 border-b border-slate-800">
          <div>
            <div class="flex items-center gap-2.5 text-white">
              <span class="font-extrabold text-xl tracking-tight">レンカチ</span>
              <span class="text-xs px-2.5 py-0.5 rounded-full bg-teal-600/30 text-teal-200 border border-teal-500/40 font-semibold">香り選べるハンカチシェア</span>
            </div>
            <p class="text-xs text-slate-300 mt-2 font-semibold">運営会社：株式会社SOEL（SOEL Inc.）</p>
          </div>
          <div class="flex flex-wrap gap-5 text-xs font-semibold">
            <button onclick="openAuthModal('register')" class="text-slate-300 hover:text-white">新規会員登録</button>
            <button onclick="openAuthModal('login')" class="text-slate-300 hover:text-white">会員ログイン</button>
            <a href="#pricing-section" class="text-slate-300 hover:text-white">料金・返金規定</a>
            <button onclick="switchGlobalMode('app')" class="text-teal-400 hover:text-teal-300">📱 スマホアプリ体験</button>
          </div>
        </div>
        <div class="pt-6 flex flex-col sm:flex-row justify-between items-center gap-3 text-xs text-slate-500">
          <p>© 2026 株式会社SOEL (SOEL Inc.) All rights reserved.</p>
          <p>衛生クリーニング・天然アロマ管理基準認証済みレンタルシステム</p>
        </div>
      </div>
    </footer>
  </main>

  <!-- ===================================================================== -->
  <!-- 2. スマホアプリ体験モード（モバイルフレーム UI）                        -->
  <!-- ===================================================================== -->
  <section id="view-app" class="hidden py-6 sm:py-10 px-3 sm:px-6 min-h-[calc(100vh-4rem)] bg-slate-100">
    <div class="max-w-5xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">

      <!-- 左側：操作ガイド＆デモコントロール -->
      <div class="lg:col-span-5 bg-white rounded-2xl p-6 border border-slate-200 shadow-sm space-y-5">
        <div>
          <span class="inline-block px-2.5 py-1 rounded-md bg-teal-50 text-teal-700 border border-teal-200 text-xs font-extrabold mb-2">株式会社SOEL 公式アプリUI</span>
          <h2 class="text-xl font-extrabold text-navy-900">レンカチ スマホアプリ体験</h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">
            右側のスマートフォン画面を操作して、会員登録・ログイン、自販機QRの読み取り、<strong>5種類の香り選択レンタル</strong>、返却デポジット返金、サブスク途中解約返金をお試しいただけます。
          </p>
        </div>

        <!-- 会員ステータス＆プラン切替パネル -->
        <div id="demo-member-panel" class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
          <!-- JSで描画 -->
        </div>

        <!-- 体験ガイド -->
        <div class="space-y-2.5 text-xs sm:text-sm">
          <p class="font-extrabold text-navy-900">動作確認ステップ：</p>
          <div class="flex items-start gap-2.5 text-slate-600">
            <span class="w-5 h-5 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-xs shrink-0 mt-0.5">1</span>
            <span><strong>「会員登録 / デモ会員で即ログイン」</strong>から会員状態にする</span>
          </div>
          <div class="flex items-start gap-2.5 text-slate-600">
            <span class="w-5 h-5 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-xs shrink-0 mt-0.5">2</span>
            <span><strong>「自販機QRをスキャンして借りる」</strong>または「探す」タブから<strong>東京CPA会計学院 東京中野校</strong>などを選び、<strong>5種類の香り</strong>を選択してレンタル</span>
          </div>
          <div class="flex items-start gap-2.5 text-slate-600">
            <span class="w-5 h-5 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-xs shrink-0 mt-0.5">3</span>
            <span>返却時の<strong>補償額1,000円自動返金</strong>や、マイページからの<strong>サブスク途中解約返金</strong>を確認</span>
          </div>
        </div>
      </div>

      <!-- 右側：スマートフォン実機フレーム -->
      <div class="lg:col-span-7 flex justify-center">
        <div class="w-full max-w-[400px] bg-navy-950 rounded-[44px] p-3 shadow-2xl border-[4px] border-navy-800 relative">
          <!-- ノッチ -->
          <div class="w-32 h-5 bg-navy-950 rounded-b-2xl mx-auto absolute top-3 left-1/2 -translate-x-1/2 z-30"></div>

          <!-- スクリーン本体 -->
          <div class="bg-slate-50 w-full h-[760px] rounded-[34px] overflow-hidden flex flex-col relative">
            
            <!-- ステータスバー -->
            <div class="h-10 px-6 pt-2 flex items-center justify-between text-xs font-bold text-slate-700 bg-white shrink-0">
              <span>9:41</span>
              <span class="text-slate-400 text-xs">SOEL 5G</span>
            </div>

            <!-- アプリヘッダー -->
            <div class="px-5 py-3 bg-white border-b border-slate-200 flex items-center justify-between shrink-0">
              <div class="flex items-center gap-2">
                <div class="w-7 h-7 rounded-lg bg-gradient-to-br from-teal-600 to-navy-900 text-white flex items-center justify-center">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 6a2 2 0 012-2h12a2 2 0 012 2v12a2 2 0 01-2 2H6a2 2 0 01-2-2V6z" />
                  </svg>
                </div>
                <div>
                  <span class="font-extrabold text-base text-navy-900 leading-none block">レンカチ</span>
                  <span class="text-slate-500 font-semibold block text-xs">株式会社SOEL</span>
                </div>
              </div>
              <span id="app-header-plan-badge" class="px-2.5 py-1 rounded-full text-xs font-bold bg-slate-100 text-slate-600 border border-slate-200">
                未ログイン
              </span>
            </div>

            <!-- アプリメイン領域 -->
            <div class="flex-1 overflow-y-auto no-scrollbar p-4 space-y-4">

              <!-- =========================================================== -->
              <!-- TAB 1: ホームタブ                                            -->
              <!-- =========================================================== -->
              <div id="app-tab-home" class="space-y-4">
                
                <!-- 会員ステータスカード -->
                <div id="app-plan-card" class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs">
                  <!-- JSで描画 -->
                </div>

                <!-- レンタル中ハンカチカード（レンタル中のみ表示） -->
                <div id="app-active-rental-card" class="hidden bg-gradient-to-br from-teal-700 via-teal-800 to-navy-900 text-white rounded-2xl p-4 shadow-md space-y-3">
                  <div class="flex items-center justify-between">
                    <span class="px-2.5 py-0.5 rounded-full bg-emerald-400/20 text-emerald-200 border border-emerald-400/30 text-xs font-bold flex items-center gap-1.5">
                      <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
                      レンタル中
                    </span>
                    <span id="active-rental-timer" class="text-xs font-mono text-teal-100">経過 00:00:01</span>
                  </div>
                  <div class="flex items-center gap-3 bg-white/10 rounded-xl p-3">
                    <div id="active-scent-icon" class="w-12 h-12 rounded-xl bg-sky-100 text-navy-900 flex items-center justify-center text-2xl shrink-0 border-2 border-white/40">🫧</div>
                    <div class="min-w-0">
                      <span id="active-scent-badge" class="inline-block px-2 py-0.5 rounded-md text-xs font-extrabold bg-sky-100 text-sky-900">フレッシュ・ソープ</span>
                      <p id="active-cloth-name" class="font-bold text-xs text-white mt-1 truncate">今治タオル・パイル地</p>
                      <p id="active-machine-name" class="text-xs text-teal-100 mt-0.5 truncate">貸出機：東京CPA会計学院 東京中野校</p>
                    </div>
                  </div>
                  <div id="active-deposit-notice" class="hidden text-xs bg-amber-500/20 border border-amber-300/40 text-amber-100 rounded-lg px-3 py-2">
                    紛失補償デポジット <strong>1,000円</strong> をお預かり中です。返却QR確定後に自動返金されます。
                  </div>
                  <button onclick="openReturnModal()"
                    class="w-full py-3 rounded-xl bg-white text-navy-900 font-extrabold text-sm hover:bg-teal-50 transition flex items-center justify-center gap-2 shadow-sm">
                    <span>↩️</span>
                    <span>返却ボックスに返却する（返却QR）</span>
                  </button>
                </div>

                <!-- ワンタップ QRスキャンボタン（未レンタル時） -->
                <div id="app-scan-cta-card" class="bg-white rounded-2xl p-5 border border-slate-200 shadow-xs text-center space-y-3.5">
                  <div class="w-14 h-14 rounded-2xl bg-teal-50 text-teal-600 mx-auto flex items-center justify-center border border-teal-200">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01M12 12h4.01M16 20h4M4 12h4m12 0h.01M5 8h2a1 1 0 001-1V5a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1zm12 0h2a1 1 0 001-1V5a1 1 0 00-1-1h-2a1 1 0 00-1 1v2a1 1 0 001 1zM5 20h2a1 1 0 001-1v-2a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1z" />
                    </svg>
                  </div>
                  <div>
                    <h3 class="font-extrabold text-base text-navy-900">自販機QRをスキャンして借りる</h3>
                    <p class="text-xs text-slate-500 mt-1 leading-relaxed">
                      5種類の香りから好みのハンカチを選んで取り出せます。
                    </p>
                  </div>
                  <button onclick="handleAppScanClick()"
                    class="w-full py-3.5 px-4 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-extrabold text-sm shadow-md transition flex items-center justify-center gap-2">
                    <span>📷</span>
                    <span id="btn-scan-label">自販機QRをスキャンして借りる</span>
                  </button>
                </div>

                <!-- お気に入りの香り設定カード -->
                <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs space-y-2.5">
                  <div class="flex items-center justify-between">
                    <h4 class="text-xs font-extrabold text-navy-900">お気に入りの香り設定</h4>
                    <span class="text-xs text-slate-400">QR読取時に自動選択</span>
                  </div>
                  <div id="app-favorite-scent-pills" class="flex gap-1.5 overflow-x-auto no-scrollbar pb-1">
                    <!-- JSで描画 -->
                  </div>
                </div>

                <!-- 注目スポット（東京CPA会計学院 東京中野校ほか）クイック表示 -->
                <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs space-y-2.5">
                  <div class="flex items-center justify-between">
                    <h4 class="text-xs font-extrabold text-navy-900">設置自販機・香り別在庫</h4>
                    <button onclick="switchAppTab('spots')" class="text-xs font-bold text-teal-600">すべて見る →</button>
                  </div>
                  <div id="app-home-nearby-list" class="space-y-2">
                    <!-- JSで描画 -->
                  </div>
                </div>
              </div>

              <!-- =========================================================== -->
              <!-- TAB 2: 探すタブ（キーワード検索＋香りフィルター＋スポット一覧） -->
              <!-- =========================================================== -->
              <div id="app-tab-spots" class="hidden space-y-3">
                <div class="bg-white rounded-2xl p-3.5 border border-slate-200 space-y-2.5">
                  <p class="text-xs font-extrabold text-navy-900">設置場所・香りの在庫で探す</p>
                  <div class="relative">
                    <input type="text" id="spot-search-input" oninput="renderAppSpotsList()"
                      placeholder="例：東京CPA、中野、渋谷、新宿、東京駅..."
                      class="w-full pl-9 pr-3 py-2 rounded-xl bg-slate-100 text-xs text-navy-900 placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-teal-500">
                    <svg class="w-4 h-4 text-slate-400 absolute left-3 top-2.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                    </svg>
                  </div>
                  <!-- 香り在庫フィルター -->
                  <div class="flex gap-1.5 overflow-x-auto no-scrollbar pt-1" id="spot-scent-filter-bar">
                    <!-- JSで描画 -->
                  </div>
                </div>

                <div id="app-spots-full-list" class="space-y-2.5">
                  <!-- JSで全スポット描画 -->
                </div>
              </div>

              <!-- =========================================================== -->
              <!-- TAB 3: マイページ・履歴タブ                                  -->
              <!-- =========================================================== -->
              <div id="app-tab-account" class="hidden space-y-4">
                <!-- 未ログイン時の案内 -->
                <div id="account-guest-box" class="bg-white rounded-2xl p-5 border border-slate-200 shadow-xs text-center space-y-3">
                  <div class="w-12 h-12 rounded-full bg-slate-100 text-slate-500 mx-auto flex items-center justify-center text-xl">👤</div>
                  <div>
                    <h3 class="text-sm font-extrabold text-navy-900">会員登録・ログインが必要です</h3>
                    <p class="text-xs text-slate-500 mt-1">レンカチをご利用いただくには、会員登録またはログインを行ってください。</p>
                  </div>
                  <div class="grid grid-cols-2 gap-2 pt-1">
                    <button onclick="openAuthModal('register')" class="py-2.5 rounded-xl bg-teal-600 text-white text-xs font-bold">新規会員登録</button>
                    <button onclick="openAuthModal('login')" class="py-2.5 rounded-xl border border-slate-300 text-navy-900 text-xs font-bold">ログイン</button>
                  </div>
                  <button onclick="quickDemoLogin()" class="w-full py-2.5 rounded-xl bg-teal-50 text-teal-900 border border-teal-200 text-xs font-extrabold">
                    ⚡ デモ会員で即ログイン
                  </button>
                </div>

                <!-- ログイン済み会員画面 -->
                <div id="account-member-box" class="hidden space-y-4">
                  <!-- デジタル会員証 -->
                  <div class="bg-gradient-to-r from-navy-900 to-teal-900 text-white rounded-2xl p-4 shadow-md space-y-3">
                    <div class="flex items-center justify-between">
                      <div>
                        <span class="text-teal-300 text-xs font-bold block">SOEL MEMBER ID</span>
                        <p id="member-card-name" class="font-extrabold text-base mt-0.5">SOEL 太郎 様</p>
                      </div>
                      <button onclick="handleLogout()" class="px-3 py-1 rounded-lg bg-white/15 hover:bg-white/25 text-xs font-bold text-white">
                        ログアウト
                      </button>
                    </div>
                    <div class="flex items-center justify-between text-xs text-slate-300 pt-2 border-t border-white/15">
                      <span id="member-card-email">taro@soel.co.jp</span>
                      <span id="member-card-id" class="font-mono">ID: RK-88412</span>
                    </div>
                  </div>

                  <!-- ご契約プラン＆途中解約シミュレーター -->
                  <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs space-y-3">
                    <div class="flex items-center justify-between">
                      <h3 class="text-sm font-extrabold text-navy-900">ご契約プラン・返金管理</h3>
                      <span id="account-status-badge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">契約中</span>
                    </div>

                    <!-- サブスク契約中の詳細＆インライン解約シミュレーター -->
                    <div id="account-sub-details" class="space-y-3">
                      <div class="p-3.5 rounded-xl bg-teal-50/70 border border-teal-200 text-xs space-y-1.5">
                        <div class="flex justify-between">
                          <span class="text-slate-600">プラン名</span>
                          <span class="font-extrabold text-navy-900">サブスクリプション年額</span>
                        </div>
                        <div class="flex justify-between">
                          <span class="text-slate-600">前払い決済済み額</span>
                          <span class="font-extrabold text-teal-700">6,600円（550円×12ヶ月）</span>
                        </div>
                        <div class="flex justify-between">
                          <span class="text-slate-600">現在の利用経過月数</span>
                          <span id="account-elapsed-months" class="font-extrabold text-navy-900">3ヶ月目</span>
                        </div>
                      </div>

                      <!-- マイページ内 途中解約返金シミュレーター -->
                      <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                        <div class="flex justify-between items-center text-xs">
                          <span class="font-bold text-slate-700">途中解約シミュレーター：</span>
                          <span id="inline-cancel-months-label" class="font-extrabold text-teal-700 bg-white px-2 py-0.5 rounded border border-slate-200">3ヶ月利用</span>
                        </div>
                        <input type="range" id="inline-cancel-slider" min="1" max="12" value="3" class="w-full" oninput="updateInlineCancelSim(this.value)">
                        <div class="flex justify-between text-xs pt-1">
                          <span class="text-slate-600">利用分：<strong id="inline-cancel-used">1,650円</strong></span>
                          <span class="text-emerald-700 font-extrabold">返金額：<span id="inline-cancel-refund">4,950円</span></span>
                        </div>
                        <button onclick="executeInlineSubscriptionCancel()"
                          class="w-full py-2 px-3 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold transition mt-1">
                          この条件で解約して返金を実行する
                        </button>
                      </div>
                    </div>

                    <!-- 都度利用プラン時の詳細 -->
                    <div id="account-payg-details" class="hidden space-y-3">
                      <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs space-y-1.5">
                        <div class="flex justify-between">
                          <span class="text-slate-600">プラン名</span>
                          <span class="font-extrabold text-navy-900">都度利用（1回レンタル）</span>
                        </div>
                        <div class="flex justify-between">
                          <span class="text-slate-600">貸出時前払い内訳</span>
                          <span class="font-bold text-navy-900">基礎200円 ＋ 補償1,000円</span>
                        </div>
                        <div class="flex justify-between">
                          <span class="text-slate-600">返却時の自動返金</span>
                          <span class="font-extrabold text-emerald-600">補償額 1,000円 全額返金</span>
                        </div>
                      </div>
                      <button onclick="setAppPlan('sub')"
                        class="w-full py-2.5 px-3 rounded-xl bg-teal-600 text-white text-xs font-bold hover:bg-teal-700 transition">
                        お得な年額サブスク（6,600円）に切り替える
                      </button>
                    </div>
                  </div>

                  <!-- 利用・決済・返金履歴ログ -->
                  <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-xs space-y-3">
                    <h4 class="text-xs font-extrabold text-navy-900">利用・決済・返金履歴ログ</h4>
                    <div id="app-history-list" class="space-y-2.5 text-xs">
                      <!-- JSで履歴描画 -->
                    </div>
                  </div>
                </div>
              </div>

            </div>

            <!-- 下部ナビゲーションバー（3タブ） -->
            <nav class="h-16 bg-white border-t border-slate-200 grid grid-cols-3 shrink-0 px-2">
              <button onclick="switchAppTab('home')" id="nav-tab-home"
                class="flex flex-col items-center justify-center gap-0.5 text-teal-600 font-extrabold">
                <span class="text-base">🏠</span>
                <span class="text-xs">ホーム</span>
              </button>
              <button onclick="switchAppTab('spots')" id="nav-tab-spots"
                class="flex flex-col items-center justify-center gap-0.5 text-slate-400 hover:text-navy-900 font-semibold">
                <span class="text-base">📍</span>
                <span class="text-xs">探す</span>
              </button>
              <button onclick="switchAppTab('account')" id="nav-tab-account"
                class="flex flex-col items-center justify-center gap-0.5 text-slate-400 hover:text-navy-900 font-semibold">
                <span class="text-base">👤</span>
                <span class="text-xs">マイページ・履歴</span>
              </button>
            </nav>

            <!-- =============================================================== -->
            <!-- スマホ内モーダル 1: QRスキャン＆香り選択・料金内訳確認モーダル    -->
            <!-- =============================================================== -->
            <div id="modal-qr-scanner" class="hidden absolute inset-0 z-40 bg-navy-950/95 text-white flex flex-col justify-between p-4 overflow-y-auto no-scrollbar">
              <div class="flex items-center justify-between pt-3 shrink-0">
                <span class="text-sm font-extrabold">レンカチ 自販機QRスキャン</span>
                <button onclick="closeQrScannerModal()" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white font-bold">✕</button>
              </div>

              <!-- ステップA: QR読み取り画面 -->
              <div id="qr-step-camera" class="space-y-4 text-center my-auto py-2">
                <p class="text-xs text-slate-300">自販機本体のQRコードを枠内に合わせてください</p>
                <div class="w-48 h-48 mx-auto rounded-3xl border-2 border-teal-400 relative overflow-hidden bg-navy-900 flex items-center justify-center">
                  <div class="absolute top-3 left-3 w-6 h-6 border-t-4 border-l-4 border-emerald-400 rounded-tl-lg"></div>
                  <div class="absolute top-3 right-3 w-6 h-6 border-t-4 border-r-4 border-emerald-400 rounded-tr-lg"></div>
                  <div class="absolute bottom-3 left-3 w-6 h-6 border-b-4 border-l-4 border-emerald-400 rounded-bl-lg"></div>
                  <div class="absolute bottom-3 right-3 w-6 h-6 border-b-4 border-r-4 border-emerald-400 rounded-br-lg"></div>
                  <div class="absolute left-2 right-2 h-0.5 bg-emerald-400 shadow-[0_0_12px_#34d399] animate-scan"></div>
                  <div class="p-3 bg-white rounded-2xl text-navy-900">
                    <svg class="w-24 h-24" fill="currentColor" viewBox="0 0 24 24">
                      <path d="M3 3h8v8H3V3zm2 2v4h4V5H5zm8-2h8v8h-8V3zm2 2v4h4V5h-4zM3 13h8v8H3v-8zm2 2v4h4v-4H5zm13-2h3v2h-3v-2zm-3 2h2v2h-2v-2zm3 2h3v4h-5v-2h2v-2zm-3 2h2v2h-2v-2z"/>
                    </svg>
                  </div>
                </div>
                <div class="space-y-1.5 text-left">
                  <label class="text-xs text-slate-300 font-bold block">自販機を選択（設置スポット）：</label>
                  <select id="qr-machine-select" class="w-full bg-navy-900 border border-slate-700 rounded-xl px-3 py-2.5 text-xs text-white font-semibold">
                    <!-- JSで動的に全スポット（東京CPA会計学院 東京中野校を先頭）描画 -->
                  </select>
                </div>
                <button onclick="simulateQrDetected()"
                  class="w-full py-3.5 rounded-xl bg-teal-500 hover:bg-teal-400 text-navy-950 font-extrabold text-sm transition shadow-lg">
                  QRコード読み取りを完了する
                </button>
              </div>

              <!-- ステップB: 香り選択＆料金内訳確認 -->
              <div id="qr-step-select" class="hidden space-y-3 my-auto bg-white text-navy-900 rounded-3xl p-4 animate-pop">
                <div class="flex items-center justify-between">
                  <span class="text-emerald-600 text-xs font-extrabold">✓ 自販機と接続完了</span>
                  <span class="text-xs text-slate-400 font-semibold">在庫連動</span>
                </div>
                <h4 id="qr-connected-machine" class="font-extrabold text-sm text-navy-900 leading-tight">東京CPA会計学院 東京中野校</h4>
                <p class="text-xs text-slate-600">借りたいハンカチの<strong>香り</strong>を選択してください：</p>

                <!-- 5種類の香り選択ボタンリスト -->
                <div id="qr-scent-options-list" class="space-y-1.5 max-h-56 overflow-y-auto no-scrollbar pr-0.5">
                  <!-- JSで描画 -->
                </div>

                <!-- 料金内訳表示 -->
                <div id="qr-checkout-summary" class="p-3 rounded-xl bg-slate-100 text-xs space-y-1 border border-slate-200">
                  <!-- JSで描画 -->
                </div>

                <button onclick="confirmDispenseHandkerchief()"
                  class="w-full py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-extrabold text-sm transition shadow-sm">
                  ロック解除してハンカチを受け取る
                </button>
              </div>

              <div class="text-center text-xs text-slate-400 pt-2 shrink-0">
                株式会社SOEL 衛生・天然アロマ管理基準クリア
              </div>
            </div>

            <!-- =============================================================== -->
            <!-- スマホ内モーダル 2: 返却確認モーダル                             -->
            <!-- =============================================================== -->
            <div id="modal-return" class="hidden absolute inset-0 z-40 bg-navy-950/80 backdrop-blur-xs flex items-center justify-center p-5">
              <div class="bg-white rounded-3xl p-5 w-full space-y-4 shadow-xl animate-pop">
                <div class="flex items-center justify-between">
                  <h4 class="font-extrabold text-base text-navy-900">返却ボックスへの返却</h4>
                  <button onclick="closeReturnModal()" class="text-slate-400 hover:text-navy-900 text-sm font-bold">✕</button>
                </div>
                <p class="text-xs text-slate-600 leading-relaxed">
                  お近くの「レンカチ」自販機の返却投入口にハンカチを入れ、返却先の自販機を選択してください。
                </p>
                <div>
                  <label class="text-xs font-bold text-slate-700 block mb-1">返却先の自販機：</label>
                  <select id="return-machine-select" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-xs bg-white font-semibold">
                    <!-- JSで動的に全スポット描画 -->
                  </select>
                </div>
                <div id="return-refund-preview" class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-xs text-emerald-900 leading-relaxed">
                  <!-- JSで描画 -->
                </div>
                <button onclick="completeReturnProcess()"
                  class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm transition">
                  返却を確定する
                </button>
              </div>
            </div>

          </div>
        </div>
      </div>

    </div>
  </section>

  <script>
    // =========================================================================
    // 1. 5種類の香りラインナップデータ
    // =========================================================================
    const SCENTS = [
      {
        id: 'soap',
        name: 'フレッシュ・ソープ',
        shortName: 'ソープ',
        icon: '🫧',
        tagline: '清潔感のある石けんの香り',
        description: 'お風呂上がりのような澄んだシャボン調。男女問わず好まれる一番人気の定番フレグランスです。',
        fabric: '今治タオル・パイル地（ライトブルー）',
        badgeBg: 'bg-sky-100',
        badgeText: 'text-sky-900',
        borderClass: 'border-sky-300',
        cardBg: 'bg-sky-50/80'
      },
      {
        id: 'citrus',
        name: 'シトラス・ブリーズ',
        shortName: 'シトラス',
        icon: '🍋',
        tagline: '気分リフレッシュする柑橘の香り',
        description: 'ベルガモットと瀬戸内レモンをブレンド。汗ばむ季節や午後の気分転換に爽快感をもたらします。',
        fabric: '速乾ワッフル織り（サニーイエロー）',
        badgeBg: 'bg-amber-100',
        badgeText: 'text-amber-900',
        borderClass: 'border-amber-300',
        cardBg: 'bg-amber-50/80'
      },
      {
        id: 'hinoki',
        name: 'ヒノキ＆ウッディ',
        shortName: 'ヒノキ',
        icon: '🌲',
        tagline: '心を落ち着かせる森の香り',
        description: '国産ヒノキ精油をベースにした穏やかなウッディノート。集中したい時や深呼吸したい瞬間に。',
        fabric: 'オーガニックガーゼ（フォレストグリーン）',
        badgeBg: 'bg-emerald-100',
        badgeText: 'text-emerald-900',
        borderClass: 'border-emerald-300',
        cardBg: 'bg-emerald-50/80'
      },
      {
        id: 'linen',
        name: 'ホワイト・リネン',
        shortName: 'リネン',
        icon: '🤍',
        tagline: '洗い立ての柔らかな香り',
        description: 'コットンフラワーとホワイトムスクが優しく香る、陽だまりで干したような柔らかな仕上がり。',
        fabric: '高級コーマ綿・生成り（アイボリー）',
        badgeBg: 'bg-orange-100',
        badgeText: 'text-orange-900',
        borderClass: 'border-orange-300',
        cardBg: 'bg-orange-50/80'
      },
      {
        id: 'unscented',
        name: '無香料・ピュア',
        shortName: '無香料',
        icon: '💧',
        tagline: '香りなし・食事前やビジネス・試験向け',
        description: '香料を一切使用せず高温スチーム殺菌のみで仕上げた無臭タイプ。お食事前や試験・商談にも安心。',
        fabric: '高密度ブロード生地（ピュアホワイト）',
        badgeBg: 'bg-slate-200',
        badgeText: 'text-slate-800',
        borderClass: 'border-slate-300',
        cardBg: 'bg-slate-100/80'
      }
    ];

    function getScentById(id) {
      return SCENTS.find(s => s.id === id) || SCENTS[0];
    }

    // =========================================================================
    // 2. アプリケーション全体状態管理（LPとアプリ間で完全連動）
    // =========================================================================
    const state = {
      globalMode: 'web', // 'web' | 'app'
      appTab: 'home',    // 'home' | 'spots' | 'account'
      spotScentFilter: 'all',
      user: null,        // { id, name, email } or null
      plan: 'sub',       // 'sub' (6,600円前払) | 'payg' (1,200円前払)
      favoriteScentId: 'soap',
      subActive: true,
      subElapsedMonths: 3,
      activeRental: null, // { scentId, machineId, machineName, startTime, isPaygDepositHeld }
      timerInterval: null,
      // 貸し出しスポット一覧（先頭に「東京CPA会計学院 東京中野校」を配置）
      machines: [
        {
          id: 1,
          name: '東京CPA会計学院 東京中野校',
          area: '中野',
          access: 'JR中野駅 北口 徒歩3分',
          featured: true,
          tag: '注目キャンパススポット',
          description: '講義の合間や試験会場へ向かう前のエチケットに最適。試験・商談向けの「無香料」や集中を高める「ヒノキ」も充実。',
          capacity: 30,
          returnSlots: 10,
          scentStock: { soap: 5, citrus: 4, hinoki: 7, linen: 4, unscented: 8 }
        },
        {
          id: 2,
          name: '渋谷駅 ハチ公口改札外',
          area: '渋谷',
          access: 'JR渋谷駅 ハチ公口 徒歩1分',
          featured: false,
          tag: '駅ナカ・待ち合わせスポット',
          description: '待ち合わせやショッピング前に人気のソープ・シトラスを豊富にラインナップ。',
          capacity: 25,
          returnSlots: 8,
          scentStock: { soap: 5, citrus: 5, hinoki: 2, linen: 3, unscented: 3 }
        },
        {
          id: 3,
          name: '新宿駅 西口地下プロムナード',
          area: '新宿',
          access: '新宿駅 西口改札 徒歩2分',
          featured: false,
          tag: '通勤・乗り換えハブ',
          description: '複数路線の乗り換え動線上に設置。返却ボックスの空き枠も余裕があります。',
          capacity: 25,
          returnSlots: 12,
          scentStock: { soap: 3, citrus: 3, hinoki: 0, linen: 4, unscented: 4 }
        },
        {
          id: 4,
          name: '東京駅 丸の内地下中央口',
          area: '丸の内・東京',
          access: 'JR東京駅 丸の内地下中央口 すぐ',
          featured: false,
          tag: 'ビジネス・出張スポット',
          description: '商談前や新幹線乗車前の身だしなみケアに便利なビジネス拠点スポット。',
          capacity: 25,
          returnSlots: 9,
          scentStock: { soap: 4, citrus: 2, hinoki: 4, linen: 0, unscented: 6 }
        }
      ],
      history: [
        {
          date: '2026/09/01',
          title: 'サブスクリプション年額前払い（12ヶ月分）',
          scentId: null,
          amount: '-6,600円',
          badge: '決済完了',
          badgeType: 'neutral'
        },
        {
          date: '2026/11/20',
          title: 'ハンカチ返却完了（東京CPA会計学院 東京中野校）',
          scentId: 'hinoki',
          amount: '0円（サブスク適用）',
          badge: '返却済',
          badgeType: 'success'
        }
      ]
    };

    function getMachineTotalStock(machine) {
      return Object.values(machine.scentStock).reduce((sum, n) => sum + n, 0);
    }

    // =========================================================================
    // 3. トースト通知
    // =========================================================================
    function showToast(title, message, type = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const colors = {
        info: 'bg-navy-900 text-white border-slate-700',
        success: 'bg-teal-800 text-white border-teal-600',
        warning: 'bg-amber-800 text-white border-amber-600'
      };
      toast.className = `pointer-events-auto p-4 rounded-2xl border shadow-xl transition-all duration-300 transform translate-y-2 opacity-0 ${colors[type] || colors.info}`;
      toast.innerHTML = `
        <div class="flex items-start justify-between gap-3">
          <div>
            <p class="text-xs font-extrabold">${title}</p>
            <p class="text-xs opacity-90 mt-0.5 leading-relaxed">${message}</p>
          </div>
          <button onclick="this.parentElement.parentElement.remove()" class="text-xs opacity-75 hover:opacity-100 font-bold">✕</button>
        </div>
      `;
      container.appendChild(toast);
      requestAnimationFrame(() => toast.classList.remove('translate-y-2', 'opacity-0'));
      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => toast.remove(), 300);
      }, 4500);
    }

    // =========================================================================
    // 4. 会員登録・ログインモーダル制御
    // =========================================================================
    function openAuthModal(defaultTab = 'register') {
      document.getElementById('auth-modal').classList.remove('hidden');
      switchAuthTab(defaultTab);
    }

    function openRegisterWithPlan(plan) {
      openAuthModal('register');
      document.getElementById('reg-plan').value = plan;
    }

    function closeAuthModal() {
      document.getElementById('auth-modal').classList.add('hidden');
    }

    function switchAuthTab(tab) {
      const isReg = tab === 'register';
      document.getElementById('auth-modal-title').textContent = isReg ? 'レンカチ 新規会員登録' : 'レンカチ 会員ログイン';
      document.getElementById('form-register').classList.toggle('hidden', !isReg);
      document.getElementById('form-login').classList.toggle('hidden', isReg);

      document.getElementById('auth-tab-register').className = isReg
        ? 'py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-teal-700 shadow-xs transition'
        : 'py-2 rounded-lg text-xs sm:text-sm font-bold text-slate-600 hover:text-navy-900 transition';
      document.getElementById('auth-tab-login').className = !isReg
        ? 'py-2 rounded-lg text-xs sm:text-sm font-bold bg-white text-teal-700 shadow-xs transition'
        : 'py-2 rounded-lg text-xs sm:text-sm font-bold text-slate-600 hover:text-navy-900 transition';
    }

    function handleRegisterSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('reg-name').value.trim();
      const email = document.getElementById('reg-email').value.trim();
      const plan = document.getElementById('reg-plan').value;
      const scentId = document.getElementById('reg-scent').value;
      const scent = getScentById(scentId);

      state.user = {
        id: 'RK-' + Math.floor(10000 + Math.random() * 90000),
        name,
        email
      };
      state.plan = plan;
      state.favoriteScentId = scentId;
      state.subActive = (plan === 'sub');
      state.subElapsedMonths = 1;

      if (plan === 'sub') {
        state.history.unshift({
          date: '2026/12/01',
          title: '新規会員登録・サブスク年額前払い（12ヶ月分）',
          scentId: null,
          amount: '-6,600円',
          badge: '決済完了',
          badgeType: 'neutral'
        });
      }

      closeAuthModal();
      renderGlobalAuthArea();
      renderAllAppViews();
      switchGlobalMode('app');
      showToast(
        `ようこそ、${name}様！`,
        `会員登録が完了しました（お気に入りの香り：${scent.icon} ${scent.name}）。`,
        'success'
      );
    }

    function handleLoginSubmit(e) {
      e.preventDefault();
      const email = document.getElementById('login-email').value.trim();
      const nameFromEmail = email.split('@')[0] || 'レンカチ会員';

      state.user = {
        id: 'RK-61204',
        name: nameFromEmail,
        email
      };

      closeAuthModal();
      renderGlobalAuthArea();
      renderAllAppViews();
      showToast('ログインしました', `${nameFromEmail}様、おかえりなさいませ。`, 'success');
    }

    function quickDemoLogin() {
      state.user = {
        id: 'RK-88412',
        name: 'SOEL 太郎',
        email: 'taro@soel.co.jp'
      };
      state.plan = 'sub';
      state.subActive = true;
      state.subElapsedMonths = 3;

      closeAuthModal();
      renderGlobalAuthArea();
      renderAllAppViews();
      switchGlobalMode('app');
      showToast(
        'デモ会員でログインしました',
        'SOEL 太郎様（サブスク会員・年額6,600円前払済）としてログインしました。',
        'success'
      );
    }

    function handleLogout() {
      if (state.activeRental) {
        showToast('レンタル中です', 'ログアウトする前に、現在レンタル中のハンカチを返却してください。', 'warning');
        return;
      }
      state.user = null;
      renderGlobalAuthArea();
      renderAllAppViews();
      showToast('ログアウトしました', 'またのご利用をお待ちしております。', 'info');
    }

    function renderGlobalAuthArea() {
      const area = document.getElementById('global-auth-area');
      if (!state.user) {
        area.innerHTML = `
          <button onclick="openAuthModal('login')"
            class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold text-slate-700 hover:bg-slate-100 transition">
            ログイン
          </button>
          <button onclick="openAuthModal('register')"
            class="px-3.5 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs sm:text-sm font-bold transition shadow-xs">
            新規会員登録
          </button>
        `;
      } else {
        area.innerHTML = `
          <button onclick="switchGlobalMode('app'); switchAppTab('account');"
            class="flex items-center gap-2 px-3 py-1.5 rounded-xl bg-teal-50 hover:bg-teal-100 border border-teal-200 text-navy-900 transition">
            <span class="w-6 h-6 rounded-full bg-teal-600 text-white text-xs font-extrabold flex items-center justify-center">
              ${state.user.name.slice(0, 1)}
            </span>
            <span class="text-xs font-extrabold hidden sm:inline">${state.user.name}様</span>
          </button>
        `;
      }
    }

    // =========================================================================
    // 5. グローバルモード切替（LP ⇔ スマホアプリ）
    // =========================================================================
    function switchGlobalMode(mode) {
      state.globalMode = mode;
      const webView = document.getElementById('view-web');
      const appView = document.getElementById('view-app');
      const btnWeb = document.getElementById('btn-mode-web');
      const btnApp = document.getElementById('btn-mode-app');

      if (mode === 'web') {
        webView.classList.remove('hidden');
        appView.classList.add('hidden');
        btnWeb.className = 'flex items-center gap-1.5 px-2.5 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-teal-700 shadow-xs';
        btnApp.className = 'flex items-center gap-1.5 px-2.5 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-navy-900';
      } else {
        webView.classList.add('hidden');
        appView.classList.remove('hidden');
        btnApp.className = 'flex items-center gap-1.5 px-2.5 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-teal-700 shadow-xs';
        btnWeb.className = 'flex items-center gap-1.5 px-2.5 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-navy-900';
        renderAllAppViews();
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // =========================================================================
    // 6. LP側描画（5つの香り・シミュレーター・貸し出しスポット）
    // =========================================================================
    function renderLpScents() {
      const grid = document.getElementById('lp-scents-grid');
      grid.innerHTML = SCENTS.map(s => `
        <div class="rounded-2xl p-5 border ${s.borderClass} ${s.cardBg} flex flex-col justify-between transition hover:shadow-md">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="w-11 h-11 rounded-2xl bg-white shadow-xs flex items-center justify-center text-2xl border border-slate-200/70">${s.icon}</span>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold ${s.badgeBg} ${s.badgeText}">${s.shortName}</span>
            </div>
            <h3 class="font-extrabold text-base text-navy-900">${s.name}</h3>
            <p class="text-xs font-bold text-teal-700 mt-1">${s.tagline}</p>
            <p class="text-xs text-slate-600 mt-2.5 leading-relaxed">${s.description}</p>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-200/80">
            <span class="text-slate-500 block text-xs">生地・カラー仕様</span>
            <span class="text-xs font-bold text-navy-900">${s.fabric}</span>
          </div>
        </div>
      `).join('');
    }

    function updateLpSubSimulator(monthsVal) {
      const months = parseInt(monthsVal, 10);
      const used = months * 550;
      const refund = 6600 - used;

      document.getElementById('lp-months-display').textContent = `${months}ヶ月利用`;
      document.getElementById('lp-used-amount').textContent = `${used.toLocaleString()}円`;
      document.getElementById('lp-used-formula').textContent = `550円 × ${months}ヶ月`;
      document.getElementById('lp-refund-amount').textContent = `${refund.toLocaleString()}円`;
    }

    function renderLpSpots() {
      const grid = document.getElementById('lp-spots-grid');
      grid.innerHTML = state.machines.map(m => {
        const total = getMachineTotalStock(m);
        const scentBadges = SCENTS.map(s => {
          const cnt = m.scentStock[s.id] || 0;
          return `<span class="inline-flex items-center gap-0.5 px-2 py-0.5 rounded text-xs font-bold ${cnt > 0 ? s.badgeBg + ' ' + s.badgeText : 'bg-slate-100 text-slate-400 line-through'}">${s.icon}${cnt}</span>`;
        }).join('');

        return `
          <div class="bg-white rounded-2xl p-5 ${m.featured ? 'border-2 border-teal-600 ring-2 ring-teal-100' : 'border border-slate-200'} flex flex-col justify-between shadow-xs">
            <div>
              <div class="flex items-center justify-between gap-2 mb-2">
                <span class="text-xs font-extrabold text-teal-700">エリア：${m.area}</span>
                <span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800 shrink-0">在庫 ${total}枚</span>
              </div>
              <span class="inline-block mb-1.5 px-2 py-0.5 rounded bg-navy-900 text-white text-xs font-bold">${m.tag}</span>
              <h3 class="font-extrabold text-base text-navy-900 mt-0.5">${m.name}</h3>
              <p class="text-xs font-semibold text-slate-500 mt-1">📍 ${m.access}</p>
              <p class="text-xs text-slate-600 mt-2 leading-relaxed">${m.description}</p>
              <div class="flex flex-wrap gap-1 mt-3">
                ${scentBadges}
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-slate-200 flex items-center justify-between text-xs">
              <span class="text-slate-500 font-medium">返却空き枠: ${m.returnSlots}枠</span>
              <button onclick="openQrWithMachine(${m.id})"
                class="px-3 py-1.5 rounded-lg bg-teal-600 hover:bg-teal-700 text-white font-bold transition">
                この場所で借りる
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    // =========================================================================
    // 7. スマホアプリUI制御・描画
    // =========================================================================
    function populateMachineSelectOptions() {
      const qrSelect = document.getElementById('qr-machine-select');
      const retSelect = document.getElementById('return-machine-select');
      const optionsHtml = state.machines.map(m =>
        `<option value="${m.id}">${m.name}（${m.access}）</option>`
      ).join('');
      if (qrSelect) {
        const prev = qrSelect.value;
        qrSelect.innerHTML = optionsHtml;
        if (prev) qrSelect.value = prev;
      }
      if (retSelect) {
        const prevR = retSelect.value;
        retSelect.innerHTML = optionsHtml;
        if (prevR) retSelect.value = prevR;
      }
    }

    function setAppPlan(plan) {
      if (state.activeRental) {
        showToast('レンタル中です', 'プランを切り替える前に、現在のハンカチを返却してください。', 'warning');
        return;
      }
      state.plan = plan;
      if (plan === 'sub') state.subActive = true;
      renderAllAppViews();
      showToast(
        plan === 'sub' ? 'サブスク会員モードに切替' : '都度利用モードに切替',
        plan === 'sub' ? '年額6,600円前払い済み（全5種の香りが追加料金0円）' : 'レンタル時に基礎200円＋紛失補償1,000円＝1,200円を前払いします'
      );
    }

    function setFavoriteScent(scentId) {
      state.favoriteScentId = scentId;
      const scent = getScentById(scentId);
      renderAllAppViews();
      showToast(
        'お気に入りの香りを変更しました',
        `QRスキャン時に「${scent.icon} ${scent.name}」が自動で初期選択されます。`,
        'info'
      );
    }

    function setSpotScentFilter(filterVal) {
      state.spotScentFilter = filterVal;
      renderAppSpotsList();
    }

    function switchAppTab(tab) {
      state.appTab = tab;
      ['home', 'spots', 'account'].forEach(t => {
        document.getElementById(`app-tab-${t}`).classList.toggle('hidden', t !== tab);
        const navBtn = document.getElementById(`nav-tab-${t}`);
        if (t === tab) {
          navBtn.className = 'flex flex-col items-center justify-center gap-0.5 text-teal-600 font-extrabold';
        } else {
          navBtn.className = 'flex flex-col items-center justify-center gap-0.5 text-slate-400 hover:text-navy-900 font-semibold';
        }
      });
      renderAllAppViews();
    }

    function renderAllAppViews() {
      populateMachineSelectOptions();

      // 左サイド：デモコントロールパネル
      const demoPanel = document.getElementById('demo-member-panel');
      if (!state.user) {
        demoPanel.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold text-rose-700">状態：未ログイン（ゲスト）</span>
            <span class="text-xs text-slate-500">レンタルには登録必須</span>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <button onclick="openAuthModal('register')" class="py-2 px-3 rounded-xl bg-teal-600 text-white text-xs font-bold">新規会員登録</button>
            <button onclick="quickDemoLogin()" class="py-2 px-3 rounded-xl bg-white border border-slate-300 text-navy-900 text-xs font-extrabold">⚡ デモ会員で即ログイン</button>
          </div>
        `;
      } else {
        demoPanel.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold text-emerald-700">✓ ログイン中：${state.user.name}様</span>
            <button onclick="handleLogout()" class="text-xs text-slate-500 underline font-semibold">ログアウト</button>
          </div>
          <p class="text-xs text-slate-600 font-semibold">テスト用プラン切替：</p>
          <div class="grid grid-cols-2 gap-2">
            <button onclick="setAppPlan('sub')"
              class="p-2 rounded-xl border-2 ${state.plan === 'sub' && state.subActive ? 'border-teal-600 bg-white' : 'border-slate-200 bg-white/60'} text-left transition">
              <span class="text-xs font-extrabold text-teal-700 block">サブスク会員</span>
              <span class="text-xs text-slate-500">年額6,600円前払済</span>
            </button>
            <button onclick="setAppPlan('payg')"
              class="p-2 rounded-xl border-2 ${state.plan === 'payg' || !state.subActive ? 'border-navy-900 bg-white' : 'border-slate-200 bg-white/60'} text-left transition">
              <span class="text-xs font-extrabold text-navy-900 block">都度利用プラン</span>
              <span class="text-xs text-slate-500">200円＋補償1,000円</span>
            </button>
          </div>
        `;
      }

      // アプリヘッダーバッジ
      const headerBadge = document.getElementById('app-header-plan-badge');
      if (!state.user) {
        headerBadge.textContent = '未ログイン';
        headerBadge.className = 'px-2.5 py-1 rounded-full text-xs font-bold bg-rose-50 text-rose-700 border border-rose-200';
      } else if (state.plan === 'sub' && state.subActive) {
        headerBadge.textContent = 'サブスク会員';
        headerBadge.className = 'px-2.5 py-1 rounded-full text-xs font-bold bg-teal-50 text-teal-800 border border-teal-200';
      } else {
        headerBadge.textContent = '都度利用会員';
        headerBadge.className = 'px-2.5 py-1 rounded-full text-xs font-bold bg-amber-50 text-amber-800 border border-amber-200';
      }

      // ホーム画面：会員ステータスカード
      const planCard = document.getElementById('app-plan-card');
      const scanBtnLabel = document.getElementById('btn-scan-label');
      if (!state.user) {
        planCard.innerHTML = `
          <div class="flex items-center justify-between gap-2">
            <div>
              <span class="text-xs font-extrabold text-navy-900 block">ようこそ「レンカチ」へ</span>
              <span class="text-xs text-slate-500">QRレンタルには会員登録が必要です</span>
            </div>
            <button onclick="openAuthModal('register')" class="px-3 py-1.5 rounded-xl bg-teal-600 text-white text-xs font-bold shrink-0">
              登録 / ログイン
            </button>
          </div>
        `;
        scanBtnLabel.textContent = '会員登録・ログインして借りる';
      } else if (state.plan === 'sub' && state.subActive) {
        planCard.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold text-teal-800">${state.user.name}様（年額サブスク有効）</span>
            <span class="text-xs text-emerald-600 font-extrabold">● 追加料金 0円</span>
          </div>
          <p class="text-xs text-slate-500 mt-1">年額6,600円前払い済み・利用${state.subElapsedMonths}ヶ月目</p>
        `;
        scanBtnLabel.textContent = '自販機QRをスキャンして借りる';
      } else {
        planCard.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold text-navy-900">${state.user.name}様（都度利用プラン）</span>
            <span class="text-xs text-amber-800 font-extrabold">前払い 1,200円</span>
          </div>
          <p class="text-xs text-slate-500 mt-1">基礎200円 ＋ 紛失補償1,000円（返却時1,000円自動返金）</p>
        `;
        scanBtnLabel.textContent = '自販機QRをスキャンして借りる';
      }

      // お気に入りの香り設定ピル
      const favPills = document.getElementById('app-favorite-scent-pills');
      favPills.innerHTML = SCENTS.map(s => {
        const isFav = state.favoriteScentId === s.id;
        return `
          <button onclick="setFavoriteScent('${s.id}')"
            class="shrink-0 px-2.5 py-1.5 rounded-xl text-xs font-bold border transition flex items-center gap-1 ${isFav ? s.badgeBg + ' ' + s.badgeText + ' ' + s.borderClass + ' shadow-2xs' : 'bg-slate-50 text-slate-600 border-slate-200 hover:bg-slate-100'}">
            <span>${s.icon}</span>
            <span>${s.shortName}</span>
            ${isFav ? '<span>★</span>' : ''}
          </button>
        `;
      }).join('');

      // レンタル中カード vs スキャンCTA
      const activeCard = document.getElementById('app-active-rental-card');
      const scanCtaCard = document.getElementById('app-scan-cta-card');
      if (state.activeRental) {
        const scent = getScentById(state.activeRental.scentId);
        activeCard.classList.remove('hidden');
        scanCtaCard.classList.add('hidden');
        document.getElementById('active-scent-icon').textContent = scent.icon;
        document.getElementById('active-scent-icon').className = `w-12 h-12 rounded-xl flex items-center justify-center text-2xl shrink-0 border-2 border-white/40 ${scent.badgeBg}`;
        document.getElementById('active-scent-badge').textContent = `${scent.icon} ${scent.name}`;
        document.getElementById('active-scent-badge').className = `inline-block px-2 py-0.5 rounded-md text-xs font-extrabold ${scent.badgeBg} ${scent.badgeText}`;
        document.getElementById('active-cloth-name').textContent = scent.fabric;
        document.getElementById('active-machine-name').textContent = `貸出機：${state.activeRental.machineName}`;
        document.getElementById('active-deposit-notice').classList.toggle('hidden', !state.activeRental.isPaygDepositHeld);
      } else {
        activeCard.classList.add('hidden');
        scanCtaCard.classList.remove('hidden');
      }

      // ホーム画面の注目スポット（東京CPA会計学院 東京中野校を含む上位2件）
      const nearbyList = document.getElementById('app-home-nearby-list');
      nearbyList.innerHTML = state.machines.slice(0, 2).map(m => {
        const total = getMachineTotalStock(m);
        const scentIcons = SCENTS.map(s => {
          const cnt = m.scentStock[s.id] || 0;
          return `<span class="text-xs ${cnt > 0 ? 'opacity-100' : 'opacity-25 grayscale'}" title="${s.name}: ${cnt}枚">${s.icon}${cnt}</span>`;
        }).join('');

        return `
          <div class="p-2.5 rounded-xl ${m.featured ? 'bg-teal-50/70 border border-teal-200' : 'bg-slate-50 border border-slate-200'} space-y-1.5">
            <div class="flex items-center justify-between gap-1">
              <p class="text-xs font-extrabold text-navy-900 truncate">${m.name}</p>
              <span class="px-2 py-0.5 rounded-md bg-emerald-100 text-emerald-800 text-xs font-extrabold shrink-0">計 ${total}枚</span>
            </div>
            <div class="flex items-center justify-between text-xs text-slate-500">
              <span class="truncate">${m.access}</span>
              <div class="flex items-center gap-1.5 shrink-0 font-bold text-slate-700">${scentIcons}</div>
            </div>
          </div>
        `;
      }).join('');

      // 探すタブ描画
      renderAppSpotsList();

      // マイページ・履歴タブ描画
      document.getElementById('account-guest-box').classList.toggle('hidden', !!state.user);
      document.getElementById('account-member-box').classList.toggle('hidden', !state.user);

      if (state.user) {
        document.getElementById('member-card-name').textContent = `${state.user.name} 様`;
        document.getElementById('member-card-email').textContent = state.user.email;
        document.getElementById('member-card-id').textContent = `ID: ${state.user.id}`;

        const isSub = (state.plan === 'sub' && state.subActive);
        document.getElementById('account-sub-details').classList.toggle('hidden', !isSub);
        document.getElementById('account-payg-details').classList.toggle('hidden', isSub);
        document.getElementById('account-status-badge').textContent = isSub ? '年額契約中' : '都度利用';
        document.getElementById('account-elapsed-months').textContent = `${state.subElapsedMonths}ヶ月目`;

        // マイページ内解約シミュレーター初期化
        const inlineSlider = document.getElementById('inline-cancel-slider');
        if (inlineSlider) {
          inlineSlider.value = state.subElapsedMonths;
          updateInlineCancelSim(state.subElapsedMonths);
        }

        // 履歴ログ描画
        const historyList = document.getElementById('app-history-list');
        historyList.innerHTML = state.history.map(h => {
          const badgeStyle = h.badgeType === 'refund'
            ? 'bg-emerald-100 text-emerald-800'
            : h.badgeType === 'deposit'
              ? 'bg-amber-100 text-amber-900'
              : 'bg-slate-100 text-slate-700';
          const scentObj = h.scentId ? getScentById(h.scentId) : null;
          const scentTag = scentObj
            ? `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded mt-1 text-xs ${scentObj.badgeBg} ${scentObj.badgeText} font-bold">${scentObj.icon} ${scentObj.name}</span>`
            : '';

          return `
            <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-2">
              <div>
                <span class="text-slate-400 block text-xs">${h.date}</span>
                <span class="font-bold text-navy-900 block">${h.title}</span>
                ${scentTag}
              </div>
              <div class="text-right shrink-0">
                <span class="font-extrabold text-navy-900 block">${h.amount}</span>
                <span class="inline-block px-2 py-0.5 rounded text-xs font-bold mt-0.5 ${badgeStyle}">${h.badge}</span>
              </div>
            </div>
          `;
        }).join('');
      }
    }

    function renderAppSpotsList() {
      const filterBar = document.getElementById('spot-scent-filter-bar');
      if (filterBar) {
        const allBtn = `<button onclick="setSpotScentFilter('all')" class="shrink-0 px-2.5 py-1 rounded-lg text-xs font-bold border ${state.spotScentFilter === 'all' ? 'bg-teal-600 text-white border-teal-600' : 'bg-slate-50 text-slate-600 border-slate-200'}">すべて</button>`;
        const scentBtns = SCENTS.map(s => {
          const active = state.spotScentFilter === s.id;
          return `<button onclick="setSpotScentFilter('${s.id}')" class="shrink-0 px-2.5 py-1 rounded-lg text-xs font-bold border ${active ? s.badgeBg + ' ' + s.badgeText + ' ' + s.borderClass : 'bg-slate-50 text-slate-600 border-slate-200'}">${s.icon} ${s.shortName}</button>`;
        }).join('');
        filterBar.innerHTML = allBtn + scentBtns;
      }

      const query = document.getElementById('spot-search-input')?.value || '';
      const container = document.getElementById('app-spots-full-list');
      const filtered = state.machines.filter(m => {
        const matchText =
          m.name.toLowerCase().includes(query.toLowerCase()) ||
          m.area.toLowerCase().includes(query.toLowerCase()) ||
          m.access.toLowerCase().includes(query.toLowerCase());
        const matchScent = state.spotScentFilter === 'all' || (m.scentStock[state.spotScentFilter] || 0) > 0;
        return matchText && matchScent;
      });

      container.innerHTML = filtered.map(m => {
        const total = getMachineTotalStock(m);
        const scentChips = SCENTS.map(s => {
          const cnt = m.scentStock[s.id] || 0;
          return `
            <div class="flex items-center justify-between px-2 py-1 rounded-lg border text-xs ${cnt > 0 ? s.cardBg + ' ' + s.borderClass + ' text-navy-900' : 'bg-slate-100 border-slate-200 text-slate-400'}">
              <span>${s.icon} ${s.shortName}</span>
              <span class="font-extrabold">${cnt > 0 ? cnt + '枚' : '完売'}</span>
            </div>
          `;
        }).join('');

        return `
          <div class="bg-white rounded-2xl p-3.5 border ${m.featured ? 'border-2 border-teal-600 bg-teal-50/20' : 'border-slate-200'} shadow-xs space-y-2.5">
            <div class="flex items-start justify-between gap-2">
              <div>
                <span class="text-xs font-extrabold text-teal-700">エリア：${m.area} ｜ ${m.access}</span>
                <h4 class="text-sm font-extrabold text-navy-900 mt-0.5">${m.name}</h4>
              </div>
              <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-extrabold shrink-0">
                在庫 ${total}/${m.capacity}
              </span>
            </div>
            <div class="grid grid-cols-2 gap-1.5">
              ${scentChips}
            </div>
            <div class="flex items-center justify-between pt-2 border-t border-slate-100 text-xs">
              <span class="text-slate-500 font-semibold">返却空き枠：<strong>${m.returnSlots}枠</strong></span>
              <button onclick="openQrWithMachine(${m.id})"
                class="px-3 py-1.5 rounded-lg bg-teal-600 text-white font-extrabold hover:bg-teal-700 transition">
                ここでQRレンタル
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    // =========================================================================
    // 8. QRスキャン＆香り選択レンタル処理
    // =========================================================================
    function handleAppScanClick() {
      if (!state.user) {
        openAuthModal('register');
        showToast('会員登録が必要です', 'QRレンタルを利用するには、新規会員登録またはログインを行ってください。', 'info');
        return;
      }
      if (state.activeRental) {
        showToast('すでにレンタル中です', '1度にレンタルできるハンカチは1枚までです。先に返却してください。', 'warning');
        return;
      }
      openQrScannerModal();
    }

    function openQrWithMachine(machineId) {
      if (!state.user) {
        openAuthModal('register');
        showToast('会員登録が必要です', '新規会員登録またはログイン後にレンタルできます。', 'info');
        return;
      }
      if (state.activeRental) {
        showToast('すでにレンタル中です', '1度にレンタルできるハンカチは1枚までです。先に返却してください。', 'warning');
        switchAppTab('home');
        return;
      }
      switchGlobalMode('app');
      switchAppTab('home');
      openQrScannerModal();
      document.getElementById('qr-machine-select').value = String(machineId);
    }

    function openQrScannerModal() {
      populateMachineSelectOptions();
      document.getElementById('modal-qr-scanner').classList.remove('hidden');
      document.getElementById('qr-step-camera').classList.remove('hidden');
      document.getElementById('qr-step-select').classList.add('hidden');
    }

    function closeQrScannerModal() {
      document.getElementById('modal-qr-scanner').classList.add('hidden');
    }

    function simulateQrDetected() {
      const machineId = parseInt(document.getElementById('qr-machine-select').value, 10);
      const machine = state.machines.find(m => m.id === machineId) || state.machines[0];

      document.getElementById('qr-connected-machine').textContent = `${machine.name}（${machine.access}）`;
      document.getElementById('qr-step-camera').classList.add('hidden');
      document.getElementById('qr-step-select').classList.remove('hidden');

      let defaultSelectedId = state.favoriteScentId;
      if ((machine.scentStock[defaultSelectedId] || 0) <= 0) {
        const firstAvailable = SCENTS.find(s => (machine.scentStock[s.id] || 0) > 0);
        defaultSelectedId = firstAvailable ? firstAvailable.id : SCENTS[0].id;
      }

      const optionsContainer = document.getElementById('qr-scent-options-list');
      optionsContainer.innerHTML = SCENTS.map(s => {
        const stock = machine.scentStock[s.id] || 0;
        const isOut = stock <= 0;
        const isChecked = !isOut && s.id === defaultSelectedId;

        return `
          <label class="flex items-center justify-between gap-2 p-2.5 rounded-xl border transition ${isOut ? 'bg-slate-100 border-slate-200 opacity-55 cursor-not-allowed' : isChecked ? s.cardBg + ' ' + s.borderClass + ' border-2 cursor-pointer' : 'bg-white border-slate-200 hover:bg-slate-50 cursor-pointer'}">
            <div class="flex items-center gap-2.5 min-w-0">
              <input type="radio" name="scent_choice" value="${s.id}" ${isChecked ? 'checked' : ''} ${isOut ? 'disabled' : ''} class="accent-teal-600 shrink-0">
              <span class="w-8 h-8 rounded-lg ${s.badgeBg} flex items-center justify-center text-lg shrink-0">${s.icon}</span>
              <div class="text-xs min-w-0">
                <span class="font-extrabold text-navy-900 block truncate">${s.name}</span>
                <span class="text-slate-500 block truncate">${s.tagline}</span>
              </div>
            </div>
            <span class="px-2 py-0.5 rounded-md text-xs font-extrabold shrink-0 ${isOut ? 'bg-slate-200 text-slate-500' : 'bg-emerald-100 text-emerald-800'}">
              ${isOut ? '在庫切れ' : `残${stock}`}
            </span>
          </label>
        `;
      }).join('');

      const summaryBox = document.getElementById('qr-checkout-summary');
      const isSub = (state.plan === 'sub' && state.subActive);
      if (isSub) {
        summaryBox.innerHTML = `
          <div class="flex justify-between font-extrabold text-teal-800">
            <span>今回のお支払い額（サブスク適用）</span>
            <span>0円</span>
          </div>
          <p class="text-slate-500 text-xs">年額6,600円前払い済みのため追加決済は発生しません。</p>
        `;
      } else {
        summaryBox.innerHTML = `
          <div class="flex justify-between text-slate-700 font-semibold">
            <span>レンタル基礎料金</span>
            <span>200円</span>
          </div>
          <div class="flex justify-between text-amber-800 font-bold">
            <span>紛失時補償デポジット（返却時返金）</span>
            <span>1,000円</span>
          </div>
          <div class="flex justify-between font-extrabold text-navy-900 pt-1 border-t border-slate-200">
            <span>前払い決済合計</span>
            <span>1,200円</span>
          </div>
        `;
      }
    }

    function confirmDispenseHandkerchief() {
      const machineId = parseInt(document.getElementById('qr-machine-select').value, 10);
      const machine = state.machines.find(m => m.id === machineId) || state.machines[0];
      const checkedRadio = document.querySelector('input[name="scent_choice"]:checked');

      if (!checkedRadio) {
        showToast('在庫切れです', '別の香りまたは別の自販機をお選びください。', 'warning');
        return;
      }

      const scentId = checkedRadio.value;
      const scent = getScentById(scentId);
      const isPayg = !(state.plan === 'sub' && state.subActive);

      if (machine.scentStock[scentId] > 0) {
        machine.scentStock[scentId] -= 1;
        machine.returnSlots += 1;
      }

      state.activeRental = {
        scentId,
        machineId: machine.id,
        machineName: machine.name,
        startTime: Date.now(),
        isPaygDepositHeld: isPayg
      };

      const today = '2026/12/01';
      if (isPayg) {
        state.history.unshift({
          date: today,
          title: `都度レンタル開始（${machine.name}）`,
          scentId,
          amount: '-1,200円',
          badge: '基礎200円+補償1,000円',
          badgeType: 'deposit'
        });
        showToast(
          `${scent.icon} ${scent.name} を取り出しました！`,
          '1,200円（基礎200円＋紛失補償1,000円）を決済しました。返却時に1,000円が自動返金されます。',
          'info'
        );
      } else {
        state.history.unshift({
          date: today,
          title: `サブスクレンタル開始（${machine.name}）`,
          scentId,
          amount: '0円',
          badge: 'サブスク利用',
          badgeType: 'neutral'
        });
        showToast(
          `${scent.icon} ${scent.name} を取り出しました！`,
          `${machine.name} の取り出し口から清潔なハンカチをお受け取りください。`,
          'success'
        );
      }

      startRentalTimer();
      closeQrScannerModal();
      renderAllAppViews();
      renderLpSpots();
    }

    function startRentalTimer() {
      if (state.timerInterval) clearInterval(state.timerInterval);
      state.timerInterval = setInterval(() => {
        if (!state.activeRental) return;
        const diffSec = Math.floor((Date.now() - state.activeRental.startTime) / 1000);
        const hrs = String(Math.floor(diffSec / 3600)).padStart(2, '0');
        const mins = String(Math.floor((diffSec % 3600) / 60)).padStart(2, '0');
        const secs = String(diffSec % 60).padStart(2, '0');
        const el = document.getElementById('active-rental-timer');
        if (el) el.textContent = `経過 ${hrs}:${mins}:${secs}`;
      }, 1000);
    }

    // =========================================================================
    // 9. 返却＆補償デポジット1,000円自動返金処理
    // =========================================================================
    function openReturnModal() {
      if (!state.activeRental) return;
      populateMachineSelectOptions();
      document.getElementById('modal-return').classList.remove('hidden');
      const preview = document.getElementById('return-refund-preview');
      if (state.activeRental.isPaygDepositHeld) {
        preview.innerHTML = `
          <strong>都度利用デポジット自動返金：</strong><br>
          返却確定と同時に、お預かりしていた紛失補償額 <strong>1,000円</strong> が自動返金されます（実質負担 200円）。
        `;
      } else {
        preview.innerHTML = `
          <strong>サブスクリプション会員：</strong><br>
          洗濯不要でそのまま返却完了となります（追加料金 0円）。
        `;
      }
    }

    function closeReturnModal() {
      document.getElementById('modal-return').classList.add('hidden');
    }

    function completeReturnProcess() {
      if (!state.activeRental) return;
      const returnMachineId = parseInt(document.getElementById('return-machine-select').value, 10);
      const returnMachine = state.machines.find(m => m.id === returnMachineId) || state.machines[0];
      const wasPayg = state.activeRental.isPaygDepositHeld;
      const rentedScentId = state.activeRental.scentId;

      if (returnMachine.returnSlots > 0) {
        returnMachine.returnSlots -= 1;
      }

      const today = '2026/12/01';
      if (wasPayg) {
        state.history.unshift({
          date: today,
          title: `返却完了・補償デポジット自動返金（${returnMachine.name}）`,
          scentId: rentedScentId,
          amount: '+1,000円',
          badge: '補償額1,000円返金済',
          badgeType: 'refund'
        });
        showToast(
          '返却完了＆補償額1,000円を自動返金！',
          '紛失時補償デポジット1,000円が自動返金されました（実質利用料 200円）。',
          'success'
        );
      } else {
        state.history.unshift({
          date: today,
          title: `ハンカチ返却完了（${returnMachine.name}）`,
          scentId: rentedScentId,
          amount: '0円',
          badge: '返却済',
          badgeType: 'success'
        });
        showToast(
          '返却が完了しました！',
          `${returnMachine.name} への返却を確認しました。ご利用ありがとうございました。`,
          'success'
        );
      }

      if (state.timerInterval) clearInterval(state.timerInterval);
      state.activeRental = null;
      closeReturnModal();
      renderAllAppViews();
      renderLpSpots();
    }

    // =========================================================================
    // 10. マイページ内サブスク途中解約シミュレーター＆返金実行
    // =========================================================================
    function updateInlineCancelSim(val) {
      const m = parseInt(val, 10);
      const used = m * 550;
      const refund = 6600 - used;
      document.getElementById('inline-cancel-months-label').textContent = `${m}ヶ月利用`;
      document.getElementById('inline-cancel-used').textContent = `${used.toLocaleString()}円`;
      document.getElementById('inline-cancel-refund').textContent = `${refund.toLocaleString()}円`;
    }

    function executeInlineSubscriptionCancel() {
      const m = parseInt(document.getElementById('inline-cancel-slider').value, 10);
      const used = m * 550;
      const refund = 6600 - used;

      state.subActive = false;
      state.plan = 'payg';
      state.history.unshift({
        date: '2026/12/01',
        title: `サブスク中途解約返金（利用${m}ヶ月分 ${used.toLocaleString()}円差引）`,
        scentId: null,
        amount: `+${refund.toLocaleString()}円`,
        badge: '解約返金完了',
        badgeType: 'refund'
      });

      renderAllAppViews();
      showToast(
        `解約完了・${refund.toLocaleString()}円を返金しました`,
        `年額6,600円からご利用${m}ヶ月分（${used.toLocaleString()}円）を差し引いた残額を自動返金しました。`,
        'success'
      );
    }

    // =========================================================================
    // 初期化
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      populateMachineSelectOptions();
      renderGlobalAuthArea();
      renderLpScents();
      renderLpSpots();
      updateLpSubSimulator(4);
      renderAllAppViews();
    });
  </script>
</body>
</html>
