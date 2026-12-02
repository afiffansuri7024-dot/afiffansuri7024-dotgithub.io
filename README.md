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
                    fontFamily: {
                        arabic: ['"Amiri"', 'serif'],
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts for Arabic Text -->
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&display=swap" rel="stylesheet">
    <style>
        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeIn 0.4s; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }
        
        /* Accordion Styles */
        .accordion-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease-out, padding 0.3s ease;
        }
        .accordion-content.expanded {
            max-height: 500px;
            padding-top: 1rem;
            padding-bottom: 1rem;
        }
        
        /* Flip Card Styles */
        .flip-card { perspective: 1000px; }
        .flip-card-inner {
            transition: transform 0.5s;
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
<body class="bg-gray-50 text-gray-900 dark:bg-gray-900 dark:text-gray-100 transition-colors duration-300 min-h-screen">

    <!-- Header -->
    <header class="bg-white border-b border-gray-200 dark:bg-gray-800 dark:border-gray-700 sticky top-0 z-10 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 py-4 flex justify-between items-center">
            <div>
                <h1 class="text-2xl font-bold text-blue-600 dark:text-blue-400">'Ulum al-Hadith Revision</h1>
                <p class="text-sm text-gray-600 dark:text-gray-400 font-medium">Status of Hadith - From Sahih to Fabricated</p>
            </div>
            <button id="themeToggle" class="p-3 rounded-full bg-gray-100 hover:bg-gray-200 dark:bg-gray-700 dark:hover:bg-gray-600 transition shadow-inner">
                <!-- Moon Icon -->
                <svg class="w-5 h-5 text-gray-600 hidden dark:block" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
                <!-- Sun Icon -->
                <svg class="w-5 h-5 text-yellow-400 block dark:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
            </button>
        </div>
    </header>

    <!-- Navigation Tabs -->
    <nav class="max-w-5xl mx-auto px-4 py-6 overflow-x-auto">
        <div class="flex space-x-2">
            <button onclick="openTab('intro')" class="tab-btn active-tab bg-blue-600 text-white px-5 py-2.5 rounded-lg text-sm font-bold whitespace-nowrap shadow-md">1. Intro</button>
            <button onclick="openTab('verification')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-5 py-2.5 rounded-lg text-sm font-bold whitespace-nowrap shadow-sm">2. Verification</button>
            <button onclick="openTab('sahih')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-5 py-2.5 rounded-lg text-sm font-bold whitespace-nowrap shadow-sm">3. Criteria & Books</button>
            <button onclick="openTab('classification')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-5 py-2.5 rounded-lg text-sm font-bold whitespace-nowrap shadow-sm">4. Classifications</button>
            <button onclick="openTab('glossary')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-5 py-2.5 rounded-lg text-sm font-bold whitespace-nowrap shadow-sm">5. Flashcards</button>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="max-w-5xl mx-auto px-4 pb-16">
        
        <!-- Tab 1: Intro -->
        <div id="intro" class="tab-content active space-y-6">
            <div class="p-8 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-800 dark:border-gray-700">
                <h2 class="text-2xl font-bold mb-4">What Is Hadith?</h2>
                <p class="mb-4 text-lg">A <strong>Hadith (الحديث)</strong> is a report about the sayings, actions, approvals, or descriptions of Prophet Muhammad ﷺ.</p>
                <p class="text-lg"><strong>'Ulum al-Hadith (علوم الحديث)</strong> is the science that studies Hadith, including its transmission, narrators, and authenticity.</p>
            </div>
            
            <h2 class="text-xl font-bold mt-8 mb-2">The Two Main Components (Click to open)</h2>
            <div class="space-y-3">
                <!-- Accordion 1 -->
                <div class="border rounded-lg border-gray-200 dark:border-gray-700 bg-white dark:bg-gray-800 shadow-sm overflow-hidden">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-4 bg-gray-50 hover:bg-gray-100 dark:bg-gray-700 dark:hover:bg-gray-600 transition">
                        <h3 class="font-bold text-lg text-blue-600 dark:text-blue-400">1. Sanad (السند)</h3>
                        <svg class="icon w-5 h-5 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-4 bg-white dark:bg-gray-800 text-gray-700 dark:text-gray-300">
                        <p class="mb-2">The <strong>chain of narrators</strong> who transmitted a Hadith from one person to another.</p>
                        <p>It helps scholars investigate where a report came from and whether its transmission is reliable.</p>
                    </div>
                </div>

                <!-- Accordion 2 -->
                <div class="border rounded-lg border-gray-200 dark:border-gray-700 bg-white dark:bg-gray-800 shadow-sm overflow-hidden">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-4 bg-gray-50 hover:bg-gray-100 dark:bg-gray-700 dark:hover:bg-gray-600 transition">
                        <h3 class="font-bold text-lg text-blue-600 dark:text-blue-400">2. Matn (المتن)</h3>
                        <svg class="icon w-5 h-5 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-4 bg-white dark:bg-gray-800 text-gray-700 dark:text-gray-300">
                        <p class="mb-2">The <strong>actual text or content</strong> of the Hadith.</p>
                        <p>It contains the reported saying, action, approval, or description of the Prophet ﷺ.</p>
                    </div>
                </div>
            </div>

            <!-- Example Section -->
            <div class="p-6 mt-6 rounded-xl border-l-4 border-blue-500 bg-blue-50 dark:bg-gray-800 dark:border-blue-400 shadow-sm">
                <h3 class="font-bold text-lg mb-4 text-center">Example: Sahih al-Bukhari 5027</h3>
                <div class="text-center p-6 bg-white dark:bg-gray-900 rounded-lg shadow-inner mb-6">
                    <p class="text-4xl font-arabic mb-4 text-blue-800 dark:text-blue-300" dir="rtl">خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ</p>
                    <p class="italic text-lg font-medium">"The best among you are those who learn the Qur'an and teach it."</p>
                </div>
            </div>
        </div>

        <!-- Tab 2: Verification -->
        <div id="verification" class="tab-content space-y-6">
            <div class="text-center mb-6">
                <h2 class="text-2xl font-bold mb-2">How Do Scholars Verify Hadith?</h2>
                <p class="text-gray-600 dark:text-gray-400">Click on each area below to reveal what Muhaddithun (Scholars) investigate.</p>
            </div>
            
            <div class="space-y-4">
                <!-- Verif 1 -->
                <div class="border-2 border-transparent rounded-xl shadow-sm overflow-hidden hover:border-blue-300 transition">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 bg-white dark:bg-gray-800 border-b dark:border-gray-700">
                        <div class="flex items-center space-x-4">
                            <span class="bg-blue-100 text-blue-700 dark:bg-blue-900 dark:text-blue-300 font-bold px-3 py-1 rounded-full text-sm">1</span>
                            <h3 class="font-bold text-xl">'Adalah (العدالة) - Trustworthiness</h3>
                        </div>
                        <svg class="icon w-6 h-6 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-6 bg-gray-50 dark:bg-gray-900 text-lg">
                        <p>Scholars study whether each narrator has the required <strong>integrity and upright character</strong>. They investigate the narrator's reputation, honesty, and reliability in transmitting reports.</p>
                    </div>
                </div>

                <!-- Verif 2 -->
                <div class="border-2 border-transparent rounded-xl shadow-sm overflow-hidden hover:border-blue-300 transition">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 bg-white dark:bg-gray-800 border-b dark:border-gray-700">
                        <div class="flex items-center space-x-4">
                            <span class="bg-blue-100 text-blue-700 dark:bg-blue-900 dark:text-blue-300 font-bold px-3 py-1 rounded-full text-sm">2</span>
                            <h3 class="font-bold text-xl">Dabt (الضبط) - Precision and Memory</h3>
                        </div>
                        <svg class="icon w-6 h-6 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-6 bg-gray-50 dark:bg-gray-900 text-lg">
                        <p>Scholars examine whether narrators accurately remember, record, and transmit what they heard. <br><br><em>Note: A narrator might be honest but have a weak memory. Therefore, honesty alone is not enough.</em></p>
                    </div>
                </div>

                <!-- Verif 3 -->
                <div class="border-2 border-transparent rounded-xl shadow-sm overflow-hidden hover:border-blue-300 transition">
                    <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-5 bg-white dark:bg-gray-800 border-b dark:border-gray-700">
                        <div class="flex items-center space-x-4">
                            <span class="bg-blue-100 text-blue-700 dark:bg-blue-900 dark:text-blue-300 font-bold px-3 py-1 rounded-full text-sm">3</span>
                            <h3 class="font-bold text-xl">Ittisal al-Sanad (اتصال السند) - Continuity</h3>
                        </div>
                        <svg class="icon w-6 h-6 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </div>
                    <div class="accordion-content px-6 bg-gray-50 dark:bg-gray-900 text-lg">
                        <p>Scholars examine whether the chain is connected and whether each narrator received the report directly from the preceding narrator in the chain. If a link is missing, it cannot be Sahih.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Tab 3: Sahih Criteria & Kutub al-Sittah -->
        <div id="sahih" class="tab-content space-y-8">
            <div>
                <h2 class="text-2xl font-bold mb-2">The 5 Criteria of Sahih Hadith</h2>
                <p class="text-gray-600 dark:text-gray-400 mb-4">A Hadith is only Sahih if it meets ALL 5 criteria below. (Click to reveal details)</p>
                
                <div class="space-y-3">
                    <!-- Criteria Array -->
                    <div class="border rounded-lg bg-white dark:bg-gray-800 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-4 hover:bg-gray-50 dark:hover:bg-gray-700">
                            <h3 class="font-bold text-lg"><span class="mr-2 text-blue-500">1.</span> Continuous Chain (اتصال السند)</h3>
                            <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-10 bg-gray-50 dark:bg-gray-900"><p>The chain of narrators is fully connected from start to finish.</p></div>
                    </div>

                    <div class="border rounded-lg bg-white dark:bg-gray-800 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-4 hover:bg-gray-50 dark:hover:bg-gray-700">
                            <h3 class="font-bold text-lg"><span class="mr-2 text-blue-500">2.</span> Uprightness (العدالة)</h3>
                            <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-10 bg-gray-50 dark:bg-gray-900"><p>All narrators possess the required integrity and upright Islamic character.</p></div>
                    </div>

                    <div class="border rounded-lg bg-white dark:bg-gray-800 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-4 hover:bg-gray-50 dark:hover:bg-gray-700">
                            <h3 class="font-bold text-lg"><span class="mr-2 text-blue-500">3.</span> Precision & Accuracy (ضبط الرواة)</h3>
                            <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-10 bg-gray-50 dark:bg-gray-900"><p>All narrators demonstrate the required accuracy and strong memory in transmitting the report.</p></div>
                    </div>

                    <div class="border rounded-lg bg-white dark:bg-gray-800 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-4 hover:bg-gray-50 dark:hover:bg-gray-700">
                            <h3 class="font-bold text-lg"><span class="mr-2 text-blue-500">4.</span> Freedom from Irregularity (عدم الشذوذ)</h3>
                            <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-10 bg-gray-50 dark:bg-gray-900"><p>The narration does not contradict a stronger, more reliable report.</p></div>
                    </div>

                    <div class="border rounded-lg bg-white dark:bg-gray-800 shadow-sm overflow-hidden">
                        <div onclick="toggleAccordion(this)" class="cursor-pointer flex justify-between items-center p-4 hover:bg-gray-50 dark:hover:bg-gray-700">
                            <h3 class="font-bold text-lg"><span class="mr-2 text-blue-500">5.</span> Freedom from Hidden Defects (عدم العلة)</h3>
                            <svg class="icon w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </div>
                        <div class="accordion-content px-10 bg-gray-50 dark:bg-gray-900"><p>The narration has no hidden defect ('Illah) that undermines its authenticity, which only advanced scholars can detect.</p></div>
                    </div>
                </div>
            </div>
            
            <div class="p-6 rounded-xl border border-gray-200 bg-white dark:bg-gray-800 dark:border-gray-700 shadow-sm">
                <h2 class="text-xl font-bold mb-4 text-center border-b pb-2 dark:border-gray-700">Kutub al-Sittah (The Six Books)</h2>
                <div class="grid md:grid-cols-3 gap-4 text-center mt-6">
                    <div class="p-4 bg-gray-50 dark:bg-gray-700 rounded-lg shadow font-bold text-blue-600 dark:text-blue-300">1. Sahih al-Bukhari</div>
                    <div class="p-4 bg-gray-50 dark:bg-gray-700 rounded-lg shadow font-bold text-blue-600 dark:text-blue-300">2. Sahih Muslim</div>
                    <div class="p-4 bg-gray-50 dark:bg-gray-700 rounded-lg shadow font-bold text-blue-600 dark:text-blue-300">3. Sunan Abi Dawud</div>
                    <div class="p-4 bg-gray-50 dark:bg-gray-700 rounded-lg shadow font-bold text-blue-600 dark:text-blue-300">4. Sunan al-Tirmidhi</div>
                    <div class="p-4 bg-gray-50 dark:bg-gray-700 rounded-lg shadow font-bold text-blue-600 dark:text-blue-300">5. Sunan al-Nasa'i</div>
                    <div class="p-4 bg-gray-50 dark:bg-gray-700 rounded-lg shadow font-bold text-blue-600 dark:text-blue-300">6. Sunan Ibn Majah</div>
                </div>
            </div>
        </div>

        <!-- Tab 4: Classification -->
        <div id="classification" class="tab-content space-y-6">
            <h2 class="text-2xl font-bold mb-4 text-center">The 4 Hadith Classifications</h2>
            <div class="grid md:grid-cols-2 gap-6">
                <!-- Sahih -->
                <div class="border-t-4 border-green-500 bg-white dark:bg-gray-800 p-6 rounded-b-xl shadow-md hover:-translate-y-1 transition duration-300">
                    <h3 class="font-bold text-2xl text-green-600 mb-2">Sahih (صحيح)</h3>
                    <p class="font-semibold text-gray-500 dark:text-gray-400 mb-4">Authentic</p>
                    <p>Meets all five criteria of Sahih. It is the highest standard of reliability.</p>
                </div>
                <!-- Hasan -->
                <div class="border-t-4 border-blue-500 bg-white dark:bg-gray-800 p-6 rounded-b-xl shadow-md hover:-translate-y-1 transition duration-300">
                    <h3 class="font-bold text-2xl text-blue-600 mb-2">Hasan (حسن)</h3>
                    <p class="font-semibold text-gray-500 dark:text-gray-400 mb-4">Good / Acceptable</p>
                    <p>Meets the essential conditions of acceptance, but narrator precision (Dabt) is comparatively lower than Sahih.</p>
                </div>
                <!-- Da'if -->
                <div class="border-t-4 border-orange-500 bg-white dark:bg-gray-800 p-6 rounded-b-xl shadow-md hover:-translate-y-1 transition duration-300">
                    <h3 class="font-bold text-2xl text-orange-600 mb-2">Da'if (ضعيف)</h3>
                    <p class="font-semibold text-gray-500 dark:text-gray-400 mb-4">Weak</p>
                    <p>Does not meet one or more required criteria (e.g., disconnected chain or poor memory). <em>Note: A weak Hadith is not automatically fabricated.</em></p>
                </div>
                <!-- Mawdu' -->
                <div class="border-t-4 border-red-500 bg-white dark:bg-gray-800 p-6 rounded-b-xl shadow-md hover:-translate-y-1 transition duration-300">
                    <h3 class="font-bold text-2xl text-red-600 mb-2">Mawdu' (موضوع)</h3>
                    <p class="font-semibold text-gray-500 dark:text-gray-400 mb-4">Fabricated</p>
                    <p>A report invented or falsely attributed to Prophet Muhammad. It MUST NOT be presented as an authentic statement.</p>
                </div>
            </div>
            
            <div class="mt-8 p-6 bg-white dark:bg-gray-800 border dark:border-gray-700 rounded-xl shadow-sm">
                <h3 class="font-bold text-xl mb-4 text-center">Why Were Hadith Fabricated?</h3>
                <ul class="grid sm:grid-cols-2 gap-4 text-sm font-medium">
                    <li class="bg-gray-50 dark:bg-gray-700 p-3 rounded">🏛️ <strong>Political Motives:</strong> To support a ruler.</li>
                    <li class="bg-gray-50 dark:bg-gray-700 p-3 rounded">📜 <strong>Sectarian Motives:</strong> To support own beliefs/groups.</li>
                    <li class="bg-gray-50 dark:bg-gray-700 p-3 rounded">🤝 <strong>Tribal Pride:</strong> To praise one's own community.</li>
                    <li class="bg-gray-50 dark:bg-gray-700 p-3 rounded">💰 <strong>Personal Gain:</strong> For money or influence.</li>
                    <li class="bg-gray-50 dark:bg-gray-700 p-3 rounded sm:col-span-2 text-center">⚠️ <strong>Misguided Religious Zeal:</strong> Inventing reports to encourage good deeds (Strictly prohibited in Islam).</li>
                </ul>
            </div>
        </div>

        <!-- Tab 5: Glossary (Interactive Flashcards) -->
        <div id="glossary" class="tab-content space-y-6">
            <div class="text-center mb-6">
                <h2 class="text-2xl font-bold mb-2">Interactive Flashcards</h2>
                <p class="text-gray-600 dark:text-gray-400">Click on any card to flip it and reveal the meaning. Great for memorization!</p>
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
                <div class="flip-card cursor-pointer h-40" onclick="toggleFlip(this)">
                    <div class="flip-card-inner relative w-full h-full shadow-md hover:shadow-lg rounded-xl transition-shadow">
                        <!-- Front of Card -->
                        <div class="flip-card-front bg-white dark:bg-gray-800 rounded-xl flex items-center justify-center border border-gray-200 dark:border-gray-700 p-4">
                            <h4 class="font-bold text-blue-600 dark:text-blue-400 text-xl text-center">${item.term}</h4>
                            <p class="absolute bottom-3 text-xs text-gray-400 font-medium">Click to flip ↺</p>
                        </div>
                        <!-- Back of Card -->
                        <div class="flip-card-back bg-blue-600 dark:bg-blue-700 text-white rounded-xl flex items-center justify-center p-6 text-center shadow-inner">
                            <p class="text-sm font-medium leading-relaxed">${item.meaning}</p>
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
                btn.className = "tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-5 py-2.5 rounded-lg text-sm font-bold whitespace-nowrap shadow-sm";
            });
            
            // Activate selected tab
            document.getElementById(tabId).classList.add('active');
            event.currentTarget.className = "tab-btn active-tab bg-blue-600 text-white px-5 py-2.5 rounded-lg text-sm font-bold whitespace-nowrap shadow-md";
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
