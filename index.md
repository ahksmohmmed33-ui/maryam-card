<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
  <title>إلى أجمل ما في حياتي • 2027</title>  
  
  <script src="https://cdn.tailwindcss.com"></script>  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Tajawal:wght@300;400;500;700&display=swap" rel="stylesheet">  
  
  <script>  
    tailwind.config = {  
      theme: {  
        extend: {  
          fontFamily: {  
            amiri: ['Amiri', 'serif'],  
            tajawal: ['Tajawal', 'sans-serif'],  
          },  
          colors: {  
            midnight: '#05070e',  
            gold: { light: '#f5e1b8', DEFAULT: '#d4af6a', dark: '#9e7a3c' },  
            rose: { soft: '#e6b8b0', glow: '#c98882' }  
          }  
        }  
      }  
    }  
  </script>  
  
  <style>  
    html, body {  
      margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden;  
      background: radial-gradient(ellipse at 50% 20%, #151b30 0%, #090c18 45%, #04050a 100%);  
      color: #f8f4ec; font-family: 'Tajawal', sans-serif; -webkit-tap-highlight-color: transparent;  
    }  
    .ambient-orb {  
      position: fixed; border-radius: 50%; filter: blur(80px);  
      pointer-events: none; z-index: 0; opacity: 0.35;  
      animation: floatOrb 14s ease-in-out infinite alternate;  
    }  
    @keyframes floatOrb {  
      0% { transform: translate(0, 0) scale(1); }  
      100% { transform: translate(20px, -25px) scale(1.1); }  
    }  
    .glass-card {  
      background: linear-gradient(145deg, rgba(255, 255, 255, 0.06) 0%, rgba(255, 255, 255, 0.02) 100%);  
      backdrop-filter: blur(22px); -webkit-backdrop-filter: blur(22px);  
      border: 1px solid rgba(212, 175, 106, 0.22);  
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 255, 255, 0.14);  
    }  
    .gold-text {  
      background: linear-gradient(110deg, #e5c384 0%, #fff2d6 40%, #c9a15d 70%, #f5e1b8 100%);  
      background-size: 200% auto; -webkit-background-clip: text; -webkit-text-fill-color: transparent;  
      animation: shimmer 6s linear infinite;  
    }  
    @keyframes shimmer { to { background-position: 200% center; } }  
    .open-btn {  
      background: linear-gradient(135deg, rgba(212, 175, 106, 0.22), rgba(201, 136, 130, 0.18));  
      border: 1px solid rgba(212, 175, 106, 0.5);  
      box-shadow: 0 0 28px rgba(212, 175, 106, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.25);  
      transition: all 0.4s cubic-bezier(0.22, 1, 0.36, 1);  
    }  
    .open-btn:hover { transform: translateY(-2px) scale(1.03); border-color: rgba(245, 225, 184, 0.85); }  
    .letter-line { opacity: 0; transform: translateY(16px); transition: opacity 1.1s ease, transform 1.1s cubic-bezier(0.22, 1, 0.36, 1); }  
    .letter-line.visible { opacity: 1; transform: translateY(0); }  
    .eq-bar { width: 3px; border-radius: 9999px; background: linear-gradient(to top, #c9a15d, #f8e9c9); height: 6px; }  
    .playing .eq-bar:nth-child(1) { animation: eq 0.9s ease-in-out infinite; }  
    .playing .eq-bar:nth-child(2) { animation: eq 0.6s ease-in-out infinite 0.15s; }  
    .playing .eq-bar:nth-child(3) { animation: eq 0.8s ease-in-out infinite 0.3s; }  
    .playing .eq-bar:nth-child(4) { animation: eq 0.7s ease-in-out infinite 0.1s; }  
    @keyframes eq { 0%, 100% { height: 5px; } 50% { height: 18px; } }  
    @keyframes softPulse { 0%, 100% { transform: scale(1); opacity: 0.85; } 50% { transform: scale(1.06); opacity: 1; } }  
    .soft-pulse { animation: softPulse 3.6s ease-in-out infinite; }  
    input[type="range"].volume-slider { -webkit-appearance: none; appearance: none; height: 3px; background: rgba(255, 255, 255, 0.2); border-radius: 9999px; outline: none; }  
    input[type="range"].volume-slider::-webkit-slider-thumb { -webkit-appearance: none; width: 11px; height: 11px; border-radius: 50%; background: #f5e1b8; cursor: pointer; }  
    #intro-screen { transition: opacity 1.1s ease, transform 1.1s ease, visibility 1.1s; }  
    #intro-screen.hidden-screen { opacity: 0; transform: scale(1.05); visibility: hidden; pointer-events: none; }  
    #main-card-screen { transition: opacity 1.2s ease 0.3s, transform 1.2s ease 0.3s; }  
    #main-card-screen.hidden-screen { opacity: 0; transform: translateY(20px) scale(0.98); pointer-events: none; }  
    .card-scroll::-webkit-scrollbar { width: 3px; }  
    .card-scroll::-webkit-scrollbar-thumb { background: rgba(212, 175, 106, 0.3); border-radius: 9999px; }  
    #toast-msg { transition: opacity 0.4s ease, transform 0.4s ease; }  
  </style>  
</head>  
<body class="relative flex items-center justify-center">  
  <div class="ambient-orb w-80 h-80 bg-gold/25 -top-24 -right-20"></div>  
  <div class="ambient-orb w-96 h-96 bg-rose-glow/20 -bottom-32 -left-24" style="animation-delay: -5s;"></div>  
  <canvas id="bg-canvas" class="fixed inset-0 w-full h-full pointer-events-none z-0"></canvas>  
  
  <section id="intro-screen" class="fixed inset-0 z-30 flex flex-col items-center justify-center px-6 text-center">  
    <div class="soft-pulse mb-7 relative flex items-center justify-center">  
      <div class="w-20 h-20 rounded-full border border-gold/40 flex items-center justify-center glass-card">  
        <svg class="w-8 h-8 text-gold-light" viewBox="0 0 24 24" fill="currentColor">  
          <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>  
        </svg>  
      </div>  
    </div>  
    <p class="text-gold/80 tracking-[0.25em] text-xs sm:text-sm uppercase mb-3">New Year • 2027</p>  
    <h1 class="font-amiri text-3xl sm:text-5xl font-bold gold-text leading-snug mb-4 max-w-md">إلى أجمل ما في حياتي.. 2027</h1>  
    <p class="text-white/60 text-sm sm:text-base font-light mb-10 max-w-xs leading-relaxed">رسالة كُتبت لكِ وحدكِ، مع لحن هادئ لبداية سنة جديدة تشبه قلبك.</p>  
    <button id="open-btn" type="button" class="open-btn px-9 py-3.5 rounded-full text-gold-light font-medium text-base sm:text-lg flex items-center gap-2.5 cursor-pointer">  
      <span>افتحي الرسالة</span><span>✨</span>  
    </button>  
  </section>  
  
  <main id="main-card-screen" class="hidden-screen relative z-20 w-full h-full flex flex-col items-center justify-center px-4 sm:px-6 pt-24 pb-8">  
    <div id="music-player" class="fixed top-4 left-1/2 -translate-x-1/2 z-40 w-[94%] max-w-2xl glass-card rounded-2xl sm:rounded-full px-3.5 sm:px-4 py-2.5 flex flex-wrap sm:flex-nowrap items-center justify-between gap-2.5 sm:gap-3">  
      <div class="flex items-center gap-2.5 min-w-0 flex-1">  
        <button id="play-pause-btn" type="button" aria-label="تشغيل أو إيقاف الموسيقى" class="w-9 h-9 rounded-full bg-gold/20 border border-gold/45 flex items-center justify-center text-gold-light hover:bg-gold/30 transition cursor-pointer shrink-0">  
          <svg id="icon-pause" class="w-4 h-4 hidden" viewBox="0 0 24 24" fill="currentColor"><path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/></svg>  
          <svg id="icon-play" class="w-4 h-4 ml-0.5" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>  
        </button>  
        <div class="flex items-center gap-2 min-w-0 flex-1">  
          <div id="eq-bars" class="flex items-end gap-[2.5px] h-5 shrink-0">  
            <span class="eq-bar"></span><span class="eq-bar"></span><span class="eq-bar"></span><span class="eq-bar"></span>  
          </div>  
          <div class="min-w-0 truncate text-right">  
            <p id="track-title" class="text-xs sm:text-sm text-gold-light font-medium truncate">قلب على الورقة نرسم — محمد عبد الجبار</p>  
            <p id="track-status" class="text-[10px] sm:text-[11px] text-white/55 truncate">جاهز لتشغيل song.mp3</p>  
          </div>  
        </div>  
      </div>  
  
      <div class="flex items-center justify-end gap-2 w-full sm:w-auto shrink-0 border-t border-white/10 pt-2 sm:border-t-0 sm:pt-0">  
        <div class="hidden md:flex items-center gap-1.5 shrink-0 ml-1">  
          <input id="volume-slider" type="range" min="0" max="1" step="0.02" value="0.65" class="volume-slider w-14">  
        </div>  
        <label for="audio-upload" class="px-3 py-1.5 rounded-full bg-gold/15 hover:bg-gold/25 border border-gold/40 text-gold-light text-[11px] sm:text-xs font-medium cursor-pointer shrink-0">  
          <span>رفع MP3</span>  
          <input id="audio-upload" type="file" accept="audio/*" class="hidden">  
        </label>  
        <a href="https://www.youtube.com/results?search_query=%D9%85%D8%AD%D9%85%D8%AF+%D8%B9%D8%A8%D8%AF+%D8%A7%D9%84%D8%AC%D8%A8%D8%A7%D8%B1+%D9%82%D9%84%D8%A8+%D8%B9%D9%84%D9%89+%D8%A7%D9%84%D9%88%D8%B1%D9%82%D8%A9+%D9%86%D8%B1%D8%B3%D9%85" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-full bg-red-600/20 hover:bg-red-600/35 border border-red-400/40 text-red-200 text-[11px] sm:text-xs font-medium shrink-0">  
          <span>يوتيوب</span>  
        </a>  
      </div>  
    </div>  
  
    <article class="glass-card rounded-3xl w-full max-w-xl max-h-[74vh] overflow-y-auto card-scroll px-6 sm:px-10 py-8 sm:py-11 text-center relative mt-2 sm:mt-0">  
      <div class="space-y-5 font-amiri text-xl sm:text-2xl leading-relaxed sm:leading-loose text-white/90">  
        <p class="letter-line">حبيبتي وبنيتي كل سنه تمر وانتي بخير يروحي</p>  
        <p class="letter-line">وان شاء الله كل السنين نبقى مع بعض والله لا يبعدنا عن بعض 🫂❤️</p>  
        <p class="letter-line">أتمنى لج سنه مليانه خير وفرح وسعاده يعيوني انتي</p>  
        <p class="letter-line">واتمنى لج النجاح وتوصلين للتريدينه يارب واشوفج ناجحه بكل شي 😔❤️</p>  
        <p class="letter-line">اريدج تعرفين اني احبج حب لا نهاية اله وبكل يوم حبي يزيد الج اضعاف 😔🤍</p>  
        <p class="letter-line text-gold-light/95">وب الأخير حبي حاب اعتذر الج اذا ضوجتج او زعلتج ب الايام الراحت وحاب اكلج كل سنه نحتفل سوا ❤️🫂</p>  
        <p class="letter-line font-bold gold-text text-2xl sm:text-3xl pt-2">احبج مريمتي</p>  
      </div>  
  
      <div class="my-7 flex items-center justify-center letter-line">  
        <span class="h-px w-20 bg-gradient-to-r from-transparent via-gold/40 to-transparent"></span>  
      </div>  
      <p class="font-amiri text-lg sm:text-xl text-gold-light/95 italic mb-8 letter-line">بكل الحب — معك في كل سنة قادمة 🤍</p>  
      <div class="flex items-center justify-center gap-3 letter-line">  
        <button id="heart-btn" type="button" class="open-btn px-7 py-2.5 rounded-full text-gold-light text-sm sm:text-base flex items-center gap-2 cursor-pointer">  
          <span>تمنّي أمنية</span><span>🤍</span>  
        </button>  
      </div>  
    </article>  
  
    <div id="toast-msg" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-40 px-5 py-2 rounded-full glass-card text-gold-light text-xs sm:text-sm opacity-0 translate-y-3 pointer-events-none whitespace-nowrap">  
      أمنيتك وصلت للنجوم ✨  
    </div>  
  </main>  
  
  <audio id="custom-audio" src="song.mp3" preload="auto" loop></audio>  
  
  <script>  
    const introScreen = document.getElementById('intro-screen');  
    const mainCardScreen = document.getElementById('main-card-screen');  
    const openBtn = document.getElementById('open-btn');  
    const playPauseBtn = document.getElementById('play-pause-btn');  
    const iconPlay = document.getElementById('icon-play');  
    const iconPause = document.getElementById('icon-pause');  
    const eqBars = document.getElementById('eq-bars');  
    const volumeSlider = document.getElementById('volume-slider');  
    const audioUpload = document.getElementById('audio-upload');  
    const customAudio = document.getElementById('custom-audio');  
    const trackTitle = document.getElementById('track-title');  
    const trackStatus = document.getElementById('track-status');  
    const heartBtn = document.getElementById('heart-btn');  
    const toastMsg = document.getElementById('toast-msg');  
    const canvas = document.getElementById('bg-canvas');  
    const ctx = canvas.getContext('2d');  
  
    let hearts = [];  
    let stars = [];  
  
    function resizeCanvas() {  
      canvas.width = window.innerWidth;  
      canvas.height = window.innerHeight;  
      if (!stars.length) {  
        stars = Array.from({ length: 65 }, () => ({  
          x: Math.random() * canvas.width,  
          y: Math.random() * canvas.height,  
          r: Math.random() * 1.6 + 0.4,  
          a: Math.random() * 0.7 + 0.2,  
          s: (Math.random() - 0.5) * 0.015  
        }));  
      }  
    }  
    window.addEventListener('resize', resizeCanvas);  
    resizeCanvas();  
  
    function triggerHeartsShower(count = 24) {  
      for (let i = 0; i < count; i++) {  
        hearts.push({  
          x: Math.random() * canvas.width,  
          y: canvas.height + 20,  
          size: Math.random() * 12 + 8,  
          vy: Math.random() * 2.2 + 1.2,  
          vx: (Math.random() - 0.5) * 1.2,  
          alpha: 1  
        });  
      }  
    }  
  
    function drawHeart(x, y, size, alpha) {  
      ctx.save();  
      ctx.translate(x, y);  
      ctx.globalAlpha = Math.max(0, alpha);  
      ctx.fillStyle = '#e5c384';  
      ctx.beginPath();  
      ctx.moveTo(0, size * 0.35);  
      ctx.bezierCurveTo(-size * 0.6, -size * 0.25, -size, size * 0.35, 0, size);  
      ctx.bezierCurveTo(size, size * 0.35, size * 0.6, -size * 0.25, 0, size * 0.35);  
      ctx.fill();  
      ctx.restore();  
    }  
  
    function animateBg() {  
      ctx.clearRect(0, 0, canvas.width, canvas.height);  
      for (const st of stars) {  
        st.a = Math.min(0.95, Math.max(0.15, st.a + st.s));  
        ctx.fillStyle = `rgba(245, 225, 184, ${st.a})`;  
        ctx.beginPath();  
        ctx.arc(st.x, st.y, st.r, 0, Math.PI * 2);  
        ctx.fill();  
      }  
      hearts = hearts.filter(h => h.alpha > 0.02);  
      for (const h of hearts) {  
        h.y -= h.vy;  
        h.x += h.vx;  
        h.alpha -= 0.006;  
        drawHeart(h.x, h.y, h.size, h.alpha);  
      }  
      requestAnimationFrame(animateBg);  
    }  
    animateBg();  
  
    function setAudioUI(playing, labelText) {  
      iconPlay.classList.toggle('hidden', playing);  
      iconPause.classList.toggle('hidden', !playing);  
      eqBars.classList.toggle('playing', playing);  
      if (labelText) trackStatus.textContent = labelText;  
    }  
  
    function showToast(text) {  
      toastMsg.textContent = text;  
      toastMsg.classList.remove('opacity-0', 'translate-y-3');  
      toastMsg.classList.add('opacity-100', 'translate-y-0');  
      clearTimeout(showToast._t);  
      showToast._t = setTimeout(() => {  
        toastMsg.classList.add('opacity-0', 'translate-y-3');  
        toastMsg.classList.remove('opacity-100', 'translate-y-0');  
      }, 2800);  
    }  
  
    function revealLetterLines() {  
      document.querySelectorAll('.letter-line').forEach((line, idx) => {  
        setTimeout(() => line.classList.add('visible'), 550 + idx * 450);  
      });  
    }  
  
    openBtn.addEventListener('click', () => {  
      introScreen.classList.add('hidden-screen');  
      mainCardScreen.classList.remove('hidden-screen');  
      customAudio.volume = parseFloat(volumeSlider.value);  
      customAudio.play().then(() => {  
        setAudioUI(true, 'يعمل الآن من song.mp3 🎶');  
      }).catch(() => {  
        setAudioUI(false, 'ارفعي ملف MP3 أو افتحيها عبر يوتيوب');  
      });  
      revealLetterLines();  
      triggerHeartsShower(24);  
    });  
  
    playPauseBtn.addEventListener('click', () => {  
      if (customAudio.paused) {  
        customAudio.play().then(() => setAudioUI(true, 'يعمل الآن 🎶')).catch(() => {  
          showToast('ارفعي ملف MP3 أو ضعي song.mp3 بجانب الصفحة');  
        });  
      } else {  
        customAudio.pause();  
        setAudioUI(false, 'متوقف مؤقتاً');  
      }  
    });  
  
    volumeSlider.addEventListener('input', (e) => {  
      customAudio.volume = parseFloat(e.target.value);  
    });  
  
    audioUpload.addEventListener('change', (e) => {  
      const file = e.target.files[0];  
      if (!file) return;  
      customAudio.src = URL.createObjectURL(file);  
      trackTitle.textContent = file.name.replace(/\.[^/.]+$/, '');  
      customAudio.play().then(() => {  
        setAudioUI(true, 'يعمل الآن من ملفك 🎶');  
        showToast('تم تشغيل الأغنية بنجاح 🎶');  
      });  
    });  
  
    const wishes = [  
      'أمنيتك وصلت للنجوم ✨',  
      'سنة 2027 كلها خير وفرح لكِ 🤍',  
      'يا رب تتحقق كل أحلامك خطوة بخطوة ✨'  
    ];  
    let wishIdx = 0;  
  
    heartBtn.addEventListener('click', () => {  
      triggerHeartsShower(42);  
      showToast(wishes[wishIdx % wishes.length]);  
      wishIdx++;  
    });  
  </script>  
</body>  
</html>  
