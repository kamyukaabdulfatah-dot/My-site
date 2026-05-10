<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Kamyuka — Islamic Companion</title>

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css"/>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap');

    :root {
      --primary: #10b981;
      --primary-dark: #059669;
      --bg-dark: #020617;
    }

    * { margin:0; padding:0; box-sizing:border-box; scroll-behavior: smooth; }
    
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: var(--bg-dark);
      color: white;
      overflow-x: hidden;
    }

    .arabic { font-family: 'Amiri', serif; line-height: 1.8; direction: rtl; }

    /* Animated Background Mesh */
    .mesh-gradient {
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      z-index: -1;
      background: 
        radial-gradient(at 0% 0%, rgba(16, 185, 129, 0.15) 0px, transparent 50%),
        radial-gradient(at 100% 100%, rgba(5, 150, 105, 0.15) 0px, transparent 50%);
    }

    .glass {
      background: rgba(255, 255, 255, 0.03);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.05);
      backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 255, 255, 0.1);
      transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
    }

    .glass-card:hover {
      background: rgba(255, 255, 255, 0.08);
      border-color: var(--primary);
      transform: translateY(-5px);
      box-shadow: 0 20px 40px rgba(0,0,0,0.4), 0 0 20px rgba(16, 185, 129, 0.1);
    }

    .btn-emerald {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      transition: all 0.3s;
    }
    .btn-emerald:hover {
      transform: scale(1.05);
      box-shadow: 0 0 25px rgba(16, 185, 129, 0.4);
    }

    .nav-active {
      color: var(--primary);
      position: relative;
    }
    .nav-active::after {
      content: ''; position: absolute; bottom: -4px; left: 0; width: 100%; height: 2px;
      background: var(--primary); border-radius: 2px;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.1); border-radius: 10px; }
    ::-webkit-scrollbar-thumb:hover { background: var(--primary); }
  </style>
</head>

<body class="min-h-screen pb-12">
  <div class="mesh-gradient"></div>

  <!-- NAVBAR -->
  <nav class="glass fixed top-0 left-0 right-0 z-50">
    <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
      <div class="flex items-center gap-4 group cursor-pointer" onclick="showPage('home')">
        <div class="w-12 h-12 rounded-2xl bg-emerald-500/20 flex items-center justify-center text-3xl border border-emerald-500/30 group-hover:rotate-12 transition-transform">
          <span class="text-emerald-400">☪</span>
        </div>
        <div>
          <h1 class="text-2xl font-bold tracking-tight">Kamyuka</h1>
          <p class="text-emerald-400 text-[10px] font-bold tracking-[0.2em] uppercase">Companion</p>
        </div>
      </div>

      <div class="hidden lg:flex items-center gap-10 text-sm font-semibold text-slate-300">
        <button onclick="showPage('home')" class="nav-link hover:text-white transition-colors">Home</button>
        <button onclick="showPage('quran')" class="nav-link hover:text-white transition-colors">Qur'an</button>
        <button onclick="showPage('hadith')" class="nav-link hover:text-white transition-colors">Hadith</button>
        <button onclick="showPage('prayer')" class="nav-link hover:text-white transition-colors">Prayer</button>
        <button onclick="showPage('ai')" class="nav-link hover:text-white transition-colors font-bold text-emerald-400">AI Assistant</button>
      </div>

      <div class="flex items-center gap-4">
        <div class="hidden md:block text-right mr-4 border-r border-white/10 pr-4">
          <p id="hijri-date" class="text-xs text-emerald-400 font-medium">14 Shawwal 1445</p>
          <p id="current-time" class="text-lg font-bold">12:00 PM</p>
        </div>
        <button class="w-10 h-10 rounded-full glass flex items-center justify-center hover:bg-white/10 transition-colors">
          <i class="fa-regular fa-user text-sm"></i>
        </button>
      </div>
    </div>
  </nav>

  <!-- MAIN CONTENT -->
  <main class="pt-32">

    <!-- HERO SECTION -->
    <section id="home-page" class="page max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-12 items-center">
      <div>
        <span class="inline-block px-4 py-1 rounded-full bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 text-sm font-bold mb-6">
          ✨ Your Digital Spiritual Sanctuary
        </span>
        <h1 class="text-7xl font-extrabold leading-[1.1] mb-8">
          Elevate Your <br/><span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 to-teal-200">Deen & Soul</span>
        </h1>
        <p class="text-xl text-slate-400 mb-10 leading-relaxed max-w-lg">
          An all-in-one immersive experience for the modern Muslim. Access the Holy Qur'an, authentic Hadith, and real-time guidance.
        </p>
        <div class="flex flex-wrap gap-4">
          <button onclick="showPage('quran')" class="btn-emerald px-10 py-4 rounded-2xl font-bold">Explore Qur'an</button>
          <button onclick="showPage('ai')" class="glass px-10 py-4 rounded-2xl font-bold hover:bg-white/5 transition-colors">Talk to AI</button>
        </div>
      </div>
      
      <div class="grid grid-cols-2 gap-4">
        <div class="glass-card p-8 rounded-[2rem] text-center">
          <div class="text-4xl mb-4">📖</div>
          <h3 class="font-bold text-xl mb-1">Qur'an</h3>
          <p class="text-sm text-slate-400">114 Surahs with deep insights</p>
        </div>
        <div class="glass-card p-8 rounded-[2rem] mt-8 text-center">
          <div class="text-4xl mb-4">🕋</div>
          <h3 class="font-bold text-xl mb-1">Prayer</h3>
          <p class="text-sm text-slate-400">Accurate times & Qibla</p>
        </div>
        <div class="glass-card p-8 rounded-[2rem] -mt-8 text-center">
          <div class="text-4xl mb-4">📜</div>
          <h3 class="font-bold text-xl mb-1">Hadith</h3>
          <p class="text-sm text-slate-400">Verified Sunnah sources</p>
        </div>
        <div class="glass-card p-8 rounded-[2rem] text-center">
          <div class="text-4xl mb-4">🤲</div>
          <h3 class="font-bold text-xl mb-1">Duas</h3>
          <p class="text-sm text-slate-400">Daily adhkar collection</p>
        </div>
      </div>
    </section>

    <!-- QURAN PAGE -->
    <section id="quran-page" class="page hidden max-w-7xl mx-auto px-6">
      <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
        <div>
          <h2 class="text-5xl font-extrabold mb-2">The Noble Qur'an</h2>
          <p class="text-slate-400">Read, study, and reflect on the divine revelation.</p>
        </div>
        <div class="relative w-full md:w-96">
          <i class="fa-solid fa-magnifying-glass absolute left-5 top-1/2 -translate-y-1/2 text-slate-500"></i>
          <input id="quran-search" type="text" placeholder="Search Surah..." 
                 class="w-full bg-white/5 border border-white/10 rounded-2xl py-4 pl-14 pr-6 focus:outline-none focus:border-emerald-500 transition-all"
                 onkeyup="filterSurahs()">
        </div>
      </div>

      <div id="surah-list" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- JS Injection -->
      </div>
    </section>

    <!-- PRAYER PAGE -->
    <section id="prayer-page" class="page hidden max-w-5xl mx-auto px-6">
      <div class="glass-card p-12 rounded-[3rem] text-center relative overflow-hidden">
        <div class="relative z-10">
            <h2 class="text-emerald-400 font-bold tracking-widest uppercase mb-4">Next Prayer</h2>
            <h3 class="text-6xl font-black mb-2">Asr</h3>
            <p class="text-2xl text-slate-400 mb-8">Starts in <span class="text-white font-mono">01:42:10</span></p>
            
            <div class="grid grid-cols-5 gap-4">
                <div class="p-4 rounded-2xl bg-white/5 border border-white/5">
                    <p class="text-xs text-slate-500 uppercase font-bold mb-2">Fajr</p>
                    <p class="text-lg font-bold">04:12</p>
                </div>
                <div class="p-4 rounded-2xl bg-white/5 border border-white/5">
                    <p class="text-xs text-slate-500 uppercase font-bold mb-2">Dhuhr</p>
                    <p class="text-lg font-bold">12:30</p>
                </div>
                <div class="p-4 rounded-2xl bg-emerald-500/20 border border-emerald-500/40">
                    <p class="text-xs text-emerald-400 uppercase font-bold mb-2">Asr</p>
                    <p class="text-lg font-bold text-emerald-400">15:45</p>
                </div>
                <div class="p-4 rounded-2xl bg-white/5 border border-white/5">
                    <p class="text-xs text-slate-500 uppercase font-bold mb-2">Maghrib</p>
                    <p class="text-lg font-bold">18:42</p>
                </div>
                <div class="p-4 rounded-2xl bg-white/5 border border-white/5">
                    <p class="text-xs text-slate-500 uppercase font-bold mb-2">Isha</p>
                    <p class="text-lg font-bold">20:01</p>
                </div>
            </div>
        </div>
      </div>
    </section>

    <!-- AI PAGE -->
    <section id="ai-page" class="page hidden max-w-4xl mx-auto px-6">
        <div class="glass-card rounded-[2.5rem] flex flex-col h-[700px]">
            <div class="p-8 border-b border-white/10 flex items-center gap-4">
                <div class="w-12 h-12 rounded-full bg-emerald-500 flex items-center justify-center text-xl shadow-lg shadow-emerald-500/20">
                    🤖
                </div>
                <div>
                    <h3 class="font-bold text-lg">Kamyuka AI Assistant</h3>
                    <p class="text-xs text-emerald-400 flex items-center gap-2">
                        <span class="w-2 h-2 bg-emerald-500 rounded-full animate-pulse"></span>
                        Online & Ready to help
                    </p>
                </div>
            </div>

            <div id="chat-box" class="flex-1 overflow-y-auto p-8 space-y-6">
                <!-- Messages -->
                <div class="flex gap-4">
                    <div class="w-10 h-10 rounded-xl bg-white/5 flex-shrink-0 flex items-center justify-center">☪</div>
                    <div class="bg-white/5 p-5 rounded-2xl rounded-tl-none max-w-[80%] border border-white/5">
                        Assalamu Alaikum! I am Kamyuka AI. You can ask me about Qur'anic verses, Hadiths, or general Islamic knowledge. How can I assist you in your journey today?
                    </div>
                </div>
            </div>

            <div class="p-6">
                <div class="relative flex items-center">
                    <input id="ai-input" type="text" placeholder="Type your message..." 
                           class="w-full bg-white/5 border border-white/10 rounded-2xl py-5 pl-6 pr-16 focus:outline-none focus:border-emerald-500"
                           onkeypress="if(event.key==='Enter') sendAI()">
                    <button onclick="sendAI()" class="absolute right-3 w-12 h-12 bg-emerald-500 rounded-xl flex items-center justify-center hover:bg-emerald-400 transition-colors">
                        <i class="fa-solid fa-paper-plane"></i>
                    </button>
                </div>
            </div>
        </div>
    </section>

  </main>

  <!-- QURAN MODAL -->
  <div id="verse-modal" class="hidden fixed inset-0 z-[100] flex items-center justify-center p-6">
    <div class="absolute inset-0 bg-black/90 backdrop-blur-sm" onclick="closeModal()"></div>
    <div class="glass-card max-w-2xl w-full p-10 rounded-[3rem] relative z-10">
      <div class="flex justify-between items-center mb-8">
        <span id="modal-num" class="text-emerald-400 font-bold text-xl">01</span>
        <button onclick="closeModal()" class="w-10 h-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-red-500/20 hover:text-red-400 transition-all">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <h2 id="modal-surah" class="text-4xl font-black mb-6"></h2>
      <div class="space-y-8">
        <p id="modal-arabic" class="arabic text-5xl leading-[1.8] text-right"></p>
        <div class="h-px bg-white/10 w-full"></div>
        <p id="modal-translation" class="text-slate-300 text-lg leading-relaxed italic"></p>
      </div>
    </div>
  </div>

  <script>
    // Enhanced Data
    const surahs = [
      {num:1, name:"Al-Fatiha", arabic:"الفاتحة", verses:7, type:"Meccan", text:"بِسْمِ اللّٰهِ الرَّحْمٰنِ الرَّحِيْمِ (١) اَلْحَمْدُ لِلّٰهِ رَبِّ الْعٰلَمِيْنَ (٢) الرَّحْمٰنِ الرَّحِيْمِ (٣) مٰلِكِ يَوْمِ الدِّيْنِ (٤)", trans:"In the name of Allah, the Entirely Merciful, the Especially Merciful. [All] praise is [due] to Allah, Lord of the worlds..."},
      {num:2, name:"Al-Baqarah", arabic:"البقرة", verses:286, type:"Medinan", text:"الٓمٓ (١) ذٰلِكَ الْكِتٰبُ لَا رَيْبَ ۛ فِيْهِ ۛ هُدًى لِّلْمُتَّقِيْنَ", trans:"Alif, Lam, Meem. This is the Book about which there is no doubt, a guidance for those conscious of Allah."},
      {num:18, name:"Al-Kahf", arabic:"الكهف", verses:110, type:"Meccan", text:"الْحَمْدُ لِلَّهِ الَّذِي أَنْزَلَ عَلَىٰ عَبْدِهِ الْكِتَابَ وَلَمْ يَجْعَلْ لَهُ عِوَجًا", trans:"[All] praise is [due] to Allah, who has sent down upon His Servant the Book and has not made therein any deviance."},
      {num:36, name:"Ya-Sin", arabic:"يس", verses:83, type:"Meccan", text:"يس (١) وَالْقُرْآنِ الْحَكِيمِ (٢) إِنَّكَ لَمِنَ الْمُرْسَلِينَ", trans:"Ya, Seen. By the wise Qur'an. Indeed you, [O Muhammad], are from among the messengers."},
      {num:55, name:"Ar-Rahman", arabic:"الرحمن", verses:78, type:"Meccan", text:"الرَّحْمَٰنُ (١) عَلَّمَ الْقُرْآنَ (٢) خَلَقَ الْإِنْسَانَ", trans:"The Most Merciful. Taught the Qur'an. Created man."},
      {num:112, name:"Al-Ikhlas", arabic:"الإخلاص", verses:4, type:"Meccan", text:"قُلْ هُوَ اللّٰهُ أَحَدٌ (١) اَللّٰهُ الصَّمَدُ (٢)", trans:"Say, 'He is Allah, [who is] One. Allah, the Eternal Refuge.'"}
    ];

    function showPage(pageId) {
      document.querySelectorAll('.page').forEach(p => p.classList.add('hidden'));
      document.getElementById(pageId + '-page').classList.remove('hidden');
      
      // Update Nav links
      document.querySelectorAll('.nav-link').forEach(link => {
        link.classList.remove('nav-active');
        if(link.innerText.toLowerCase() === pageId) link.classList.add('nav-active');
      });

      if(pageId === 'quran') renderSurahs();
    }

    function renderSurahs(data = surahs) {
      const container = document.getElementById('surah-list');
      container.innerHTML = data.map(s => `
        <div onclick="openVerse(${s.num})" class="glass-card p-8 rounded-[2rem] cursor-pointer group">
          <div class="flex justify-between items-start mb-6">
            <div class="w-12 h-12 rounded-xl bg-emerald-500/10 flex items-center justify-center text-emerald-400 font-bold border border-emerald-500/20">
              ${s.num}
            </div>
            <span class="px-3 py-1 rounded-lg bg-white/5 text-[10px] font-bold uppercase tracking-wider text-slate-400">${s.type}</span>
          </div>
          <h3 class="arabic text-3xl mb-2 group-hover:text-emerald-400 transition-colors">${s.arabic}</h3>
          <p class="font-bold text-xl">${s.name}</p>
          <p class="text-slate-500 text-sm">${s.verses} Verses</p>
        </div>
      `).join('');
    }

    function openVerse(num) {
      const s = surahs.find(x => x.num === num);
      document.getElementById('modal-num').innerText = String(s.num).padStart(2, '0');
      document.getElementById('modal-surah').innerText = s.name;
      document.getElementById('modal-arabic').innerText = s.text;
      document.getElementById('modal-translation').innerText = s.trans;
      document.getElementById('verse-modal').classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('verse-modal').classList.add('hidden');
    }

    function filterSurahs() {
      const q = document.getElementById('quran-search').value.toLowerCase();
      const filtered = surahs.filter(s => s.name.toLowerCase().includes(q) || s.arabic.includes(q));
      renderSurahs(filtered);
    }

    function sendAI() {
        const input = document.getElementById('ai-input');
        const box = document.getElementById('chat-box');
        if(!input.value.trim()) return;

        const userMsg = input.value;
        box.innerHTML += `
            <div class="flex justify-end">
                <div class="bg-emerald-500 p-5 rounded-2xl rounded-tr-none max-w-[80%] text-white shadow-lg shadow-emerald-500/20">
                    ${userMsg}
                </div>
            </div>
        `;
        input.value = '';
        box.scrollTop = box.scrollHeight;

        // Simulated Response
        setTimeout(() => {
            box.innerHTML += `
                <div class="flex gap-4">
                    <div class="w-10 h-10 rounded-xl bg-white/5 flex-shrink-0 flex items-center justify-center">☪</div>
                    <div class="bg-white/5 p-5 rounded-2xl rounded-tl-none max-w-[80%] border border-white/5">
                        SubhanAllah, that is an excellent question regarding <span class="text-emerald-400">"${userMsg}"</span>. Based on the teachings of the Prophet ﷺ and the Holy Qur'an, we should always seek knowledge with sincerity.
                    </div>
                </div>
            `;
            box.scrollTop = box.scrollHeight;
        }, 1000);
    }

    // Time Clock
    setInterval(() => {
        const now = new Date();
        document.getElementById('current-time').innerText = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    }, 1000);

    window.onload = () => showPage('home');
  </script>
</body>
</html>
