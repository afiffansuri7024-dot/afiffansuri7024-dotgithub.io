<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>'Ulum al-Hadith Revision</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        nude: {
                            50: '#FDFBF7',  // Background paling cerah
                            100: '#F6EFE6', // Background elemen
                            200: '#EAE0D3', // Garisan / Border
                            300: '#D6C5B3',
                            400: '#C2A38E',
                            500: '#B0886F', // Warna Utama (Butang/Accent)
                            600: '#946B54', // Tajuk Utama / Hover
                            700: '#755340', // Teks sekunder
                            800: '#543A2C', // Teks utama
                            900: '#34231A', // Background Dark Mode
                            950: '#241710'  // Kad Dark Mode
                        },
                        earth: {
                            green: '#748C70',
                            blue: '#698B94',
                            mustard: '#C19859',
                            terracotta: '#B66D5D'
                        }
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
    <!-- Google Fonts for Elegant Typography & Arabic Text -->
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Lora:ital,wght@0,400;0,600;0,700;1,400&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeIn 0.5s cubic-bezier(0.16, 1, 0.3, 1); }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        /* Accordion Styles */
        .accordion-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.4s ease-out, padding 0.4s ease;
        }
        .accordion-content.expanded {
            max-height: 500px;
            padding-top: 1rem;
            padding-bottom: 1.25rem;
        }
        
        /* Flip Card Styles */
        .flip-card { perspective: 1000px; }
        .flip-card-inner {
            transition: transform 0.6s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
        }
        .flip-card.flipped .flip-card-inner {
            transform: rotateY(180deg);
        }
        .flip-card-front, .flip-card-back {
            backface-visibility: hidden;
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
        }
        .flip-card-back {
            transform: rotateY(180deg);
        }
    </style>
</head>
<body class="bg-nude-50 text-nude-800 dark:bg-nude-900 dark:text-nude-100 transition-colors duration-300 min-h-screen font-sans">

    <!-- Header -->
    <header class="bg-white/80 backdrop-blur-md border-b border-nude-200 dark:bg-nude-950/80 dark:border-nude-800 sticky top-0 z-10 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 py-5 flex justify-between items-center">
            <div>
                <h1 class="text-3xl font-bold font-heading text-nude-600 dark:text-nude-400">'Ulum al-Hadith</h1>
                <p class="text-sm text-nude-500 dark:text-nude-300 font-medium tracking-wide uppercase mt-1 text-[11px]">Status of Hadith - Revision Notes</p>
            </div>
            <button id="themeToggle" class="p-3 rounded-full bg-nude-100 hover:bg-nude-200 dark:bg-nude-800 dark:hover:bg-nude-700 transition shadow-inner">
                <!-- Moon Icon -->
                <svg class="w-5 h-5 text-nude-700 hidden dark:block" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
                <!-- Sun Icon -->
                <svg class="w-5 h-5 text-nude-500 block dark:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
            </button>
        </div>
    </header>

    <!-- Navigation Tabs -->
    <nav class="max-w-5xl mx-auto px-4 py-8 overflow-x-auto hide-scrollbar">
        <div class="flex space-x-3">
            <button onclick="openTab('intro')" class="tab-btn active-tab bg-nude-500 text-white px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-md transition transform hover:-translate-y-0.5">1. Intro</button>
            <button onclick="openTab('verification')" class="tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">2. Verification</button>
            <button onclick="openTab('sahih')" class="tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">3. Criteria & Books</button>
            <button onclick="openTab('classification')" class="tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">4. Classifications</button>
            <button onclick="openTab('glossary')" class="tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5">5. Flashcards</button>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="max-w-5xl mx-auto px-4 pb-20">
        
        <!-- Tab 1: Intro -->
        <div id="intro" class="tab-content active space-y-8">
            <div class="p-8 rounded-2xl shadow-sm border bg-white border-nude-100 dark:bg-nude-950 dark:border-nude-800">
                <h2 class="text-3xl font-heading font-bold mb-4 text-nude-900 dark:text-nude-100">What Is Hadith?</h2>
                <p class="mb-4 text-lg leading-relaxed text-nude-700 dark:text-nude-300">A <strong>Hadith (الحديث)</strong> is a report about the sayings, actions, approvals, or descriptions of Prophet Muhammad ﷺ.</p>
                <p class="text-lg leading-relaxed text-nude-700 dark:text-nude-300"><strong>'Ulum al-Hadith (علوم الحديث)</strong> is the science that studies Hadith, including its transmission, narrators, and authenticity.</p>
            </div>
            
            <div class="mt-8">
                <h2 class="text-2xl font-heading font-bold mb-4 text-nude-900 dark:text-nude-100">The Two Main Components <span class="text-sm font-sans font-normal text-nude-500 ml-2">(Click to open)</span></h2>
                <div class="space-y-4">
                    <!-- Accordion 1 -->
                    <div class="border rounded-2xl border-nude-200 dark:border-nude-800 bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900 transition">
                            <h3 class="font-bold text-xl text-nude-600 dark:text-nude-400">1. Sanad (السند)</h3>
                            <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-6 bg-white dark:bg-nude-950 text-nude-700 dark:text-nude-300">
                            <p class="mb-2 text-lg">The <strong>chain of narrators</strong> who transmitted a Hadith from one person to another.</p>
                            <p class="text-lg">It helps scholars investigate where a report came from and whether its transmission is reliable.</p>
                        </div>
                    </div>

                    <!-- Accordion 2 -->
                    <div class="border rounded-2xl border-nude-200 dark:border-nude-800 bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900 transition">
                            <h3 class="font-bold text-xl text-nude-600 dark:text-nude-400">2. Matn (المتن)</h3>
                            <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-6 bg-white dark:bg-nude-950 text-nude-700 dark:text-nude-300">
                            <p class="mb-2 text-lg">The <strong>actual text or content</strong> of the Hadith.</p>
                            <p class="text-lg">It contains the reported saying, action, approval, or description of the Prophet ﷺ.</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Example Section -->
            <div class="p-8 mt-8 rounded-3xl border-2 border-nude-300 bg-nude-100 dark:bg-nude-900 dark:border-nude-700 shadow-sm relative overflow-hidden">
                <div class="absolute -top-10 -right-10 w-40 h-40 bg-nude-200 dark:bg-nude-800 rounded-full opacity-50 blur-3xl"></div>
                <h3 class="font-heading font-bold text-xl mb-6 text-center text-nude-800 dark:text-nude-200 relative z-10">Example: Sahih al-Bukhari 5027</h3>
                <div class="text-center p-8 bg-white/70 backdrop-blur-sm dark:bg-nude-950/70 rounded-2xl shadow-sm mb-2 relative z-10">
                    <p class="text-4xl md:text-5xl font-arabic mb-6 text-nude-800 dark:text-nude-100 leading-relaxed" dir="rtl">خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ</p>
                    <p class="italic text-lg md:text-xl font-medium text-nude-600 dark:text-nude-300">"The best among you are those who learn the Qur'an and teach it."</p>
                </div>
            </div>
        </div>

        <!-- Tab 2: Verification -->
        <div id="verification" class="tab-content space-y-6">
            <div class="text-center mb-10">
                <h2 class="text-3xl font-heading font-bold mb-3 text-nude-900 dark:text-nude-100">Verification of Hadith</h2>
                <p class="text-nude-600 dark:text-nude-400 text-lg">Click on each area below to reveal what Muhaddithun investigate.</p>
            </div>
            
            <div class="space-y-5">
                <!-- Verif 1 -->
                <div class="border border-nude-200 rounded-2xl shadow-sm overflow-hidden hover:shadow-md hover:border-nude-400 transition bg-white dark:bg-nude-950 dark:border-nude-800">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-6 border-b border-transparent dark:border-transparent">
                        <div class="flex items-center space-x-5">
                            <span class="bg-nude-100 text-nude-600 dark:bg-nude-800 dark:text-nude-300 font-bold px-4 py-1.5 rounded-full text-sm">1</span>
                            <h3 class="font-bold font-heading text-2xl text-nude-800 dark:text-nude-100">'Adalah (العدالة) - Trustworthiness</h3>
                        </div>
                        <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-8 bg-nude-50 dark:bg-nude-900 text-lg text-nude-700 dark:text-nude-300 border-t border-nude-100 dark:border-nude-800">
                        <p>Scholars study whether each narrator has the required <strong>integrity and upright character</strong>. They investigate the narrator's reputation, honesty, and reliability in transmitting reports.</p>
                    </div>
                </div>

                <!-- Verif 2 -->
                <div class="border border-nude-200 rounded-2xl shadow-sm overflow-hidden hover:shadow-md hover:border-nude-400 transition bg-white dark:bg-nude-950 dark:border-nude-800">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-6">
                        <div class="flex items-center space-x-5">
                            <span class="bg-nude-100 text-nude-600 dark:bg-nude-800 dark:text-nude-300 font-bold px-4 py-1.5 rounded-full text-sm">2</span>
                            <h3 class="font-bold font-heading text-2xl text-nude-800 dark:text-nude-100">Dabt (الضبط) - Precision & Memory</h3>
                        </div>
                        <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-8 bg-nude-50 dark:bg-nude-900 text-lg text-nude-700 dark:text-nude-300 border-t border-nude-100 dark:border-nude-800">
                        <p>Scholars examine whether narrators accurately remember, record, and transmit what they heard. <br><br><span class="inline-block px-3 py-1 bg-nude-200 dark:bg-nude-800 rounded text-sm font-semibold mt-2">Note</span> <em>A narrator might be honest but have a weak memory. Therefore, honesty alone is not enough.</em></p>
                    </div>
                </div>

                <!-- Verif 3 -->
                <div class="border border-nude-200 rounded-2xl shadow-sm overflow-hidden hover:shadow-md hover:border-nude-400 transition bg-white dark:bg-nude-950 dark:border-nude-800">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-6">
                        <div class="flex items-center space-x-5">
                            <span class="bg-nude-100 text-nude-600 dark:bg-nude-800 dark:text-nude-300 font-bold px-4 py-1.5 rounded-full text-sm">3</span>
                            <h3 class="font-bold font-heading text-2xl text-nude-800 dark:text-nude-100">Ittisal al-Sanad (اتصال السند)</h3>
                        </div>
                        <svg class="icon w-6 h-6 text-nude-400 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-8 bg-nude-50 dark:bg-nude-900 text-lg text-nude-700 dark:text-nude-300 border-t border-nude-100 dark:border-nude-800">
                        <p>Scholars examine whether the chain is connected and whether each narrator received the report directly from the preceding narrator in the chain. If a link is missing, it cannot be Sahih.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Tab 3: Sahih Criteria & Kutub al-Sittah -->
        <div id="sahih" class="tab-content space-y-10">
            <div>
                <h2 class="text-3xl font-heading font-bold mb-3 text-nude-900 dark:text-nude-100">The 5 Criteria of Sahih Hadith</h2>
                <p class="text-nude-600 dark:text-nude-400 mb-6 text-lg">A Hadith is only Sahih if it meets ALL 5 criteria below.</p>
                
                <div class="space-y-4">
                    <!-- Criteria Array -->
                    <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900">
                            <h3 class="font-bold text-lg text-nude-800 dark:text-nude-200"><span class="mr-3 text-nude-400">01.</span> Continuous Chain (اتصال السند)</h3>
                            <svg class="icon w-5 h-5 text-nude-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100 dark:border-nude-800"><p class="text-lg">The chain of narrators is fully connected from start to finish.</p></div>
                    </div>

                    <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900">
                            <h3 class="font-bold text-lg text-nude-800 dark:text-nude-200"><span class="mr-3 text-nude-400">02.</span> Uprightness (العدالة)</h3>
                            <svg class="icon w-5 h-5 text-nude-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100 dark:border-nude-800"><p class="text-lg">All narrators possess the required integrity and upright Islamic character.</p></div>
                    </div>

                    <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900">
                            <h3 class="font-bold text-lg text-nude-800 dark:text-nude-200"><span class="mr-3 text-nude-400">03.</span> Precision & Accuracy (ضبط الرواة)</h3>
                            <svg class="icon w-5 h-5 text-nude-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100 dark:border-nude-800"><p class="text-lg">All narrators demonstrate the required accuracy and strong memory in transmitting the report.</p></div>
                    </div>

                    <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900">
                            <h3 class="font-bold text-lg text-nude-800 dark:text-nude-200"><span class="mr-3 text-nude-400">04.</span> No Irregularity (عدم الشذوذ)</h3>
                            <svg class="icon w-5 h-5 text-nude-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100 dark:border-nude-800"><p class="text-lg">The narration does not contradict a stronger, more reliable report.</p></div>
                    </div>

                    <div class="border border-nude-200 rounded-2xl bg-white dark:bg-nude-950 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 hover:bg-nude-50 dark:hover:bg-nude-900">
                            <h3 class="font-bold text-lg text-nude-800 dark:text-nude-200"><span class="mr-3 text-nude-400">05.</span> No Hidden Defects (عدم العلة)</h3>
                            <svg class="icon w-5 h-5 text-nude-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-12 bg-nude-50 dark:bg-nude-900 border-t border-nude-100 dark:border-nude-800"><p class="text-lg">The narration has no hidden defect ('Illah) that undermines its authenticity, which only advanced scholars can detect.</p></div>
                    </div>
                </div>
            </div>
            
            <div class="p-8 rounded-3xl border border-nude-200 bg-white dark:bg-nude-950 dark:border-nude-800 shadow-sm">
                <h2 class="text-2xl font-heading font-bold mb-6 text-center text-nude-900 dark:text-nude-100">Kutub al-Sittah (The Six Books)</h2>
                <div class="grid grid-cols-2 md:grid-cols-3 gap-4 text-center">
                    <div class="p-5 bg-nude-50 dark:bg-nude-900 rounded-2xl border border-nude-100 dark:border-nude-800 font-bold text-nude-700 dark:text-nude-300">Sahih al-Bukhari</div>
                    <div class="p-5 bg-nude-50 dark:bg-nude-900 rounded-2xl border border-nude-100 dark:border-nude-800 font-bold text-nude-700 dark:text-nude-300">Sahih Muslim</div>
                    <div class="p-5 bg-nude-50 dark:bg-nude-900 rounded-2xl border border-nude-100 dark:border-nude-800 font-bold text-nude-700 dark:text-nude-300">Sunan Abi Dawud</div>
                    <div class="p-5 bg-nude-50 dark:bg-nude-900 rounded-2xl border border-nude-100 dark:border-nude-800 font-bold text-nude-700 dark:text-nude-300">Sunan al-Tirmidhi</div>
                    <div class="p-5 bg-nude-50 dark:bg-nude-900 rounded-2xl border border-nude-100 dark:border-nude-800 font-bold text-nude-700 dark:text-nude-300">Sunan al-Nasa'i</div>
                    <div class="p-5 bg-nude-50 dark:bg-nude-900 rounded-2xl border border-nude-100 dark:border-nude-800 font-bold text-nude-700 dark:text-nude-300">Sunan Ibn Majah</div>
                </div>
            </div>
        </div>

        <!-- Tab 4: Classification -->
        <div id="classification" class="tab-content space-y-8">
            <div class="text-center mb-8">
                <h2 class="text-3xl font-heading font-bold mb-3 text-nude-900 dark:text-nude-100">The 4 Hadith Classifications</h2>
            </div>
            
            <div class="grid md:grid-cols-2 gap-6">
                <!-- Sahih -->
                <div class="border-t-4 border-earth-green bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm hover:shadow-md transition duration-300">
                    <h3 class="font-heading font-bold text-3xl text-earth-green mb-2">Sahih (صحيح)</h3>
                    <p class="font-bold text-nude-400 tracking-wide uppercase text-xs mb-5">Authentic</p>
                    <p class="text-lg text-nude-800 dark:text-nude-200">Meets all five criteria of Sahih. It is the highest standard of reliability.</p>
                </div>
                <!-- Hasan -->
                <div class="border-t-4 border-earth-blue bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm hover:shadow-md transition duration-300">
                    <h3 class="font-heading font-bold text-3xl text-earth-blue mb-2">Hasan (حسن)</h3>
                    <p class="font-bold text-nude-400 tracking-wide uppercase text-xs mb-5">Good / Acceptable</p>
                    <p class="text-lg text-nude-800 dark:text-nude-200">Meets the essential conditions of acceptance, but narrator precision (Dabt) is comparatively lower.</p>
                </div>
                <!-- Da'if -->
                <div class="border-t-4 border-earth-mustard bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm hover:shadow-md transition duration-300">
                    <h3 class="font-heading font-bold text-3xl text-earth-mustard mb-2">Da'if (ضعيف)</h3>
                    <p class="font-bold text-nude-400 tracking-wide uppercase text-xs mb-5">Weak</p>
                    <p class="text-lg text-nude-800 dark:text-nude-200">Does not meet one or more criteria. <span class="italic text-nude-500">Note: A weak Hadith is not automatically fabricated.</span></p>
                </div>
                <!-- Mawdu' -->
                <div class="border-t-4 border-earth-terracotta bg-white dark:bg-nude-950 p-8 rounded-b-2xl shadow-sm hover:shadow-md transition duration-300">
                    <h3 class="font-heading font-bold text-3xl text-earth-terracotta mb-2">Mawdu' (موضوع)</h3>
                    <p class="font-bold text-nude-400 tracking-wide uppercase text-xs mb-5">Fabricated</p>
                    <p class="text-lg text-nude-800 dark:text-nude-200">A report invented or falsely attributed to the Prophet. It MUST NOT be presented as authentic.</p>
                </div>
            </div>
            
            <div class="mt-10 p-8 bg-nude-100 dark:bg-nude-900 border border-nude-200 dark:border-nude-800 rounded-3xl shadow-sm relative">
                <h3 class="font-heading font-bold text-2xl mb-6 text-center text-nude-900 dark:text-nude-100">Why Were Hadith Fabricated?</h3>
                <ul class="grid sm:grid-cols-2 gap-4 text-base font-medium">
                    <li class="bg-white dark:bg-nude-950 p-4 rounded-xl shadow-sm">🏛️ <strong class="text-nude-700 dark:text-nude-300">Political Motives:</strong> To support a ruler.</li>
                    <li class="bg-white dark:bg-nude-950 p-4 rounded-xl shadow-sm">📜 <strong class="text-nude-700 dark:text-nude-300">Sectarian Motives:</strong> To support own beliefs.</li>
                    <li class="bg-white dark:bg-nude-950 p-4 rounded-xl shadow-sm">🤝 <strong class="text-nude-700 dark:text-nude-300">Tribal Pride:</strong> To praise one's community.</li>
                    <li class="bg-white dark:bg-nude-950 p-4 rounded-xl shadow-sm">💰 <strong class="text-nude-700 dark:text-nude-300">Personal Gain:</strong> For money or influence.</li>
                    <li class="bg-white/70 dark:bg-nude-950/70 p-4 rounded-xl shadow-sm sm:col-span-2 text-center border border-earth-terracotta/30">⚠️ <strong class="text-earth-terracotta">Misguided Religious Zeal:</strong> Inventing reports to encourage good deeds (Strictly prohibited).</li>
                </ul>
            </div>
        </div>

        <!-- Tab 5: Glossary (Interactive Flashcards) -->
        <div id="glossary" class="tab-content space-y-8">
            <div class="text-center mb-8">
                <h2 class="text-3xl font-heading font-bold mb-3 text-nude-900 dark:text-nude-100">Interactive Flashcards</h2>
                <p class="text-nude-600 dark:text-nude-400 text-lg">Click on any card to flip it and reveal the meaning. Great for memorization!</p>
            </div>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6" id="glossaryList">
                <!-- Javascript will populate the flip cards here -->
            </div>
        </div>
    </main>

    <!-- Interactive Scripts -->
    <script>
        // Accordion Toggle Function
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

        // Flip Card Toggle Function
        function toggleFlip(element) {
            element.classList.toggle('flipped');
        }

        // Glossary Data
        const terms = [
            { term: "Hadith", meaning: "A report about the Prophet's sayings, actions, approvals, or descriptions." },
            { term: "'Ulum al-Hadith", meaning: "The science of studying and verifying Hadith." },
            { term: "Sanad", meaning: "The chain of narrators." },
            { term: "Matn", meaning: "The text of the Hadith." },
            { term: "Muhaddith", meaning: "Hadith scholar." },
            { term: "'Adalah", meaning: "Narrator integrity and uprightness." },
            { term: "Dabt", meaning: "Narrator precision and accuracy." },
            { term: "Ittisal al-Sanad", meaning: "Continuity of the chain." },
            { term: "Shudhudh", meaning: "An irregularity in a narration." },
            { term: "'Illah", meaning: "A hidden defect affecting authenticity." },
            { term: "'Ilm al-Rijal", meaning: "The study of narrators and their biographies." }
        ];

        // Populate Glossary Flip Cards
        const glossaryContainer = document.getElementById('glossaryList');
        terms.forEach(item => {
            glossaryContainer.innerHTML += `
                <div class="flip-card cursor-pointer h-48" onclick="toggleFlip(this)">
                    <div class="flip-card-inner relative w-full h-full shadow-sm hover:shadow-md rounded-2xl transition-shadow">
                        <!-- Front of Card -->
                        <div class="flip-card-front bg-white dark:bg-nude-950 rounded-2xl flex items-center justify-center border border-nude-200 dark:border-nude-800 p-6">
                            <h4 class="font-heading font-bold text-nude-700 dark:text-nude-300 text-2xl text-center">${item.term}</h4>
                            <p class="absolute bottom-4 text-xs text-nude-400 font-bold uppercase tracking-wider">Click to flip ↺</p>
                        </div>
                        <!-- Back of Card -->
                        <div class="flip-card-back bg-nude-500 dark:bg-nude-700 text-white rounded-2xl flex items-center justify-center p-8 text-center shadow-inner">
                            <p class="text-base md:text-lg font-medium leading-relaxed">${item.meaning}</p>
                        </div>
                    </div>
                </div>
            `;
        });

        // Tab Navigation Logic
        function openTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
            
            // Reset all tabs UI
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.className = "tab-btn bg-white text-nude-600 border border-nude-200 hover:bg-nude-100 dark:bg-nude-950 dark:text-nude-300 dark:border-nude-800 dark:hover:bg-nude-800 px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-sm transition transform hover:-translate-y-0.5";
            });
            
            // Activate selected tab
            document.getElementById(tabId).classList.add('active');
            event.currentTarget.className = "tab-btn active-tab bg-nude-500 text-white px-6 py-2.5 rounded-full text-sm font-bold whitespace-nowrap shadow-md transition transform hover:-translate-y-0.5";
        }

        // Dark Mode Logic
        const themeToggleBtn = document.getElementById('themeToggle');
        
        if (localStorage.theme === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            document.documentElement.classList.add('dark');
        } else {
            document.documentElement.classList.remove('dark');
        }

        themeToggleBtn.addEventListener('click', () => {
            if (document.documentElement.classList.contains('dark')) {
                document.documentElement.classList.remove('dark');
                localStorage.theme = 'light';
            } else {
                document.documentElement.classList.add('dark');
                localStorage.theme = 'dark';
            }
        });
    </script>
</body>
</html>
