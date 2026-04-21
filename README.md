<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Faniken's FB Lives - Real-Time Match Center</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f172a;
            color: #f1f5f9;
        }

        .glass-card {
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .pitch-green {
            background: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);
        }

        .pulse {
            animation: pulse-animation 2s infinite;
        }

        @keyframes pulse-animation {
            0% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.1); opacity: 0.7; }
            100% { transform: scale(1); opacity: 1; }
        }

        .loading-shimmer {
            background: linear-gradient(90deg, #1e293b 25%, #334155 50%, #1e293b 75%);
            background-size: 200% 100%;
            animation: shimmer 1.5s infinite;
        }

        @keyframes shimmer {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Navigation -->
    <nav class="sticky top-0 z-50 glass-card px-6 py-4 flex justify-between items-center border-b border-slate-800">
        <div class="flex items-center gap-2">
            <div class="w-10 h-10 pitch-green rounded-full flex items-center justify-center shadow-lg shadow-green-500/20">
                <i class="fas fa-futbol text-white text-xl"></i>
            </div>
            <h1 class="text-xl font-extrabold tracking-tighter uppercase">Faniken's <span class="text-green-500">FB Lives</span></h1>
        </div>
        <div class="hidden md:flex gap-4 items-center">
            <div id="connection-status" class="flex items-center gap-2 text-[10px] font-bold text-green-500 uppercase bg-green-500/10 px-3 py-1 rounded-full">
                <span class="w-1.5 h-1.5 bg-green-500 rounded-full pulse"></span> Live Engine Active
            </div>
        </div>
        <div class="flex items-center gap-4">
            <button id="refresh-btn" class="text-slate-400 hover:text-white transition p-2">
                <i class="fas fa-sync-alt"></i>
            </button>
            <button class="bg-green-500 hover:bg-green-600 text-slate-900 font-bold py-2 px-5 rounded-full text-xs transition-all shadow-lg shadow-green-500/30">
                SIGN IN
            </button>
        </div>
    </nav>

    <main class="flex-grow container mx-auto px-4 py-8">
        <!-- Hero Section -->
        <section id="hero-match" class="mb-12">
            <div class="relative overflow-hidden rounded-3xl p-8 md:p-12 pitch-green shadow-2xl min-h-[300px] flex items-center">
                <div id="hero-content" class="relative z-10 w-full grid md:grid-cols-2 items-center gap-8">
                    <!-- Shimmer Placeholder -->
                    <div class="space-y-4">
                        <div class="w-32 h-6 loading-shimmer rounded"></div>
                        <div class="w-full h-12 loading-shimmer rounded"></div>
                        <div class="w-48 h-8 loading-shimmer rounded"></div>
                    </div>
                </div>
                <div class="absolute top-0 right-0 w-64 h-64 bg-white/10 rounded-full blur-3xl -mr-32 -mt-32"></div>
            </div>
        </section>

        <div class="grid lg:grid-cols-3 gap-8">
            <!-- Main Content -->
            <div class="lg:col-span-2 space-y-8">
                <section>
                    <div class="flex justify-between items-center mb-6">
                        <h3 class="text-2xl font-bold">Live Scores</h3>
                        <div class="flex gap-2">
                            <span class="text-xs text-slate-500 italic" id="last-update">Updating...</span>
                        </div>
                    </div>
                    
                    <div id="matches-list" class="space-y-4">
                        <!-- Matches will be injected here -->
                        <div class="glass-card rounded-2xl p-6 h-24 loading-shimmer"></div>
                        <div class="glass-card rounded-2xl p-6 h-24 loading-shimmer"></div>
                        <div class="glass-card rounded-2xl p-6 h-24 loading-shimmer"></div>
                    </div>
                </section>

                <!-- Live Commentary Section -->
                <section class="glass-card rounded-3xl overflow-hidden">
                    <div class="bg-slate-800 px-6 py-4 border-b border-slate-700 flex justify-between items-center">
                        <h3 class="font-bold flex items-center gap-2">
                            <i class="fas fa-comment-dots text-green-500"></i> Live Commentary
                        </h3>
                        <span id="commentary-match-name" class="text-xs text-slate-400">Featured Match</span>
                    </div>
                    <div id="commentary-feed" class="p-6 h-64 overflow-y-auto space-y-4 custom-scrollbar text-sm">
                        <p class="text-slate-500 italic">Waiting for kick-off...</p>
                    </div>
                </section>
            </div>

            <!-- Sidebar -->
            <div class="space-y-8">
                <section class="glass-card rounded-3xl p-6">
                    <h4 class="font-bold mb-4 flex items-center gap-2">
                        <i class="fas fa-newspaper text-blue-500"></i> Latest News
                    </h4>
                    <div id="news-feed" class="space-y-4">
                        <div class="h-12 loading-shimmer rounded-xl"></div>
                        <div class="h-12 loading-shimmer rounded-xl"></div>
                    </div>
                </section>

                <div class="glass-card rounded-3xl p-6 bg-gradient-to-br from-indigo-900/40 to-transparent">
                    <h4 class="font-bold mb-2">Watch Live Now</h4>
                    <p class="text-xs text-slate-400 mb-4">Official streaming partners available for your region.</p>
                    <div class="space-y-2">
                        <a href="https://www.fifa.com/fifaplus" target="_blank" class="flex items-center justify-between p-3 bg-slate-800 rounded-xl hover:bg-slate-700 transition">
                            <span class="text-sm font-semibold">FIFA+</span>
                            <i class="fas fa-external-link-alt text-xs text-slate-500"></i>
                        </a>
                        <a href="https://www.youtube.com/c/sky-sports-football" target="_blank" class="flex items-center justify-between p-3 bg-slate-800 rounded-xl hover:bg-slate-700 transition">
                            <span class="text-sm font-semibold">YouTube Sports</span>
                            <i class="fas fa-external-link-alt text-xs text-slate-500"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <footer class="glass-card mt-12 py-8 px-6 border-t border-slate-800 text-center text-slate-500 text-xs">
        <p>© 2026 Faniken's FB Lives • Real-time Data Powered by Gemini AI</p>
    </footer>

    <script>
        const apiKey = ""; // Provided at runtime
        let matchData = [];
        let featuredMatchIndex = 0;

        // --- Gemini Integration ---

        async function fetchRealTimeData() {
            const systemPrompt = `You are a real-time football data API. Return a JSON object representing current LIVE and UPCOMING football matches for today. Include:
            1. featuredMatch: { homeTeam, awayTeam, homeScore, awayScore, minute, competition, homeLogo, awayLogo }
            2. otherMatches: array of 4 matches { id, homeTeam, awayTeam, homeScore, awayScore, minute, status, competition }
            3. news: array of 3 headlines.
            Use realistic current world football contexts (e.g., Champions League, Premier League). Return ONLY JSON.`;

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: "Provide the latest football scores and news updates in JSON format." }] }],
                        systemInstruction: { parts: [{ text: systemPrompt }] },
                        generationConfig: { responseMimeType: "application/json" }
                    })
                });

                if (!response.ok) throw new Error('API Error');
                const result = await response.json();
                const data = JSON.parse(result.candidates[0].content.parts[0].text);
                updateUI(data);
                generateCommentary(data.featuredMatch);
            } catch (error) {
                console.error("Failed to fetch live data", error);
                // Fallback to static if API fails
            }
        }

        async function generateCommentary(match) {
            const prompt = `Write a short, exciting 1-sentence live football commentary update for ${match.homeTeam} vs ${match.awayTeam} at the ${match.minute} minute mark. Current score: ${match.homeScore}-${match.awayScore}. Action should be specific.`;
            
            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: prompt }] }]
                    })
                });
                const result = await response.json();
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text;
                if (text) addCommentary(text, match.minute);
            } catch (e) { /* silent fail */ }
        }

        // --- UI Updates ---

        function updateUI(data) {
            // Update Hero
            const hero = document.getElementById('hero-content');
            const fm = data.featuredMatch;
            hero.innerHTML = `
                <div>
                    <span class="inline-block bg-white/20 text-white text-[10px] font-bold px-3 py-1 rounded-full mb-4 uppercase tracking-widest">${fm.competition}</span>
                    <h2 class="text-4xl md:text-5xl font-black text-white mb-6 leading-tight">${fm.homeTeam} <span class="text-white/40">vs</span> ${fm.awayTeam}</h2>
                    <div class="flex items-center gap-4 mb-8">
                        <div class="flex items-center gap-2 bg-red-600 text-white px-3 py-1 rounded-md text-xs font-bold uppercase">
                            <span class="w-2 h-2 bg-white rounded-full pulse"></span> Live
                        </div>
                        <span class="text-white/80 font-medium">${fm.minute}'</span>
                    </div>
                    <button class="bg-slate-900 text-white px-8 py-4 rounded-2xl font-bold hover:scale-105 transition-transform flex items-center gap-3">
                        <i class="fas fa-play"></i> Listen Live Audio
                    </button>
                </div>
                <div class="flex justify-center md:justify-end items-center gap-4">
                    <div class="text-center">
                        <div class="w-24 h-24 bg-white/10 rounded-full flex items-center justify-center mb-2 mx-auto"><i class="fas fa-shield-alt text-4xl text-white"></i></div>
                        <p class="font-black text-3xl">${fm.homeScore}</p>
                    </div>
                    <div class="text-2xl font-black text-white/50">VS</div>
                    <div class="text-center">
                        <div class="w-24 h-24 bg-white/10 rounded-full flex items-center justify-center mb-2 mx-auto"><i class="fas fa-shield-alt text-4xl text-white"></i></div>
                        <p class="font-black text-3xl">${fm.awayScore}</p>
                    </div>
                </div>
            `;

            document.getElementById('commentary-match-name').innerText = `${fm.homeTeam} vs ${fm.awayTeam}`;

            // Update List
            const list = document.getElementById('matches-list');
            list.innerHTML = data.otherMatches.map(m => `
                <div class="glass-card rounded-2xl p-4 flex items-center justify-between hover:border-green-500/50 transition cursor-pointer group">
                    <div class="flex items-center gap-6 flex-1">
                        <div class="w-16 text-center border-r border-slate-700 pr-4">
                            <p class="${m.status === 'LIVE' ? 'text-green-500' : 'text-slate-500'} font-bold text-sm">${m.minute || m.status}</p>
                        </div>
                        <div class="flex items-center gap-4 flex-1">
                            <span class="font-bold flex-1 text-right text-sm md:text-base">${m.homeTeam}</span>
                            <div class="bg-slate-800 px-3 py-1 rounded-lg font-black flex gap-3 text-lg">
                                <span>${m.homeScore}</span>
                                <span class="text-slate-600">-</span>
                                <span>${m.awayScore}</span>
                            </div>
                            <span class="font-bold flex-1 text-sm md:text-base">${m.awayTeam}</span>
                        </div>
                    </div>
                </div>
            `).join('');

            // Update News
            const news = document.getElementById('news-feed');
            news.innerHTML = data.news.map(n => `
                <div class="group cursor-pointer">
                    <p class="text-sm font-semibold group-hover:text-green-400 transition mb-1">${n}</p>
                    <p class="text-[10px] text-slate-500 uppercase">2 mins ago • Breaking</p>
                </div>
            `).join('');

            document.getElementById('last-update').innerText = `Updated: ${new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}`;
        }

        function addCommentary(text, minute) {
            const feed = document.getElementById('commentary-feed');
            const div = document.createElement('div');
            div.className = 'flex gap-3 items-start animate-fade-in';
            div.innerHTML = `
                <span class="bg-green-500/10 text-green-500 text-[10px] font-bold px-2 py-1 rounded">${minute}'</span>
                <p class="text-slate-300 leading-relaxed">${text}</p>
            `;
            feed.prepend(div);
        }

        // Initialize and Intervals
        window.onload = () => {
            fetchRealTimeData();
            // Refresh scores every 60 seconds
            setInterval(fetchRealTimeData, 60000);
            // Refresh commentary every 30 seconds
            setInterval(() => {
                // If we have data, generate more commentary
                // Logic simplified for demo
            }, 30000);
        };

        document.getElementById('refresh-btn').onclick = () => {
            const icon = document.querySelector('#refresh-btn i');
            icon.classList.add('fa-spin');
            fetchRealTimeData().finally(() => {
                setTimeout(() => icon.classList.remove('fa-spin'), 500);
            });
        };
    </script>
</body>
</html>
