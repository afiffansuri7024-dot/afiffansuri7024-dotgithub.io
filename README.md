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
        .tab-content.active { display: block; animation: fadeIn 0.3s; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    </style>
</head>
<body class="bg-gray-50 text-gray-900 dark:bg-gray-900 dark:text-gray-100 transition-colors duration-300 min-h-screen">

    <!-- Header -->
    <header class="bg-white border-b border-gray-200 dark:bg-gray-800 dark:border-gray-700 sticky top-0 z-10">
        <div class="max-w-5xl mx-auto px-4 py-4 flex justify-between items-center">
            <div>
                <h1 class="text-2xl font-bold">'Ulum al-Hadith Revision</h1>
                <p class="text-sm text-gray-600 dark:text-gray-400">Status of Hadith - From Sahih to Fabricated</p>
            </div>
            <button id="themeToggle" class="p-2 rounded-full bg-gray-100 hover:bg-gray-200 dark:bg-gray-700 dark:hover:bg-gray-600 transition">
                <!-- Moon Icon -->
                <svg id="moonIcon" class="w-5 h-5 text-gray-600 hidden dark:block" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
                <!-- Sun Icon -->
                <svg id="sunIcon" class="w-5 h-5 text-yellow-400 block dark:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
            </button>
        </div>
    </header>

    <!-- Navigation Tabs -->
    <nav class="max-w-5xl mx-auto px-4 py-6 overflow-x-auto">
        <div class="flex space-x-2">
            <button onclick="openTab('intro')" class="tab-btn active-tab bg-blue-600 text-white px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap">1. Introduction</button>
            <button onclick="openTab('verification')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap">2. Verification</button>
            <button onclick="openTab('sahih')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap">3. Sahih Criteria</button>
            <button onclick="openTab('classification')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap">4. Classifications</button>
            <button onclick="openTab('glossary')" class="tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap">5. Glossary</button>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="max-w-5xl mx-auto px-4 pb-12">
        
        <!-- Tab 1: Intro -->
        <div id="intro" class="tab-content active space-y-6">
            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">1. What Is Hadith?</h2>
                <p class="mb-4">A <strong>Hadith (الحديث)</strong> is a report about the sayings, actions, approvals, or descriptions of Prophet Muhammad ﷺ.</p>
                <p><strong>'Ulum al-Hadith (علوم الحديث)</strong> is the science that studies Hadith, including its transmission, narrators, and authenticity.</p>
            </div>
            
            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">2. The Two Main Components</h2>
                <div class="grid md:grid-cols-2 gap-4">
                    <div class="p-4 rounded border border-gray-200 bg-gray-50 dark:border-gray-700 dark:bg-gray-800">
                        <h3 class="font-bold text-lg mb-2 text-blue-500">Sanad (السند)</h3>
                        <p>The chain of narrators who transmitted a Hadith from one person to another. It helps scholars investigate the reliability of the report.</p>
                    </div>
                    <div class="p-4 rounded border border-gray-200 bg-gray-50 dark:border-gray-700 dark:bg-gray-800">
                        <h3 class="font-bold text-lg mb-2 text-blue-500">Matn (المتن)</h3>
                        <p>The actual text or content of the Hadith containing the reported saying, action, approval, or description.</p>
                    </div>
                </div>
            </div>

            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">Example: Sahih al-Bukhari 5027</h2>
                <div class="text-center p-6 border rounded-lg mb-4 bg-gray-50 dark:bg-gray-800">
                    <p class="text-3xl font-arabic mb-2" dir="rtl">خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ</p>
                    <p class="italic">"The best among you are those who learn the Qur'an and teach it."</p>
                </div>
                <p class="text-sm font-semibold mb-2">The Sanad (Chain of Narrators):</p>
                <div class="text-sm p-4 rounded bg-gray-100 dark:bg-gray-800 flex flex-col items-center">
                    <span>Hajjaj ibn Minhal (Bukhari's source)</span>
                    <span class="my-1">↓</span>
                    <span>Shu'bah ibn al-Hajjaj</span>
                    <span class="my-1">↓</span>
                    <span>Alqamah ibn Mirthad</span>
                    <span class="my-1">↓</span>
                    <span>Sa'd ibn Ubaydah</span>
                    <span class="my-1">↓</span>
                    <span>Abu 'Abd al-Rahman al-Sulami</span>
                    <span class="my-1">↓</span>
                    <span>'Uthman ibn 'Affan رضي الله عنه</span>
                    <span class="my-1">↓</span>
                    <span class="font-bold text-blue-500">Prophet Muhammad ﷺ</span>
                </div>
            </div>
        </div>

        <!-- Tab 2: Verification -->
        <div id="verification" class="tab-content space-y-6">
            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">How Do Scholars Verify Hadith?</h2>
                <p class="mb-4">Hadith scholars (Muhaddithun) investigate three important areas using <strong>'Ilm al-Rijal</strong> (The study of narrators' biographies).</p>
                
                <ul class="space-y-4">
                    <li class="p-4 border-l-4 border-blue-500 rounded bg-white shadow-sm dark:bg-gray-800">
                        <h4 class="font-bold text-lg">'Adalah (العدالة) - Trustworthiness</h4>
                        <p>Scholars study whether each narrator has the required integrity and upright character (reputation, honesty, and reliability).</p>
                    </li>
                    <li class="p-4 border-l-4 border-blue-500 rounded bg-white shadow-sm dark:bg-gray-800">
                        <h4 class="font-bold text-lg">Dabt (الضبط) - Precision and Memory</h4>
                        <p>Scholars examine whether narrators accurately remember, record, and transmit what they heard. Honesty alone is not enough if memory is weak.</p>
                    </li>
                    <li class="p-4 border-l-4 border-blue-500 rounded bg-white shadow-sm dark:bg-gray-800">
                        <h4 class="font-bold text-lg">Ittisal al-Sanad (اتصال السند) - Continuity of Chain</h4>
                        <p>Scholars examine whether the chain is connected and whether each narrator received the report directly from the preceding narrator.</p>
                    </li>
                </ul>
            </div>
        </div>

        <!-- Tab 3: Sahih -->
        <div id="sahih" class="tab-content space-y-6">
            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">The 5 Criteria of Sahih Hadith</h2>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-gray-100 text-gray-800 dark:bg-gray-800 dark:text-gray-200">
                                <th class="p-3 border dark:border-gray-700">No.</th>
                                <th class="p-3 border dark:border-gray-700">Criterion</th>
                                <th class="p-3 border dark:border-gray-700">Arabic Term</th>
                                <th class="p-3 border dark:border-gray-700">Explanation</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td class="p-3 border dark:border-gray-700">1</td>
                                <td class="p-3 border dark:border-gray-700 font-semibold">Continuous Chain</td>
                                <td class="p-3 border dark:border-gray-700 font-arabic" dir="rtl">اتصال السند</td>
                                <td class="p-3 border dark:border-gray-700">The chain of narrators is connected.</td>
                            </tr>
                            <tr>
                                <td class="p-3 border dark:border-gray-700">2</td>
                                <td class="p-3 border dark:border-gray-700 font-semibold">Uprightness</td>
                                <td class="p-3 border dark:border-gray-700 font-arabic" dir="rtl">العدالة</td>
                                <td class="p-3 border dark:border-gray-700">All narrators possess required integrity.</td>
                            </tr>
                            <tr>
                                <td class="p-3 border dark:border-gray-700">3</td>
                                <td class="p-3 border dark:border-gray-700 font-semibold">Precision</td>
                                <td class="p-3 border dark:border-gray-700 font-arabic" dir="rtl">ضبط الرواة</td>
                                <td class="p-3 border dark:border-gray-700">All narrators demonstrate required accuracy.</td>
                            </tr>
                            <tr>
                                <td class="p-3 border dark:border-gray-700">4</td>
                                <td class="p-3 border dark:border-gray-700 font-semibold">No Irregularity</td>
                                <td class="p-3 border dark:border-gray-700 font-arabic" dir="rtl">عدم الشذوذ</td>
                                <td class="p-3 border dark:border-gray-700">Does not contradict a stronger, more reliable report.</td>
                            </tr>
                            <tr>
                                <td class="p-3 border dark:border-gray-700">5</td>
                                <td class="p-3 border dark:border-gray-700 font-semibold">No Hidden Defects</td>
                                <td class="p-3 border dark:border-gray-700 font-arabic" dir="rtl">عدم العلة</td>
                                <td class="p-3 border dark:border-gray-700">No hidden defect that undermines authenticity.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            
            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">Kutub al-Sittah (The Six Books)</h2>
                <ul class="grid md:grid-cols-2 gap-4">
                    <li class="p-3 border rounded font-semibold bg-gray-50 border-gray-200 dark:bg-gray-800 dark:border-gray-700">Sahih al-Bukhari</li>
                    <li class="p-3 border rounded font-semibold bg-gray-50 border-gray-200 dark:bg-gray-800 dark:border-gray-700">Sahih Muslim</li>
                    <li class="p-3 border rounded font-semibold bg-gray-50 border-gray-200 dark:bg-gray-800 dark:border-gray-700">Sunan Abi Dawud</li>
                    <li class="p-3 border rounded font-semibold bg-gray-50 border-gray-200 dark:bg-gray-800 dark:border-gray-700">Sunan al-Tirmidhi</li>
                    <li class="p-3 border rounded font-semibold bg-gray-50 border-gray-200 dark:bg-gray-800 dark:border-gray-700">Sunan al-Nasa'i</li>
                    <li class="p-3 border rounded font-semibold bg-gray-50 border-gray-200 dark:bg-gray-800 dark:border-gray-700">Sunan Ibn Majah</li>
                </ul>
            </div>
        </div>

        <!-- Tab 4: Classification -->
        <div id="classification" class="tab-content space-y-6">
            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">The 4 Hadith Classifications</h2>
                <div class="grid sm:grid-cols-2 gap-4">
                    <div class="p-4 rounded-lg border-l-4 border-green-500 shadow bg-white dark:bg-gray-800">
                        <h3 class="font-bold text-lg text-green-600">Sahih (صحيح) - Authentic</h3>
                        <p class="text-sm mt-2">Meets all 5 criteria of Sahih. Highest level of authenticity.</p>
                    </div>
                    <div class="p-4 rounded-lg border-l-4 border-blue-500 shadow bg-white dark:bg-gray-800">
                        <h3 class="font-bold text-lg text-blue-600">Hasan (حسن) - Acceptable</h3>
                        <p class="text-sm mt-2">Meets essential criteria but narrators' precision is comparatively lower.</p>
                    </div>
                    <div class="p-4 rounded-lg border-l-4 border-orange-500 shadow bg-white dark:bg-gray-800">
                        <h3 class="font-bold text-lg text-orange-600">Da'if (ضعيف) - Weak</h3>
                        <p class="text-sm mt-2">Does not meet one or more required criteria. Not automatically fabricated.</p>
                    </div>
                    <div class="p-4 rounded-lg border-l-4 border-red-500 shadow bg-white dark:bg-gray-800">
                        <h3 class="font-bold text-lg text-red-600">Mawdu' (موضوع) - Fabricated</h3>
                        <p class="text-sm mt-2">Falsely attributed to the Prophet. Must not be presented as authentic.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Tab 5: Glossary -->
        <div id="glossary" class="tab-content space-y-6">
            <div class="p-6 rounded-xl shadow-sm border bg-white border-gray-100 dark:bg-gray-900 dark:border-gray-800">
                <h2 class="text-xl font-bold mb-4">Revision Glossary</h2>
                <div class="grid md:grid-cols-2 gap-4" id="glossaryList">
                    <!-- Javascript will populate this -->
                </div>
            </div>
        </div>
    </main>

    <!-- Interactive Scripts -->
    <script>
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

        // Populate Glossary
        const glossaryContainer = document.getElementById('glossaryList');
        terms.forEach(item => {
            glossaryContainer.innerHTML += `
                <div class="p-4 rounded border border-gray-200 bg-white hover:bg-gray-50 dark:border-gray-700 dark:bg-gray-800 dark:hover:bg-gray-700 transition">
                    <h4 class="font-bold text-blue-600 mb-1">${item.term}</h4>
                    <p class="text-sm">${item.meaning}</p>
                </div>
            `;
        });

        // Tab Navigation Logic
        function openTab(tabId) {
            // Hide all contents
            document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
            // Reset all buttons style
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.className = "tab-btn bg-white text-gray-600 border border-gray-200 hover:bg-gray-100 dark:bg-gray-800 dark:text-gray-300 dark:border-gray-700 dark:hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap";
            });
            
            // Show selected content
            document.getElementById(tabId).classList.add('active');
            // Update selected button style
            event.currentTarget.className = "tab-btn active-tab bg-blue-600 text-white px-4 py-2 rounded-lg text-sm font-medium whitespace-nowrap";
        }

        // Dark Mode Logic
        const themeToggleBtn = document.getElementById('themeToggle');
        
        // Check for saved theme preference or OS preference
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
