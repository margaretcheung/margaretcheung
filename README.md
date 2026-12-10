<!DOCTYPE html>
<html lang="zh-Hant" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>張國穎 Margaret Cheung《Directions》— 各大音樂串流平台立即收聽</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts: Noto Sans TC & Playfair Display -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Playfair+Display:ital,wght@0,600;0,700;1,500&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans TC"', 'sans-serif'],
                        serif: ['"Playfair Display"', 'serif'],
                    },
                    colors: {
                        obsidian: '#0B0C10',
                        velvet: '#14161D',
                        gold: {
                            400: '#E5C17B',
                            500: '#D4AF37',
                            600: '#B59024',
                        }
                    },
                    animation: {
                        'spin-slow': 'spin 18s linear infinite',
                        'pulse-glow': 'pulseGlow 4s ease-in-out infinite',
                    },
                    keyframes: {
                        pulseGlow: {
                            '0%, 100%': { opacity: 0.45, transform: 'scale(1)' },
                            '50%': { opacity: 0.75, transform: 'scale(1.06)' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* 自訂滾動條與發燒音響黑金質感 */
        body {
            background-color: #090A0F;
            color: #F3F4F6;
            overflow-x: hidden;
        }

        /* 音頻律動條動畫 */
        .eq-bar {
            width: 3px;
            border-radius: 9999px;
            background: linear-gradient(to top, #B59024, #F3DFA2);
            animation: eqPulse 1.2s ease-in-out infinite;
        }
        .eq-bar:nth-child(1) { height: 10px; animation-delay: 0.1s; }
        .eq-bar:nth-child(2) { height: 18px; animation-delay: 0.3s; }
        .eq-bar:nth-child(3) { height: 14px; animation-delay: 0.5s; }
        .eq-bar:nth-child(4) { height: 22px; animation-delay: 0.2s; }
        .eq-bar:nth-child(5) { height: 12px; animation-delay: 0.4s; }

        @keyframes eqPulse {
            0%, 100% { transform: scaleY(0.45); }
            50% { transform: scaleY(1); }
        }

        /* 玻璃擬態卡片與平滑懸停 */
        .glass-card {
            background: rgba(24, 27, 36, 0.72);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            transition: all 0.28s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .platform-card:hover {
            transform: translateY(-2px);
            background: rgba(34, 38, 50, 0.92);
            border-color: rgba(212, 175, 55, 0.45);
            box-shadow: 0 12px 28px -8px rgba(0, 0, 0, 0.65);
        }

        .platform-card:active {
            transform: scale(0.985);
        }

        /* 黑膠唱片反光紋理 */
        .vinyl-grooves {
            background: repeating-radial-gradient(
                circle at center,
                #111216 0px,
                #111216 2px,
                #1c1e26 3px,
                #111216 4px
            );
        }
    </style>
</head>
<body class="min-h-screen relative flex flex-col items-center justify-between selection:bg-gold-500 selection:text-black">

    <!-- 背景環境光暈 (Ambient Backdrop) -->
    <div class="fixed inset-0 pointer-events-none overflow-hidden z-0">
        <div class="absolute -top-24 left-1/2 -translate-x-1/2 w-[520px] h-[520px] rounded-full bg-gradient-to-tr from-amber-700/25 via-gold-500/15 to-rose-900/20 blur-[110px] animate-pulse-glow"></div>
        <div class="absolute bottom-0 right-0 w-[380px] h-[380px] rounded-full bg-indigo-950/30 blur-[100px]"></div>
    </div>

    <!-- 頂部功能導航列 -->
    <header class="w-full max-w-lg px-5 pt-6 pb-2 flex items-center justify-between z-10">
        <div class="flex items-center gap-2 text-xs tracking-widest uppercase text-gold-400/90 font-medium">
            <span class="inline-block w-2 h-2 rounded-full bg-gold-500 animate-ping"></span>
            <span>Official Album Release</span>
        </div>

        <div class="flex items-center gap-2">
            <!-- 分享頁面按鈕 -->
            <button id="shareBtn" type="button" class="flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-white/5 hover:bg-white/10 active:scale-95 border border-white/10 text-xs font-medium text-gray-200 transition cursor-pointer" aria-label="分享頁面">
                <svg class="w-3.5 h-3.5 text-gold-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"/>
                </svg>
                <span>分享</span>
            </button>
        </div>
    </header>

    <!-- 主內容區 -->
    <main class="w-full max-w-lg px-5 py-4 flex-1 flex flex-col items-center z-10">

        <!-- 專輯封面與黑膠視覺呈現 -->
        <section class="w-full flex flex-col items-center text-center mt-2 mb-7">
            <div class="relative w-56 h-56 sm:w-64 sm:h-64 mb-6 group flex items-center justify-center">
                <!-- 背後露出的旋轉黑膠唱片 -->
                <div class="absolute -right-5 w-48 h-48 sm:w-56 sm:h-56 rounded-full vinyl-grooves shadow-2xl border border-white/10 flex items-center justify-center animate-spin-slow opacity-90 group-hover:translate-x-2 transition-transform duration-500">
                    <div class="w-16 h-16 rounded-full bg-gradient-to-br from-gold-400 to-amber-700 border-4 border-neutral-900 flex items-center justify-center">
                        <div class="w-3 h-3 rounded-full bg-neutral-950"></div>
                    </div>
                </div>

                <!-- 專輯主封面卡片 -->
                <div class="relative w-52 h-52 sm:w-60 sm:h-60 rounded-2xl overflow-hidden shadow-[0_20px_50px_rgba(0,0,0,0.85)] border border-gold-400/30 bg-gradient-to-br from-[#1f222e] via-[#13151d] to-[#0a0b0e] flex flex-col justify-between p-5 text-left">
                    <!-- 裝飾性羅盤指針幾何線條 (呼應 Directions 主題) -->
                    <svg class="absolute inset-0 w-full h-full opacity-20 pointer-events-none" viewBox="0 0 200 200" fill="none">
                        <circle cx="100" cy="100" r="78" stroke="#D4AF37" stroke-width="0.75" stroke-dasharray="3 3"/>
                        <circle cx="100" cy="100" r="54" stroke="#D4AF37" stroke-width="0.5"/>
                        <line x1="100" y1="10" x2="100" y2="190" stroke="#D4AF37" stroke-width="0.5"/>
                        <line x1="10" y1="100" x2="190" y2="100" stroke="#D4AF37" stroke-width="0.5"/>
                        <polygon points="100,26 106,94 174,100 106,106 100,174 94,106 26,100 94,94" stroke="#E5C17B" stroke-width="0.8" fill="rgba(212,175,55,0.06)"/>
                    </svg>

                    <div class="flex items-center justify-between z-10">
                        <span class="text-[10px] tracking-[0.25em] uppercase text-gold-400/90 font-semibold">New Century</span>
                        <!-- 動態音頻律動條 -->
                        <div class="flex items-end gap-1 h-5" title="Now Streaming">
                            <span class="eq-bar"></span>
                            <span class="eq-bar"></span>
                            <span class="eq-bar"></span>
                            <span class="eq-bar"></span>
                            <span class="eq-bar"></span>
                        </div>
                    </div>

                    <div class="z-10 my-auto">
                        <p class="text-xs tracking-[0.2em] text-gray-400 uppercase mb-1">Margaret Cheung</p>
                        <h2 class="font-serif italic text-3xl sm:text-4xl font-bold tracking-wide text-transparent bg-clip-text bg-gradient-to-r from-amber-100 via-gold-400 to-amber-200 drop-shadow">
                            Directions
                        </h2>
                        <p class="text-sm font-medium text-gray-300 tracking-widest mt-1">張國穎</p>
                    </div>

                    <div class="flex items-center justify-between text-[10px] text-gray-400 tracking-wider border-t border-white/10 pt-2.5 z-10">
                        <span>AUDIOPHILE EDITION</span>
                        <span>2024</span>
                    </div>
                </div>
            </div>

            <!-- 專輯標題與發行資訊 -->
            <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-white">
                張國穎 <span class="font-serif italic text-gold-400 font-semibold">《Directions》</span>
            </h1>
            <p class="text-sm text-gray-400 mt-1.5 font-light">
                Margaret Cheung · 2024 個人發燒專輯 · New Century Workshop
            </p>

            <!-- 曲目與試聽快捷按鈕列 -->
            <div class="flex flex-wrap items-center justify-center gap-2.5 mt-4">
                <button id="togglePreviewBtn" type="button" class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-gold-500/15 hover:bg-gold-500/25 border border-gold-400/40 text-gold-400 text-xs font-medium transition cursor-pointer">
                    <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"/>
                    </svg>
                    <span id="previewBtnText">試聽主打歌《留下半點溫柔贈我》</span>
                </button>

                <button id="toggleTracklistBtn" type="button" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-full bg-white/5 hover:bg-white/10 border border-white/10 text-gray-300 text-xs font-medium transition cursor-pointer">
                    <svg class="w-3.5 h-3.5 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 10h16M4 14h16M4 18h16"/>
                    </svg>
                    <span>精選曲目一覽</span>
                </button>
            </div>

            <!-- 可展開的官方 YouTube 試聽播放器 -->
            <div id="youtubePreviewBox" class="hidden w-full mt-4 glass-card rounded-2xl p-3 overflow-hidden transition-all">
                <div class="flex items-center justify-between text-xs text-gray-400 mb-2 px-1">
                    <span>官方音訊試聽：留下半點溫柔贈我</span>
                    <button id="closePreviewBtn" type="button" class="text-gray-400 hover:text-white px-2 py-0.5 rounded bg-white/5">收起 ✕</button>
                </div>
                <div class="relative w-full aspect-video rounded-xl overflow-hidden bg-black">
                    <iframe id="ytIframe" class="w-full h-full" src="" title="張國穎 - 留下半點溫柔贈我 Official Audio" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
                </div>
            </div>

            <!-- 可展開的專輯曲目卡片 -->
            <div id="tracklistBox" class="hidden w-full mt-4 glass-card rounded-2xl p-4 text-left">
                <div class="flex items-center justify-between border-b border-white/10 pb-2.5 mb-3">
                    <span class="text-xs font-semibold tracking-wider uppercase text-gold-400">Album Highlights · 專輯曲目</span>
                    <button id="closeTracklistBtn" type="button" class="text-xs text-gray-400 hover:text-white">關閉</button>
                </div>
                <ul class="space-y-2.5 text-sm">
                    <li class="flex items-center justify-between py-1 px-2 rounded-lg hover:bg-white/5">
                        <div class="flex items-center gap-3">
                            <span class="text-xs font-mono text-gold-400">01</span>
                            <div>
                                <p class="text-gray-100 font-medium">留下半點溫柔贈我</p>
                                <p class="text-[11px] text-gray-400">原創主打單曲</p>
                            </div>
                        </div>
                        <a href="https://www.youtube.com/watch?v=SJPZ1-u79x8" target="_blank" rel="noopener noreferrer" class="text-xs text-gold-400 hover:underline">YouTube ↗</a>
                    </li>
                    <li class="flex items-center justify-between py-1 px-2 rounded-lg hover:bg-white/5">
                        <div class="flex items-center gap-3">
                            <span class="text-xs font-mono text-gray-500">02</span>
                            <div>
                                <p class="text-gray-100 font-medium">泥路上</p>
                                <p class="text-[11px] text-gray-400">發燒重編演繹</p>
                            </div>
                        </div>
                        <a href="https://www.youtube.com/watch?v=BcBgGGCol-4" target="_blank" rel="noopener noreferrer" class="text-xs text-gold-400 hover:underline">YouTube ↗</a>
                    </li>
                    <li class="flex items-center justify-between py-1 px-2 rounded-lg hover:bg-white/5">
                        <div class="flex items-center gap-3">
                            <span class="text-xs font-mono text-gray-500">03</span>
                            <div>
                                <p class="text-gray-100 font-medium">破曉</p>
                                <p class="text-[11px] text-gray-400">發燒重編演繹</p>
                            </div>
                        </div>
                        <a href="https://www.youtube.com/watch?v=NXB9oAQ2qRU" target="_blank" rel="noopener noreferrer" class="text-xs text-gold-400 hover:underline">YouTube ↗</a>
                    </li>
                </ul>
            </div>
        </section>

        <!-- 六大串流平台按鈕清單 -->
        <section class="w-full space-y-3.5" aria-label="串流平台選擇">
            <div class="flex items-center justify-between px-1 mb-1">
                <span class="text-xs font-medium tracking-wider text-gray-400 uppercase">選擇你常用的音樂平台收聽</span>
                <span id="editModeBadge" class="hidden text-[11px] px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-500/30">連結編輯模式已開啟</span>
            </div>

            <!-- 平台容器由 JS 動態渲染並支援自訂編輯 -->
            <div id="platformsContainer" class="space-y-3"></div>
        </section>

        <!-- 編輯模式工具列 (預設隱藏，點擊底部「自訂平台連結」開啟) -->
        <section id="editorPanel" class="hidden w-full mt-6 glass-card rounded-2xl p-4 border border-gold-500/40">
            <div class="flex items-start justify-between gap-2 mb-3">
                <div>
                    <h3 class="text-sm font-bold text-gold-400">自訂各大平台精準專輯連結</h3>
                    <p class="text-xs text-gray-400 mt-0.5">貼上你的 Spotify、YouTube Music、MOOV 或 JOOX 專輯專屬網址，即可一鍵匯出更新後的完整網頁 HTML。</p>
                </div>
            </div>
            <div class="flex flex-wrap gap-2 mt-3">
                <button id="saveLinksBtn" type="button" class="flex-1 py-2.5 px-4 rounded-xl bg-gold-500 hover:bg-gold-400 text-black font-semibold text-xs transition cursor-pointer">
                    儲存並預覽效果
                </button>
                <button id="exportHtmlBtn" type="button" class="flex-1 py-2.5 px-4 rounded-xl bg-white/10 hover:bg-white/20 text-white font-medium text-xs border border-white/15 transition cursor-pointer">
                    複製最新網頁 HTML 程式碼
                </button>
                <button id="resetLinksBtn" type="button" class="py-2.5 px-3 rounded-xl bg-red-500/15 hover:bg-red-500/25 text-red-300 text-xs transition cursor-pointer">
                    重設預設值
                </button>
            </div>
        </section>

    </main>

    <!-- 頁尾資訊 -->
    <footer class="w-full max-w-lg px-5 py-7 text-center z-10 border-t border-white/5 mt-6">
        <p class="text-xs text-gray-400">
            © 2024 Margaret Cheung 張國穎 · New Century Workshop
        </p>
        <div class="mt-3 flex items-center justify-center gap-4 text-[11px] text-gray-500">
            <button id="toggleEditModeBtn" type="button" class="hover:text-gold-400 transition underline underline-offset-4 cursor-pointer">
                站長工具：編輯/貼上平台精準連結
            </button>
        </div>
    </footer>

    <!-- 全域提示訊息 Toast (取代 alert) -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300">
        <div id="toastContent" class="px-4 py-2.5 rounded-full bg-neutral-900/95 text-white text-xs font-medium shadow-2xl border border-gold-400/40 flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-gold-400"></span>
            <span id="toastMessage">已複製連結</span>
        </div>
    </div>

    <script>
        // 六大音樂串流平台預設資料 (包含真實品牌色、高解析 SVG 圖示與預設/官方連結)
        const DEFAULT_PLATFORMS = [
            {
                id: 'spotify',
                name: 'Spotify',
                subtitle: '全球串流音樂平台',
                actionText: '立即收聽',
                url: 'https://open.spotify.com/search/%E5%BC%B5%E5%9C%8B%E7%A9%8E%20Directions',
                brandColor: '#1DB954',
                badgeBg: 'rgba(29, 185, 84, 0.14)',
                svg: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="#1DB954"><path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/></svg>`
            },
            {
                id: 'apple-music',
                name: 'Apple Music',
                subtitle: '無損音質 Lossless · 官方專輯頁',
                actionText: '立即收聽',
                url: 'https://music.apple.com/hk/album/directions/1732398638',
                brandColor: '#FA243C',
                badgeBg: 'rgba(250, 36, 60, 0.14)',
                svg: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="#FA243C"><path d="M23.994 6.124a9.23 9.23 0 00-.24-2.19c-.317-1.31-1.062-2.31-2.18-3.043a5.022 5.022 0 00-1.877-.726 10.496 10.496 0 00-1.564-.15c-.04-.003-.083-.01-.124-.013H5.986c-.152.01-.303.017-.455.026-.747.043-1.49.123-2.193.4-1.336.53-2.3 1.452-2.865 2.78-.192.448-.292.925-.363 1.408-.056.392-.088.785-.1 1.18 0 .032-.007.062-.01.093v12.223c.01.14.017.283.027.424.05.815.154 1.624.497 2.373.65 1.42 1.738 2.353 3.234 2.801.42.127.856.187 1.293.228.555.053 1.11.06 1.667.06h11.03a12.5 12.5 0 001.57-.1c.822-.106 1.596-.35 2.295-.81a5.046 5.046 0 001.88-2.207c.186-.42.293-.87.37-1.324.113-.675.138-1.358.137-2.04-.002-3.8 0-7.595-.003-11.393zm-6.423 3.99v5.712c0 .417-.058.827-.244 1.206-.29.59-.76.962-1.388 1.14-.35.1-.706.157-1.07.173-.95.045-1.773-.6-1.943-1.536a1.88 1.88 0 011.038-2.022c.323-.16.67-.25 1.018-.324.378-.082.758-.153 1.134-.24.274-.063.457-.23.51-.516a.904.904 0 00.02-.193c0-1.815 0-3.63-.002-5.443a.725.725 0 00-.026-.185c-.04-.15-.15-.243-.304-.234-.16.01-.318.035-.475.066l-7.6 1.53-.005.002c-.23.048-.35.197-.352.435-.004 1.25-.002 2.5-.002 3.75v4.318c0 .43-.053.854-.245 1.246-.293.597-.77.972-1.406 1.148-.348.097-.704.152-1.066.168-.946.043-1.766-.603-1.934-1.536a1.88 1.88 0 011.038-2.022c.323-.16.67-.25 1.018-.324.378-.082.758-.153 1.134-.24.274-.063.457-.23.51-.516a.904.904 0 00.02-.193V7.96c0-.49.252-.787.734-.888l8.84-1.785c.14-.028.282-.052.425-.064.35-.03.61.202.633.553.008.118.01.236.01.354v3.984z"/></svg>`
            },
            {
                id: 'youtube-music',
                name: 'YouTube Music',
                subtitle: '官方串流專輯播放清單',
                actionText: '立即收聽',
                url: 'https://music.youtube.com/search?q=%E5%BC%B5%E5%9C%8B%E7%A9%8E+Directions',
                brandColor: '#FF0000',
                badgeBg: 'rgba(255, 0, 0, 0.14)',
                svg: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="#FF0000"><path d="M12 0C5.376 0 0 5.376 0 12s5.376 12 12 12 12-5.376 12-12S18.624 0 12 0zm0 19.104c-3.924 0-7.104-3.18-7.104-7.104S8.076 4.896 12 4.896s7.104 3.18 7.104 7.104-3.18 7.104-7.104 7.104zm0-13.332c-3.432 0-6.228 2.796-6.228 6.228S8.568 18.228 12 18.228s6.228-2.796 6.228-6.228S15.432 5.772 12 5.772zM9.684 15.54V8.46L15.816 12l-6.132 3.54z"/></svg>`
            },
            {
                id: 'youtube',
                name: 'YouTube',
                subtitle: 'Official Audio 官方音訊頻道',
                actionText: '觀看播放',
                url: 'https://www.youtube.com/watch?v=SJPZ1-u79x8',
                brandColor: '#FF0000',
                badgeBg: 'rgba(255, 0, 0, 0.14)',
                svg: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="#FF0000"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>`
            },
            {
                id: 'moov',
                name: 'MOOV',
                subtitle: '24-bit 高清無損廣東歌庫',
                actionText: '立即收聽',
                url: 'https://moov.hk/#/search/%E5%BC%B5%E5%9C%8B%E7%A9%8E',
                brandColor: '#FF6B00',
                badgeBg: 'rgba(255, 107, 0, 0.16)',
                svg: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none"><rect width="24" height="24" rx="6" fill="#FF6B00"/><path d="M5.5 16V8.5L9 13.5L12.5 8.5V16M15.5 12.25C15.5 10.4551 16.9551 9 18.75 9C20.5449 9 22 10.4551 22 12.25C22 14.0449 20.5449 15.5 18.75 15.5C16.9551 15.5 15.5 14.0449 15.5 12.25Z" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>`
            },
            {
                id: 'joox',
                name: 'JOOX',
                subtitle: '香港流行音樂串流平台',
                actionText: '立即收聽',
                url: 'https://www.joox.com/hk/search/%E5%BC%B5%E5%9C%8B%E7%A9%8E',
                brandColor: '#1ED760',
                badgeBg: 'rgba(30, 215, 96, 0.14)',
                svg: `<svg class="w-6 h-6" viewBox="0 0 24 24" fill="none"><rect width="24" height="24" rx="6" fill="#18181B"/><path d="M14.5 5.5V14.2C14.5 16.5748 12.5748 18.5 10.2 18.5C8.1 18.5 6.5 17.1 6.5 15.2C6.5 13.4 7.9 12 9.8 12C10.8 12 11.6 12.35 12.2 12.9V5.5H14.5Z" fill="#FFCC00"/><circle cx="16.8" cy="7.5" r="1.7" fill="#1ED760"/></svg>`
            }
        ];

        // 狀態管理
        let platforms = [];
        let isEditMode = false;

        // 初始化讀取 localStorage
        function loadPlatforms() {
            try {
                const saved = localStorage.getItem('margaret_directions_links_v1');
                if (saved) {
                    const parsed = JSON.parse(saved);
                    platforms = DEFAULT_PLATFORMS.map(def => {
                        const match = parsed.find(p => p.id === def.id);
                        return match ? { ...def, url: match.url } : def;
                    });
                } else {
                    platforms = JSON.parse(JSON.stringify(DEFAULT_PLATFORMS));
                }
            } catch (e) {
                platforms = JSON.parse(JSON.stringify(DEFAULT_PLATFORMS));
            }
        }

        // 渲染串流平台列表
        function renderPlatforms() {
            const container = document.getElementById('platformsContainer');
            container.innerHTML = '';

            platforms.forEach((item) => {
                if (!isEditMode) {
                    // 一般訪客模式：美觀可點擊的平台卡片
                    const card = document.createElement('a');
                    card.href = item.url;
                    card.target = '_blank';
                    card.rel = 'noopener noreferrer';
                    card.className = 'platform-card glass-card rounded-2xl p-3.5 sm:p-4 flex items-center justify-between group cursor-pointer block';
                    card.innerHTML = `
                        <div class="flex items-center gap-3.5 min-w-0">
                            <div class="w-11 h-11 rounded-xl flex items-center justify-center shrink-0 transition-transform duration-300 group-hover:scale-105" style="background-color: ${item.badgeBg}; border: 1px solid rgba(255,255,255,0.06);">
                                ${item.svg}
                            </div>
                            <div class="min-w-0">
                                <h2 class="text-base font-bold text-white tracking-wide flex items-center gap-2">
                                    <span>${item.name}</span>
                                </h2>
                                <p class="text-xs text-gray-400 truncate mt-0.5">${item.subtitle}</p>
                            </div>
                        </div>
                        <div class="shrink-0 ml-3">
                            <span class="inline-flex items-center gap-1 px-3.5 py-2 rounded-full text-xs font-semibold bg-white/10 text-white group-hover:bg-gold-500 group-hover:text-black transition-colors duration-200">
                                <span>${item.actionText}</span>
                                <svg class="w-3.5 h-3.5 transition-transform group-hover:translate-x-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                                </svg>
                            </span>
                        </div>
                    `;
                    container.appendChild(card);
                } else {
                    // 站長編輯模式：可直接在卡片內貼上精準網址
                    const editCard = document.createElement('div');
                    editCard.className = 'glass-card rounded-2xl p-3.5 border border-gold-400/30 space-y-2';
                    editCard.innerHTML = `
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-2.5">
                                <div class="w-8 h-8 rounded-lg flex items-center justify-center" style="background-color: ${item.badgeBg};">
                                    ${item.svg}
                                </div>
                                <span class="text-sm font-bold text-white">${item.name}</span>
                            </div>
                            <a href="${item.url}" target="_blank" rel="noopener noreferrer" class="text-[11px] text-gold-400 hover:underline">測試開啟 ↗</a>
                        </div>
                        <div>
                            <label class="sr-only" for="input-${item.id}">${item.name} 網址</label>
                            <input
                                id="input-${item.id}"
                                data-id="${item.id}"
                                type="url"
                                value="${item.url}"
                                placeholder="請貼上 ${item.name} 專輯連結..."
                                class="platform-url-input w-full px-3 py-2 rounded-xl bg-black/50 border border-white/15 focus:border-gold-400 focus:outline-none text-xs text-gray-100 font-mono"
                            />
                        </div>
                    `;
                    container.appendChild(editCard);
                }
            });
        }

        // 顯示 Toast 提示訊息
        let toastTimer = null;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            const toastMessage = document.getElementById('toastMessage');
            toastMessage.textContent = msg;
            toast.classList.remove('opacity-0', 'translate-y-3');
            toast.classList.add('opacity-100', 'translate-y-0');

            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.remove('opacity-100', 'translate-y-0');
                toast.classList.add('opacity-0', 'translate-y-3');
            }, 2600);
        }

        // 複製文字到剪貼簿 (相容 iFrame 環境)
        function copyTextToClipboard(text) {
            const textArea = document.createElement('textarea');
            textArea.value = text;
            textArea.style.position = 'fixed';
            textArea.style.left = '-9999px';
            document.body.appendChild(textArea);
            textArea.focus();
            textArea.select();
            try {
                document.execCommand('copy');
                return true;
            } catch (err) {
                return false;
            } finally {
                document.body.removeChild(textArea);
            }
        }

        // 綁定頁面互動事件
        document.addEventListener('DOMContentLoaded', () => {
            loadPlatforms();
            renderPlatforms();

            // 1. 分享按鈕
            document.getElementById('shareBtn').addEventListener('click', async () => {
                const shareData = {
                    title: '張國穎 Margaret Cheung《Directions》',
                    text: '立即在各大音樂平台收聽張國穎 2024 個人發燒專輯《Directions》！',
                    url: window.location.href
                };
                if (navigator.share) {
                    try {
                        await navigator.share(shareData);
                        return;
                    } catch (err) {
                        // 使用者取消分享時改為複製連結
                    }
                }
                const ok = copyTextToClipboard(window.location.href);
                showToast(ok ? '已複製頁面分享連結！' : '請複製瀏覽器網址列分享');
            });

            // 2. YouTube 試聽播放器開關
            const previewBox = document.getElementById('youtubePreviewBox');
            const ytIframe = document.getElementById('ytIframe');
            const ytEmbedUrl = 'https://www.youtube.com/embed/SJPZ1-u79x8?autoplay=1&rel=0';

            document.getElementById('togglePreviewBtn').addEventListener('click', () => {
                const isHidden = previewBox.classList.contains('hidden');
                if (isHidden) {
                    previewBox.classList.remove('hidden');
                    ytIframe.src = ytEmbedUrl;
                } else {
                    previewBox.classList.add('hidden');
                    ytIframe.src = '';
                }
            });

            document.getElementById('closePreviewBtn').addEventListener('click', () => {
                previewBox.classList.add('hidden');
                ytIframe.src = '';
            });

            // 3. 精選曲目卡片開關
            const tracklistBox = document.getElementById('tracklistBox');
            document.getElementById('toggleTracklistBtn').addEventListener('click', () => {
                tracklistBox.classList.toggle('hidden');
            });
            document.getElementById('closeTracklistBtn').addEventListener('click', () => {
                tracklistBox.classList.add('hidden');
            });

            // 4. 站長工具：切換編輯模式
            const editorPanel = document.getElementById('editorPanel');
            const editModeBadge = document.getElementById('editModeBadge');
            const toggleEditModeBtn = document.getElementById('toggleEditModeBtn');

            toggleEditModeBtn.addEventListener('click', () => {
                isEditMode = !isEditMode;
                editorPanel.classList.toggle('hidden', !isEditMode);
                editModeBadge.classList.toggle('hidden', !isEditMode);
                toggleEditModeBtn.textContent = isEditMode
                    ? '退出連結編輯模式'
                    : '站長工具：編輯/貼上平台精準連結';
                renderPlatforms();
            });

            // 5. 儲存自訂連結
            document.getElementById('saveLinksBtn').addEventListener('click', () => {
                const inputs = document.querySelectorAll('.platform-url-input');
                inputs.forEach(input => {
                    const id = input.getAttribute('data-id');
                    const val = input.value.trim();
                    const target = platforms.find(p => p.id === id);
                    if (target && val) {
                        target.url = val;
                    }
                });
                try {
                    localStorage.setItem('margaret_directions_links_v1', JSON.stringify(platforms));
                } catch (e) {}

                isEditMode = false;
                editorPanel.classList.add('hidden');
                editModeBadge.classList.add('hidden');
                toggleEditModeBtn.textContent = '站長工具：編輯/貼上平台精準連結';
                renderPlatforms();
                showToast('已更新並儲存所有平台連結！');
            });

            // 6. 重設預設連結
            document.getElementById('resetLinksBtn').addEventListener('click', () => {
                platforms = JSON.parse(JSON.stringify(DEFAULT_PLATFORMS));
                try {
                    localStorage.removeItem('margaret_directions_links_v1');
                } catch (e) {}
                renderPlatforms();
                showToast('已重設為預設串流連結');
            });

            // 7. 匯出更新後的完整 HTML 程式碼
            document.getElementById('exportHtmlBtn').addEventListener('click', () => {
                // 先同步輸入框內的最新網址
                const inputs = document.querySelectorAll('.platform-url-input');
                inputs.forEach(input => {
                    const id = input.getAttribute('data-id');
                    const val = input.value.trim();
                    const target = platforms.find(p => p.id === id);
                    if (target && val) target.url = val;
                });

                // 產生將自訂網址寫入 DEFAULT_PLATFORMS 的乾淨 HTML 原始碼
                let htmlSource = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
                platforms.forEach(p => {
                    const def = DEFAULT_PLATFORMS.find(d => d.id === p.id);
                    if (def && def.url !== p.url) {
                        htmlSource = htmlSource.replace(def.url, p.url);
                    }
                });

                const ok = copyTextToClipboard(htmlSource);
                showToast(ok ? '已複製完整網頁 HTML 程式碼，可直接上傳使用！' : '複製失敗，請手動儲存');
            });
        });
    </script>
</body>
</html>
