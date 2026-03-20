<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eduzone Education - Student Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        royal: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            500: '#3b82f6',
                            600: '#2563eb',
                            700: '#1d4ed8',
                            800: '#1e40af',
                            900: '#1e3a8a',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
        }
        
        .circular-progress {
            transform: rotate(-90deg);
            transform-origin: 50% 50%;
        }
        
        .progress-circle {
            transition: stroke-dashoffset 1s ease-in-out;
        }
        
        .timer-pulse {
            animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: .5; }
        }
        
        .sidebar-link {
            transition: all 0.3s ease;
        }
        
        .sidebar-link:hover {
            transform: translateX(5px);
        }
        
        .deadline-card {
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        
        .deadline-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
        }
        
        .glass-effect {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <div class="flex h-screen overflow-hidden">
        <!-- Sidebar -->
        <aside class="w-64 bg-white border-r border-gray-200 flex flex-col shadow-lg z-20">
            <!-- Logo -->
            <div class="p-6 border-b border-gray-100">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-royal-700 rounded-xl flex items-center justify-center shadow-lg shadow-royal-500/30">
                        <i class="fas fa-graduation-cap text-white text-lg"></i>
                    </div>
                    <div>
                        <h1 class="text-xl font-bold text-royal-900 tracking-tight">Eduzone</h1>
                        <p class="text-xs text-gray-500 font-medium">Education</p>
                    </div>
                </div>
            </div>

            <!-- Navigation -->
            <nav class="flex-1 p-4 space-y-2 overflow-y-auto">
                <div class="mb-6">
                    <p class="text-xs font-semibold text-gray-400 uppercase tracking-wider mb-3 px-4">Menu</p>
                    
                    <a href="#" class="sidebar-link flex items-center gap-3 px-4 py-3 bg-royal-50 text-royal-700 rounded-xl font-medium">
                        <i class="fas fa-th-large w-5"></i>
                        Dashboard
                    </a>
                    
                    <a href="#" class="sidebar-link flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 hover:text-royal-700 rounded-xl font-medium">
                        <i class="fas fa-book-open w-5"></i>
                        My Courses
                    </a>
                    
                    <a href="#" class="sidebar-link flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 hover:text-royal-700 rounded-xl font-medium">
                        <i class="fas fa-tasks w-5"></i>
                        Assignments
                    </a>
                    
                    <a href="#" class="sidebar-link flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 hover:text-royal-700 rounded-xl font-medium">
                        <i class="fas fa-chart-line w-5"></i>
                        Grades
                    </a>
                </div>

                <div>
                    <p class="text-xs font-semibold text-gray-400 uppercase tracking-wider mb-3 px-4">Preferences</p>
                    
                    <a href="#" class="sidebar-link flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 hover:text-royal-700 rounded-xl font-medium">
                        <i class="fas fa-cog w-5"></i>
                        Settings
                    </a>
                    
                    <a href="#" class="sidebar-link flex items-center gap-3 px-4 py-3 text-gray-600 hover:bg-gray-50 hover:text-red-600 rounded-xl font-medium">
                        <i class="fas fa-sign-out-alt w-5"></i>
                        Logout
                    </a>
                </div>
            </nav>

            <!-- User Mini Profile -->
            <div class="p-4 border-t border-gray-100">
                <div class="flex items-center gap-3 p-3 bg-gray-50 rounded-xl">
                    <div class="w-10 h-10 bg-royal-600 rounded-full flex items-center justify-center text-white font-semibold">
                        AS
                    </div>
                    <div class="flex-1 min-w-0">
                        <p class="text-sm font-semibold text-gray-900 truncate">Alex Smith</p>
                        <p class="text-xs text-gray-500 truncate">Computer Science</p>
                    </div>
                </div>
            </div>
        </aside>

        <!-- Main Content -->
        <main class="flex-1 overflow-y-auto relative">
            <!-- Header -->
            <header class="glass-effect sticky top-0 z-10 border-b border-gray-200 px-8 py-6">
                <div class="flex justify-between items-start">
                    <div>
                        <p class="text-sm text-gray-500 mb-1" id="currentDate">Monday, March 17, 2025</p>
                        <h2 class="text-3xl font-bold text-gray-900 mb-2">
                            Welcome back, <span class="text-royal-700" id="studentName">Alex</span>! 👋
                        </h2>
                        <div class="flex items-center gap-2 bg-royal-50 border border-royal-100 rounded-lg px-4 py-2 inline-flex">
                            <i class="fas fa-quote-left text-royal-500 text-sm"></i>
                            <p class="text-sm text-royal-800 font-medium italic" id="motivationQuote">"The future belongs to those who believe in the beauty of their dreams."</p>
                        </div>
                    </div>
                    
                    <div class="flex items-center gap-4">
                        <button class="w-10 h-10 rounded-full bg-white border border-gray-200 flex items-center justify-center text-gray-600 hover:bg-gray-50 transition-colors relative">
                            <i class="fas fa-bell"></i>
                            <span class="absolute top-2 right-2 w-2 h-2 bg-red-500 rounded-full"></span>
                        </button>
                        <button class="w-10 h-10 rounded-full bg-white border border-gray-200 flex items-center justify-center text-gray-600 hover:bg-gray-50 transition-colors">
                            <i class="fas fa-envelope"></i>
                        </button>
                    </div>
                </div>
            </header>

            <!-- Dashboard Content -->
            <div class="p-8 space-y-8">
                <!-- Progress Section -->
                <section>
                    <div class="flex justify-between items-center mb-6">
                        <h3 class="text-xl font-bold text-gray-900">Course Progress</h3>
                        <button class="text-royal-600 hover:text-royal-700 font-medium text-sm">View All Courses →</button>
                    </div>
                    
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <!-- Course 1 -->
                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center">
                                    <i class="fas fa-code text-blue-600 text-xl"></i>
                                </div>
                                <span class="text-xs font-semibold text-blue-600 bg-blue-50 px-2 py-1 rounded-full">In Progress</span>
                            </div>
                            <h4 class="font-bold text-gray-900 mb-1">Web Development</h4>
                            <p class="text-sm text-gray-500 mb-4">Advanced JavaScript & React</p>
                            
                            <div class="flex items-center justify-between">
                                <div class="relative w-16 h-16">
                                    <svg class="circular-progress w-16 h-16" viewBox="0 0 100 100">
                                        <circle cx="50" cy="50" r="45" fill="none" stroke="#e5e7eb" stroke-width="8"/>
                                        <circle id="progress1" class="progress-circle" cx="50" cy="50" r="45" fill="none" stroke="#2563eb" stroke-width="8" 
                                                stroke-dasharray="283" stroke-dashoffset="283" stroke-linecap="round"/>
                                    </svg>
                                    <span class="absolute inset-0 flex items-center justify-center text-sm font-bold text-gray-900">75%</span>
                                </div>
                                <div class="text-right">
                                    <p class="text-xs text-gray-500">12/16 modules</p>
                                    <p class="text-xs text-gray-400">completed</p>
                                </div>
                            </div>
                        </div>

                        <!-- Course 2 -->
                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 bg-purple-100 rounded-xl flex items-center justify-center">
                                    <i class="fas fa-database text-purple-600 text-xl"></i>
                                </div>
                                <span class="text-xs font-semibold text-purple-600 bg-purple-50 px-2 py-1 rounded-full">Active</span>
                            </div>
                            <h4 class="font-bold text-gray-900 mb-1">Data Structures</h4>
                            <p class="text-sm text-gray-500 mb-4">Algorithms & Complexity</p>
                            
                            <div class="flex items-center justify-between">
                                <div class="relative w-16 h-16">
                                    <svg class="circular-progress w-16 h-16" viewBox="0 0 100 100">
                                        <circle cx="50" cy="50" r="45" fill="none" stroke="#e5e7eb" stroke-width="8"/>
                                        <circle id="progress2" class="progress-circle" cx="50" cy="50" r="45" fill="none" stroke="#7c3aed" stroke-width="8" 
                                                stroke-dasharray="283" stroke-dashoffset="283" stroke-linecap="round"/>
                                    </svg>
                                    <span class="absolute inset-0 flex items-center justify-center text-sm font-bold text-gray-900">60%</span>
                                </div>
                                <div class="text-right">
                                    <p class="text-xs text-gray-500">9/15 modules</p>
                                    <p class="text-xs text-gray-400">completed</p>
                                </div>
                            </div>
                        </div>

                        <!-- Course 3 -->
                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
                            <div class="flex items-center justify-between mb-4">
                                <div class="w-12 h-12 bg-green-100 rounded-xl flex items-center justify-center">
                                    <i class="fas fa-mobile-alt text-green-600 text-xl"></i>
                                </div>
                                <span class="text-xs font-semibold text-green-600 bg-green-50 px-2 py-1 rounded-full">On Track</span>
                            </div>
                            <h4 class="font-bold text-gray-900 mb-1">Mobile App Dev</h4>
                            <p class="text-sm text-gray-500 mb-4">iOS & Android Basics</p>
                            
                            <div class="flex items-center justify-between">
                                <div class="relative w-16 h-16">
                                    <svg class="circular-progress w-16 h-16" viewBox="0 0 100 100">
                                        <circle cx="50" cy="50" r="45" fill="none" stroke="#e5e7eb" stroke-width="8"/>
                                        <circle id="progress3" class="progress-circle" cx="50" cy="50" r="45" fill="none" stroke="#059669" stroke-width="8" 
                                                stroke-dasharray="283" stroke-dashoffset="283" stroke-linecap="round"/>
                                    </svg>
                                    <span class="absolute inset-0 flex items-center justify-center text-sm font-bold text-gray-900">45%</span>
                                </div>
                                <div class="text-right">
                                    <p class="text-xs text-gray-500">6/14 modules</p>
                                    <p class="text-xs text-gray-400">completed</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <!-- Upcoming Deadlines -->
                    <section class="lg:col-span-2">
                        <div class="flex justify-between items-center mb-6">
                            <h3 class="text-xl font-bold text-gray-900">Upcoming Deadlines</h3>
                            <div class="flex gap-2">
                                <span class="flex items-center gap-1 text-xs text-red-600"><span class="w-2 h-2 bg-red-500 rounded-full"></span> Urgent</span>
                                <span class="flex items-center gap-1 text-xs text-yellow-600"><span class="w-2 h-2 bg-yellow-500 rounded-full"></span> This Week</span>
                            </div>
                        </div>

                        <div class="space-y-4">
                            <!-- Urgent Deadline -->
                            <div class="deadline-card bg-white rounded-xl p-5 border-l-4 border-red-500 shadow-sm">
                                <div class="flex justify-between items-start">
                                    <div class="flex gap-4">
                                        <div class="w-14 h-14 bg-red-50 rounded-lg flex flex-col items-center justify-center border border-red-100">
                                            <span class="text-xs font-bold text-red-600 uppercase">MAR</span>
                                            <span class="text-xl font-bold text-red-700">18</span>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-gray-900 mb-1">Final Project Submission</h4>
                                            <p class="text-sm text-gray-500 mb-2">Web Development • Assignment 4</p>
                                            <div class="flex items-center gap-2">
                                                <span class="px-2 py-1 bg-red-100 text-red-700 text-xs font-semibold rounded">Urgent</span>
                                                <span class="text-xs text-gray-400"><i class="far fa-clock mr-1"></i>Due tomorrow</span>
                                            </div>
                                        </div>
                                    </div>
                                    <button class="text-gray-400 hover:text-royal-600 transition-colors">
                                        <i class="fas fa-ellipsis-v"></i>
                                    </button>
                                </div>
                            </div>

                            <!-- This Week Deadline -->
                            <div class="deadline-card bg-white rounded-xl p-5 border-l-4 border-yellow-500 shadow-sm">
                                <div class="flex justify-between items-start">
                                    <div class="flex gap-4">
                                        <div class="w-14 h-14 bg-yellow-50 rounded-lg flex flex-col items-center justify-center border border-yellow-100">
                                            <span class="text-xs font-bold text-yellow-600 uppercase">MAR</span>
                                            <span class="text-xl font-bold text-yellow-700">20</span>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-gray-900 mb-1">Quiz: Algorithms</h4>
                                            <p class="text-sm text-gray-500 mb-2">Data Structures • Module 5</p>
                                            <div class="flex items-center gap-2">
                                                <span class="px-2 py-1 bg-yellow-100 text-yellow-700 text-xs font-semibold rounded">This Week</span>
                                                <span class="text-xs text-gray-400"><i class="far fa-clock mr-1"></i>3 days left</span>
                                            </div>
                                        </div>
                                    </div>
                                    <button class="text-gray-400 hover:text-royal-600 transition-colors">
                                        <i class="fas fa-ellipsis-v"></i>
                                    </button>
                                </div>
                            </div>

                            <!-- This Week Deadline 2 -->
                            <div class="deadline-card bg-white rounded-xl p-5 border-l-4 border-yellow-500 shadow-sm">
                                <div class="flex justify-between items-start">
                                    <div class="flex gap-4">
                                        <div class="w-14 h-14 bg-yellow-50 rounded-lg flex flex-col items-center justify-center border border-yellow-100">
                                            <span class="text-xs font-bold text-yellow-600 uppercase">MAR</span>
                                            <span class="text-xl font-bold text-yellow-700">22</span>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-gray-900 mb-1">UI/UX Design Review</h4>
                                            <p class="text-sm text-gray-500 mb-2">Mobile App Dev • Sprint 3</p>
                                            <div class="flex items-center gap-2">
                                                <span class="px-2 py-1 bg-yellow-100 text-yellow-700 text-xs font-semibold rounded">This Week</span>
                                                <span class="text-xs text-gray-400"><i class="far fa-clock mr-1"></i>5 days left</span>
                                            </div>
                                        </div>
                                    </div>
                                    <button class="text-gray-400 hover:text-royal-600 transition-colors">
                                        <i class="fas fa-ellipsis-v"></i>
                                    </button>
                                </div>
                            </div>

                            <!-- Normal Deadline -->
                            <div class="deadline-card bg-white rounded-xl p-5 border-l-4 border-gray-300 shadow-sm opacity-75">
                                <div class="flex justify-between items-start">
                                    <div class="flex gap-4">
                                        <div class="w-14 h-14 bg-gray-50 rounded-lg flex flex-col items-center justify-center border border-gray-200">
                                            <span class="text-xs font-bold text-gray-500 uppercase">MAR</span>
                                            <span class="text-xl font-bold text-gray-600">28</span>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-gray-900 mb-1">Research Paper Draft</h4>
                                            <p class="text-sm text-gray-500 mb-2">Computer Science • Essay</p>
                                            <div class="flex items-center gap-2">
                                                <span class="px-2 py-1 bg-gray-100 text-gray-600 text-xs font-semibold rounded">Upcoming</span>
                                                <span class="text-xs text-gray-400"><i class="far fa-clock mr-1"></i>2 weeks left</span>
                                            </div>
                                        </div>
                                    </div>
                                    <button class="text-gray-400 hover:text-royal-600 transition-colors">
                                        <i class="fas fa-ellipsis-v"></i>
                                    </button>
                                </div>
                            </div>
                        </div>
                    </section>

                    <!-- Study Timer Widget -->
                    <section class="lg:col-span-1">
                        <div class="bg-white rounded-2xl shadow-lg border border-gray-100 overflow-hidden sticky top-24">
                            <div class="bg-royal-700 p-4 text-white">
                                <div class="flex items-center gap-2">
                                    <i class="fas fa-stopwatch"></i>
                                    <h3 class="font-bold">Focus Timer</h3>
                                </div>
                            </div>
                            
                            <div class="p-6 text-center">
                                <div class="mb-6 relative inline-block">
                                    <svg class="w-40 h-40 transform -rotate-90" viewBox="0 0 100 100">
                                        <circle cx="50" cy="50" r="45" fill="none" stroke="#e5e7eb" stroke-width="3"/>
                                        <circle id="timerCircle" cx="50" cy="50" r="45" fill="none" stroke="#1d4ed8" stroke-width="3" 
                                                stroke-dasharray="283" stroke-dashoffset="0" stroke-linecap="round" class="transition-all duration-1000"/>
                                    </svg>
                                    <div class="absolute inset-0 flex flex-col items-center justify-center">
                                        <span id="timerDisplay" class="text-4xl font-bold text-gray-900 font-mono">25:00</span>
                                        <span id="timerStatus" class="text-xs text-gray-500 uppercase tracking-wider mt-1">Ready</span>
                                    </div>
                                </div>

                                <div class="flex justify-center gap-3 mb-4">
                                    <button id="startBtn" onclick="startTimer()" class="px-6 py-2 bg-royal-600 hover:bg-royal-700 text-white rounded-lg font-semibold transition-colors flex items-center gap-2">
                                        <i class="fas fa-play text-xs"></i> Start
                                    </button>
                                    <button id="pauseBtn" onclick="pauseTimer()" class="px-6 py-2 bg-gray-200 hover:bg-gray-300 text-gray-700 rounded-lg font-semibold transition-colors hidden flex items-center gap-2">
                                        <i class="fas fa-pause text-xs"></i> Pause
                                    </button>
                                    <button onclick="resetTimer()" class="px-4 py-2 border border-gray-300 hover:bg-gray-50 text-gray-600 rounded-lg transition-colors">
                                        <i class="fas fa-redo"></i>
                                    </button>
                                </div>

                                <div class="flex justify-center gap-2 text-xs text-gray-500">
                                    <button onclick="setTimer(25)" class="px-3 py-1 bg-royal-50 text-royal-700 rounded-full font-medium hover:bg-royal-100 transition-colors">Pomodoro</button>
                                    <button onclick="setTimer(5)" class="px-3 py-1 hover:bg-gray-100 rounded-full transition-colors">Short Break</button>
                                    <button onclick="setTimer(15)" class="px-3 py-1 hover:bg-gray-100 rounded-full transition-colors">Long Break</button>
                                </div>

                                <div class="mt-6 pt-6 border-t border-gray-100">
                                    <p class="text-xs text-gray-400 mb-2">Today's Sessions</p>
                                    <div class="flex justify-center gap-1">
                                        <div class="w-8 h-8 bg-royal-600 rounded-lg flex items-center justify-center text-white text-xs"><i class="fas fa-check"></i></div>
                                        <div class="w-8 h-8 bg-royal-600 rounded-lg flex items-center justify-center text-white text-xs"><i class="fas fa-check"></i></div>
                                        <div class="w-8 h-8 bg-royal-600 rounded-lg flex items-center justify-center text-white text-xs"><i class="fas fa-check"></i></div>
                                        <div class="w-8 h-8 bg-gray-200 rounded-lg flex items-center justify-center text-gray-400 text-xs">4</div>
                                    </div>
                                    <p class="text-xs text-royal-600 font-medium mt-2">3 completed today</p>
                                </div>
                            </div>
                        </div>
                    </section>
                </div>
            </div>
        </main>
    </div>

    <script>
        // Dynamic Date
        function updateDate() {
            const now = new Date();
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            document.getElementById('currentDate').textContent = now.toLocaleDateString('en-US', options);
        }
        updateDate();

        // Daily Motivation Quotes
        const quotes = [
            "The future belongs to those who believe in the beauty of their dreams.",
            "Success is not final, failure is not fatal: it is the courage to continue that counts.",
            "Don't watch the clock; do what it does. Keep going.",
            "The only way to do great work is to love what you do.",
            "Believe you can and you're halfway there.",
            "Your time is limited, don't waste it living someone else's life."
        ];
        
        function setDailyQuote() {
            const today = new Date().getDate();
            const quoteIndex = today % quotes.length;
            document.getElementById('motivationQuote').textContent = `"${quotes[quoteIndex]}"`;
        }
        setDailyQuote();

        // Animate Progress Circles on Load
        function animateProgress() {
            const circles = [
                { id: 'progress1', percent: 75, color: '#2563eb' },
                { id: 'progress2', percent: 60, color: '#7c3aed' },
                { id: 'progress3', percent: 45, color: '#059669' }
            ];

            circles.forEach((circle, index) => {
                setTimeout(() => {
                    const element = document.getElementById(circle.id);
                    const circumference = 2 * Math.PI * 45;
                    const offset = circumference - (circle.percent / 100) * circumference;
                    element.style.strokeDashoffset = offset;
                }, index * 200);
            });
        }
        
        setTimeout(animateProgress, 500);

        // Pomodoro Timer Logic
        let timeLeft = 25 * 60;
        let totalTime = 25 * 60;
        let timerInterval = null;
        let isRunning = false;

        function updateTimerDisplay() {
            const minutes = Math.floor(timeLeft / 60);
            const seconds = timeLeft % 60;
            document.getElementById('timerDisplay').textContent = 
                `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
            
            // Update circle progress
            const circle = document.getElementById('timerCircle');
            const circumference = 283;
            const offset = circumference - (timeLeft / totalTime) * circumference;
            circle.style.strokeDashoffset = offset;
        }

        function startTimer() {
            if (!isRunning) {
                isRunning = true;
                document.getElementById('timerStatus').textContent = 'Focusing...';
                document.getElementById('timerStatus').classList.add('text-royal-600', 'timer-pulse');
                document.getElementById('startBtn').classList.add('hidden');
                document.getElementById('pauseBtn').classList.remove('hidden');
                
                timerInterval = setInterval(() => {
                    if (timeLeft > 0) {
                        timeLeft--;
                        updateTimerDisplay();
                    } else {
                        completeTimer();
                    }
                }, 1000);
            }
        }

        function pauseTimer() {
            if (isRunning) {
                isRunning = false;
                clearInterval(timerInterval);
                document.getElementById('timerStatus').textContent = 'Paused';
                document.getElementById('timerStatus').classList.remove('timer-pulse');
                document.getElementById('startBtn').classList.remove('hidden');
                document.getElementById('startBtn').innerHTML = '<i class="fas fa-play text-xs"></i> Resume';
                document.getElementById('pauseBtn').classList.add('hidden');
            }
        }

        function resetTimer() {
            pauseTimer();
            timeLeft = totalTime;
            updateTimerDisplay();
            document.getElementById('timerStatus').textContent = 'Ready';
            document.getElementById('timerStatus').classList.remove('text-royal-600', 'timer-pulse');
            document.getElementById('startBtn').innerHTML = '<i class="fas fa-play text-xs"></i> Start';
        }

        function setTimer(minutes) {
            resetTimer();
            totalTime = minutes * 60;
            timeLeft = totalTime;
            updateTimerDisplay();
            
            // Update active button styling
            const buttons = document.querySelectorAll('button[onclick^="setTimer"]');
            buttons.forEach(btn => {
                if (btn.getAttribute('onclick').includes(minutes)) {
                    btn.className = 'px-3 py-1 bg-royal-50 text-royal-700 rounded-full font-medium hover:bg-royal-100 transition-colors';
                } else {
                    btn.className = 'px-3 py-1 hover:bg-gray-100 rounded-full transition-colors text-gray-500';
                }
            });
        }

        function completeTimer() {
            pauseTimer();
            document.getElementById('timerStatus').textContent = 'Completed!';
            document.getElementById('timerStatus').classList.remove('timer-pulse');
            document.getElementById('timerStatus').classList.add('text-green-600');
            
            // Play notification sound (optional - using visual feedback instead)
            const circle = document.getElementById('timerCircle');
            circle.style.stroke = '#059669';
            
            setTimeout(() => {
                alert('Focus session complete! Take a break.');
                resetTimer();
                circle.style.stroke = '#1d4ed8';
                document.getElementById('timerStatus').classList.remove('text-green-600');
            }, 500);
        }

        // Initialize timer display
        updateTimerDisplay();
    </script>
</body>
</html>