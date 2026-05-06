<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>مێشکچی - یاریەکانی مێشک</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            vazir: ['Vazirmatn', 'sans-serif'],
          },
          colors: {
            primary: '#0f172a',
            accent: '#f59e0b',
            accent2: '#06b6d4',
            accent3: '#8b5cf6',
            surface: '#1e293b',
            surface2: '#334155',
          }
        }
      }
    }
  </script>
  <style>
    * { font-family: 'Vazirmatn', sans-serif; }
    
    body {
      background: #0a0e1a;
      overflow-x: hidden;
    }
    
    /* Animated background */
    .bg-orb {
      position: fixed;
      border-radius: 50%;
      filter: blur(80px);
      opacity: 0.15;
      pointer-events: none;
      z-index: 0;
    }
    
    .orb-1 {
      width: 600px; height: 600px;
      background: #f59e0b;
      top: -200px; right: -200px;
      animation: float1 20s ease-in-out infinite;
    }
    
    .orb-2 {
      width: 500px; height: 500px;
      background: #06b6d4;
      bottom: -150px; left: -150px;
      animation: float2 25s ease-in-out infinite;
    }
    
    .orb-3 {
      width: 400px; height: 400px;
      background: #8b5cf6;
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      animation: float3 18s ease-in-out infinite;
    }
    
    @keyframes float1 {
      0%, 100% { transform: translate(0, 0); }
      50% { transform: translate(50px, 80px); }
    }
    
    @keyframes float2 {
      0%, 100% { transform: translate(0, 0); }
      50% { transform: translate(-60px, -40px); }
    }
    
    @keyframes float3 {
      0%, 100% { transform: translate(-50%, -50%) scale(1); }
      50% { transform: translate(-45%, -55%) scale(1.1); }
    }
    
    /* Card hover effects */
    .game-card {
      transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      position: relative;
      overflow: hidden;
    }
    
    .game-card::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, transparent 40%, rgba(255,255,255,0.03) 100%);
      pointer-events: none;
    }
    
    .game-card:hover {
      transform: translateY(-8px) scale(1.02);
      box-shadow: 0 25px 50px -12px rgba(245, 158, 11, 0.15);
    }
    
    .game-card .card-icon {
      transition: transform 0.5s ease;
    }
    
    .game-card:hover .card-icon {
      transform: rotate(10deg) scale(1.1);
    }
    
    /* Button styles */
    .btn-primary {
      background: linear-gradient(135deg, #f59e0b, #d97706);
      transition: all 0.3s ease;
      position: relative;
      overflow: hidden;
    }
    
    .btn-primary::after {
      content: '';
      position: absolute;
      top: 0; left: -100%;
      width: 100%; height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
      transition: left 0.5s ease;
    }
    
    .btn-primary:hover::after {
      left: 100%;
    }
    
    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 30px rgba(245, 158, 11, 0.3);
    }
    
    .btn-secondary {
      background: linear-gradient(135deg, #06b6d4, #0891b2);
      transition: all 0.3s ease;
    }
    
    .btn-secondary:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 30px rgba(6, 182, 212, 0.3);
    }
    
    /* Game area */
    .game-area {
      background: rgba(30, 41, 59, 0.6);
      backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.05);
    }
    
    /* Number tile */
    .num-tile {
      transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      cursor: pointer;
      user-select: none;
    }
    
    .num-tile:hover {
      transform: scale(1.05);
    }
    
    .num-tile:active {
      transform: scale(0.95);
    }
    
    /* Memory card */
    .mem-card {
      perspective: 1000px;
      cursor: pointer;
    }
    
    .mem-card-inner {
      transition: transform 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      transform-style: preserve-3d;
    }
    
    .mem-card.flipped .mem-card-inner {
      transform: rotateY(180deg);
    }
    
    .mem-card-front, .mem-card-back {
      backface-visibility: hidden;
      position: absolute;
      inset: 0;
    }
    
    .mem-card-back {
      transform: rotateY(180deg);
    }
    
    /* Tower disk */
    .tower-disk {
      transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      cursor: pointer;
    }
    
    .tower-disk:hover {
      filter: brightness(1.2);
    }
    
    /* Hangman letter */
    .hang-letter {
      transition: all 0.3s ease;
      cursor: pointer;
    }
    
    .hang-letter:hover:not(.used) {
      transform: scale(1.15);
      background: rgba(245, 158, 11, 0.2);
    }
    
    .hang-letter.used {
      opacity: 0.3;
      cursor: not-allowed;
      transform: scale(0.9);
    }
    
    /* Maze cell */
    .maze-cell {
      transition: all 0.2s ease;
    }
    
    .maze-cell.player {
      animation: pulse-player 1s ease-in-out infinite;
    }
    
    @keyframes pulse-player {
      0%, 100% { box-shadow: 0 0 5px #06b6d4, 0 0 10px #06b6d4; }
      50% { box-shadow: 0 0 15px #06b6d4, 0 0 25px #06b6d4; }
    }
    
    /* Slide puzzle tile */
    .slide-tile {
      transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      cursor: pointer;
    }
    
    .slide-tile:hover {
      transform: scale(1.03);
    }
    
    /* Confetti */
    .confetti {
      position: fixed;
      pointer-events: none;
      z-index: 9999;
      animation: confetti-fall 3s ease-out forwards;
    }
    
    @keyframes confetti-fall {
      0% { transform: translateY(-100px) rotate(0deg); opacity: 1; }
      100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
    }
    
    /* Progress bar */
    .progress-fill {
      transition: width 0.5s ease;
    }
    
    /* Timer */
    .timer-display {
      font-variant-numeric: tabular-nums;
    }
    
    /* Navbar glass */
    .nav-glass {
      background: rgba(15, 23, 42, 0.8);
      backdrop-filter: blur(20px);
      border-bottom: 1px solid rgba(255,255,255,0.05);
    }
    
    /* Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    
    ::-webkit-scrollbar-track {
      background: #0f172a;
    }
    
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 4px;
    }
    
    ::-webkit-scrollbar-thumb:hover {
      background: #475569;
    }
    
    /* Difficulty selector */
    .diff-btn {
      transition: all 0.3s ease;
    }
    
    .diff-btn.active {
      background: #f59e0b;
      color: #0f172a;
      box-shadow: 0 0 20px rgba(245, 158, 11, 0.3);
    }
    
    /* Trophy animation */
    @keyframes trophy-bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    
    .trophy-anim {
      animation: trophy-bounce 2s ease-in-out infinite;
    }
    
    /* Fade in animation */
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    .fade-in-up {
      animation: fadeInUp 0.6s ease forwards;
    }
    
    /* Shake animation for wrong moves */
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-8px); }
      75% { transform: translateX(8px); }
    }
    
    .shake {
      animation: shake 0.4s ease;
    }
    
    /* Glow text */
    .glow-text {
      text-shadow: 0 0 20px rgba(245, 158, 11, 0.3);
    }
    
    /* Pattern background */
    .pattern-bg {
      background-image: radial-gradient(circle at 1px 1px, rgba(255,255,255,0.03) 1px, transparent 0);
      background-size: 40px 40px;
    }
  </style>
</head>
<body class="text-white min-h-screen pattern-bg relative">

  <!-- Animated background orbs -->
  <div class="bg-orb orb-1"></div>
  <div class="bg-orb orb-2"></div>
  <div class="bg-orb orb-3"></div>

  <!-- Navigation -->
  <nav class="nav-glass fixed top-0 left-0 right-0 z-50 px-4 py-3">
    <div class="max-w-7xl mx-auto flex items-center justify-between">
      <div class="flex items-center gap-3 cursor-pointer" onclick="showHome()">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-500 to-orange-600 flex items-center justify-center text-lg font-bold">
          <i class="fas fa-brain"></i>
        </div>
        <div>
          <h1 class="text-xl font-bold tracking-tight">مێشکچی</h1>
          <p class="text-xs text-gray-400">یاریەکانی مێشک</p>
        </div>
      </div>
      <div class="flex items-center gap-4">
        <div class="hidden md:flex items-center gap-2 bg-surface/50 rounded-full px-4 py-2">
          <i class="fas fa-trophy text-amber-400 text-sm"></i>
          <span class="text-sm font-medium" id="total-score">0</span>
        </div>
        <button onclick="showHome()" class="w-10 h-10 rounded-xl bg-surface hover:bg-surface2 transition-colors flex items-center justify-center">
          <i class="fas fa-home"></i>
        </button>
      </div>
    </div>
  </nav>

  <!-- Main Content -->
  <main class="relative z-10 pt-24 pb-12 px-4">
    
    <!-- Home Page -->
    <div id="home-page" class="max-w-7xl mx-auto">
      
      <!-- Hero Section -->
      <section class="text-center mb-16 fade-in-up">
        <div class="inline-flex items-center gap-2 bg-amber-500/10 border border-amber-500/20 rounded-full px-5 py-2 mb-6">
          <i class="fas fa-star text-amber-400 text-sm"></i>
          <span class="text-amber-300 text-sm font-medium">6 یاری سەرنجڕاکێش</span>
        </div>
        <h2 class="text-4xl md:text-6xl font-black mb-4 glow-text leading-tight">
          مێشکت تاقی بکەرەوە<br>
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-400 via-orange-400 to-amber-500">بە یاری سادە بەڵام قورس</span>
        </h2>
        <p class="text-gray-400 text-lg max-w-2xl mx-auto mb-8 leading-relaxed">
          هەر یارییەک سادەیە بۆ فێربوون، بەڵام زۆر قورسە بۆ مامەڵەکردن. ئایا دەتوانیت هەموویان تەواو بکەیت؟
        </p>
        <div class="flex flex-wrap justify-center gap-4">
          <div class="flex items-center gap-2 bg-surface rounded-full px-5 py-2.5">
            <i class="fas fa-clock text-accent2"></i>
            <span class="text-sm text-gray-300">تایمەر</span>
          </div>
          <div class="flex items-center gap-2 bg-surface rounded-full px-5 py-2.5">
            <i class="fas fa-chart-line text-accent3"></i>
            <span class="text-sm text-gray-300">ئاستی قورسی</span>
          </div>
          <div class="flex items-center gap-2 bg-surface rounded-full px-5 py-2.5">
            <i class="fas fa-medal text-amber-400"></i>
            <span class="text-sm text-gray-300">خاڵدان</span>
          </div>
        </div>
      </section>

      <!-- Games Grid -->
      <section class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        
        <!-- Game 1: Number Puzzle -->
        <div class="game-card bg-surface rounded-2xl p-6 border border-white/5 cursor-pointer" onclick="startGame(1)">
          <div class="flex items-start justify-between mb-4">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-amber-500/20 to-orange-600/20 flex items-center justify-center card-icon">
              <i class="fas fa-th text-2xl text-amber-400"></i>
            </div>
            <span class="text-xs bg-amber-500/10 text-amber-300 px-3 py-1 rounded-full font-medium">یاری ١</span>
          </div>
          <h3 class="text-xl font-bold mb-2">پەڕدەی ژمارەکان</h3>
          <p class="text-gray-400 text-sm mb-4 leading-relaxed">ژمارەکان بە ڕیزبەندی دروست ڕێکبخە. سادەیە، بەڵام زۆر قورسە!</p>
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-1">
              <i class="fas fa-fire text-orange-400 text-xs"></i>
              <span class="text-xs text-gray-400">قورس</span>
            </div>
            <div class="w-8 h-8 rounded-full bg-amber-500/10 flex items-center justify-center">
              <i class="fas fa-arrow-left text-amber-400 text-sm"></i>
            </div>
          </div>
        </div>

        <!-- Game 2: Memory -->
        <div class="game-card bg-surface rounded-2xl p-6 border border-white/5 cursor-pointer" onclick="startGame(2)">
          <div class="flex items-start justify-between mb-4">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-accent2/20 to-cyan-600/20 flex items-center justify-center card-icon">
              <i class="fas fa-clone text-2xl text-accent2"></i>
            </div>
            <span class="text-xs bg-accent2/10 text-accent2 px-3 py-1 rounded-full font-medium">یاری ٢</span>
          </div>
          <h3 class="text-xl font-bold mb-2">بیرگەی وێنەکان</h3>
          <p class="text-gray-400 text-sm mb-4 leading-relaxed">وێنەکانی هاوشێوە بدۆزەرەوە. بیرگەت تاقی بکەرەوە!</p>
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-1">
              <i class="fas fa-brain text-accent2 text-xs"></i>
              <span class="text-xs text-gray-400">ناوەند</span>
            </div>
            <div class="w-8 h-8 rounded-full bg-accent2/10 flex items-center justify-center">
              <i class="fas fa-arrow-left text-accent2 text-sm"></i>
            </div>
          </div>
        </div>

        <!-- Game 3: Tower of Hanoi -->
        <div class="game-card bg-surface rounded-2xl p-6 border border-white/5 cursor-pointer" onclick="startGame(3)">
          <div class="flex items-start justify-between mb-4">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-accent3/20 to-violet-600/20 flex items-center justify-center card-icon">
              <i class="fas fa-layer-group text-2xl text-accent3"></i>
            </div>
            <span class="text-xs bg-accent3/10 text-accent3 px-3 py-1 rounded-full font-medium">یاری ٣</span>
          </div>
          <h3 class="text-xl font-bold mb-2">بورجی هانۆی</h3>
          <p class="text-gray-400 text-sm mb-4 leading-relaxed">هەموو دیسکەکان بگوازەرەوە بە کەمترین جوڵە. ماتماتیکی!</p>
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-1">
              <i class="fas fa-fire text-red-400 text-xs"></i>
              <span class="text-xs text-gray-400">زۆر قورس</span>
            </div>
            <div class="w-8 h-8 rounded-full bg-accent3/10 flex items-center justify-center">
              <i class="fas fa-arrow-left text-accent3 text-sm"></i>
            </div>
          </div>
        </div>

        <!-- Game 4: Reaction -->
        <div class="game-card bg-surface rounded-2xl p-6 border border-white/5 cursor-pointer" onclick="startGame(4)">
          <div class="flex items-start justify-between mb-4">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-emerald-500/20 to-green-600/20 flex items-center justify-center card-icon">
              <i class="fas fa-bolt text-2xl text-emerald-400"></i>
            </div>
            <span class="text-xs bg-emerald-500/10 text-emerald-300 px-3 py-1 rounded-full font-medium">یاری ٤</span>
          </div>
          <h3 class="text-xl font-bold mb-2">خێرایی وەرگرتن</h3>
          <p class="text-gray-400 text-sm mb-4 leading-relaxed">بە خێرایی کلیک بکە. کاتەکەت سنووردارە!</p>
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-1">
              <i class="fas fa-stopwatch text-emerald-400 text-xs"></i>
              <span class="text-xs text-gray-400">خێرا</span>
            </div>
            <div class="w-8 h-8 rounded-full bg-emerald-500/10 flex items-center justify-center">
              <i class="fas fa-arrow-left text-emerald-400 text-sm"></i>
            </div>
          </div>
        </div>

        <!-- Game 5: Hangman -->
        <div class="game-card bg-surface rounded-2xl p-6 border border-white/5 cursor-pointer" onclick="startGame(5)">
          <div class="flex items-start justify-between mb-4">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-rose-500/20 to-pink-600/20 flex items-center justify-center card-icon">
              <i class="fas fa-font text-2xl text-rose-400"></i>
            </div>
            <span class="text-xs bg-rose-500/10 text-rose-300 px-3 py-1 rounded-full font-medium">یاری ٥</span>
          </div>
          <h3 class="text-xl font-bold mb-2">وشەدان</h3>
          <p class="text-gray-400 text-sm mb-4 leading-relaxed">وشەی نهێنی بدۆزەرەوە پێش ئەوەی هەموو هەستیەکەت لەدەست بدەیت.</p>
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-1">
              <i class="fas fa-brain text-rose-400 text-xs"></i>
              <span class="text-xs text-gray-400">زمان</span>
            </div>
            <div class="w-8 h-8 rounded-full bg-rose-500/10 flex items-center justify-center">
              <i class="fas fa-arrow-left text-rose-400 text-sm"></i>
            </div>
          </div>
        </div>

        <!-- Game 6: Slide Puzzle -->
        <div class="game-card bg-surface rounded-2xl p-6 border border-white/5 cursor-pointer" onclick="startGame(6)">
          <div class="flex items-start justify-between mb-4">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-indigo-500/20 to-blue-600/20 flex items-center justify-center card-icon">
              <i class="fas fa-puzzle-piece text-2xl text-indigo-400"></i>
            </div>
            <span class="text-xs bg-indigo-500/10 text-indigo-300 px-3 py-1 rounded-full font-medium">یاری ٦</span>
          </div>
          <h3 class="text-xl font-bold mb-2">پەڕدەی جوڵاو</h3>
          <p class="text-gray-400 text-sm mb-4 leading-relaxed">وێنەکە ڕێکبخە بە جوڵاندنی پارچەکان. زۆر قورسە!</p>
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-1">
              <i class="fas fa-fire text-orange-400 text-xs"></i>
              <span class="text-xs text-gray-400">قورس</span>
            </div>
            <div class="w-8 h-8 rounded-full bg-indigo-500/10 flex items-center justify-center">
              <i class="fas fa-arrow-left text-indigo-400 text-sm"></i>
            </div>
          </div>
        </div>

      </section>

      <!-- Stats Section -->
      <section class="mt-16 bg-surface rounded-2xl p-8 border border-white/5">
        <h3 class="text-2xl font-bold mb-6 flex items-center gap-3">
          <i class="fas fa-chart-bar text-amber-400"></i>
          ئامارەکان
        </h3>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
          <div class="text-center p-4 bg-surface2/50 rounded-xl">
            <div class="text-3xl font-black text-amber-400 mb-1" id="stat-games">0</div>
            <div class="text-sm text-gray-400">یاری تەواوکراو</div>
          </div>
          <div class="text-center p-4 bg-surface2/50 rounded-xl">
            <div class="text-3xl font-black text-accent2 mb-1" id="stat-time">0</div>
            <div class="text-sm text-gray-400">خولەک کات</div>
          </div>
          <div class="text-center p-4 bg-surface2/50 rounded-xl">
            <div class="text-3xl font-black text-accent3 mb-1" id="stat-moves">0</div>
            <div class="text-sm text-gray-400">کۆی جوڵەکان</div>
          </div>
          <div class="text-center p-4 bg-surface2/50 rounded-xl">
            <div class="text-3xl font-black text-emerald-400 mb-1" id="stat-best">0</div>
            <div class="text-sm text-gray-400">باشترین خاڵ</div>
          </div>
        </div>
      </section>
    </div>

    <!-- Game Container -->
    <div id="game-container" class="max-w-4xl mx-auto hidden">
      <!-- Game header -->
      <div class="flex items-center justify-between mb-6">
        <button onclick="showHome()" class="flex items-center gap-2 text-gray-400 hover:text-white transition-colors">
          <i class="fas fa-arrow-right"></i>
          <span>گەڕانەوە</span>
        </button>
        <div class="flex items-center gap-4">
          <div class="bg-surface rounded-full px-4 py-2 flex items-center gap-2">
            <i class="fas fa-clock text-accent2"></i>
            <span class="timer-display font-mono font-bold" id="game-timer">00:00</span>
          </div>
          <div class="bg-surface rounded-full px-4 py-2 flex items-center gap-2">
            <i class="fas fa-star text-amber-400"></i>
            <span class="font-bold" id="game-score">0</span>
          </div>
        </div>
      </div>

      <!-- Game Title -->
      <div class="text-center mb-8">
        <h2 class="text-3xl font-black mb-2" id="game-title"></h2>
        <p class="text-gray-400" id="game-desc"></p>
      </div>

      <!-- Difficulty Selector -->
      <div class="flex justify-center gap-3 mb-8" id="difficulty-selector">
        <button class="diff-btn active px-5 py-2 rounded-full bg-surface border border-white/10 text-sm font-medium" onclick="setDifficulty('easy')">ئاسان</button>
        <button class="diff-btn px-5 py-2 rounded-full bg-surface border border-white/10 text-sm font-medium" onclick="setDifficulty('medium')">ناوەند</button>
        <button class="diff-btn px-5 py-2 rounded-full bg-surface border border-white/10 text-sm font-medium" onclick="setDifficulty('hard')">قورس</button>
      </div>

      <!-- Game Area -->
      <div class="game-area rounded-2xl p-6 md:p-8 min-h-[400px] flex flex-col items-center justify-center" id="game-board">
        <!-- Game content injected here -->
      </div>

      <!-- Game Controls -->
      <div class="flex justify-center gap-4 mt-6">
        <button onclick="restartGame()" class="btn-secondary px-6 py-3 rounded-xl font-bold text-sm flex items-center gap-2">
          <i class="fas fa-redo"></i>
          دووبارە کردنەوە
        </button>
        <button onclick="showHelp()" class="px-6 py-3 rounded-xl font-bold text-sm flex items-center gap-2 bg-surface hover:bg-surface2 transition-colors border border-white/10">
          <i class="fas fa-question-circle"></i>
          ڕێنمایی
        </button>
      </div>
    </div>

  </main>

  <!-- Help Modal -->
  <div id="help-modal" class="fixed inset-0 z-[100] hidden items-center justify-center p-4">
    <div class="absolute inset-0 bg-black/70 backdrop-blur-sm" onclick="hideHelp()"></div>
    <div class="relative bg-surface rounded-2xl p-8 max-w-md w-full border border-white/10 shadow-2xl">
      <button onclick="hideHelp()" class="absolute top-4 left-4 w-8 h-8 rounded-full bg-surface2 flex items-center justify-center hover:bg-white/10 transition-colors">
        <i class="fas fa-times"></i>
      </button>
      <div class="text-center mb-6">
        <div class="w-16 h-16 rounded-2xl bg-amber-500/10 flex items-center justify-center mx-auto mb-4">
          <i class="fas fa-lightbulb text-2xl text-amber-400"></i>
        </div>
        <h3 class="text-xl font-bold" id="help-title">ڕێنمایی</h3>
      </div>
      <p class="text-gray-300 leading-relaxed text-sm" id="help-text"></p>
    </div>
  </div>

  <!-- Win Modal -->
  <div id="win-modal" class="fixed inset-0 z-[100] hidden items-center justify-center p-4">
    <div class="absolute inset-0 bg-black/80 backdrop-blur-sm"></div>
    <div class="relative bg-surface rounded-2xl p-8 max-w-md w-full border border-amber-500/20 shadow-2xl text-center">
      <div class="trophy-anim mb-4">
        <i class="fas fa-trophy text-6xl text-amber-400"></i>
      </div>
      <h3 class="text-2xl font-black mb-2">بەرزڕاگرتن!</h3>
      <p class="text-gray-400 mb-6">تۆ یارییەکەت بە سەرکەوتوویی تەواو کرد!</p>
      <div class="grid grid-cols-2 gap-4 mb-6">
        <div class="bg-surface2/50 rounded-xl p-4">
          <div class="text-2xl font-black text-amber-400" id="win-score">0</div>
          <div class="text-xs text-gray-400">خاڵ</div>
        </div>
        <div class="bg-surface2/50 rounded-xl p-4">
          <div class="text-2xl font-black text-accent2" id="win-time">00:00</div>
          <div class="text-xs text-gray-400">کات</div>
        </div>
      </div>
      <div class="flex gap-3">
        <button onclick="restartGame()" class="flex-1 btn-primary py-3 rounded-xl font-bold text-sm">دووبارە</button>
        <button onclick="showHome()" class="flex-1 bg-surface hover:bg-surface2 py-3 rounded-xl font-bold text-sm border border-white/10 transition-colors">گەڕانەوە</button>
      </div>
    </div>
  </div>

  <script>
    // ==================== GLOBAL STATE ====================
    let currentGame = 0;
    let currentDifficulty = 'easy';
    let gameTimer = null;
    let gameSeconds = 0;
    let gameScore = 0;
    let totalScore = 0;
    let gamesCompleted = 0;
    let totalMoves = 0;
    let totalTime = 0;
    let bestScore = 0;

    // Game states
    let numPuzzleState = [];
    let memoryCards = [];
    let memoryFlipped = [];
    let memoryMatched = 0;
    let hanoiTowers = [[], [], []];
    let hanoiSelected = -1;
    let hanoiMoves = 0;
    let reactionScore = 0;
    let reactionActive = false;
    let reactionTimeout = null;
    let hangmanWord = '';
    let hangmanGuessed = [];
    let hangmanWrong = 0;
    let slidePuzzleState = [];
    let slideEmptyPos = 0;

    const games = {
      1: {
        title: 'پەڕدەی ژمارەکان',
        desc: 'ژمارەکان بە ڕیزبەندی دروست ڕێکبخە',
        help: 'کلیک لەسەر ژمارەکان بکە بۆ جوڵاندنیان. تەنها ژمارەیەک دەتوانێت بجوڵێت بۆ شوێنی بەتاڵ. ئامانج ڕێکخستنی ژمارەکان لە ١ بۆ کۆتاییە.',
        colors: ['#f59e0b', '#d97706']
      },
      2: {
        title: 'بیرگەی وێنەکان',
        desc: 'وێنەکانی هاوشێوە بدۆزەرەوە',
        help: 'کلیک لەسەر کارتاکان بکە بۆ هەڵگەڕاندنیان. دوو کارتی هاوشێوە بدۆزەرەوە. هەوڵبدا بە کەمترین هەوڵ هەموویان بدۆزیتەوە.',
        colors: ['#06b6d4', '#0891b2']
      },
      3: {
        title: 'بورجی هانۆی',
        desc: 'هەموو دیسکەکان بگوازەرەوە',
        help: 'کلیک لەسەر بورجێک بکە بۆ هەڵبژاردنی دیسکەی سەرەوە، پاشان کلیک لەسەر بورجێکی تر بکە بۆ دانانی. دیسکی گەورەتر ناتوانێت لەسەر دیسکی بچووکتربێت.',
        colors: ['#8b5cf6', '#7c3aed']
      },
      4: {
        title: 'خێرایی وەرگرتن',
        desc: 'بە خێرایی کلیک بکە',
        help: 'کاتێک ڕەنگی سەوز دەردەکەوێت، بە خێرایی کلیک بکە. چەندین جار ئەمە دووبارە بکەرەوە. خێراترین کات خاڵی زۆرت دەداتێ!',
        colors: ['#10b981', '#059669']
      },
      5: {
        title: 'وشەدان',
        desc: 'وشەی نهێنی بدۆزەرەوە',
        help: 'پیتەکان هەڵبژێرە بۆ دۆزینەوەی وشەی نهێنی. هەر هەڵەیەک وێنەیەک زیاد دەکات. ٦ هەڵە هەیە پێش ئەوەی ببازیت.',
        colors: ['#f43f5e', '#e11d48']
      },
      6: {
        title: 'پەڕدەی جوڵاو',
        desc: 'وێنەکە ڕێکبخە',
        help: 'کلیک لەسەر پارچەکان بکە بۆ جوڵاندنیان بۆ شوێنی بەتاڵ. ئامانج ڕێکخستنی ژمارەکان لە ١ بۆ ١٥ە.',
        colors: ['#6366f1', '#4f46e5']
      }
    };

    const difficultySettings = {
      easy: { pairs: 6, disks: 3, grid: 3, words: 'easy' },
      medium: { pairs: 8, disks: 4, grid: 4, words: 'medium' },
      hard: { pairs: 12, disks: 5, grid: 5, words: 'hard' }
    };

    const hangmanWords = {
      easy: ['کوردی', 'هەولێر', 'سلێمانی', 'دهۆک', 'کەرکووک', 'زەوی', 'ئاسمان', 'ئاو', 'ئاگر', 'باخ'],
      medium: ['مێشک', 'یاری', 'کۆمپیوتەر', 'مۆبایل', 'کتێب', 'قەڵەم', 'مەزن', 'بچووک', 'خۆش', 'قورس'],
      hard: ['پڕۆگرامساز', 'ئەندازیار', 'پزیشک', 'مامۆستا', 'فەرمانبەر', 'کارگێڕ', 'توێژەر', 'نووسەر', 'هونەرمەند', 'مۆسیقا']
    };

    // ==================== NAVIGATION ====================
    function showHome() {
      document.getElementById('home-page').classList.remove('hidden');
      document.getElementById('game-container').classList.add('hidden');
      stopTimer();
      updateStats();
    }

    function startGame(gameId) {
      currentGame = gameId;
      gameSeconds = 0;
      gameScore = 0;
      document.getElementById('home-page').classList.add('hidden');
      document.getElementById('game-container').classList.remove('hidden');
      document.getElementById('game-title').textContent = games[gameId].title;
      document.getElementById('game-desc').textContent = games[gameId].desc;
      document.getElementById('game-score').textContent = '0';
      document.getElementById('game-timer').textContent = '00:00';
      
      // Reset difficulty buttons
      document.querySelectorAll('.diff-btn').forEach(btn => btn.classList.remove('active'));
      document.querySelector('.diff-btn').classList.add('active');
      currentDifficulty = 'easy';
      
      initGame();
      startTimer();
    }

    function setDifficulty(diff) {
      currentDifficulty = diff;
      document.querySelectorAll('.diff-btn').forEach(btn => btn.classList.remove('active'));
      event.target.classList.add('active');
      initGame();
    }

    function restartGame() {
      gameSeconds = 0;
      gameScore = 0;
      document.getElementById('game-score').textContent = '0';
      document.getElementById('game-timer').textContent = '00:00';
      initGame();
      startTimer();
    }

    function showHelp() {
      document.getElementById('help-title').textContent = games[currentGame].title + ' - ڕێنمایی';
      document.getElementById('help-text').textContent = games[currentGame].help;
      document.getElementById('help-modal').classList.remove('hidden');
      document.getElementById('help-modal').classList.add('flex');
    }

    function hideHelp() {
      document.getElementById('help-modal').classList.add('hidden');
      document.getElementById('help-modal').classList.remove('flex');
    }

    // ==================== TIMER & SCORE ====================
    function startTimer() {
      stopTimer();
      gameTimer = setInterval(() => {
        gameSeconds++;
        const mins = Math.floor(gameSeconds / 60).toString().padStart(2, '0');
        const secs = (gameSeconds % 60).toString().padStart(2, '0');
        document.getElementById('game-timer').textContent = `${mins}:${secs}`;
      }, 1000);
    }

    function stopTimer() {
      if (gameTimer) {
        clearInterval(gameTimer);
        gameTimer = null;
      }
      if (reactionTimeout) {
        clearTimeout(reactionTimeout);
        reactionTimeout = null;
      }
    }

    function addScore(points) {
      gameScore += points;
      document.getElementById('game-score').textContent = gameScore;
    }

    function showWin() {
      stopTimer();
      gamesCompleted++;
      totalScore += gameScore;
      totalTime += gameSeconds;
      if (gameScore > bestScore) bestScore = gameScore;
      
      document.getElementById('win-score').textContent = gameScore;
      const mins = Math.floor(gameSeconds / 60).toString().padStart(2, '0');
      const secs = (gameSeconds % 60).toString().padStart(2, '0');
      document.getElementById('win-time').textContent = `${mins}:${secs}`;
      
      document.getElementById('win-modal').classList.remove('hidden');
      document.getElementById('win-modal').classList.add('flex');
      
      createConfetti();
      updateStats();
    }

    function hideWin() {
      document.getElementById('win-modal').classList.add('hidden');
      document.getElementById('win-modal').classList.remove('flex');
    }

    function updateStats() {
      document.getElementById('total-score').textContent = totalScore;
      document.getElementById('stat-games').textContent = gamesCompleted;
      document.getElementById('stat-time').textContent = Math.floor(totalTime / 60);
      document.getElementById('stat-moves').textContent = totalMoves;
      document.getElementById('stat-best').textContent = bestScore;
    }

    function createConfetti() {
      const colors = ['#f59e0b', '#06b6d4', '#8b5cf6', '#10b981', '#f43f5e', '#6366f1'];
      for (let i = 0; i < 50; i++) {
        const confetti = document.createElement('div');
        confetti.className = 'confetti';
        confetti.style.left = Math.random() * 100 + 'vw';
        confetti.style.width = (Math.random() * 10 + 5) + 'px';
        confetti.style.height = (Math.random() * 10 + 5) + 'px';
        confetti.style.background = colors[Math.floor(Math.random() * colors.length)];
        confetti.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
        confetti.style.animationDelay = Math.random() * 2 + 's';
        confetti.style.animationDuration = (Math.random() * 2 + 2) + 's';
        document.body.appendChild(confetti);
        setTimeout(() => confetti.remove(), 4000);
      }
    }

    // ==================== GAME INITIALIZATION ====================
    function initGame() {
      const board = document.getElementById('game-board');
      board.innerHTML = '';
      
      switch(currentGame) {
        case 1: initNumberPuzzle(); break;
        case 2: initMemory(); break;
        case 3: initHanoi(); break;
        case 4: initReaction(); break;
        case 5: initHangman(); break;
        case 6: initSlidePuzzle(); break;
      }
    }

    // ==================== GAME 1: NUMBER PUZZLE ====================
    function initNumberPuzzle() {
      const board = document.getElementById('game-board');
      const grid = difficultySettings[currentDifficulty].grid;
      const size = grid * grid;
      numPuzzleState = [];
      
      // Create solved state
      for (let i = 1; i < size; i++) numPuzzleState.push(i);
      numPuzzleState.push(0); // 0 = empty
      
      // Shuffle (ensure solvable)
      for (let i = 0; i < size * 10; i++) {
        const emptyIdx = numPuzzleState.indexOf(0);
        const neighbors = getNeighbors(emptyIdx, grid);
        const randomNeighbor = neighbors[Math.floor(Math.random() * neighbors.length)];
        [numPuzzleState[emptyIdx], numPuzzleState[randomNeighbor]] = [numPuzzleState[randomNeighbor], numPuzzleState[emptyIdx]];
      }
      
      renderNumberPuzzle(grid);
    }

    function getNeighbors(idx, grid) {
      const neighbors = [];
      const row = Math.floor(idx / grid);
      const col = idx % grid;
      if (row > 0) neighbors.push(idx - grid);
      if (row < grid - 1) neighbors.push(idx + grid);
      if (col > 0) neighbors.push(idx - 1);
      if (col < grid - 1) neighbors.push(idx + 1);
      return neighbors;
    }

    function renderNumberPuzzle(grid) {
      const board = document.getElementById('game-board');
      board.innerHTML = '';
      const container = document.createElement('div');
      container.className = `grid gap-2`;
      container.style.gridTemplateColumns = `repeat(${grid}, 1fr)`;
      container.style.maxWidth = `${grid * 80 + (grid - 1) * 8}px`;
      
      numPuzzleState.forEach((num, idx) => {
        const tile = document.createElement('div');
        if (num === 0) {
          tile.className = 'w-16 h-16 md:w-20 md:h-20 rounded-xl bg-transparent';
        } else {
          tile.className = 'num-tile w-16 h-16 md:w-20 md:h-20 rounded-xl flex items-center justify-center text-2xl font-black text-white shadow-lg';
          tile.style.background = `linear-gradient(135deg, ${games[1].colors[0]}, ${games[1].colors[1]})`;
          tile.textContent = num;
          tile.onclick = () => moveNumberTile(idx, grid);
        }
        container.appendChild(tile);
      });
      
      board.appendChild(container);
    }

    function moveNumberTile(idx, grid) {
      const emptyIdx = numPuzzleState.indexOf(0);
      const neighbors = getNeighbors(emptyIdx, grid);
      
      if (neighbors.includes(idx)) {
        [numPuzzleState[emptyIdx], numPuzzleState[idx]] = [numPuzzleState[idx], numPuzzleState[emptyIdx]];
        totalMoves++;
        renderNumberPuzzle(grid);
        checkNumberPuzzleWin(grid);
      } else {
        // Shake animation for invalid move
        const board = document.getElementById('game-board');
        board.classList.add('shake');
        setTimeout(() => board.classList.remove('shake'), 400);
      }
    }

    function checkNumberPuzzleWin(grid) {
      const size = grid * grid;
      let won = true;
      for (let i = 0; i < size - 1; i++) {
        if (numPuzzleState[i] !== i + 1) { won = false; break; }
      }
      if (won && numPuzzleState[size - 1] === 0) {
        const baseScore = currentDifficulty === 'easy' ? 100 : currentDifficulty === 'medium' ? 200 : 400;
        const timeBonus = Math.max(0, 300 - gameSeconds);
        addScore(baseScore + timeBonus);
        setTimeout(showWin, 300);
      }
    }

    // ==================== GAME 2: MEMORY ====================
    function initMemory() {
      const board = document.getElementById('game-board');
      const pairs = difficultySettings[currentDifficulty].pairs;
      const icons = ['🎯', '🎨', '🎭', '🎪', '🎬', '🎮', '🎲', '🎸', '🎺', '🎻', '🎹', '🎤', '🎧', '🎼', '🎵', '🎶'];
      const selectedIcons = icons.slice(0, pairs);
      memoryCards = [...selectedIcons, ...selectedIcons];
      
      // Shuffle
      for (let i = memoryCards.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [memoryCards[i], memoryCards[j]] = [memoryCards[j], memoryCards[i]];
      }
      
      memoryFlipped = [];
      memoryMatched = 0;
      renderMemory();
    }

    function renderMemory() {
      const board = document.getElementById('game-board');
      board.innerHTML = '';
      const cols = currentDifficulty === 'easy' ? 3 : currentDifficulty === 'medium' ? 4 : 4;
      const container = document.createElement('div');
      container.className = 'grid gap-3';
      container.style.gridTemplateColumns = `repeat(${cols}, 1fr)`;
      
      memoryCards.forEach((card, idx) => {
        const cardEl = document.createElement('div');
        cardEl.className = 'mem-card w-16 h-16 md:w-20 md:h-20';
        cardEl.innerHTML = `
          <div class="mem-card-inner w-full h-full relative">
            <div class="mem-card-front w-full h-full rounded-xl bg-gradient-to-br from-accent2/30 to-cyan-600/30 flex items-center justify-center border border-accent2/20">
              <i class="fas fa-question text-accent2 text-xl"></i>
            </div>
            <div class="mem-card-back w-full h-full rounded-xl bg-gradient-to-br from-accent2 to-cyan-600 flex items-center justify-center text-3xl shadow-lg">
              ${card}
            </div>
          </div>
        `;
        cardEl.onclick = () => flipMemoryCard(idx, cardEl);
        container.appendChild(cardEl);
      });
      
      board.appendChild(container);
    }

    function flipMemoryCard(idx, cardEl) {
      if (memoryFlipped.length >= 2) return;
      if (cardEl.classList.contains('flipped')) return;
      if (cardEl.dataset.matched === 'true') return;
      
      cardEl.classList.add('flipped');
      memoryFlipped.push({ idx, card: memoryCards[idx], el: cardEl });
      totalMoves++;
      
      if (memoryFlipped.length === 2) {
        setTimeout(() => checkMemoryMatch(), 600);
      }
    }

    function checkMemoryMatch() {
      const [first, second] = memoryFlipped;
      
      if (first.card === second.card) {
        first.el.dataset.matched = 'true';
        second.el.dataset.matched = 'true';
        memoryMatched += 2;
        addScore(currentDifficulty === 'easy' ? 20 : currentDifficulty === 'medium' ? 15 : 10);
        
        if (memoryMatched === memoryCards.length) {
          const timeBonus = Math.max(0, 200 - gameSeconds);
          addScore(timeBonus);
          setTimeout(showWin, 500);
        }
      } else {
        setTimeout(() => {
          first.el.classList.remove('flipped');
          second.el.classList.remove('flipped');
        }, 400);
      }
      
      memoryFlipped = [];
    }

    // ==================== GAME 3: TOWER OF HANOI ====================
    function initHanoi() {
      const board = document.getElementById('game-board');
      const numDisks = difficultySettings[currentDifficulty].disks;
      hanoiTowers = [[], [], []];
      hanoiSelected = -1;
      hanoiMoves = 0;
      
      // Initialize first tower
      for (let i = numDisks; i >= 1; i--) {
        hanoiTowers[0].push(i);
      }
      
      renderHanoi();
    }

    function renderHanoi() {
      const board = document.getElementById('game-board');
      board.innerHTML = '';
      
      const container = document.createElement('div');
      container.className = 'flex justify-center gap-4 md:gap-8 w-full max-w-lg';
      
      hanoiTowers.forEach((tower, towerIdx) => {
        const towerEl = document.createElement('div');
        towerEl.className = `flex flex-col items-center justify-end min-h-[250px] md:min-h-[300px] flex-1 cursor-pointer rounded-xl p-2 transition-colors ${hanoiSelected === towerIdx ? 'bg-accent3/10 border border-accent3/30' : 'bg-surface2/30 border border-white/5'}`;
        towerEl.onclick = () => handleHanoiClick(towerIdx);
        
        // Tower base
        const base = document.createElement('div');
        base.className = 'w-full h-2 bg-accent3/40 rounded-full mb-1';
        towerEl.appendChild(base);
        
        // Tower pole
        const pole = document.createElement('div');
        pole.className = 'w-1 h-40 md:h-48 bg-accent3/20 rounded-full absolute';
        pole.style.position = 'relative';
        
        // Disks container
        const disksContainer = document.createElement('div');
        disksContainer.className = 'flex flex-col-reverse items-center gap-1 w-full';
        
        tower.forEach((diskSize, diskIdx) => {
          const disk = document.createElement('div');
          const maxWidth = 100;
          const minWidth = 30;
          const width = minWidth + (diskSize / 5) * (maxWidth - minWidth);
          disk.className = 'tower-disk h-6 md:h-8 rounded-lg shadow-md flex items-center justify-center text-xs font-bold text-white';
          disk.style.width = `${width}%`;
          disk.style.maxWidth = `${width}px`;
          disk.style.background = `linear-gradient(135deg, hsl(${260 + diskSize * 20}, 70%, 50%), hsl(${260 + diskSize * 20}, 70%, 40%))`;
          disk.textContent = diskSize;
          disksContainer.appendChild(disk);
        });
        
        towerEl.appendChild(disksContainer);
        container.appendChild(towerEl);
      });
      
      // Moves counter
      const movesInfo = document.createElement('div');
      movesInfo.className = 'text-center mt-4 text-gray-400 text-sm';
      movesInfo.innerHTML = `جوڵەکان: <span class="text-accent3 font-bold">${hanoiMoves}</span>`;
      
      board.appendChild(container);
      board.appendChild(movesInfo);
    }

    function handleHanoiClick(towerIdx) {
      if (hanoiSelected === -1) {
        if (hanoiTowers[towerIdx].length > 0) {
          hanoiSelected = towerIdx;
          renderHanoi();
        }
      } else {
        if (hanoiSelected === towerIdx) {
          hanoiSelected = -1;
          renderHanoi();
          return;
        }
        
        const fromTower = hanoiTowers[hanoiSelected];
        const toTower = hanoiTowers[towerIdx];
        const disk = fromTower[fromTower.length - 1];
        
        if (toTower.length === 0 || disk < toTower[toTower.length - 1]) {
          toTower.push(fromTower.pop());
          hanoiMoves++;
          totalMoves++;
          hanoiSelected = -1;
          renderHanoi();
          checkHanoiWin();
        } else {
          // Invalid move - shake
          hanoiSelected = -1;
          renderHanoi();
          const board = document.getElementById('game-board');
          board.classList.add('shake');
          setTimeout(() => board.classList.remove('shake'), 400);
        }
      }
    }

    function checkHanoiWin() {
      const numDisks = difficultySettings[currentDifficulty].disks;
      if (hanoiTowers[2].length === numDisks) {
        const minMoves = Math.pow(2, numDisks) - 1;
        const efficiency = Math.max(0, 1 - (hanoiMoves - minMoves) / minMoves);
        const baseScore = currentDifficulty === 'easy' ? 300 : currentDifficulty === 'medium' ? 500 : 800;
        addScore(Math.floor(baseScore * efficiency) + 100);
        setTimeout(showWin, 300);
      }
    }

    // ==================== GAME 4: REACTION ====================
    function initReaction() {
      const board = document.getElementById('game-board');
      reactionScore = 0;
      reactionActive = false;
      
      board.innerHTML = `
        <div class="text-center">
          <div class="text-6xl font-black mb-4 text-gray-500" id="reaction-status">ئامادە بە؟</div>
          <div class="text-xl text-gray-400 mb-8" id="reaction-sub">کلیک بکە بۆ دەستپێکردن</div>
          <button id="reaction-btn" class="w-48 h-48 rounded-full bg-gradient-to-br from-emerald-500 to-green-600 flex items-center justify-center text-4xl shadow-2xl transition-all duration-200 hover:scale-105 active:scale-95">
            <i class="fas fa-hand-pointer"></i>
          </button>
          <div class="mt-8 text-2xl font-bold text-emerald-400">خاڵ: <span id="reaction-score">0</span></div>
        </div>
      `;
      
      document.getElementById('reaction-btn').onclick = handleReactionClick;
    }

    function handleReactionClick() {
      const btn = document.getElementById('reaction-btn');
      const status = document.getElementById('reaction-status');
      const sub = document.getElementById('reaction-sub');
      
      if (!reactionActive) {
        // Start round
        reactionActive = true;
        btn.style.background = 'linear-gradient(135deg, #ef4444, #dc2626)';
        status.textContent = 'چاوەڕێ بکە...';
        sub.textContent = 'کاتێک سەوز بوو، خێرا کلیک بکە!';
        
        const delay = Math.random() * 3000 + 1500;
        reactionTimeout = setTimeout(() => {
          btn.style.background = 'linear-gradient(135deg, #10b981, #059669)';
          status.textContent = 'ئێستا!';
          sub.textContent = 'خێرا کلیک بکە!';
          reactionStartTime = Date.now();
        }, delay);
      } else {
        // Check if green
        const btnStyle = window.getComputedStyle(btn);
        if (btn.style.background.includes('10b981') || btn.style.background.includes('emerald')) {
          const reactionTime = Date.now() - reactionStartTime;
          let points = 0;
          if (reactionTime < 300) points = 50;
          else if (reactionTime < 500) points = 30;
          else if (reactionTime < 800) points = 20;
          else points = 10;
          
          reactionScore += points;
          addScore(points);
          document.getElementById('reaction-score').textContent = reactionScore;
          
          status.textContent = `${reactionTime}ms`;
          sub.textContent = `+${points} خاڵ`;
          
          if (reactionScore >= 200) {
            addScore(100);
            setTimeout(showWin, 500);
            return;
          }
        } else {
          status.textContent = 'زۆر خێرا بووی!';
          sub.textContent = 'چاوەڕێی سەوز بوون بکە';
        }
        
        // Reset for next round
        reactionActive = false;
        setTimeout(() => {
          btn.style.background = 'linear-gradient(135deg, #10b981, #059669)';
          status.textContent = 'ئامادە بە؟';
          sub.textContent = 'کلیک بکە بۆ دەستپێکردن';
        }, 1000);
      }
    }

    // ==================== GAME 5: HANGMAN ====================
    function initHangman() {
      const words = hangmanWords[difficultySettings[currentDifficulty].words];
      hangmanWord = words[Math.floor(Math.random() * words.length)];
      hangmanGuessed = [];
      hangmanWrong = 0;
      renderHangman();
    }

    function renderHangman() {
      const board = document.getElementById('game-board');
      
      // Word display
      let wordDisplay = '';
      for (const char of hangmanWord) {
        if (hangmanGuessed.includes(char)) {
          wordDisplay += char + ' ';
        } else {
          wordDisplay += '_ ';
        }
      }
      
      // Kurdish alphabet
      const alphabet = 'ئابتجحخدرزسشصضطظعغفقلمنهویچپژکگۆەوھ';
      
      board.innerHTML = `
        <div class="text-center w-full max-w-lg">
          <!-- Hangman figure -->
          <div class="mb-6 flex justify-center">
            <svg width="150" height="180" viewBox="0 0 150 180">
              <!-- Gallows -->
              <line x1="20" y1="170" x2="100" y2="170" stroke="#475569" stroke-width="3"/>
              <line x1="60" y1="170" x2="60" y2="20" stroke="#475569" stroke-width="3"/>
              <line x1="60" y1="20" x2="110" y2="20" stroke="#475569" stroke-width="3"/>
              <line x1="110" y1="20" x2="110" y2="40" stroke="#475569" stroke-width="3"/>
              ${hangmanWrong >= 1 ? '<circle cx="110" cy="55" r="15" stroke="#f43f5e" stroke-width="3" fill="none"/>' : ''}
              ${hangmanWrong >= 2 ? '<line x1="110" y1="70" x2="110" y2="120" stroke="#f43f5e" stroke-width="3"/>' : ''}
              ${hangmanWrong >= 3 ? '<line x1="110" y1="80" x2="90" y2="100" stroke="#f43f5e" stroke-width="3"/>' : ''}
              ${hangmanWrong >= 4 ? '<line x1="110" y1="80" x2="130" y2="100" stroke="#f43f5e" stroke-width="3"/>' : ''}
              ${hangmanWrong >= 5 ? '<line x1="110" y1="120" x2="90" y2="150" stroke="#f43f5e" stroke-width="3"/>' : ''}
              ${hangmanWrong >= 6 ? '<line x1="110" y1="120" x2="130" y2="150" stroke="#f43f5e" stroke-width="3"/>' : ''}
            </svg>
          </div>
          
          <!-- Word -->
          <div class="text-3xl md:text-4xl font-black tracking-widest mb-6 text-rose-300" style="direction: rtl;">
            ${wordDisplay.trim()}
          </div>
          
          <!-- Wrong guesses -->
          <div class="mb-4 text-sm text-gray-400">
            هەڵە: <span class="text-rose-400 font-bold">${hangmanWrong}/6</span>
          </div>
          
          <!-- Keyboard -->
          <div class="flex flex-wrap justify-center gap-1.5 max-w-md mx-auto" style="direction: rtl;">
            ${alphabet.split('').map(letter => `
              <button class="hang-letter w-8 h-8 md:w-10 md:h-10 rounded-lg bg-surface2 border border-white/10 text-sm font-bold flex items-center justify-center ${hangmanGuessed.includes(letter) ? 'used' : ''}" 
                onclick="guessLetter('${letter}')" ${hangmanGuessed.includes(letter) ? 'disabled' : ''}>
                ${letter}
              </button>
            `).join('')}
          </div>
        </div>
      `;
    }

    function guessLetter(letter) {
      if (hangmanGuessed.includes(letter)) return;
      
      hangmanGuessed.push(letter);
      totalMoves++;
      
      if (!hangmanWord.includes(letter)) {
        hangmanWrong++;
      } else {
        addScore(10);
      }
      
      renderHangman();
      checkHangmanWin();
    }

    function checkHangmanWin() {
      // Check if word is complete
      let complete = true;
      for (const char of hangmanWord) {
        if (!hangmanGuessed.includes(char)) {
          complete = false;
          break;
        }
      }
      
      if (complete) {
        const baseScore = currentDifficulty === 'easy' ? 200 : currentDifficulty === 'medium' ? 300 : 500;
        const wrongPenalty = hangmanWrong * 20;
        addScore(Math.max(50, baseScore - wrongPenalty));
        setTimeout(showWin, 300);
      } else if (hangmanWrong >= 6) {
        // Game over - show word and restart option
        const board = document.getElementById('game-board');
        board.innerHTML += `
          <div class="mt-6 text-center">
            <p class="text-rose-400 text-lg font-bold mb-2">بەداخەوە باختت هێنا!</p>
            <p class="text-gray-400 mb-4">وشەکە بریتی بوو لە: <span class="text-amber-400 font-bold text-xl">${hangmanWord}</span></p>
            <button onclick="restartGame()" class="btn-primary px-6 py-2 rounded-xl font-bold text-sm">دووبارە هەوڵ بدە</button>
          </div>
        `;
      }
    }

    // ==================== GAME 6: SLIDE PUZZLE ====================
    function initSlidePuzzle() {
      const board = document.getElementById('game-board');
      const grid = difficultySettings[currentDifficulty].grid;
      const size = grid * grid;
      slidePuzzleState = [];
      
      // Create solved state
      for (let i = 1; i < size; i++) slidePuzzleState.push(i);
      slidePuzzleState.push(0);
      slideEmptyPos = size - 1;
      
      // Shuffle
      for (let i = 0; i < size * 15; i++) {
        const neighbors = getNeighbors(slideEmptyPos, grid);
        const randomNeighbor = neighbors[Math.floor(Math.random() * neighbors.length)];
        [slidePuzzleState[slideEmptyPos], slidePuzzleState[randomNeighbor]] = [slidePuzzleState[randomNeighbor], slidePuzzleState[slideEmptyPos]];
        slideEmptyPos = randomNeighbor;
      }
      
      renderSlidePuzzle(grid);
    }

    function renderSlidePuzzle(grid) {
      const board = document.getElementById('game-board');
      board.innerHTML = '';
      const container = document.createElement('div');
      container.className = 'grid gap-2';
      container.style.gridTemplateColumns = `repeat(${grid}, 1fr)`;
      container.style.maxWidth = `${grid * 70 + (grid - 1) * 8}px`;
      
      slidePuzzleState.forEach((num, idx) => {
        const tile = document.createElement('div');
        if (num === 0) {
          tile.className = 'w-14 h-14 md:w-16 md:h-16 rounded-xl bg-transparent';
        } else {
          // Create gradient based on number
          const hue = 240 + (num / (grid * grid)) * 60;
          tile.className = 'slide-tile w-14 h-14 md:w-16 md:h-16 rounded-xl flex items-center justify-center text-xl font-black text-white shadow-lg';
          tile.style.background = `linear-gradient(135deg, hsl(${hue}, 70%, 55%), hsl(${hue}, 70%, 40%))`;
          tile.textContent = num;
          tile.onclick = () => moveSlideTile(idx, grid);
        }
        container.appendChild(tile);
      });
      
      board.appendChild(container);
    }

    function moveSlideTile(idx, grid) {
      const neighbors = getNeighbors(slideEmptyPos, grid);
      
      if (neighbors.includes(idx)) {
        [slidePuzzleState[slideEmptyPos], slidePuzzleState[idx]] = [slidePuzzleState[idx], slidePuzzleState[slideEmptyPos]];
        slideEmptyPos = idx;
        totalMoves++;
        renderSlidePuzzle(grid);
        checkSlidePuzzleWin(grid);
      } else {
        const board = document.getElementById('game-board');
        board.classList.add('shake');
        setTimeout(() => board.classList.remove('shake'), 400);
      }
    }

    function checkSlidePuzzleWin(grid) {
      const size = grid * grid;
      let won = true;
      for (let i = 0; i < size - 1; i++) {
        if (slidePuzzleState[i] !== i + 1) { won = false; break; }
      }
      if (won && slidePuzzleState[size - 1] === 0) {
        const baseScore = currentDifficulty === 'easy' ? 150 : currentDifficulty === 'medium' ? 300 : 600;
        const timeBonus = Math.max(0, 400 - gameSeconds);
        addScore(baseScore + timeBonus);
        setTimeout(showWin, 300);
      }
    }

    // ==================== INITIALIZE ====================
    document.addEventListener('DOMContentLoaded', () => {
      updateStats();
    });
  </script>
</body>
</html>
