<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Islamic Studies Revision Hub</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        // Hadith Theme Colors (Nude)
                        nude: {
                            50: '#FDFBF7', 100: '#F6EFE6', 200: '#EAE0D3', 300: '#D6C5B3', 
                            400: '#C2A38E', 500: '#B0886F', 600: '#946B54', 700: '#755340', 
                            800: '#543A2C', 900: '#34231A', 950: '#241710'
                        },
                        earth: { green: '#748C70', blue: '#698B94', mustard: '#C19859', terracotta: '#B66D5D' },
                        
                        // Qur'an Theme Colors (Sage/Sand)
                        sage: {
                            50: '#F4F7F4', 100: '#E4EBE4', 200: '#C9D6CA', 300: '#A1B8A4', 
                            400: '#79997C', 500: '#587D5C', 600: '#436146', 700: '#354D37', 
                            800: '#2A3C2B', 900: '#233124', 950: '#131C14'
                        },
                        sand: { 50: '#FDFBF7', 100: '#F6EFE6', 200: '#EAE0D3', 800: '#543A2C', 900: '#34231A' }
                    },
                    fontFamily: {
                        arabic: ['"Amiri"', 'serif'],
                        heading: ['"Lora"', 'serif'],
                        sans: ['"Nunito"', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Lora:ital,wght@0,400;0,600;0,700;1,400&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeIn 0.5s cubic-bezier(0.16, 1, 0.3, 1); }
        .view-section { display: none; animation: fadeIn 0.5s ease-in-out; }
        .view-section.active-view { display: block; }
        
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        /* Accordion */
        .accordion-content { max-height: 0; overflow: hidden; transition: max-height 0.4s ease-out, padding 0.4s ease; }
        .accordion-content.expanded { max-height: 800px; padding-top: 1rem; padding-bottom: 1.25rem; }
        
        /* Timeline Dot */
        .timeline-dot { position: absolute; left: -0.45rem; top: 1.5rem; width: 1rem; height: 1rem; border-radius: 50%; border: 3px solid white; }
        .dark .timeline-dot { border-color: #131C14; }

        /* Flip Cards */
        .flip-card { perspective: 1000px; }
        .flip-card-inner { transition: transform 0.6s cubic-bezier(0.4, 0.2, 0.2, 1); transform-style: preserve-3d; }
        .flip-card.flipped .flip-card-inner { transform: rotateY(180deg); }
        .flip-card-front, .flip-card-back { backface-visibility: hidden; position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
        .flip-card-back { transform: rotateY(180deg); }

        .hide-scrollbar::-webkit-scrollbar { display: none; }
        .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<!-- Initial Body uses a neutral theme for the Home screen -->
<body id="mainBody" class="bg-gray-50 text-gray-900 dark:bg-gray-900 dark:text-gray-100 transition-colors duration-500 min-h-screen font-sans">

    <!-- ========================================== -->
    <!-- VIEW 1: HOME DASHBOARD (TOPIC SELECTION) -->
    <!-- ========================================== -->
    <div id="view-home" class="view-section active-view">
        
        <!-- Global Header for Home -->
        <header class="bg-white/80 backdrop-blur-md border-b border-gray-200 dark:bg-gray-800/80 dark:border-gray-700 sticky top-0 z-20 shadow-sm">
            <div class="max-w-5xl mx-auto px-4 py-5 flex justify-between items-center">
                <div>
                    <h1 class="text-3xl font-bold font-heading text-blue-600 dark:text-blue-400">Islamic Studies</h1>
                    <p class="text-sm text-gray-500 dark:text-gray-400 font-bold tracking-wide uppercase mt-1 text-[11px]">Interactive Revision Hub</p>
                </div>
                <button onclick="toggleTheme()" class="p-3 rounded-full bg-gray-100 hover:bg-gray-200 dark:bg-gray-700 dark:hover:bg-gray-600 transition shadow-inner">
                    <svg class="w-5 h-5 text-gray-600 hidden dark:block" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
                    <svg class="w-5 h-5 text-yellow-500 block dark:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
                </button>
            </div>
        </header>

        <main class="max-w-4xl mx-auto px-4 py-16">
            <div class="text-center mb-12">
                <h2 class="text-4xl font-heading font-bold mb-4">Select Your Revision Topic</h2>
                <p class="text-lg text-gray-600 dark:text-gray-400">Tap on any module to enter the interactive notes.</p>
            </div>

            <div class="grid md:grid-cols-2 gap-8">
                <!-- Topic 1: 'Ulum al-Hadith -->
                <button onclick="openView('view-hadith')" class="group text-left bg-white dark:bg-gray-800 rounded-3xl p-8 shadow-sm hover:shadow-xl hover:-translate-y-2 transition duration-300 border-t-8 border-nude-500 relative overflow-hidden">
                    <div class="absolute -right-10 -top-10 bg-nude-100 dark:bg-nude-900/40 w-40 h-40 rounded-full blur-3xl opacity-50 group-hover:opacity-100 transition duration-500"></div>
                    <h3 class="text-3xl font-heading font-bold text-nude-700 dark:text-nude-300 mb-2">'Ulum al-Hadith</h3>
                    <p class="text-sm font-bold uppercase tracking-widest text-nude-500 mb-6">Module 1</p>
                    <p class="text-gray-600 dark:text-gray-300 mb-8 text-lg line-clamp-2">Understanding Hadith, verification methods, Sahih criteria, and classifications.</p>
                    <span class="inline-flex items-center gap-2 font-bold text-nude-600 dark:text-nude-400">Enter Topic <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg></span>
                </button>

                <!-- Topic 2: 'Ulum al-Qur'an -->
                <button onclick="openView('view-quran')" class="group text-left bg-white dark:bg-gray-800 rounded-3xl p-8 shadow-sm hover:shadow-xl hover:-translate-y-2 transition duration-300 border-t-8 border-sage-500 relative overflow-hidden">
                    <div class="absolute -right-10 -top-10 bg-sage-100 dark:bg-sage-900/40 w-40 h-40 rounded-full blur-3xl opacity-50 group-hover:opacity-100 transition duration-500"></div>
                    <h3 class="text-3xl font-heading font-bold text-sage-600 dark:text-sage-400 mb-2">'Ulum al-Qur'an</h3>
                    <p class="text-sm font-bold uppercase tracking-widest text-sage-500 mb-6">Module 2</p>
                    <p class="text-gray-600 dark:text-gray-300 mb-8 text-lg line-clamp-2">Translation, Tafsir, Tadabbur, Famous Mufassirūn, and Tafsir Approaches.</p>
                    <span class="inline-flex items-center gap-2 font-bold text-sage-600 dark:text-sage-400">Enter Topic <svg class="w-5 h-5 group-hover:translate-x-2 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg></span>
                </button>
            </div>
        </main>
    </div>

    <!-- ========================================== -->
    <!-- VIEW 2: 'ULUM AL-HADITH (NUDE THEME)       -->
    <!-- ========================================== -->
    <div id="view-hadith" class="view-section">
        
        <!-- Hadith Header with Back Button -->
        <header class="bg-white/80 backdrop-blur-md border-b border-nude-200 dark:bg-nude-950/80 dark:border-nude-800 sticky top-0 z-20 shadow-sm">
            <div class="max-w-5xl mx-auto px-4 py-4 flex justify-between items-center">
                <div class="flex items-center gap-4">
                    <button onclick="openView('view-home')" class="p-2 bg-nude-100 dark:bg-nude-800 hover:bg-nude-200 dark:hover:bg-nude-700 rounded-lg text-nude-700 dark:text-nude-200 transition" title="Back to Hub">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path></svg>
                    </button>
                    <div>
                        <h1 class="text-2xl md:text-3xl font-bold font-heading text-nude-600 dark:text-nude-400">'Ulum al-Hadith</h1>
                        <p class="text-xs text-nude-500 dark:text-nude-300 font-medium tracking-wide uppercase mt-1">Status of Hadith</p>
                    </div>
                </div>
                <button onclick="toggleTheme()" class="p-3 rounded-full bg-nude-100 hover:bg-nude-200 dark:bg-nude-800 dark:hover:bg-nude-700 transition shadow-inner hidden md:block">
                    <svg class="w-5 h-5 text-nude-700 hidden dark:block" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
                    <svg class="w-5 h-5 text-nude-500 block dark:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
                </button>
            </div>
        </header>

        <!-- Hadith Navigation Tabs -->
        <nav class="max-w-5xl mx-auto px-4 py-8 overflow-x-auto hide-scrollbar">
            <div class="flex space-x-3">
                <button onclick="openTab('hadith-intro', 'hadith')" class="hadith-tab-btn active-tab bg-nude-500 text-white px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-md transition transform hover:-translate-y-0.5">1. Intro</button>
                <button onclick="openTab('hadith-verification', 'hadith')" class="hadith-tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">2. Verification</button>
                <button onclick="openTab('hadith-sahih', 'hadith')" class="hadith-tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">3. Criteria</button>
                <button onclick="openTab('hadith-classification', 'hadith')" class="hadith-tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">4. Classifications</button>
                <button onclick="openTab('hadith-glossary', 'hadith')" class="hadith-tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">5. Flashcards</button>
            </div>
        </nav>

        <main class="max-w-5xl mx-auto px-4 pb-20">
            <!-- Hadith: Intro -->
            <div id="hadith-intro" class="hadith-tab-content tab-content active space-y-8">
                <div class="p-8 rounded-2xl shadow-sm border bg-white border-nude-100 dark:bg-nude-950 dark:border-nude-800">
                    <h2 class="text-3xl font-heading font-bold mb-4">What Is Hadith?</h2>
                    <p class="mb-4 text-lg leading-relaxed">A <strong>Hadith (الحديث)</strong> is a report about the sayings, actions, approvals, or descriptions of Prophet Muhammad ﷺ.</p>
                    <p class="text-lg leading-relaxed"><strong>'Ulum al-Hadith (علوم الحديث)</strong> is the science that studies Hadith, including its transmission, narrators, and authenticity.</p>
                </div>
                <div>
                    <h2 class="text-2xl font-heading font-bold mb-4">The Two Main Components <span class="text-sm font-sans font-normal text-nude-500 ml-2">(Click to open)</span></h2>
                    <div class="space-y-4">
                        <div class="border rounded-2xl border-nude-200 dark:border-nude-800 bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                            <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900 transition">
                                <h3 class="font-bold text-xl text-nude-600 dark:text-nude-400">1. Sanad (السند)</h3>
                                <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                            </div>
                            <div class="accordion-content px-6 bg-white dark:bg-nude-950"><p class="text-lg">The <strong>chain of narrators</strong> who transmitted a Hadith from one person to another.</p></div>
                        </div>
                        <div class="border rounded-2xl border-nude-200 dark:border-nude-800 bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                            <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900 transition">
                                <h3 class="font-bold text-xl text-nude-600 dark:text-nude-400">2. Matn (المتن)</h3>
                                <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                            </div>
                            <div class="accordion-content px-6 bg-white dark:bg-nude-950"><p class="text-lg">The <strong>actual text or content</strong> of the Hadith.</p></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Hadith: Verification -->
            <div id="hadith-verification" class="hadith-tab-content tab-content space-y-6">
                <div class="text-center mb-10"><h2 class="text-3xl font-heading font-bold mb-3">Verification of Hadith</h2></div>
                <div class="space-y-5">
                    <div class="border border-nude-200 rounded-2xl shadow-sm overflow-hidden bg-white dark:bg-nude-950 dark:border-nude-800">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-6">
                            <div class="flex items-center space-x-5">
                                <span class="bg-nude-100 text-nude-600 dark:bg-nude-800 dark:text-nude-300 font-bold px-4 py-1.5 rounded-full text-sm">1</span>
                                <h3 class="font-bold font-heading text-2xl">'Adalah (العدالة) - Trustworthiness</h3>
                            </div>
                            <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-8 bg-nude-50 dark:bg-nude-900 text-lg border-t border-nude-100 dark:border-nude-800"><p>Scholars study whether each narrator has the required <strong>integrity and upright character</strong>.</p></div>
                    </div>
                    <div class="border border-nude-200 rounded-2xl shadow-sm overflow-hidden bg-white dark:bg-nude-950 dark:border-nude-800">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-6">
                            <div class="flex items-center space-x-5">
                                <span class="bg-nude-100 text-nude-600 dark:bg-nude-800 dark:text-nude-300 font-bold px-4 py-1.5 rounded-full text-sm">2</span>
                                <h3 class="font-bold font-heading text-2xl">Dabt (الضبط) - Precision & Memory</h3>
                            </div>
                            <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-8 bg-nude-50 dark:bg-nude-900 text-lg border-t border-nude-100 dark:border-nude-800"><p>Scholars examine whether narrators accurately remember, record, and transmit what they heard.</p></div>
                    </div>
                    <div class="border border-nude-200 rounded-2xl shadow-sm overflow-hidden bg-white dark:bg-nude-950 dark:border-nude-800">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-6">
                            <div class="flex items-center space-x-5">
                                <span class="bg-nude-100 text-nude-600 dark:bg-nude-800 dark:text-nude-300 font-bold px-4 py-1.5 rounded-full text-sm">3</span>
                                <h3 class="font-bold font-heading text-2xl">Ittisal al-Sanad (اتصال السند)</h3>
                            </div>
                            <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-8 bg-nude-50 dark:bg-nude-900 text-lg border-t border-nude-100 dark:border-nude-800"><p>Scholars examine whether the chain is connected from start to finish.</p></div>
                    </div>
                </div>
            </div>

            <!-- Hadith: Sahih -->
            <div id="hadith-sahih" class="hadith-tab-content tab-content space-y-10">
                <div>
                    <h2 class="text-3xl font-heading font-bold mb-3">The 5 Criteria of Sahih Hadith</h2>
                    <div class="space-y-4">
                        <!-- Simplified criteria list for brevity in merging -->
                        <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                            <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5">
                                <h3 class="font-bold text-lg"><span class="mr-3 text-nude-400">1.</span> Continuous Chain (اتصال السند)</h3>
                                <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                            </div>
                            <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100"><p class="text-lg">Chain is fully connected.</p></div>
                        </div>
                        <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                            <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5">
                                <h3 class="font-bold text-lg"><span class="mr-3 text-nude-400">2.</span> Uprightness (العدالة)</h3>
                                <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                            </div>
                            <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100"><p class="text-lg">All narrators possess required integrity.</p></div>
                        </div>
                        <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                            <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5">
                                <h3 class="font-bold text-lg"><span class="mr-3 text-nude-400">3.</span> Precision & Accuracy (ضبط الرواة)</h3>
                                <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                            </div>
                            <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100"><p class="text-lg">All narrators demonstrate strong memory.</p></div>
                        </div>
                        <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                            <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5">
                                <h3 class="font-bold text-lg"><span class="mr-3 text-nude-400">4.</span> No Irregularity (عدم الشذوذ)</h3>
                                <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                            </div>
                            <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100"><p class="text-lg">Does not contradict a stronger report.</p></div>
                        </div>
                        <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                            <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5">
                                <h3 class="font-bold text-lg"><span class="mr-3 text-nude-400">5.</span> No Hidden Defects (عدم العلة)</h3>
                                <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                            </div>
                            <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100"><p class="text-lg">No hidden defect ('Illah).</p></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Hadith: Classifications -->
            <div id="hadith-classification" class="hadith-tab-content tab-content space-y-8">
                <div class="grid md:grid-cols-2 gap-6">
                    <div class="border-t-4 border-earth-green bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm">
                        <h3 class="font-heading font-bold text-3xl text-earth-green mb-2">Sahih (صحيح)</h3>
                        <p class="text-lg">Meets all five criteria of Sahih.</p>
                    </div>
                    <div class="border-t-4 border-earth-blue bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm">
                        <h3 class="font-heading font-bold text-3xl text-earth-blue mb-2">Hasan (حسن)</h3>
                        <p class="text-lg">Meets essential conditions, but lower precision.</p>
                    </div>
                    <div class="border-t-4 border-earth-mustard bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm">
                        <h3 class="font-heading font-bold text-3xl text-earth-mustard mb-2">Da'if (ضعيف)</h3>
                        <p class="text-lg">Does not meet one or more criteria.</p>
                    </div>
                    <div class="border-t-4 border-earth-terracotta bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm">
                        <h3 class="font-heading font-bold text-3xl text-earth-terracotta mb-2">Mawdu' (موضوع)</h3>
                        <p class="text-lg">Fabricated. Invented or falsely attributed.</p>
                    </div>
                </div>
            </div>

            <!-- Hadith: Flashcards -->
            <div id="hadith-glossary" class="hadith-tab-content tab-content space-y-8">
                <div class="text-center mb-8">
                    <h2 class="text-3xl font-heading font-bold mb-3">Interactive Flashcards</h2>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6" id="hadith-flashcardList">
                    <!-- Populated via JS -->
                </div>
            </div>
        </main>
    </div>

    <!-- ========================================== -->
    <!-- VIEW 3: 'ULUM AL-QUR'AN (SAGE THEME)      -->
    <!-- ========================================== -->
    <div id="view-quran" class="view-section">
        
        <!-- Qur'an Header with Back Button -->
        <header class="bg-white/80 backdrop-blur-md border-b border-sage-200 dark:bg-sage-900/80 dark:border-sage-800 sticky top-0 z-20 shadow-sm">
            <div class="max-w-5xl mx-auto px-4 py-4 flex justify-between items-center">
                <div class="flex items-center gap-4">
                    <button onclick="openView('view-home')" class="p-2 bg-sage-50 dark:bg-sage-800 hover:bg-sage-100 dark:hover:bg-sage-700 rounded-lg text-sage-700 dark:text-sage-200 transition" title="Back to Hub">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path></svg>
                    </button>
                    <div>
                        <h1 class="text-2xl md:text-3xl font-bold font-heading text-sage-600 dark:text-sage-400">'Ulūm al-Qur'an</h1>
                        <p class="text-xs text-sage-500 dark:text-sage-300 font-bold tracking-wide uppercase mt-1">Translation, Tafsir & Tadabbur</p>
                    </div>
                </div>
                <button onclick="toggleTheme()" class="p-3 rounded-full bg-sage-50 hover:bg-sage-100 dark:bg-sage-800 dark:hover:bg-sage-700 transition shadow-inner border border-sage-100 dark:border-sage-700 hidden md:block">
                    <svg class="w-5 h-5 text-sage-700 hidden dark:block" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
                    <svg class="w-5 h-5 text-yellow-500 block dark:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
                </button>
            </div>
        </header>

        <!-- Qur'an Navigation Tabs -->
        <nav class="max-w-5xl mx-auto px-4 py-8 overflow-x-auto hide-scrollbar">
            <div class="flex space-x-3">
                <button onclick="openTab('quran-concepts', 'quran')" class="quran-tab-btn active-tab bg-sage-600 text-white px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-md transition transform hover:-translate-y-0.5">1. Core Concepts</button>
                <button onclick="openTab('quran-types', 'quran')" class="quran-tab-btn bg-white text-sage-700 border border-sage-200 hover:bg-sage-50 dark:bg-sage-900 dark:text-sage-300 dark:border-sage-700 dark:hover:bg-sage-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">2. Types of Tafsir</button>
                <button onclick="openTab('quran-scholars', 'quran')" class="quran-tab-btn bg-white text-sage-700 border border-sage-200 hover:bg-sage-50 dark:bg-sage-900 dark:text-sage-300 dark:border-sage-700 dark:hover:bg-sage-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">3. Mufassirūn</button>
                <button onclick="openTab('quran-flashcards', 'quran')" class="quran-tab-btn bg-white text-sage-700 border border-sage-200 hover:bg-sage-50 dark:bg-sage-900 dark:text-sage-300 dark:border-sage-700 dark:hover:bg-sage-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">4. Flashcards</button>
            </div>
        </nav>

        <main class="max-w-5xl mx-auto px-4 pb-20">
            <!-- Quran: Concepts -->
            <div id="quran-concepts" class="quran-tab-content tab-content active space-y-6">
                <div class="p-8 rounded-3xl shadow-sm border-2 border-sage-100 bg-white dark:bg-sage-900 relative overflow-hidden">
                    <h3 class="text-2xl font-heading font-bold mb-2">1. Translation (التَّرْجَمَة)</h3>
                    <p class="mb-4 text-lg">Transferring the meaning of the Qur'an from Arabic into another language.</p>
                </div>
                <div class="p-8 rounded-3xl shadow-sm border-2 border-sage-100 bg-white dark:bg-sage-900 relative overflow-hidden">
                    <h3 class="text-2xl font-heading font-bold mb-4">2. Tafsir (التفسير)</h3>
                    <p class="text-lg font-medium">The study of the Qur'an to understand what Allah intends by its verses according to human ability.</p>
                </div>
                <div class="p-8 rounded-3xl shadow-sm border-2 border-sage-100 bg-white dark:bg-sage-900 relative overflow-hidden">
                    <h3 class="text-2xl font-heading font-bold mb-2">3. Tadabbur (التَّدَبُّر)</h3>
                    <p class="mb-4 text-lg">Reflecting deeply on the Qur'an and thinking about its lessons and guidance.</p>
                </div>
            </div>

            <!-- Quran: Types of Tafsir -->
            <div id="quran-types" class="quran-tab-content tab-content space-y-8">
                <div class="grid md:grid-cols-2 gap-6">
                    <div class="border-t-4 border-sage-500 bg-white dark:bg-sage-900 p-8 rounded-b-3xl shadow-sm">
                        <h3 class="font-heading font-bold text-2xl text-sage-700 dark:text-sage-300 mb-1">Tafsir bil-Ma'thūr</h3>
                        <p class="font-arabic text-xl mb-4 text-sage-500" dir="rtl">التَّفْسِيرُ بِالْمَأْثُور</p>
                        <p class="text-lg mb-6">Interpretation based on what comes from the Qur'an, Sunnah, or sayings of the Companions.</p>
                    </div>
                    <div class="border-t-4 border-yellow-600 bg-white dark:bg-sage-900 p-8 rounded-b-3xl shadow-sm">
                        <h3 class="font-heading font-bold text-2xl text-yellow-700 dark:text-yellow-500 mb-1">Tafsir bil-Ra'y</h3>
                        <p class="font-arabic text-xl mb-4 text-yellow-600" dir="rtl">التَّفْسِيرُ بِالرَّأْي</p>
                        <p class="text-lg mb-6">Interpretation through <strong>Ijtihad</strong> and qualified scholarly reasoning, based on knowledge and proper methodology.</p>
                    </div>
                </div>
            </div>

            <!-- Quran: Scholars Timeline -->
            <div id="quran-scholars" class="quran-tab-content tab-content space-y-8">
                <div class="relative max-w-3xl mx-auto pl-6 md:pl-8 py-4 border-l-4 border-sage-300 dark:border-sage-700">
                    <div class="mb-12 relative">
                        <div class="timeline-dot bg-sage-500"></div>
                        <div class="bg-white dark:bg-sage-900 p-6 rounded-2xl shadow-sm border border-sage-100 dark:border-sage-800 ml-4">
                            <span class="bg-sage-100 dark:bg-sage-800 text-sage-700 font-bold px-3 py-1 rounded-full text-xs uppercase mb-3 inline-block">1. Era of the Companions</span>
                            <p class="font-bold text-lg">'Abdullah ibn Mas'ud & 'Abdullah ibn 'Abbās</p>
                        </div>
                    </div>
                    <div class="mb-12 relative">
                        <div class="timeline-dot bg-sage-500"></div>
                        <div class="bg-white dark:bg-sage-900 p-6 rounded-2xl shadow-sm border border-sage-100 dark:border-sage-800 ml-4">
                            <span class="bg-sage-100 dark:bg-sage-800 text-sage-700 font-bold px-3 py-1 rounded-full text-xs uppercase mb-3 inline-block">3. Classical Scholars</span>
                            <p class="font-bold text-lg">Imām al-Tabarī, al-Rāzī, al-Qurtubi, Ibn Kathīr</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Quran: Flashcards -->
            <div id="quran-flashcards" class="quran-tab-content tab-content space-y-8">
                <div class="text-center mb-8"><h2 class="text-3xl font-heading font-bold mb-3">Concept Review</h2></div>
                <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6" id="quran-flashcardList">
                    <!-- Populated via JS -->
                </div>
            </div>
        </main>
    </div>

    <!-- Interactive Scripts -->
    <script>
        // --- 1. Global View Navigation ---
        function openView(viewId) {
            // Sembunyikan semua views
            document.querySelectorAll('.view-section').forEach(view => {
                view.classList.remove('active-view');
            });
            // Tunjukkan view yang dipilih
            document.getElementById(viewId).classList.add('active-view');
            
            // Tukar tema badan (Body Theme Change)
            const body = document.getElementById('mainBody');
            body.className = "transition-colors duration-500 min-h-screen font-sans"; // Reset kelas
            
            if(viewId === 'view-hadith') {
                body.classList.add('bg-nude-50', 'text-nude-800', 'dark:bg-nude-900', 'dark:text-nude-100');
            } else if (viewId === 'view-quran') {
                body.classList.add('bg-sand-50', 'text-sage-900', 'dark:bg-sage-950', 'dark:text-sage-100');
            } else { // view-home
                body.classList.add('bg-gray-50', 'text-gray-900', 'dark:bg-gray-900', 'dark:text-gray-100');
            }
            window.scrollTo(0, 0); // Scroll ke atas
        }

        // --- 2. Tab Navigation ---
        function openTab(tabId, module) {
            // Sembunyikan content tab module tersebut
            document.querySelectorAll(`.${module}-tab-content`).forEach(tab => tab.classList.remove('active'));
            
            // Reset butang tab module tersebut (warna bergantung kepada module)
            document.querySelectorAll(`.${module}-tab-btn`).forEach(btn => {
                if(module === 'hadith') {
                    btn.className = "hadith-tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5";
                } else {
                    btn.className = "quran-tab-btn bg-white text-sage-700 border border-sage-200 hover:bg-sage-50 dark:bg-sage-900 dark:text-sage-300 dark:border-sage-700 dark:hover:bg-sage-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5";
                }
            });
            
            // Aktifkan tab pilihan
            document.getElementById(tabId).classList.add('active');
            
            // Aktifkan butang pilihan (warna bergantung kepada module)
            if(module === 'hadith') {
                event.currentTarget.className = "hadith-tab-btn active-tab bg-nude-500 text-white px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-md transition transform hover:-translate-y-0.5";
            } else {
                event.currentTarget.className = "quran-tab-btn active-tab bg-sage-600 text-white px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-md transition transform hover:-translate-y-0.5";
            }
        }

        // --- 3. Interactive Tools ---
        function toggleAccordion(element) {
            const content = element.nextElementSibling;
            const icon = element.querySelector('.icon');
            if (content.classList.contains('expanded')) {
                content.classList.remove('expanded');
                icon.style.transform = 'rotate(0deg)';
            } else {
                content.classList.add('expanded');
                icon.style.transform = 'rotate(180deg)';
            }
        }

        function toggleFlip(element) { element.classList.toggle('flipped'); }

        // --- 4. Flashcards Data & Population ---
        const hadithTerms = [
            { term: "Hadith", meaning: "A report about the Prophet's sayings, actions, approvals, or descriptions." },
            { term: "'Ulum al-Hadith", meaning: "The science of studying and verifying Hadith." },
            { term: "'Adalah", meaning: "Narrator integrity and uprightness." },
            { term: "Dabt", meaning: "Narrator precision and accuracy." },
            { term: "Shudhudh", meaning: "An irregularity in a narration." },
            { term: "'Illah", meaning: "A hidden defect affecting authenticity." }
        ];

        const quranTerms = [
            { term: "Translation", meaning: "What do these words mean in another language?" },
            { term: "Tafsir", meaning: "What does this Qur'anic verse mean?" },
            { term: "Tadabbur", meaning: "What can I reflect on and learn?" },
            { term: "Bil-Ma'thūr", meaning: "What kind of sources explain it?" },
            { term: "Bil-Ra'y", meaning: "How can qualified scholarly reasoning explain it?" },
            { term: "Ittijāh", meaning: "What is the main focus of this Book of Tafsir?" }
        ];

        // Render Hadith Flashcards (Nude Theme)
        const hadithContainer = document.getElementById('hadith-flashcardList');
        hadithTerms.forEach(item => {
            hadithContainer.innerHTML += `
                <div class="flip-card cursor-pointer h-48" onclick="toggleFlip(this)">
                    <div class="flip-card-inner relative w-full h-full shadow-sm hover:shadow-md rounded-2xl transition-shadow">
                        <div class="flip-card-front bg-white dark:bg-nude-950 rounded-2xl flex items-center justify-center border border-nude-200 p-6">
                            <h4 class="font-heading font-bold text-nude-700 text-2xl text-center">${item.term}</h4>
                            <p class="absolute bottom-4 text-xs text-nude-400 font-bold uppercase tracking-wider">Click to flip ↺</p>
                        </div>
                        <div class="flip-card-back bg-nude-500 text-white rounded-2xl flex items-center justify-center p-8 text-center shadow-inner">
                            <p class="text-base font-medium leading-relaxed">${item.meaning}</p>
                        </div>
                    </div>
                </div>`;
        });

        // Render Quran Flashcards (Sage Theme)
        const quranContainer = document.getElementById('quran-flashcardList');
        quranTerms.forEach(item => {
            quranContainer.innerHTML += `
                <div class="flip-card cursor-pointer h-56" onclick="toggleFlip(this)">
                    <div class="flip-card-inner relative w-full h-full shadow-sm hover:shadow-md rounded-3xl transition-shadow">
                        <div class="flip-card-front bg-white dark:bg-sage-900 rounded-3xl flex items-center justify-center border-2 border-sage-100 p-6">
                            <h4 class="font-heading font-bold text-sage-700 dark:text-sage-300 text-2xl text-center leading-tight">${item.term}</h4>
                            <p class="absolute bottom-4 text-[10px] text-sage-400 font-bold uppercase tracking-widest bg-sage-50 px-3 py-1 rounded-full">Click to flip</p>
                        </div>
                        <div class="flip-card-back bg-sage-600 text-white rounded-3xl flex items-center justify-center p-8 text-center shadow-inner border-2 border-sage-500">
                            <p class="text-xl font-heading font-semibold leading-relaxed">"${item.meaning}"</p>
                        </div>
                    </div>
                </div>`;
        });

        // --- 5. Theme Toggle Logic ---
        function toggleTheme() {
            if (document.documentElement.classList.contains('dark')) {
                document.documentElement.classList.remove('dark');
                localStorage.theme = 'light';
            } else {
                document.documentElement.classList.add('dark');
                localStorage.theme = 'dark';
            }
        }

        // Init Theme
        if (localStorage.theme === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            document.documentElement.classList.add('dark');
        }
    </script>
</body>
</html>
