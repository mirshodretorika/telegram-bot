[Uploading index.html…]()
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>USTOZGRAM — Real-vaqt Muloqot Platformasi</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Tone.js for crisp notification sounds -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        tg: {
                            blue: '#2AABEE',
                            darkBlue: '#229ED9',
                            bgLight: '#F4F4F5',
                            bgDark: '#0E1621',
                            panelDark: '#17212B',
                            hoverDark: '#202B36',
                            bubbleOutLight: '#EEFFDE',
                            bubbleOutDark: '#2B5278',
                            bubbleInDark: '#182533',
                            accentDark: '#6AB2F2'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            font-family: 'Inter', sans-serif;
            overflow: hidden;
            user-select: none;
        }
        .selectable-text {
            user-select: text;
        }

        /* Custom Telegram Wallpaper Pattern */
        .chat-wallpaper-light {
            background-color: #E6EBEF;
            background-image: radial-gradient(#cbd5e1 1px, transparent 1px), radial-gradient(#cbd5e1 1px, #E6EBEF 1px);
            background-size: 28px 28px;
            background-position: 0 0, 14px 14px;
        }
        .chat-wallpaper-dark {
            background-color: #0E1621;
            background-image: radial-gradient(#1e2c3a 1px, transparent 1px), radial-gradient(#1e2c3a 1px, #0E1621 1px);
            background-size: 28px 28px;
            background-position: 0 0, 14px 14px;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(156, 163, 175, 0.4);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(156, 163, 175, 0.7);
        }

        /* Message Bubble Tails & Animations */
        @keyframes msgPop {
            0% { opacity: 0; transform: translateY(8px) scale(0.98); }
            100% { opacity: 1; transform: translateY(0) scale(1); }
        }
        .msg-animate {
            animation: msgPop 0.18s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes pulseHighlight {
            0%, 100% { background-color: transparent; }
            50% { background-color: rgba(42, 171, 238, 0.25); }
        }
        .highlight-msg {
            animation: pulseHighlight 1.4s ease-in-out;
        }

        /* Typing indicator dots */
        .typing-dot {
            animation: typingBounce 1.4s infinite ease-in-out both;
        }
        .typing-dot:nth-child(1) { animation-delay: -0.32s; }
        .typing-dot:nth-child(2) { animation-delay: -0.16s; }
        @keyframes typingBounce {
            0%, 80%, 100% { transform: scale(0); }
            40% { transform: scale(1); }
        }
    </style>
</head>
<body class="bg-slate-100 dark:bg-tg-bgDark text-slate-900 dark:text-slate-100 h-screen w-screen flex flex-col">

    <!-- GLOBAL TOAST / NOTIFICATION BANNER -->
    <div id="toast-container" class="fixed top-4 right-4 z-[100] flex flex-col gap-2 pointer-events-none"></div>

    <!-- ==================== AUTH / REGISTRATION SCREEN ==================== -->
    <div id="auth-screen" class="fixed inset-0 z-50 flex items-center justify-center bg-gradient-to-br from-sky-500 via-tg-blue to-indigo-600 p-4">
        <div class="bg-white dark:bg-tg-panelDark w-full max-w-md rounded-3xl shadow-2xl p-6 sm:p-8 transition-all">
            <div class="flex flex-col items-center text-center mb-6">
                <div class="w-20 h-20 rounded-full bg-gradient-to-tr from-tg-darkBlue to-sky-400 flex items-center justify-center shadow-lg shadow-sky-500/30 mb-4">
                    <i data-lucide="send" class="w-10 h-10 text-white -ml-1 mt-0.5"></i>
                </div>
                <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-slate-900 dark:text-white">USTOZGRAM</h1>
                <p class="text-sm text-slate-500 dark:text-slate-400 mt-1.5">Tezkor, xavfsiz va zamonaviy muloqot tarmog'i</p>
            </div>

            <!-- Auth Mode Tabs -->
            <div class="grid grid-cols-2 bg-slate-100 dark:bg-tg-bgDark p-1 rounded-2xl mb-6">
                <button type="button" id="tab-register" class="py-2.5 text-sm font-semibold rounded-xl bg-white dark:bg-tg-panelDark text-tg-darkBlue dark:text-tg-accentDark shadow-sm transition-all">
                    Ro'yxatdan o'tish
                </button>
                <button type="button" id="tab-login" class="py-2.5 text-sm font-semibold rounded-xl text-slate-500 dark:text-slate-400 hover:text-slate-700 dark:hover:text-slate-200 transition-all">
                    Kirish (@username)
                </button>
            </div>

            <!-- Registration Form -->
            <form id="register-form" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Ism va familiyangiz</label>
                    <div class="relative">
                        <i data-lucide="user" class="w-4 h-4 text-slate-400 absolute left-3.5 top-3.5"></i>
                        <input type="text" id="reg-fullname" required maxlength="40" placeholder="Masalan: Alisher Navoiy"
                            class="w-full pl-10 pr-4 py-3 rounded-xl bg-slate-50 dark:bg-tg-bgDark border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-tg-blue text-sm transition-colors">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Foydalanuvchi nomi (@username)</label>
                    <div class="relative">
                        <span class="text-tg-blue font-bold absolute left-3.5 top-3">@</span>
                        <input type="text" id="reg-username" required maxlength="24" placeholder="alisher_uz"
                            class="w-full pl-9 pr-10 py-3 rounded-xl bg-slate-50 dark:bg-tg-bgDark border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-tg-blue text-sm font-medium lowercase transition-colors">
                        <div id="username-status-icon" class="absolute right-3.5 top-3.5 hidden"></div>
                    </div>
                    <p id="username-feedback" class="text-xs mt-1.5 text-slate-500 dark:text-slate-400">
                        Faqat lotin harflari, raqamlar va pastki chiziq (_). Takrorlanmas bo'lishi shart.
                    </p>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Bio / Mutaxassislik (ixtiyoriy)</label>
                    <input type="text" id="reg-bio" maxlength="70" placeholder="Masalan: Informatika o'qituvchisi"
                        class="w-full px-4 py-3 rounded-xl bg-slate-50 dark:bg-tg-bgDark border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-tg-blue text-sm transition-colors">
                </div>

                <button type="submit" id="reg-submit-btn"
                    class="w-full py-3.5 rounded-xl bg-tg-blue hover:bg-tg-darkBlue active:scale-[0.99] text-white font-semibold text-sm shadow-lg shadow-sky-500/30 transition-all flex items-center justify-center gap-2">
                    <span>Muloqotni boshlash</span>
                    <i data-lucide="arrow-right" class="w-4 h-4"></i>
                </button>
            </form>

            <!-- Quick Login Form -->
            <form id="login-form" class="space-y-4 hidden">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5">Avval ro'yxatdan o'tgan @username</label>
                    <div class="relative">
                        <span class="text-tg-blue font-bold absolute left-3.5 top-3">@</span>
                        <input type="text" id="login-username" required maxlength="24" placeholder="username"
                            class="w-full pl-9 pr-4 py-3 rounded-xl bg-slate-50 dark:bg-tg-bgDark border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-tg-blue text-sm font-medium lowercase transition-colors">
                    </div>
                    <p id="login-feedback" class="text-xs mt-1.5 text-slate-500 dark:text-slate-400">
                        O'z akkauntingizga kirish uchun foydalanuvchi nomingizni kiriting.
                    </p>
                </div>

                <button type="submit" id="login-submit-btn"
                    class="w-full py-3.5 rounded-xl bg-tg-blue hover:bg-tg-darkBlue active:scale-[0.99] text-white font-semibold text-sm shadow-lg shadow-sky-500/30 transition-all flex items-center justify-center gap-2">
                    <span>Tizimga kirish</span>
                    <i data-lucide="log-in" class="w-4 h-4"></i>
                </button>
            </form>

            <div id="auth-connection-status" class="mt-5 pt-4 border-t border-slate-100 dark:border-slate-800 flex items-center justify-center gap-2 text-xs text-slate-400">
                <span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse" id="server-dot"></span>
                <span id="server-status-text">Serverga ulanmoqda...</span>
            </div>
        </div>
    </div>

    <!-- ==================== MAIN APPLICATION SHELL ==================== -->
    <div id="app-shell" class="hidden flex-1 flex h-full w-full overflow-hidden relative">

        <!-- LEFT SIDEBAR (Chats, Search, Profile) -->
        <aside id="sidebar-panel" class="w-full md:w-[360px] lg:w-[390px] flex-shrink-0 bg-white dark:bg-tg-panelDark border-r border-slate-200 dark:border-slate-800 flex flex-col h-full z-20 transition-transform duration-200">
            
            <!-- Top User Header -->
            <div class="p-3.5 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between gap-2">
                <div class="flex items-center gap-3 min-w-0 cursor-pointer group" onclick="openProfileModal()">
                    <div id="my-avatar" class="w-11 h-11 rounded-full flex items-center justify-center text-white font-bold text-base shadow-sm flex-shrink-0 relative overflow-hidden">
                        U
                    </div>
                    <div class="min-w-0">
                        <div class="flex items-center gap-1.5">
                            <h2 id="my-display-name" class="font-bold text-sm truncate group-hover:text-tg-blue transition-colors">Foydalanuvchi</h2>
                            <span class="w-2 h-2 rounded-full bg-emerald-500 flex-shrink-0" title="Onlayn"></span>
                        </div>
                        <p id="my-username-display" class="text-xs text-tg-darkBlue dark:text-tg-accentDark font-medium truncate">@username</p>
                    </div>
                </div>

                <div class="flex items-center gap-1">
                    <button onclick="openNewGroupModal()" title="Yangi guruh yaratish" class="p-2.5 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-tg-hoverDark hover:text-tg-blue transition-colors">
                        <i data-lucide="users-round" class="w-5 h-5"></i>
                    </button>
                    <button onclick="toggleSound()" id="sound-toggle-btn" title="Ovozli bildirishnomalar" class="p-2.5 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-tg-hoverDark transition-colors">
                        <i data-lucide="volume-2" class="w-5 h-5"></i>
                    </button>
                    <button onclick="toggleDarkMode()" title="Tun / Kun rejimi" class="p-2.5 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-tg-hoverDark transition-colors">
                        <i data-lucide="moon" id="theme-icon" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>

            <!-- Search Bar -->
            <div class="p-3 pb-2">
                <div class="relative">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-3"></i>
                    <input type="text" id="global-search-input" placeholder="Qidirish (@username yoki ism)..."
                        class="w-full pl-10 pr-8 py-2.5 rounded-2xl bg-slate-100 dark:bg-tg-bgDark text-sm focus:outline-none focus:ring-2 focus:ring-tg-blue/40 transition-all">
                    <button id="clear-search-btn" onclick="clearSearch()" class="hidden absolute right-2.5 top-2.5 text-slate-400 hover:text-slate-600">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>

            <!-- Filter Tabs -->
            <div class="flex items-center px-3 border-b border-slate-100 dark:border-slate-800 text-xs font-semibold">
                <button onclick="setChatTab('all')" id="tab-btn-all" class="flex-1 py-2.5 text-tg-blue border-b-2 border-tg-blue transition-colors">
                    Barchasi
                </button>
                <button onclick="setChatTab('private')" id="tab-btn-private" class="flex-1 py-2.5 text-slate-500 dark:text-slate-400 border-b-2 border-transparent hover:text-slate-700 dark:hover:text-slate-200 transition-colors">
                    Shaxsiy
                </button>
                <button onclick="setChatTab('groups')" id="tab-btn-groups" class="flex-1 py-2.5 text-slate-500 dark:text-slate-400 border-b-2 border-transparent hover:text-slate-700 dark:hover:text-slate-200 transition-colors">
                    Guruhlar
                </button>
                <button onclick="setChatTab('users')" id="tab-btn-users" class="flex-1 py-2.5 text-slate-500 dark:text-slate-400 border-b-2 border-transparent hover:text-slate-700 dark:hover:text-slate-200 transition-colors flex items-center justify-center gap-1">
                    <span>Odamlar</span>
                    <span id="online-users-badge" class="px-1.5 py-0.2 rounded-full bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 text-[10px]">0</span>
                </button>
            </div>

            <!-- Chat / Directory List Container -->
            <div id="sidebar-list" class="flex-1 overflow-y-auto p-2 space-y-1">
                <!-- Populated dynamically -->
            </div>
        </aside>

        <!-- RIGHT CHAT AREA -->
        <main id="chat-main-panel" class="hidden md:flex flex-1 flex-col h-full relative bg-slate-100 dark:bg-tg-bgDark">
            
            <!-- Empty State (When no chat selected on desktop) -->
            <div id="no-chat-selected" class="flex-1 flex flex-col items-center justify-center p-6 text-center chat-wallpaper-light dark:chat-wallpaper-dark">
                <div class="bg-white/90 dark:bg-tg-panelDark/90 backdrop-blur-md px-6 py-5 rounded-3xl shadow-lg max-w-sm">
                    <div class="w-14 h-14 rounded-full bg-tg-blue/15 text-tg-blue flex items-center justify-center mx-auto mb-3">
                        <i data-lucide="message-circle" class="w-7 h-7"></i>
                    </div>
                    <h3 class="font-bold text-base mb-1">Muloqotni boshlash uchun chat tanlang</h3>
                    <p class="text-xs text-slate-500 dark:text-slate-400">Chap tarafdan "Umumiy Chat"ga kiring yoki @username orqali do'stlaringizni toping.</p>
                </div>
            </div>

            <!-- Active Chat Container -->
            <div id="active-chat-container" class="hidden flex-1 flex flex-col h-full overflow-hidden">
                
                <!-- Chat Header -->
                <header class="h-16 px-3 sm:px-5 bg-white dark:bg-tg-panelDark border-b border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3 z-10 flex-shrink-0">
                    <div class="flex items-center gap-2.5 min-w-0">
                        <button onclick="closeMobileChat()" class="md:hidden p-2 -ml-1 rounded-xl hover:bg-slate-100 dark:hover:bg-tg-hoverDark text-slate-600 dark:text-slate-300">
                            <i data-lucide="arrow-left" class="w-5 h-5"></i>
                        </button>
                        <div id="active-chat-avatar" onclick="openChatInfoModal()" class="w-10 h-10 rounded-full flex items-center justify-center text-white font-bold text-sm flex-shrink-0 cursor-pointer overflow-hidden">
                            U
                        </div>
                        <div class="min-w-0 cursor-pointer" onclick="openChatInfoModal()">
                            <h2 id="active-chat-title" class="font-bold text-sm sm:text-base truncate">Umumiy Chat</h2>
                            <p id="active-chat-subtitle" class="text-xs text-tg-darkBlue dark:text-tg-accentDark truncate">Yuklanmoqda...</p>
                        </div>
                    </div>

                    <div class="flex items-center gap-1 sm:gap-2">
                        <!-- In-chat Search Toggle -->
                        <div id="in-chat-search-box" class="hidden items-center bg-slate-100 dark:bg-tg-bgDark rounded-xl px-2.5 py-1.5">
                            <input type="text" id="in-chat-search-input" placeholder="Xabar qidirish..." class="bg-transparent text-xs focus:outline-none w-28 sm:w-40">
                            <button onclick="toggleInChatSearch()" class="text-slate-400 hover:text-slate-600 ml-1">
                                <i data-lucide="x" class="w-3.5 h-3.5"></i>
                            </button>
                        </div>
                        <button onclick="toggleInChatSearch()" id="in-chat-search-btn" title="Chat ichidan qidirish" class="p-2 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-tg-hoverDark transition-colors">
                            <i data-lucide="search" class="w-5 h-5"></i>
                        </button>
                        <button onclick="openChatInfoModal()" title="Chat ma'lumotlari" class="p-2 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-tg-hoverDark transition-colors">
                            <i data-lucide="info" class="w-5 h-5"></i>
                        </button>
                    </div>
                </header>

                <!-- Pinned Message Banner -->
                <div id="pinned-banner" class="hidden bg-white/95 dark:bg-tg-panelDark/95 backdrop-blur border-b border-slate-200 dark:border-slate-800 px-4 py-2 flex items-center justify-between gap-3 cursor-pointer hover:bg-slate-50 dark:hover:bg-tg-hoverDark transition-colors z-10">
                    <div class="flex items-center gap-2.5 min-w-0 flex-1" onclick="scrollToPinned()">
                        <div class="w-1 h-8 rounded-full bg-tg-blue flex-shrink-0"></div>
                        <div class="min-w-0">
                            <div class="text-[11px] font-bold text-tg-blue flex items-center gap-1">
                                <i data-lucide="pin" class="w-3 h-3"></i>
                                <span>Qadalgan xabar</span>
                            </div>
                            <p id="pinned-banner-text" class="text-xs text-slate-600 dark:text-slate-300 truncate"></p>
                        </div>
                    </div>
                    <button onclick="unpinCurrentMessage()" title="Qadashdan olish" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-500 hover:bg-slate-100 dark:hover:bg-slate-800">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- Messages Feed -->
                <div id="messages-feed" class="flex-1 overflow-y-auto p-3 sm:p-5 space-y-2.5 chat-wallpaper-light dark:chat-wallpaper-dark relative">
                    <!-- Messages rendered here -->
                </div>

                <!-- Scroll to bottom floating button -->
                <button id="scroll-bottom-btn" onclick="scrollToBottom(true)" class="hidden absolute bottom-24 right-5 w-10 h-10 rounded-full bg-white dark:bg-tg-panelDark shadow-lg border border-slate-200 dark:border-slate-700 flex items-center justify-center text-slate-600 dark:text-slate-200 hover:text-tg-blue transition-all z-20">
                    <i data-lucide="chevron-down" class="w-5 h-5"></i>
                </button>

                <!-- Reply / Edit Preview Bar -->
                <div id="reply-edit-bar" class="hidden bg-white dark:bg-tg-panelDark border-t border-slate-200 dark:border-slate-800 px-4 py-2 flex items-center justify-between gap-3">
                    <div class="flex items-center gap-2.5 min-w-0">
                        <i id="reply-edit-icon" data-lucide="reply" class="w-4 h-4 text-tg-blue flex-shrink-0"></i>
                        <div class="border-l-2 border-tg-blue pl-2.5 min-w-0">
                            <p id="reply-edit-title" class="text-xs font-bold text-tg-blue truncate">Javob berish</p>
                            <p id="reply-edit-preview" class="text-xs text-slate-500 dark:text-slate-400 truncate"></p>
                        </div>
                    </div>
                    <button onclick="cancelReplyOrEdit()" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-600 dark:hover:text-slate-200">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- Emoji Picker Popover -->
                <div id="emoji-picker" class="hidden absolute bottom-20 left-3 sm:left-5 bg-white dark:bg-tg-panelDark border border-slate-200 dark:border-slate-700 rounded-2xl shadow-2xl p-3 w-72 z-30">
                    <div class="text-xs font-semibold text-slate-400 mb-2 px-1">Emojilar va Stikerlar</div>
                    <div id="emoji-grid" class="grid grid-cols-7 gap-1 max-h-48 overflow-y-auto text-xl">
                        <!-- Populated via JS -->
                    </div>
                </div>

                <!-- Message Input Footer -->
                <footer class="bg-white dark:bg-tg-panelDark border-t border-slate-200 dark:border-slate-800 p-2.5 sm:px-4 sm:py-3 flex items-end gap-2 z-20 flex-shrink-0">
                    <!-- Hidden Image Input -->
                    <input type="file" id="image-upload-input" accept="image/*" class="hidden" onchange="handleImageSelected(event)">
                    
                    <button type="button" onclick="document.getElementById('image-upload-input').click()" title="Rasm yuborish" class="p-2.5 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-tg-hoverDark hover:text-tg-blue transition-colors flex-shrink-0">
                        <i data-lucide="image" class="w-5 h-5"></i>
                    </button>

                    <button type="button" onclick="toggleEmojiPicker()" title="Emoji tanlash" class="p-2.5 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-tg-hoverDark hover:text-amber-500 transition-colors flex-shrink-0">
                        <i data-lucide="smile" class="w-5 h-5"></i>
                    </button>

                    <div class="flex-1 bg-slate-100 dark:bg-tg-bgDark rounded-2xl px-3.5 py-2 flex items-center">
                        <textarea id="message-input" rows="1" placeholder="Xabar yozing..."
                            class="w-full bg-transparent text-sm focus:outline-none resize-none max-h-32 leading-relaxed"></textarea>
                    </div>

                    <button type="button" id="send-message-btn" onclick="sendMessage()" title="Yuborish"
                        class="p-3 rounded-2xl bg-tg-blue hover:bg-tg-darkBlue active:scale-95 text-white shadow-md shadow-sky-500/25 transition-all flex-shrink-0">
                        <i data-lucide="send" class="w-5 h-5"></i>
                    </button>
                </footer>
            </div>
        </main>
    </div>

    <!-- ==================== IMAGE PREVIEW & CAPTION MODAL ==================== -->
    <div id="image-send-modal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-tg-panelDark w-full max-w-md rounded-3xl shadow-2xl overflow-hidden animate-fadeIn">
            <div class="p-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <h3 class="font-bold text-base">Rasm yuborish</h3>
                <button onclick="closeImageSendModal()" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-4 bg-slate-100 dark:bg-tg-bgDark flex items-center justify-center max-h-80 overflow-hidden">
                <img id="image-send-preview" src="" alt="Preview" class="max-h-72 rounded-xl object-contain shadow">
            </div>
            <div class="p-4 space-y-3">
                <input type="text" id="image-caption-input" placeholder="Rasmga izoh qo'shing (ixtiyoriy)..."
                    class="w-full px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-tg-bgDark text-sm focus:outline-none focus:ring-2 focus:ring-tg-blue">
                <div class="flex justify-end gap-2">
                    <button onclick="closeImageSendModal()" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
                        Bekor qilish
                    </button>
                    <button id="confirm-send-image-btn" onclick="confirmSendImage()" class="px-5 py-2.5 rounded-xl bg-tg-blue hover:bg-tg-darkBlue text-white text-sm font-semibold flex items-center gap-2 shadow-md">
                        <span>Yuborish</span>
                        <i data-lucide="send" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== LIGHTBOX FULL IMAGE MODAL ==================== -->
    <div id="lightbox-modal" onclick="closeLightbox()" class="hidden fixed inset-0 z-[60] bg-black/90 backdrop-blur-md flex flex-col items-center justify-center p-4">
        <button onclick="closeLightbox()" class="absolute top-4 right-4 p-3 rounded-full bg-white/10 hover:bg-white/20 text-white">
            <i data-lucide="x" class="w-6 h-6"></i>
        </button>
        <img id="lightbox-img" src="" alt="Full view" class="max-w-full max-h-[85vh] rounded-xl shadow-2xl object-contain" onclick="event.stopPropagation()">
        <p id="lightbox-caption" class="text-white text-sm mt-3 text-center max-w-xl"></p>
    </div>

    <!-- ==================== NEW GROUP MODAL ==================== -->
    <div id="new-group-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-tg-panelDark w-full max-w-md rounded-3xl shadow-2xl p-6">
            <div class="flex items-center justify-between mb-4">
                <h3 class="font-bold text-lg">Yangi guruh yaratish</h3>
                <button onclick="closeNewGroupModal()" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="create-group-form" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1.5">Guruh nomi</label>
                    <input type="text" id="group-name-input" required maxlength="40" placeholder="Masalan: Matematika Ustozlari"
                        class="w-full px-4 py-3 rounded-xl bg-slate-100 dark:bg-tg-bgDark text-sm focus:outline-none focus:ring-2 focus:ring-tg-blue">
                </div>
                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1.5">Guruh tavsifi</label>
                    <input type="text" id="group-desc-input" maxlength="80" placeholder="Guruh maqsadi haqida qisqacha..."
                        class="w-full px-4 py-3 rounded-xl bg-slate-100 dark:bg-tg-bgDark text-sm focus:outline-none focus:ring-2 focus:ring-tg-blue">
                </div>
                <button type="submit" class="w-full py-3 rounded-xl bg-tg-blue hover:bg-tg-darkBlue text-white font-semibold text-sm shadow-lg shadow-sky-500/25">
                    Guruhni yaratish
                </button>
            </form>
        </div>
    </div>

    <!-- ==================== USER PROFILE & SETTINGS MODAL ==================== -->
    <div id="profile-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-tg-panelDark w-full max-w-md rounded-3xl shadow-2xl p-6">
            <div class="flex items-center justify-between mb-5">
                <h3 class="font-bold text-lg">Mening profilim</h3>
                <button onclick="closeProfileModal()" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="flex flex-col items-center text-center mb-5">
                <div class="relative group cursor-pointer" onclick="document.getElementById('avatar-upload-input').click()">
                    <div id="profile-modal-avatar" class="w-20 h-20 rounded-full flex items-center justify-center text-white font-bold text-2xl shadow-lg overflow-hidden">
                        U
                    </div>
                    <div class="absolute inset-0 bg-black/40 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity">
                        <i data-lucide="camera" class="w-6 h-6 text-white"></i>
                    </div>
                </div>
                <input type="file" id="avatar-upload-input" accept="image/*" class="hidden" onchange="handleAvatarUpload(event)">
                <p class="text-[11px] text-slate-400 mt-1.5">Rasmni o'zgartirish uchun ustiga bosing</p>
                <p id="profile-modal-username" class="text-sm font-bold text-tg-blue mt-1">@username</p>
            </div>

            <form id="update-profile-form" class="space-y-3.5">
                <div>
                    <label class="block text-xs font-semibold text-slate-500 mb-1">Ism va familiya</label>
                    <input type="text" id="edit-fullname-input" required maxlength="40"
                        class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-tg-bgDark text-sm focus:outline-none focus:ring-2 focus:ring-tg-blue">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-500 mb-1">Bio / Ma'lumot</label>
                    <input type="text" id="edit-bio-input" maxlength="70"
                        class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-tg-bgDark text-sm focus:outline-none focus:ring-2 focus:ring-tg-blue">
                </div>
                <div class="pt-2 flex gap-2">
                    <button type="button" onclick="logoutUser()" class="px-4 py-2.5 rounded-xl bg-rose-500/10 hover:bg-rose-500/20 text-rose-600 dark:text-rose-400 text-sm font-semibold flex items-center gap-1.5">
                        <i data-lucide="log-out" class="w-4 h-4"></i>
                        <span>Chiqish</span>
                    </button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-tg-blue hover:bg-tg-darkBlue text-white text-sm font-semibold">
                        Saqlash
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== CHAT INFO MODAL ==================== -->
    <div id="chat-info-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-tg-panelDark w-full max-w-md rounded-3xl shadow-2xl p-6 max-h-[85vh] flex flex-col">
            <div class="flex items-center justify-between mb-4">
                <h3 class="font-bold text-lg">Ma'lumot</h3>
                <button onclick="closeChatInfoModal()" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div id="chat-info-content" class="overflow-y-auto space-y-4">
                <!-- Filled dynamically -->
            </div>
        </div>
    </div>

    <!-- ==================== MESSAGE CONTEXT ACTION MENU ==================== -->
    <div id="msg-context-menu" class="hidden fixed z-50 bg-white dark:bg-tg-panelDark border border-slate-200 dark:border-slate-700 rounded-2xl shadow-2xl p-1.5 w-48 text-sm">
        <!-- Quick Reactions Row -->
        <div class="flex items-center justify-around py-1.5 px-1 border-b border-slate-100 dark:border-slate-800 mb-1 text-lg">
            <button onclick="reactToContextMsg('👍')" class="hover:scale-125 transition-transform">👍</button>
            <button onclick="reactToContextMsg('❤️')" class="hover:scale-125 transition-transform">❤️</button>
            <button onclick="reactToContextMsg('🔥')" class="hover:scale-125 transition-transform">🔥</button>
            <button onclick="reactToContextMsg('👏')" class="hover:scale-125 transition-transform">👏</button>
            <button onclick="reactToContextMsg('😂')" class="hover:scale-125 transition-transform">😂</button>
            <button onclick="reactToContextMsg('🤩')" class="hover:scale-125 transition-transform">🤩</button>
        </div>
        <button onclick="contextReply()" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-slate-100 dark:hover:bg-tg-hoverDark text-left">
            <i data-lucide="reply" class="w-4 h-4 text-tg-blue"></i>
            <span>Javob berish</span>
        </button>
        <button onclick="contextCopy()" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-slate-100 dark:hover:bg-tg-hoverDark text-left">
            <i data-lucide="copy" class="w-4 h-4 text-slate-400"></i>
            <span>Nusxa olish</span>
        </button>
        <button onclick="contextPin()" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-slate-100 dark:hover:bg-tg-hoverDark text-left">
            <i data-lucide="pin" class="w-4 h-4 text-amber-500"></i>
            <span>Qadash (Pin)</span>
        </button>
        <button id="ctx-edit-btn" onclick="contextEdit()" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-slate-100 dark:hover:bg-tg-hoverDark text-left">
            <i data-lucide="pencil" class="w-4 h-4 text-emerald-500"></i>
            <span>Tahrirlash</span>
        </button>
        <button id="ctx-delete-btn" onclick="contextDelete()" class="w-full flex items-center gap-2.5 px-3 py-2 rounded-xl hover:bg-rose-500/10 text-rose-600 dark:text-rose-400 text-left">
            <i data-lucide="trash-2" class="w-4 h-4"></i>
            <span>O'chirish</span>
        </button>
    </div>

    <!-- ==================== FIREBASE & APPLICATION LOGIC ==================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, getDoc, setDoc, updateDoc, deleteDoc, addDoc, collection, onSnapshot, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- Firebase Configuration & Initialization ---
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'ustozgram-default-app';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;

        let app, auth, db;
        let firebaseUser = null;
        let currentUserProfile = null; // { username, fullName, bio, avatarColor, avatarUrl, lastSeen }

        // App State
        let allUsers = {}; // username -> userObj
        let allChats = {}; // chatId -> chatObj
        let currentMessages = []; // messages of activeChatId
        let activeChatId = null;
        let currentTab = 'all';
        let searchQuery = '';
        let inChatSearchQuery = '';
        let soundEnabled = true;
        let replyToMsg = null;
        let editingMsg = null;
        let pendingImageDataUrl = null;
        let contextTargetMsg = null;
        let typingTimeout = null;
        let messagesUnsubscribe = null;
        let heartbeatInterval = null;

        // Avatar gradient colors
        const AVATAR_COLORS = [
            'from-sky-500 to-blue-600',
            'from-emerald-500 to-teal-600',
            'from-violet-500 to-purple-600',
            'from-amber-500 to-orange-600',
            'from-rose-500 to-pink-600',
            'from-indigo-500 to-blue-700',
            'from-cyan-500 to-sky-600'
        ];

        const EMOJI_LIST = [
            '😀','😂','🥰','😎','🤩','🤔','🙌','👏','👍','👎','❤️','🔥','🎉','✨','💯','🙏',
            '🤝','💡','📚','🎓','✏️','💻','🚀','🌟','✅','❌','⚡','💬','👀','🥳','😊','😇',
            '🤣','😢','😮','🫡','💪','🏆','🥇','🎯','📌','📎','📷','🎨','🎵','☕','🌸','🌍'
        ];

        // --- Helper Utilities ---
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgMap = {
                info: 'bg-slate-800 text-white dark:bg-slate-700',
                success: 'bg-emerald-600 text-white',
                error: 'bg-rose-600 text-white',
                warning: 'bg-amber-500 text-white'
            };
            toast.className = `${bgMap[type] || bgMap.info} px-4 py-3 rounded-2xl shadow-xl text-xs sm:text-sm font-medium flex items-center gap-2 transform transition-all duration-300 translate-y-2 opacity-0 pointer-events-auto max-w-xs`;
            toast.innerHTML = `<span>${escapeHtml(message)}</span>`;
            container.appendChild(toast);
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });
            setTimeout(() => {
                toast.classList.add('opacity-0', '-translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3200);
        }

        function escapeHtml(str) {
            if (!str) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function formatUsername(raw) {
            let clean = raw.trim().toLowerCase().replace(/^@+/, '').replace(/[^a-z0-9_]/g, '');
            return clean ? '@' + clean : '';
        }

        function getAvatarColor(seed) {
            let hash = 0;
            for (let i = 0; i < seed.length; i++) {
                hash = seed.charCodeAt(i) + ((hash << 5) - hash);
            }
            return AVATAR_COLORS[Math.abs(hash) % AVATAR_COLORS.length];
        }

        function getInitials(name) {
            if (!name) return 'U';
            const parts = name.trim().split(/\s+/);
            if (parts.length >= 2) return (parts[0][0] + parts[1][0]).toUpperCase();
            return name.slice(0, 2).toUpperCase();
        }

        function renderAvatarHtml(userOrChat, sizeClass = 'w-11 h-11 text-base') {
            const name = userOrChat.fullName || userOrChat.title || 'U';
            const color = userOrChat.avatarColor || getAvatarColor(name);
            if (userOrChat.avatarUrl) {
                return `<img src="${userOrChat.avatarUrl}" alt="${escapeHtml(name)}" class="${sizeClass} rounded-full object-cover">`;
            }
            return `<div class="${sizeClass} rounded-full bg-gradient-to-tr ${color} flex items-center justify-center text-white font-bold">${escapeHtml(getInitials(name))}</div>`;
        }

        function formatTime(ts) {
            if (!ts) return '';
            const date = ts.toDate ? ts.toDate() : new Date(ts);
            if (isNaN(date.getTime())) return '';
            return date.toLocaleTimeString('uz-UZ', { hour: '2-digit', minute: '2-digit' });
        }

        function formatDateLabel(ts) {
            if (!ts) return 'Bugun';
            const date = ts.toDate ? ts.toDate() : new Date(ts);
            const now = new Date();
            if (date.toDateString() === now.toDateString()) return 'Bugun';
            const yesterday = new Date(now);
            yesterday.setDate(now.getDate() - 1);
            if (date.toDateString() === yesterday.toDateString()) return 'Kecha';
            return date.toLocaleDateString('uz-UZ', { day: 'numeric', month: 'long' });
        }

        function isUserOnline(lastSeenMs) {
            if (!lastSeenMs) return false;
            return (Date.now() - lastSeenMs) < 45000; // 45 seconds threshold
        }

        function playNotificationSound() {
            if (!soundEnabled) return;
            try {
                if (typeof Tone !== 'undefined') {
                    const synth = new Tone.Synth({
                        oscillator: { type: 'sine' },
                        envelope: { attack: 0.01, decay: 0.12, sustain: 0, release: 0.1 }
                    }).toDestination();
                    synth.volume.value = -12;
                    synth.triggerAttackRelease('C6', '16n');
                }
            } catch (e) { /* Ignore audio context block before interaction */ }
        }

        // --- Theme & Sound Setup ---
        function initTheme() {
            const savedTheme = localStorage.getItem('ustozgram_theme');
            if (savedTheme === 'dark' || (!savedTheme && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                document.documentElement.classList.add('dark');
                document.getElementById('theme-icon').setAttribute('data-lucide', 'sun');
            }
            lucide.createIcons();
        }

        window.toggleDarkMode = function () {
            const isDark = document.documentElement.classList.toggle('dark');
            localStorage.setItem('ustozgram_theme', isDark ? 'dark' : 'light');
            const icon = document.getElementById('theme-icon');
            icon.setAttribute('data-lucide', isDark ? 'sun' : 'moon');
            lucide.createIcons();
        };

        window.toggleSound = function () {
            soundEnabled = !soundEnabled;
            const btn = document.getElementById('sound-toggle-btn');
            btn.innerHTML = `<i data-lucide="${soundEnabled ? 'volume-2' : 'volume-x'}" class="w-5 h-5"></i>`;
            lucide.createIcons();
            showToast(soundEnabled ? "Ovozli bildirishnomalar yoqildi" : "Ovoz o'chirildi", 'info');
        };

        // --- Firestore Collection Helpers (Strict Rule 1 Paths) ---
        function usersCol() {
            return collection(db, 'artifacts', appId, 'public', 'data', 'ustozgram_users');
        }
        function userDoc(username) {
            return doc(db, 'artifacts', appId, 'public', 'data', 'ustozgram_users', username);
        }
        function chatsCol() {
            return collection(db, 'artifacts', appId, 'public', 'data', 'ustozgram_chats');
        }
        function chatDoc(chatId) {
            return doc(db, 'artifacts', appId, 'public', 'data', 'ustozgram_chats', chatId);
        }
        function messagesCol(chatId) {
            return collection(db, 'artifacts', appId, 'public', 'data', `ustozgram_msgs_${chatId}`);
        }
        function messageDoc(chatId, msgId) {
            return doc(db, 'artifacts', appId, 'public', 'data', `ustozgram_msgs_${chatId}`, msgId);
        }

        // --- Initialize Firebase & Auth ---
        async function bootFirebase() {
            initTheme();
            populateEmojiGrid();

            if (!firebaseConfig) {
                document.getElementById('server-status-text').textContent = "Server konfiguratsiyasi topilmadi";
                return;
            }

            try {
                app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                // RULE 3: Authenticate FIRST before any Firestore operations
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }

                onAuthStateChanged(auth, async (user) => {
                    if (user) {
                        firebaseUser = user;
                        document.getElementById('server-dot').className = 'w-2 h-2 rounded-full bg-emerald-500';
                        document.getElementById('server-status-text').textContent = "Serverga ulangan (Real-vaqt)";

                        // Ensure Global Default Chat exists
                        await ensureDefaultGlobalChat();

                        // Check saved session
                        const savedUsername = localStorage.getItem('ustozgram_current_user');
                        if (savedUsername) {
                            const snap = await getDoc(userDoc(savedUsername));
                            if (snap.exists()) {
                                currentUserProfile = snap.data();
                                enterApp();
                            }
                        }
                    }
                });
            } catch (err) {
                console.error("Firebase init error:", err);
                document.getElementById('server-dot').className = 'w-2 h-2 rounded-full bg-rose-500';
                document.getElementById('server-status-text').textContent = "Serverga ulanishda xatolik";
            }
        }

        async function ensureDefaultGlobalChat() {
            if (!firebaseUser) return;
            const globalRef = chatDoc('global_ustozlar');
            const snap = await getDoc(globalRef);
            if (!snap.exists()) {
                await setDoc(globalRef, {
                    id: 'global_ustozlar',
                    type: 'group',
                    title: 'Umumiy Chat (Ustozlar Chati)',
                    description: "Barcha foydalanuvchilar uchun umumiy real-vaqt muloqot maydoni!",
                    avatarColor: 'from-tg-blue to-indigo-600',
                    createdBy: '@ustozgram',
                    createdAt: Date.now(),
                    lastMessageText: "Xush kelibsiz! Muloqotni boshlang 👋",
                    lastMessageAt: Date.now(),
                    lastMessageSender: 'USTOZGRAM',
                    pinnedMessage: null,
                    typingUsers: {}
                });
            }
        }

        // --- Auth UI Tabs & Live @username Uniqueness Check ---
        document.getElementById('tab-register').addEventListener('click', () => {
            document.getElementById('register-form').classList.remove('hidden');
            document.getElementById('login-form').classList.add('hidden');
            document.getElementById('tab-register').className = 'py-2.5 text-sm font-semibold rounded-xl bg-white dark:bg-tg-panelDark text-tg-darkBlue dark:text-tg-accentDark shadow-sm transition-all';
            document.getElementById('tab-login').className = 'py-2.5 text-sm font-semibold rounded-xl text-slate-500 dark:text-slate-400 hover:text-slate-700 dark:hover:text-slate-200 transition-all';
        });

        document.getElementById('tab-login').addEventListener('click', () => {
            document.getElementById('login-form').classList.remove('hidden');
            document.getElementById('register-form').classList.add('hidden');
            document.getElementById('tab-login').className = 'py-2.5 text-sm font-semibold rounded-xl bg-white dark:bg-tg-panelDark text-tg-darkBlue dark:text-tg-accentDark shadow-sm transition-all';
            document.getElementById('tab-register').className = 'py-2.5 text-sm font-semibold rounded-xl text-slate-500 dark:text-slate-400 hover:text-slate-700 dark:hover:text-slate-200 transition-all';
        });

        let usernameCheckTimer = null;
        document.getElementById('reg-username').addEventListener('input', (e) => {
            const raw = e.target.value;
            const clean = raw.toLowerCase().replace(/^@+/, '').replace(/[^a-z0-9_]/g, '');
            e.target.value = clean;

            const feedback = document.getElementById('username-feedback');
            const iconBox = document.getElementById('username-status-icon');

            if (!clean || clean.length < 3) {
                feedback.textContent = "Kamida 3 ta belgi (lotin harflari, raqam va _)";
                feedback.className = "text-xs mt-1.5 text-slate-500 dark:text-slate-400";
                iconBox.classList.add('hidden');
                return;
            }

            clearTimeout(usernameCheckTimer);
            usernameCheckTimer = setTimeout(async () => {
                if (!firebaseUser) return;
                const formatted = '@' + clean;
                try {
                    const snap = await getDoc(userDoc(formatted));
                    iconBox.classList.remove('hidden');
                    if (snap.exists()) {
                        feedback.textContent = `Ushbu ${formatted} band, boshqasini tanlang!`;
                        feedback.className = "text-xs mt-1.5 text-rose-500 font-medium";
                        iconBox.innerHTML = `<i data-lucide="x-circle" class="w-4 h-4 text-rose-500"></i>`;
                    } else {
                        feedback.textContent = `${formatted} — bo'sh va foydalanish mumkin!`;
                        feedback.className = "text-xs mt-1.5 text-emerald-500 font-medium";
                        iconBox.innerHTML = `<i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-500"></i>`;
                    }
                    lucide.createIcons();
                } catch (err) {
                    console.error(err);
                }
            }, 350);
        });

        // Register Submit
        document.getElementById('register-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!firebaseUser) {
                showToast("Serverga ulanish kutilmoqda...", "warning");
                return;
            }

            const fullName = document.getElementById('reg-fullname').value.trim();
            const username = formatUsername(document.getElementById('reg-username').value);
            const bio = document.getElementById('reg-bio').value.trim() || "USTOZGRAM foydalanuvchisi";

            if (fullName.length < 2) {
                showToast("Ismingizni to'liq kiriting", "error");
                return;
            }
            if (username.length < 4) { // '@' + 3 chars
                showToast("@username kamida 3 ta belgidan iborat bo'lsin", "error");
                return;
            }

            const btn = document.getElementById('reg-submit-btn');
            btn.disabled = true;
            btn.innerHTML = `<span>Tekshirilmoqda...</span>`;

            try {
                // Double check uniqueness in Firestore
                const existingSnap = await getDoc(userDoc(username));
                if (existingSnap.exists()) {
                    showToast(`Ushbu ${username} band, boshqasini tanlang!`, "error");
                    document.getElementById('username-feedback').textContent = `Ushbu ${username} band, boshqasini tanlang!`;
                    document.getElementById('username-feedback').className = "text-xs mt-1.5 text-rose-500 font-medium";
                    btn.disabled = false;
                    btn.innerHTML = `<span>Muloqotni boshlash</span><i data-lucide="arrow-right" class="w-4 h-4"></i>`;
                    lucide.createIcons();
                    return;
                }

                const newUser = {
                    username,
                    fullName,
                    bio,
                    avatarColor: getAvatarColor(username),
                    avatarUrl: '',
                    createdAt: Date.now(),
                    lastSeen: Date.now(),
                    uid: firebaseUser.uid
                };

                await setDoc(userDoc(username), newUser);
                currentUserProfile = newUser;
                localStorage.setItem('ustozgram_current_user', username);

                // Post a welcome join message in Global Chat
                await addDoc(messagesCol('global_ustozlar'), {
                    type: 'system',
                    text: `${fullName} (${username}) USTOZGRAM safiga qo'shildi!`,
                    createdAt: Date.now()
                });

                showToast("Muvaffaqiyatli ro'yxatdan o'tdingiz!", "success");
                enterApp();
            } catch (err) {
                console.error(err);
                showToast("Ro'yxatdan o'tishda xatolik yuz berdi", "error");
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<span>Muloqotni boshlash</span><i data-lucide="arrow-right" class="w-4 h-4"></i>`;
                lucide.createIcons();
            }
        });

        // Login Submit
        document.getElementById('login-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!firebaseUser) return;

            const username = formatUsername(document.getElementById('login-username').value);
            if (!username) return;

            const btn = document.getElementById('login-submit-btn');
            btn.disabled = true;

            try {
                const snap = await getDoc(userDoc(username));
                if (!snap.exists()) {
                    document.getElementById('login-feedback').textContent = `${username} topilmadi. Avval ro'yxatdan o'ting.`;
                    document.getElementById('login-feedback').className = "text-xs mt-1.5 text-rose-500 font-medium";
                    showToast("Bunday @username topilmadi", "error");
                } else {
                    currentUserProfile = snap.data();
                    localStorage.setItem('ustozgram_current_user', username);
                    await updateDoc(userDoc(username), { lastSeen: Date.now() });
                    showToast(`Xush kelibsiz, ${currentUserProfile.fullName}!`, "success");
                    enterApp();
                }
            } catch (err) {
                console.error(err);
                showToast("Kirishda xatolik yuz berdi", "error");
            } finally {
                btn.disabled = false;
            }
        });

        // --- Enter Main App & Start Real-time Listeners ---
        function enterApp() {
            document.getElementById('auth-screen').classList.add('hidden');
            document.getElementById('app-shell').classList.remove('hidden');

            updateMyHeaderUI();
            startRealtimeListeners();

            // Online heartbeat
            updatePresence();
            heartbeatInterval = setInterval(updatePresence, 20000);

            // Open Global Chat automatically on desktop
            if (window.innerWidth >= 768) {
                selectChat('global_ustozlar');
            }
        }

        function updateMyHeaderUI() {
            if (!currentUserProfile) return;
            const avatarEl = document.getElementById('my-avatar');
            avatarEl.innerHTML = renderAvatarHtml(currentUserProfile, 'w-11 h-11 text-base');
            document.getElementById('my-display-name').textContent = currentUserProfile.fullName;
            document.getElementById('my-username-display').textContent = currentUserProfile.username;
        }

        async function updatePresence() {
            if (!firebaseUser || !currentUserProfile) return;
            try {
                await updateDoc(userDoc(currentUserProfile.username), {
                    lastSeen: Date.now()
                });
            } catch (e) { /* ignore transient network issues */ }
        }

        function startRealtimeListeners() {
            if (!firebaseUser) return;

            // 1. Listen to All Users (for directory, online status, avatars)
            onSnapshot(usersCol(), (snapshot) => {
                let onlineCount = 0;
                snapshot.forEach((docSnap) => {
                    const u = docSnap.data();
                    allUsers[u.username] = u;
                    if (isUserOnline(u.lastSeen)) onlineCount++;
                });
                document.getElementById('online-users-badge').textContent = onlineCount;
                renderSidebarList();
                updateActiveChatHeader();
            }, (err) => console.error("Users listener error:", err));

            // 2. Listen to All Chats
            onSnapshot(chatsCol(), (snapshot) => {
                snapshot.forEach((docSnap) => {
                    const c = docSnap.data();
                    allChats[c.id] = c;
                });
                renderSidebarList();
                updateActiveChatHeader();
                updatePinnedBanner();
            }, (err) => console.error("Chats listener error:", err));
        }

        // --- Sidebar Rendering & Search ---
        document.getElementById('global-search-input').addEventListener('input', (e) => {
            searchQuery = e.target.value.trim().toLowerCase();
            document.getElementById('clear-search-btn').classList.toggle('hidden', !searchQuery);
            renderSidebarList();
        });

        window.clearSearch = function () {
            searchQuery = '';
            document.getElementById('global-search-input').value = '';
            document.getElementById('clear-search-btn').classList.add('hidden');
            renderSidebarList();
        };

        window.setChatTab = function (tab) {
            currentTab = tab;
            ['all', 'private', 'groups', 'users'].forEach(t => {
                const btn = document.getElementById(`tab-btn-${t}`);
                if (t === tab) {
                    btn.className = 'flex-1 py-2.5 text-tg-blue border-b-2 border-tg-blue transition-colors flex items-center justify-center gap-1';
                } else {
                    btn.className = 'flex-1 py-2.5 text-slate-500 dark:text-slate-400 border-b-2 border-transparent hover:text-slate-700 dark:hover:text-slate-200 transition-colors flex items-center justify-center gap-1';
                }
            });
            renderSidebarList();
        };

        function getChatDisplayMeta(chat) {
            if (chat.type === 'private' && Array.isArray(chat.participants)) {
                const otherUsername = chat.participants.find(u => u !== currentUserProfile.username) || currentUserProfile.username;
                const otherUser = allUsers[otherUsername];
                return {
                    title: otherUser ? otherUser.fullName : otherUsername,
                    subtitle: otherUsername,
                    avatarObj: otherUser || { fullName: otherUsername, avatarColor: getAvatarColor(otherUsername) },
                    isOnline: otherUser ? isUserOnline(otherUser.lastSeen) : false,
                    otherUser
                };
            }
            return {
                title: chat.title || 'Guruh',
                subtitle: chat.description || 'Guruh chati',
                avatarObj: chat,
                isOnline: false,
                otherUser: null
            };
        }

        function renderSidebarList() {
            const listEl = document.getElementById('sidebar-list');
            if (!currentUserProfile) return;

            // If tab is 'users' OR user is searching with '@' or no matching chats
            if (currentTab === 'users') {
                const usersArr = Object.values(allUsers)
                    .filter(u => u.username !== currentUserProfile.username)
                    .filter(u => !searchQuery || u.username.includes(searchQuery) || u.fullName.toLowerCase().includes(searchQuery))
                    .sort((a, b) => (b.lastSeen || 0) - (a.lastSeen || 0));

                if (usersArr.length === 0) {
                    listEl.innerHTML = `<div class="text-center py-10 text-xs text-slate-400">Foydalanuvchilar topilmadi</div>`;
                    return;
                }

                listEl.innerHTML = usersArr.map(u => {
                    const online = isUserOnline(u.lastSeen);
                    return `
                        <div onclick="startPrivateChat('${u.username}')" class="flex items-center gap-3 p-2.5 rounded-2xl hover:bg-slate-100 dark:hover:bg-tg-hoverDark cursor-pointer transition-colors">
                            <div class="relative flex-shrink-0">
                                ${renderAvatarHtml(u, 'w-11 h-11 text-sm')}
                                ${online ? '<span class="absolute bottom-0 right-0 w-3 h-3 rounded-full bg-emerald-500 ring-2 ring-white dark:ring-tg-panelDark"></span>' : ''}
                            </div>
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center justify-between">
                                    <h4 class="font-semibold text-sm truncate">${escapeHtml(u.fullName)}</h4>
                                    <span class="text-[11px] ${online ? 'text-emerald-500 font-medium' : 'text-slate-400'}">${online ? 'Onlayn' : 'Oflayn'}</span>
                                </div>
                                <p class="text-xs text-tg-darkBlue dark:text-tg-accentDark truncate">${escapeHtml(u.username)} • <span class="text-slate-400">${escapeHtml(u.bio || '')}</span></p>
                            </div>
                        </div>
                    `;
                }).join('');
                return;
            }

            // Filter Chats
            let chatsArr = Object.values(allChats).filter(c => {
                if (c.type === 'private') {
                    return Array.isArray(c.participants) && c.participants.includes(currentUserProfile.username);
                }
                return true; // Groups are public/joinable
            });

            if (currentTab === 'private') {
                chatsArr = chatsArr.filter(c => c.type === 'private');
            } else if (currentTab === 'groups') {
                chatsArr = chatsArr.filter(c => c.type === 'group');
            }

            if (searchQuery) {
                chatsArr = chatsArr.filter(c => {
                    const meta = getChatDisplayMeta(c);
                    return meta.title.toLowerCase().includes(searchQuery) || meta.subtitle.toLowerCase().includes(searchQuery);
                });
            }

            // Sort by latest message
            chatsArr.sort((a, b) => (b.lastMessageAt || 0) - (a.lastMessageAt || 0));

            let html = chatsArr.map(c => {
                const meta = getChatDisplayMeta(c);
                const isActive = c.id === activeChatId;
                const timeStr = formatTime(c.lastMessageAt);
                return `
                    <div onclick="selectChat('${c.id}')" class="flex items-center gap-3 p-2.5 rounded-2xl cursor-pointer transition-all ${isActive ? 'bg-tg-blue text-white shadow-md shadow-sky-500/20' : 'hover:bg-slate-100 dark:hover:bg-tg-hoverDark'}">
                        <div class="relative flex-shrink-0">
                            ${renderAvatarHtml(meta.avatarObj, 'w-12 h-12 text-base')}
                            ${meta.isOnline ? `<span class="absolute bottom-0 right-0 w-3.5 h-3.5 rounded-full bg-emerald-500 ring-2 ${isActive ? 'ring-tg-blue' : 'ring-white dark:ring-tg-panelDark'}"></span>` : ''}
                        </div>
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center justify-between gap-2">
                                <h4 class="font-bold text-sm truncate flex items-center gap-1.5">
                                    ${c.type === 'group' ? `<i data-lucide="users" class="w-3.5 h-3.5 flex-shrink-0 opacity-80"></i>` : ''}
                                    <span class="truncate">${escapeHtml(meta.title)}</span>
                                </h4>
                                <span class="text-[11px] flex-shrink-0 ${isActive ? 'text-white/80' : 'text-slate-400'}">${timeStr}</span>
                            </div>
                            <p class="text-xs truncate mt-0.5 ${isActive ? 'text-white/90' : 'text-slate-500 dark:text-slate-400'}">
                                ${c.lastMessageSender && c.type === 'group' ? `<span class="font-semibold">${escapeHtml(c.lastMessageSender)}:</span> ` : ''}
                                ${escapeHtml(c.lastMessageText || 'Hali xabarlar yo\'q')}
                            </p>
                        </div>
                    </div>
                `;
            }).join('');

            // If searching, also show matching global users to start new private chats
            if (searchQuery) {
                const matchingUsers = Object.values(allUsers).filter(u =>
                    u.username !== currentUserProfile.username &&
                    (u.username.includes(searchQuery) || u.fullName.toLowerCase().includes(searchQuery))
                );
                if (matchingUsers.length > 0) {
                    html += `<div class="px-3 pt-3 pb-1 text-[11px] font-bold uppercase tracking-wider text-slate-400">Global foydalanuvchilar</div>`;
                    html += matchingUsers.map(u => `
                        <div onclick="startPrivateChat('${u.username}')" class="flex items-center gap-3 p-2.5 rounded-2xl hover:bg-slate-100 dark:hover:bg-tg-hoverDark cursor-pointer">
                            ${renderAvatarHtml(u, 'w-10 h-10 text-sm')}
                            <div class="min-w-0">
                                <h4 class="font-semibold text-sm truncate">${escapeHtml(u.fullName)}</h4>
                                <p class="text-xs text-tg-blue truncate">${escapeHtml(u.username)}</p>
                            </div>
                        </div>
                    `).join('');
                }
            }

            if (!html) {
                html = `<div class="text-center py-10 text-xs text-slate-400">Chatlar topilmadi</div>`;
            }

            listEl.innerHTML = html;
            lucide.createIcons();
        }

        // --- Start Private Chat or Select Chat ---
        window.startPrivateChat = async function (targetUsername) {
            if (!firebaseUser || !currentUserProfile) return;
            if (targetUsername === currentUserProfile.username) return;

            const sorted = [currentUserProfile.username, targetUsername].sort();
            const chatId = `pm_${sorted[0].replace('@', '')}_${sorted[1].replace('@', '')}`;

            if (!allChats[chatId]) {
                const snap = await getDoc(chatDoc(chatId));
                if (!snap.exists()) {
                    await setDoc(chatDoc(chatId), {
                        id: chatId,
                        type: 'private',
                        participants: sorted,
                        createdAt: Date.now(),
                        lastMessageText: '',
                        lastMessageAt: Date.now(),
                        lastMessageSender: '',
                        pinnedMessage: null,
                        typingUsers: {}
                    });
                }
            }
            clearSearch();
            selectChat(chatId);
        };

        window.selectChat = function (chatId) {
            activeChatId = chatId;
            cancelReplyOrEdit();
            inChatSearchQuery = '';
            document.getElementById('in-chat-search-box').classList.add('hidden');
            document.getElementById('in-chat-search-box').classList.remove('flex');
            document.getElementById('in-chat-search-btn').classList.remove('hidden');

            // Mobile responsive view switch
            if (window.innerWidth < 768) {
                document.getElementById('sidebar-panel').classList.add('hidden');
                document.getElementById('chat-main-panel').classList.remove('hidden');
                document.getElementById('chat-main-panel').classList.add('flex');
            }

            document.getElementById('no-chat-selected').classList.add('hidden');
            document.getElementById('active-chat-container').classList.remove('hidden');

            renderSidebarList();
            updateActiveChatHeader();
            updatePinnedBanner();
            subscribeToChatMessages(chatId);
        };

        window.closeMobileChat = function () {
            activeChatId = null;
            document.getElementById('chat-main-panel').classList.add('hidden');
            document.getElementById('chat-main-panel').classList.remove('flex');
            document.getElementById('sidebar-panel').classList.remove('hidden');
            renderSidebarList();
        };

        function updateActiveChatHeader() {
            if (!activeChatId || !allChats[activeChatId]) return;
            const chat = allChats[activeChatId];
            const meta = getChatDisplayMeta(chat);

            document.getElementById('active-chat-avatar').innerHTML = renderAvatarHtml(meta.avatarObj, 'w-10 h-10 text-sm');
            document.getElementById('active-chat-title').textContent = meta.title;

            // Check typing indicator
            const typingMap = chat.typingUsers || {};
            const now = Date.now();
            const activeTypers = Object.entries(typingMap)
                .filter(([uname, ts]) => uname !== currentUserProfile.username && (now - ts) < 4000)
                .map(([uname]) => allUsers[uname]?.fullName || uname);

            const subEl = document.getElementById('active-chat-subtitle');
            if (activeTypers.length > 0) {
                subEl.innerHTML = `<span class="text-tg-blue font-semibold animate-pulse">${escapeHtml(activeTypers.join(', '))} yozmoqda...</span>`;
            } else if (chat.type === 'private') {
                subEl.innerHTML = meta.isOnline
                    ? `<span class="text-emerald-500 font-medium">● Onlayn</span> • ${escapeHtml(meta.subtitle)}`
                    : `<span class="text-slate-400">Oflayn • ${escapeHtml(meta.subtitle)}</span>`;
            } else {
                const totalUsers = Object.keys(allUsers).length;
                const onlineUsers = Object.values(allUsers).filter(u => isUserOnline(u.lastSeen)).length;
                subEl.textContent = `${totalUsers} a'zo, ${onlineUsers} onlayn`;
            }
        }

        function updatePinnedBanner() {
            const banner = document.getElementById('pinned-banner');
            if (!activeChatId || !allChats[activeChatId] || !allChats[activeChatId].pinnedMessage) {
                banner.classList.add('hidden');
                return;
            }
            const pinned = allChats[activeChatId].pinnedMessage;
            banner.classList.remove('hidden');
            document.getElementById('pinned-banner-text').textContent = `${pinned.senderName}: ${pinned.text || '📷 Rasm'}`;
        }

        // --- Subscribe to Real-time Messages ---
        function subscribeToChatMessages(chatId) {
            if (messagesUnsubscribe) {
                messagesUnsubscribe();
                messagesUnsubscribe = null;
            }

            const feed = document.getElementById('messages-feed');
            feed.innerHTML = `<div class="flex justify-center py-8"><span class="px-4 py-1.5 rounded-full bg-white/80 dark:bg-tg-panelDark/80 text-xs text-slate-500">Xabarlar yuklanmoqda...</span></div>`;

            let isInitialLoad = true;
            messagesUnsubscribe = onSnapshot(messagesCol(chatId), (snapshot) => {
                const msgs = [];
                snapshot.forEach(docSnap => {
                    msgs.push({ id: docSnap.id, ...docSnap.data() });
                });
                // Sort chronologically in memory (RULE 2)
                msgs.sort((a, b) => (a.createdAt || 0) - (b.createdAt || 0));

                if (!isInitialLoad && msgs.length > currentMessages.length) {
                    const newest = msgs[msgs.length - 1];
                    if (newest && newest.senderUsername !== currentUserProfile.username && newest.type !== 'system') {
                        playNotificationSound();
                    }
                }
                isInitialLoad = false;
                currentMessages = msgs;
                renderMessages();
            }, (err) => {
                console.error("Messages listener error:", err);
            });
        }

        function renderMessages() {
            const feed = document.getElementById('messages-feed');
            if (!activeChatId) return;

            const chat = allChats[activeChatId];
            const isGroup = chat && chat.type === 'group';

            let filtered = currentMessages;
            if (inChatSearchQuery) {
                filtered = filtered.filter(m =>
                    (m.text && m.text.toLowerCase().includes(inChatSearchQuery)) ||
                    (m.senderName && m.senderName.toLowerCase().includes(inChatSearchQuery))
                );
            }

            if (filtered.length === 0) {
                feed.innerHTML = `
                    <div class="h-full flex flex-col items-center justify-center text-center p-4">
                        <div class="bg-white/85 dark:bg-tg-panelDark/85 backdrop-blur px-5 py-4 rounded-2xl shadow-sm max-w-xs">
                            <p class="text-sm font-semibold mb-1">Hali xabarlar yo'q</p>
                            <p class="text-xs text-slate-500 dark:text-slate-400">Birinchi bo'lib salom yozing yoki rasm ulashing!</p>
                        </div>
                    </div>
                `;
                return;
            }

            let lastDateStr = '';
            let html = '';

            filtered.forEach((msg) => {
                const dateLabel = formatDateLabel(msg.createdAt);
                if (dateLabel !== lastDateStr) {
                    lastDateStr = dateLabel;
                    html += `
                        <div class="flex justify-center my-3 sticky top-1 z-10">
                            <span class="px-3 py-1 rounded-full bg-black/25 dark:bg-white/10 backdrop-blur-md text-white text-[11px] font-semibold shadow-sm">
                                ${escapeHtml(dateLabel)}
                            </span>
                        </div>
                    `;
                }

                if (msg.type === 'system') {
                    html += `
                        <div class="flex justify-center my-2">
                            <span class="px-3.5 py-1 rounded-full bg-white/80 dark:bg-tg-panelDark/80 text-slate-600 dark:text-slate-300 text-xs font-medium shadow-sm">
                                ${escapeHtml(msg.text)}
                            </span>
                        </div>
                    `;
                    return;
                }

                const isMine = msg.senderUsername === currentUserProfile.username;
                const senderUser = allUsers[msg.senderUsername] || {
                    fullName: msg.senderName || msg.senderUsername,
                    username: msg.senderUsername,
                    avatarColor: getAvatarColor(msg.senderUsername || 'U')
                };

                // Reactions pills
                const reactions = msg.reactions || {};
                const reactionEntries = Object.entries(reactions).filter(([, users]) => Array.isArray(users) && users.length > 0);
                let reactionsHtml = '';
                if (reactionEntries.length > 0) {
                    reactionsHtml = `<div class="flex flex-wrap gap-1 mt-1.5">`;
                    reactionEntries.forEach(([emoji, users]) => {
                        const iReacted = users.includes(currentUserProfile.username);
                        reactionsHtml += `
                            <button onclick="toggleReaction('${msg.id}', '${emoji}')" class="px-2 py-0.5 rounded-full text-xs font-semibold flex items-center gap-1 transition-all ${iReacted ? 'bg-tg-blue text-white' : 'bg-black/5 dark:bg-white/10 hover:bg-black/10'}">
                                <span>${emoji}</span>
                                <span>${users.length}</span>
                            </button>
                        `;
                    });
                    reactionsHtml += `</div>`;
                }

                // Reply quote block
                let replyHtml = '';
                if (msg.replyTo) {
                    replyHtml = `
                        <div onclick="scrollToMessage('${msg.replyTo.id}')" class="mb-1.5 pl-2.5 py-1 pr-2 rounded-lg border-l-2 ${isMine ? 'border-emerald-600 dark:border-sky-300 bg-black/5 dark:bg-white/10' : 'border-tg-blue bg-tg-blue/10'} cursor-pointer text-xs">
                            <div class="font-bold ${isMine ? 'text-emerald-700 dark:text-sky-200' : 'text-tg-blue'} truncate">${escapeHtml(msg.replyTo.senderName)}</div>
                            <div class="truncate opacity-80">${escapeHtml(msg.replyTo.text || '📷 Rasm')}</div>
                        </div>
                    `;
                }

                // Image attachment
                let imageHtml = '';
                if (msg.imageUrl) {
                    imageHtml = `
                        <div class="mb-1.5 overflow-hidden rounded-xl cursor-pointer group relative" onclick="openLightbox('${msg.id}')">
                            <img src="${msg.imageUrl}" alt="Rasm" class="max-h-72 w-full object-cover rounded-xl group-hover:scale-[1.01] transition-transform">
                        </div>
                    `;
                }

                html += `
                    <div id="msg-${msg.id}" class="flex items-end gap-2 msg-animate ${isMine ? 'justify-end' : 'justify-start'} group">
                        ${!isMine && isGroup ? `
                            <div onclick="startPrivateChat('${msg.senderUsername}')" title="${escapeHtml(senderUser.fullName)} bilan shaxsiy chat" class="cursor-pointer flex-shrink-0 mb-1">
                                ${renderAvatarHtml(senderUser, 'w-8 h-8 text-xs')}
                            </div>
                        ` : ''}

                        <div oncontextmenu="openMsgContextMenu(event, '${msg.id}')" onclick="handleBubbleClick(event, '${msg.id}')"
                            class="relative max-w-[82%] sm:max-w-[68%] rounded-2xl px-3.5 py-2 shadow-sm cursor-pointer transition-all
                            ${isMine
                                ? 'bg-tg-bubbleOutLight dark:bg-tg-bubbleOutDark text-slate-900 dark:text-white rounded-br-sm'
                                : 'bg-white dark:bg-tg-bubbleInDark text-slate-900 dark:text-slate-100 rounded-bl-sm'}">
                            
                            ${!isMine && isGroup ? `
                                <div onclick="event.stopPropagation(); startPrivateChat('${msg.senderUsername}')" class="flex items-center gap-1.5 mb-0.5 cursor-pointer hover:underline">
                                    <span class="text-xs font-bold text-tg-darkBlue dark:text-tg-accentDark">${escapeHtml(senderUser.fullName)}</span>
                                    <span class="text-[10px] text-slate-400">${escapeHtml(msg.senderUsername)}</span>
                                </div>
                            ` : ''}

                            ${replyHtml}
                            ${imageHtml}

                            ${msg.text ? `<div class="text-sm whitespace-pre-wrap break-words selectable-text leading-relaxed">${linkifyText(escapeHtml(msg.text))}</div>` : ''}

                            ${reactionsHtml}

                            <div class="flex items-center justify-end gap-1 mt-1 text-[10px] ${isMine ? 'text-emerald-700/70 dark:text-sky-200/70' : 'text-slate-400'}">
                                ${msg.edited ? `<span>(tahrirlangan)</span>` : ''}
                                <span>${formatTime(msg.createdAt)}</span>
                                ${isMine ? `<i data-lucide="check-check" class="w-3.5 h-3.5 text-tg-darkBlue dark:text-sky-300"></i>` : ''}
                            </div>
                        </div>
                    </div>
                `;
            });

            feed.innerHTML = html;
            lucide.createIcons();
            scrollToBottom(false);
        }

        function linkifyText(escapedText) {
            return escapedText.replace(/(https?:\/\/[^\s]+)/g, '<a href="$1" target="_blank" rel="noopener noreferrer" class="underline text-tg-darkBlue dark:text-sky-300" onclick="event.stopPropagation()">$1</a>');
        }

        window.scrollToBottom = function (smooth = true) {
            const feed = document.getElementById('messages-feed');
            feed.scrollTo({
                top: feed.scrollHeight,
                behavior: smooth ? 'smooth' : 'auto'
            });
        };

        document.getElementById('messages-feed').addEventListener('scroll', (e) => {
            const el = e.target;
            const nearBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 180;
            document.getElementById('scroll-bottom-btn').classList.toggle('hidden', nearBottom);
        });

        window.scrollToMessage = function (msgId) {
            const target = document.getElementById(`msg-${msgId}`);
            if (target) {
                target.scrollIntoView({ behavior: 'smooth', block: 'center' });
                target.classList.add('highlight-msg');
                setTimeout(() => target.classList.remove('highlight-msg'), 1500);
            } else {
                showToast("Asl xabar topilmadi", "info");
            }
        };

        window.scrollToPinned = function () {
            if (!activeChatId || !allChats[activeChatId]?.pinnedMessage) return;
            scrollToMessage(allChats[activeChatId].pinnedMessage.id);
        };

        // --- Sending, Replying, Editing Messages ---
        const msgInput = document.getElementById('message-input');
        msgInput.addEventListener('input', () => {
            msgInput.style.height = 'auto';
            msgInput.style.height = Math.min(msgInput.scrollHeight, 128) + 'px';
            broadcastTyping();
        });

        msgInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                sendMessage();
            }
        });

        async function broadcastTyping() {
            if (!firebaseUser || !activeChatId || !currentUserProfile) return;
            clearTimeout(typingTimeout);
            try {
                await updateDoc(chatDoc(activeChatId), {
                    [`typingUsers.${currentUserProfile.username}`]: Date.now()
                });
            } catch (e) { /* ignore */ }

            typingTimeout = setTimeout(async () => {
                try {
                    await updateDoc(chatDoc(activeChatId), {
                        [`typingUsers.${currentUserProfile.username}`]: 0
                    });
                } catch (e) { /* ignore */ }
            }, 3000);
        }

        window.sendMessage = async function () {
            if (!firebaseUser || !activeChatId || !currentUserProfile) return;
            const text = msgInput.value.trim();
            if (!text) return;

            msgInput.value = '';
            msgInput.style.height = 'auto';
            document.getElementById('emoji-picker').classList.add('hidden');

            try {
                if (editingMsg) {
                    const targetId = editingMsg.id;
                    cancelReplyOrEdit();
                    await updateDoc(messageDoc(activeChatId, targetId), {
                        text,
                        edited: true
                    });
                    showToast("Xabar tahrirlandi", "success");
                    return;
                }

                const payload = {
                    type: 'text',
                    text,
                    senderUsername: currentUserProfile.username,
                    senderName: currentUserProfile.fullName,
                    createdAt: Date.now(),
                    reactions: {},
                    replyTo: replyToMsg ? {
                        id: replyToMsg.id,
                        senderName: replyToMsg.senderName,
                        text: replyToMsg.text || '📷 Rasm'
                    } : null
                };

                cancelReplyOrEdit();
                await addDoc(messagesCol(activeChatId), payload);
                await updateDoc(chatDoc(activeChatId), {
                    lastMessageText: text,
                    lastMessageAt: Date.now(),
                    lastMessageSender: currentUserProfile.fullName,
                    [`typingUsers.${currentUserProfile.username}`]: 0
                });
                scrollToBottom(true);
            } catch (err) {
                console.error("Send message error:", err);
                showToast("Xabar yuborishda xatolik", "error");
            }
        };

        // --- Image Upload & Compression (Canvas Resize to Base64 DataURL) ---
        window.handleImageSelected = function (event) {
            const file = event.target.files[0];
            if (!file) return;
            event.target.value = '';

            if (!file.type.startsWith('image/')) {
                showToast("Faqat rasm fayllarini yuklang", "error");
                return;
            }

            const reader = new FileReader();
            reader.onload = function (e) {
                const img = new Image();
                img.onload = function () {
                    // Resize cleanly to max 850px so Firestore doc stays well under 1MB
                    const MAX_DIM = 850;
                    let w = img.width;
                    let h = img.height;
                    if (w > MAX_DIM || h > MAX_DIM) {
                        if (w > h) {
                            h = Math.round((h * MAX_DIM) / w);
                            w = MAX_DIM;
                        } else {
                            w = Math.round((w * MAX_DIM) / h);
                            h = MAX_DIM;
                        }
                    }
                    const canvas = document.createElement('canvas');
                    canvas.width = w;
                    canvas.height = h;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, w, h);

                    pendingImageDataUrl = canvas.toDataURL('image/jpeg', 0.78);
                    document.getElementById('image-send-preview').src = pendingImageDataUrl;
                    document.getElementById('image-caption-input').value = '';
                    document.getElementById('image-send-modal').classList.remove('hidden');
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        };

        window.closeImageSendModal = function () {
            pendingImageDataUrl = null;
            document.getElementById('image-send-modal').classList.add('hidden');
        };

        window.confirmSendImage = async function () {
            if (!pendingImageDataUrl || !activeChatId || !firebaseUser) return;
            const caption = document.getElementById('image-caption-input').value.trim();
            const imageUrl = pendingImageDataUrl;
            closeImageSendModal();

            try {
                await addDoc(messagesCol(activeChatId), {
                    type: 'image',
                    imageUrl,
                    text: caption,
                    senderUsername: currentUserProfile.username,
                    senderName: currentUserProfile.fullName,
                    createdAt: Date.now(),
                    reactions: {},
                    replyTo: replyToMsg ? {
                        id: replyToMsg.id,
                        senderName: replyToMsg.senderName,
                        text: replyToMsg.text || '📷 Rasm'
                    } : null
                });
                cancelReplyOrEdit();

                await updateDoc(chatDoc(activeChatId), {
                    lastMessageText: caption ? `📷 ${caption}` : '📷 Rasm yuborildi',
                    lastMessageAt: Date.now(),
                    lastMessageSender: currentUserProfile.fullName
                });
                scrollToBottom(true);
            } catch (err) {
                console.error("Image send error:", err);
                showToast("Rasm hajmi katta yoki tarmoqda xatolik", "error");
            }
        };

        // Lightbox
        window.openLightbox = function (msgId) {
            const msg = currentMessages.find(m => m.id === msgId);
            if (!msg || !msg.imageUrl) return;
            document.getElementById('lightbox-img').src = msg.imageUrl;
            document.getElementById('lightbox-caption').textContent = msg.text || '';
            document.getElementById('lightbox-modal').classList.remove('hidden');
        };

        window.closeLightbox = function () {
            document.getElementById('lightbox-modal').classList.add('hidden');
        };

        // --- Context Menu, Reactions, Reply, Edit, Delete, Pin ---
        window.handleBubbleClick = function (e, msgId) {
            // Open context menu on click/tap
            openMsgContextMenu(e, msgId);
        };

        window.openMsgContextMenu = function (e, msgId) {
            e.preventDefault();
            e.stopPropagation();
            const msg = currentMessages.find(m => m.id === msgId);
            if (!msg || msg.type === 'system') return;

            contextTargetMsg = msg;
            const menu = document.getElementById('msg-context-menu');
            const isMine = msg.senderUsername === currentUserProfile.username;

            document.getElementById('ctx-edit-btn').classList.toggle('hidden', !isMine || !msg.text);
            document.getElementById('ctx-delete-btn').classList.toggle('hidden', !isMine);

            menu.classList.remove('hidden');

            // Position menu safely inside viewport
            const menuW = 192;
            const menuH = 230;
            let x = e.clientX || (e.touches && e.touches[0].clientX) || window.innerWidth / 2;
            let y = e.clientY || (e.touches && e.touches[0].clientY) || window.innerHeight / 2;

            if (x + menuW > window.innerWidth) x = window.innerWidth - menuW - 12;
            if (y + menuH > window.innerHeight) y = window.innerHeight - menuH - 12;

            menu.style.left = Math.max(12, x) + 'px';
            menu.style.top = Math.max(12, y) + 'px';
            lucide.createIcons();
        };

        document.addEventListener('click', (e) => {
            const menu = document.getElementById('msg-context-menu');
            if (!menu.contains(e.target)) {
                menu.classList.add('hidden');
            }
            const emojiPicker = document.getElementById('emoji-picker');
            if (!emojiPicker.contains(e.target) && !e.target.closest('button[onclick="toggleEmojiPicker()"]')) {
                emojiPicker.classList.add('hidden');
            }
        });

        window.reactToContextMsg = async function (emoji) {
            document.getElementById('msg-context-menu').classList.add('hidden');
            if (!contextTargetMsg) return;
            await toggleReaction(contextTargetMsg.id, emoji);
        };

        window.toggleReaction = async function (msgId, emoji) {
            if (!firebaseUser || !activeChatId) return;
            const msg = currentMessages.find(m => m.id === msgId);
            if (!msg) return;

            const reactions = { ...(msg.reactions || {}) };
            const users = Array.isArray(reactions[emoji]) ? [...reactions[emoji]] : [];
            const idx = users.indexOf(currentUserProfile.username);

            if (idx >= 0) {
                users.splice(idx, 1);
            } else {
                users.push(currentUserProfile.username);
            }
            reactions[emoji] = users;

            try {
                await updateDoc(messageDoc(activeChatId, msgId), { reactions });
            } catch (e) {
                console.error(e);
            }
        };

        window.contextReply = function () {
            document.getElementById('msg-context-menu').classList.add('hidden');
            if (!contextTargetMsg) return;
            editingMsg = null;
            replyToMsg = contextTargetMsg;

            const bar = document.getElementById('reply-edit-bar');
            bar.classList.remove('hidden');
            document.getElementById('reply-edit-icon').setAttribute('data-lucide', 'reply');
            document.getElementById('reply-edit-title').textContent = `${replyToMsg.senderName} ga javob`;
            document.getElementById('reply-edit-preview').textContent = replyToMsg.text || '📷 Rasm';
            lucide.createIcons();
            msgInput.focus();
        };

        window.contextEdit = function () {
            document.getElementById('msg-context-menu').classList.add('hidden');
            if (!contextTargetMsg || !contextTargetMsg.text) return;
            replyToMsg = null;
            editingMsg = contextTargetMsg;

            const bar = document.getElementById('reply-edit-bar');
            bar.classList.remove('hidden');
            document.getElementById('reply-edit-icon').setAttribute('data-lucide', 'pencil');
            document.getElementById('reply-edit-title').textContent = 'Xabarni tahrirlash';
            document.getElementById('reply-edit-preview').textContent = editingMsg.text;
            msgInput.value = editingMsg.text;
            lucide.createIcons();
            msgInput.focus();
        };

        window.cancelReplyOrEdit = function () {
            replyToMsg = null;
            editingMsg = null;
            document.getElementById('reply-edit-bar').classList.add('hidden');
        };

        window.contextCopy = function () {
            document.getElementById('msg-context-menu').classList.add('hidden');
            if (!contextTargetMsg || !contextTargetMsg.text) return;
            const temp = document.createElement('textarea');
            temp.value = contextTargetMsg.text;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            temp.remove();
            showToast("Matndan nusxa olindi", "info");
        };

        window.contextPin = async function () {
            document.getElementById('msg-context-menu').classList.add('hidden');
            if (!contextTargetMsg || !activeChatId) return;
            try {
                await updateDoc(chatDoc(activeChatId), {
                    pinnedMessage: {
                        id: contextTargetMsg.id,
                        senderName: contextTargetMsg.senderName,
                        text: contextTargetMsg.text || '📷 Rasm'
                    }
                });
                showToast("Xabar yuqoriga qadaldi", "success");
            } catch (e) {
                console.error(e);
            }
        };

        window.unpinCurrentMessage = async function () {
            if (!activeChatId) return;
            try {
                await updateDoc(chatDoc(activeChatId), { pinnedMessage: null });
                showToast("Qadalgan xabar olib tashlandi", "info");
            } catch (e) {
                console.error(e);
            }
        };

        window.contextDelete = async function () {
            document.getElementById('msg-context-menu').classList.add('hidden');
            if (!contextTargetMsg || !activeChatId) return;
            try {
                await deleteDoc(messageDoc(activeChatId, contextTargetMsg.id));
                showToast("Xabar o'chirildi", "info");
            } catch (e) {
                console.error(e);
                showToast("O'chirishda xatolik", "error");
            }
        };

        // --- Emoji Picker ---
        function populateEmojiGrid() {
            const grid = document.getElementById('emoji-grid');
            grid.innerHTML = EMOJI_LIST.map(em => `
                <button type="button" onclick="insertEmoji('${em}')" class="p-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors">
                    ${em}
                </button>
            `).join('');
        }

        window.toggleEmojiPicker = function () {
            document.getElementById('emoji-picker').classList.toggle('hidden');
        };

        window.insertEmoji = function (emoji) {
            msgInput.value += emoji;
            msgInput.focus();
        };

        // --- In-Chat Search ---
        window.toggleInChatSearch = function () {
            const box = document.getElementById('in-chat-search-box');
            const btn = document.getElementById('in-chat-search-btn');
            const isHidden = box.classList.contains('hidden');
            if (isHidden) {
                box.classList.remove('hidden');
                box.classList.add('flex');
                btn.classList.add('hidden');
                document.getElementById('in-chat-search-input').focus();
            } else {
                box.classList.add('hidden');
                box.classList.remove('flex');
                btn.classList.remove('hidden');
                inChatSearchQuery = '';
                document.getElementById('in-chat-search-input').value = '';
                renderMessages();
            }
        };

        document.getElementById('in-chat-search-input').addEventListener('input', (e) => {
            inChatSearchQuery = e.target.value.trim().toLowerCase();
            renderMessages();
        });

        // --- Modals: New Group, Profile, Chat Info ---
        window.openNewGroupModal = function () {
            document.getElementById('new-group-modal').classList.remove('hidden');
        };
        window.closeNewGroupModal = function () {
            document.getElementById('new-group-modal').classList.add('hidden');
        };

        document.getElementById('create-group-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!firebaseUser || !currentUserProfile) return;

            const title = document.getElementById('group-name-input').value.trim();
            const desc = document.getElementById('group-desc-input').value.trim() || "Yangi muloqot guruhi";
            if (!title) return;

            const groupId = 'grp_' + Date.now();
            try {
                await setDoc(chatDoc(groupId), {
                    id: groupId,
                    type: 'group',
                    title,
                    description: desc,
                    avatarColor: getAvatarColor(title),
                    createdBy: currentUserProfile.username,
                    createdAt: Date.now(),
                    lastMessageText: `${currentUserProfile.fullName} guruh yaratdi`,
                    lastMessageAt: Date.now(),
                    lastMessageSender: 'Tizim',
                    pinnedMessage: null,
                    typingUsers: {}
                });

                await addDoc(messagesCol(groupId), {
                    type: 'system',
                    text: `${currentUserProfile.fullName} (${currentUserProfile.username}) "${title}" guruhini yaratdi`,
                    createdAt: Date.now()
                });

                document.getElementById('group-name-input').value = '';
                document.getElementById('group-desc-input').value = '';
                closeNewGroupModal();
                selectChat(groupId);
                showToast("Yangi guruh yaratildi!", "success");
            } catch (err) {
                console.error(err);
                showToast("Guruh yaratishda xatolik", "error");
            }
        });

        // Profile Modal
        window.openProfileModal = function () {
            if (!currentUserProfile) return;
            document.getElementById('profile-modal-avatar').innerHTML = renderAvatarHtml(currentUserProfile, 'w-20 h-20 text-2xl');
            document.getElementById('profile-modal-username').textContent = currentUserProfile.username;
            document.getElementById('edit-fullname-input').value = currentUserProfile.fullName;
            document.getElementById('edit-bio-input').value = currentUserProfile.bio || '';
            document.getElementById('profile-modal').classList.remove('hidden');
            lucide.createIcons();
        };

        window.closeProfileModal = function () {
            document.getElementById('profile-modal').classList.add('hidden');
        };

        window.handleAvatarUpload = function (e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (ev) {
                const img = new Image();
                img.onload = async function () {
                    const canvas = document.createElement('canvas');
                    canvas.width = 200;
                    canvas.height = 200;
                    const ctx = canvas.getContext('2d');
                    const minSide = Math.min(img.width, img.height);
                    const sx = (img.width - minSide) / 2;
                    const sy = (img.height - minSide) / 2;
                    ctx.drawImage(img, sx, sy, minSide, minSide, 0, 0, 200, 200);
                    const avatarUrl = canvas.toDataURL('image/jpeg', 0.8);

                    await updateDoc(userDoc(currentUserProfile.username), { avatarUrl });
                    currentUserProfile.avatarUrl = avatarUrl;
                    updateMyHeaderUI();
                    document.getElementById('profile-modal-avatar').innerHTML = renderAvatarHtml(currentUserProfile, 'w-20 h-20 text-2xl');
                    showToast("Profil rasmi yangilandi!", "success");
                };
                img.src = ev.target.result;
            };
            reader.readAsDataURL(file);
        };

        document.getElementById('update-profile-form').addEventListener('submit', async (e) => {
            e.preventDefault();
            const fullName = document.getElementById('edit-fullname-input').value.trim();
            const bio = document.getElementById('edit-bio-input').value.trim();
            if (!fullName) return;

            try {
                await updateDoc(userDoc(currentUserProfile.username), { fullName, bio });
                currentUserProfile.fullName = fullName;
                currentUserProfile.bio = bio;
                updateMyHeaderUI();
                closeProfileModal();
                showToast("Ma'lumotlar saqlandi", "success");
            } catch (err) {
                console.error(err);
            }
        });

        window.logoutUser = function () {
            localStorage.removeItem('ustozgram_current_user');
            clearInterval(heartbeatInterval);
            location.reload();
        };

        // Chat Info Modal
        window.openChatInfoModal = function () {
            if (!activeChatId || !allChats[activeChatId]) return;
            const chat = allChats[activeChatId];
            const meta = getChatDisplayMeta(chat);
            const content = document.getElementById('chat-info-content');

            if (chat.type === 'private' && meta.otherUser) {
                const u = meta.otherUser;
                const online = isUserOnline(u.lastSeen);
                content.innerHTML = `
                    <div class="flex flex-col items-center text-center">
                        ${renderAvatarHtml(u, 'w-20 h-20 text-2xl')}
                        <h4 class="font-bold text-lg mt-3">${escapeHtml(u.fullName)}</h4>
                        <p class="text-sm text-tg-blue font-medium">${escapeHtml(u.username)}</p>
                        <span class="mt-1 px-2.5 py-0.5 rounded-full text-xs ${online ? 'bg-emerald-500/15 text-emerald-500' : 'bg-slate-200 dark:bg-slate-800 text-slate-500'}">
                            ${online ? 'Onlayn' : 'Oflayn'}
                        </span>
                    </div>
                    <div class="bg-slate-100 dark:bg-tg-bgDark p-3.5 rounded-2xl text-sm">
                        <div class="text-xs text-slate-400 mb-1">Bio / Ma'lumot</div>
                        <div>${escapeHtml(u.bio || "Ma'lumot kiritilmagan")}</div>
                    </div>
                `;
            } else {
                const usersArr = Object.values(allUsers);
                content.innerHTML = `
                    <div class="flex flex-col items-center text-center">
                        ${renderAvatarHtml(chat, 'w-20 h-20 text-2xl')}
                        <h4 class="font-bold text-lg mt-3">${escapeHtml(chat.title)}</h4>
                        <p class="text-xs text-slate-500 mt-1">${escapeHtml(chat.description || '')}</p>
                    </div>
                    <div>
                        <div class="text-xs font-bold uppercase text-slate-400 mb-2">A'zolar (${usersArr.length})</div>
                        <div class="space-y-2 max-h-56 overflow-y-auto pr-1">
                            ${usersArr.map(u => `
                                <div onclick="closeChatInfoModal(); startPrivateChat('${u.username}')" class="flex items-center justify-between p-2 rounded-xl hover:bg-slate-100 dark:hover:bg-tg-bgDark cursor-pointer">
                                    <div class="flex items-center gap-2.5 min-w-0">
                                        ${renderAvatarHtml(u, 'w-9 h-9 text-xs')}
                                        <div class="min-w-0">
                                            <div class="text-sm font-semibold truncate">${escapeHtml(u.fullName)}</div>
                                            <div class="text-xs text-tg-blue truncate">${escapeHtml(u.username)}</div>
                                        </div>
                                    </div>
                                    <span class="text-[11px] ${isUserOnline(u.lastSeen) ? 'text-emerald-500 font-medium' : 'text-slate-400'}">
                                        ${isUserOnline(u.lastSeen) ? 'Onlayn' : ''}
                                    </span>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                `;
            }

            document.getElementById('chat-info-modal').classList.remove('hidden');
        };

        window.closeChatInfoModal = function () {
            document.getElementById('chat-info-modal').classList.add('hidden');
        };

        // Boot on load
        window.addEventListener('DOMContentLoaded', bootFirebase);
    </script>
</body>
</html>
