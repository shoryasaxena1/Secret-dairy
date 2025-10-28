<!DOCTYPE html>
<html lang="en">
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🌟 Meri Princess Ki Duniya 💖</title>
    <!-- Load Tailwind CSS --><script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Google Fonts --><link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Inter:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        /* Custom Tailwind Configuration */
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'princess-navy': '#1D3557', /* Dark Navy (Kept for overall theme, not box bgs now) */
                        'princess-gold': '#F4A261',  /* Rose Gold/Soft Orange Accent */
                        'princess-light': '#F1FAEE', /* Primary Light Background (Very light green) */
                        'box-background': '#FAFBFF', /* Subtle Cool White for Boxes */
                        'highlight-text': '#E63946', /* Deep Red/Pink Accent for Headings */
                    },
                    fontFamily: {
                        script: ['Pacifico', 'cursive'], /* Unique, flowing font for titles */
                        body: ['Inter', 'sans-serif'], /* Clean font for content */
                    }
                }
            }
        }

        /* Custom CSS for Animations and Look */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F1FAEE; /* princess-light */
            overflow-x: hidden; /* Avoid horizontal scroll */
        }

        .hero-bg {
            background: linear-gradient(135deg, #1D3557 0%, #457B9D 100%);
            min-height: 50vh;
            display: flex;
            align-items: center;
            justify-content: center;
            clip-path: polygon(0 0, 100% 0, 100% 85%, 0% 100%);
            border-bottom-left-radius: 40px;
            border-bottom-right-radius: 40px;
        }

        /* --- Reveal Animation Classes --- */
        .reveal-box {
            opacity: 0;
            transform: translateY(40px);
            transition: opacity 1.2s ease-out, transform 1.2s ease-out;
            will-change: opacity, transform;
        }

        .reveal-box.is-visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Staggered delay for internal elements */
        .stagger-1 { transition-delay: 0.1s; }
        .stagger-2 { transition-delay: 0.2s; }
        .stagger-3 { transition-delay: 0.3s; }

        .section-divider {
            height: 4px;
            background: repeating-linear-gradient(
                45deg,
                #E63946,
                #E63946 10px,
                #F4A261 10px,
                #F4A261 20px
            );
            border-radius: 2px;
        }
    </style>
</head>
<body>

    <!-- 💖 HERO SECTION: Introduction 💖 --><header class="hero-bg text-white shadow-xl mb-12 p-8">
        <div class="text-center max-w-lg mx-auto">
            <p class="text-2xl mb-4 font-script text-princess-gold drop-shadow-lg">Yeh Sirf Ek Website Nahi...</p>
            <h1 class="text-5xl md:text-6xl font-script mb-2 leading-tight">
                Meri Laxmi Ji
            </h1>
            <p class="text-4xl">😘</p>
            <p class="mt-4 text-xl font-body font-light italic">Har Choti Se Choti Detail, Sirf Tumhare Liye. Ek Lambi aur Pyaari Yaatra! ✨</p>
        </div>
    </header>

    <main class="container mx-auto px-4 pb-16">

        <!-- Section 1: Nicknames & Identity --><section class="mb-12">
            <h2 class="text-4xl font-script text-princess-navy text-center mb-8 reveal-box">
                👑 Meri Identity Cards 📝
            </h2>

            <!-- Box 1: The Official Name (Standard Cool Box) --><div class="max-w-xl mx-auto p-6 bg-box-background rounded-xl shadow-lg mb-8 reveal-box">
                <h3 class="text-xl font-bold text-highlight-text mb-2 flex items-center">
                    The Official Name 🔖
                </h3>
                <p class="text-gray-900 text-2xl font-body">
                    Meri Laxmi Ji <span class="text-4xl">😘</span>
                </p>
            </div>
            <div class="section-divider max-w-md mx-auto mb-8 reveal-box stagger-1"></div>

            <!-- Box 2: Nicknames I Call Her (Standard Cool Box - FIX: All tags now bg-black with white text) --><div class="max-w-xl mx-auto p-6 bg-box-background rounded-xl shadow-lg mb-8 reveal-box stagger-2">
                <h3 class="text-xl font-bold text-highlight-text mb-2 flex items-center">
                    Call Signs (Jo Main Bolta Hoon) 📞
                </h3>
                <p class="text-gray-900 font-body leading-relaxed">
                    <!-- FIX: All tags changed to bg-black text-white --><span class="bg-black text-white px-3 py-1 rounded-full inline-block m-1 shadow-md">madam ji</span>
                    <span class="bg-black text-white px-3 py-1 rounded-full inline-block m-1 shadow-md">princess ji 👸</span>
                    <span class="bg-black text-white px-3 py-1 rounded-full inline-block m-1 shadow-md">betu</span>
                    <span class="bg-black text-white px-3 py-1 rounded-full inline-block m-1 shadow-md">baccha 👶</span>
                    <span class="bg-black text-white px-3 py-1 rounded-full inline-block m-1 shadow-md">cutie pie 🥧</span>
                    <span class="bg-black text-white px-3 py-1 rounded-full inline-block m-1 shadow-md">panda 🐼</span>
                    <span class="bg-black text-white px-3 py-1 rounded-full inline-block m-1 shadow-md">pgl ldki 🤪</span>
                </p>
            </div>

            <!-- Box 3: Nicknames She Calls Me (Soft Pink Accent Box) --><div class="max-w-xl mx-auto p-6 bg-pink-50 rounded-xl shadow-lg mb-8 border border-pink-200 reveal-box stagger-3">
                <h3 class="text-xl font-bold text-highlight-text mb-2 flex items-center">
                    Aapke Mere Liye Nicknames 😅
                </h3>
                <p class="text-gray-900 font-body">
                    Haye! Yahan toh <span class="font-bold text-lg text-red-500">noi hai</span> 🥲... Koi baat nahi, aapki isi masoomiyat pe toh dil aa gaya hai.
                </p>
            </div>

        </section>

        <!-- Section 2: Favourites ki List --><section class="mb-12">
            <h2 class="text-4xl font-script text-princess-navy text-center mb-8 reveal-box">
                🍽️ Favourites Ki Pyaari List 💖
            </h2>

            <div class="grid md:grid-cols-2 gap-6 max-w-4xl mx-auto">
                <!-- Favourite Food --><div class="p-6 bg-box-background rounded-xl shadow-lg reveal-box">
                    <h3 class="text-xl font-bold text-highlight-text mb-3 flex items-center">
                        Best Food 🥘
                    </h3>
                    <ul class="space-y-2 text-gray-900">
                        <li class="flex items-center"><span class="text-2xl mr-2">🍴</span> **Paratha aur Aachar** (The simplest comfort!)</li>
                        <li class="flex items-center"><span class="text-2xl mr-2">🍫</span> **Dairy Milk** (Happiness in a bar!)</li>
                        <li class="flex items-center"><span class="text-2xl mr-2">🌶️</span> **Chilla Green Chatni ke Sath** (Yum!)</li>
                    </ul>
                </div>

                <!-- Favourite Drink & Song --><div class="p-6 bg-box-background rounded-xl shadow-lg reveal-box stagger-1">
                    <h3 class="text-xl font-bold text-highlight-text mb-3 flex items-center">
                        Vibe Check 🎶☕
                    </h3>
                    <p class="mb-2 text-gray-900">
                        <span class="font-bold">Drink:</span> **Chai** <span class="text-2xl">☕</span> (The ultimate stress buster.)
                    </p>
                    <p class="mb-2 text-gray-900">
                        <span class="font-bold">Songs:</span> **Radha Rani aur Kanha Ji ke songs** (Spiritual connect. Jai Shri Krishna!)
                    </p>
                    <p class="text-gray-900">
                        <span class="font-bold">Favorite Colour:</span> <span class="text-princess-navy font-extrabold">Navy Blue</span> 💙 (Deep and beautiful, just like you.)
                    </p>
                </div>
            </div>
        </section>

        <div class="section-divider max-w-2xl mx-auto my-12 reveal-box stagger-2"></div>

        <!-- Section 3: Unique Habits & Personality --><section class="mb-12">
            <h2 class="text-4xl font-script text-princess-navy text-center mb-8 reveal-box">
                🌸 Unique Traits & Personality 🧸
            </h2>

            <div class="max-w-3xl mx-auto space-y-6">
                <!-- Trait 1: The 'Pata Nahi' Moment (FIX: bg-black with white text) --><div class="p-6 bg-black text-white rounded-xl shadow-xl reveal-box">
                    <h3 class="text-xl font-bold text-yellow-300 mb-3 flex items-center">
                        The Signature Line 😠
                    </h3>
                    <p class="font-body italic text-lg">
                        Jab ghusse mein hoti ho, toh bas ek hi dialogue aata hai: **"Pta Nhii!"** 😂 Uss waqt bhi kitni cute lagti ho!
                    </p>
                </div>

                <!-- Trait 2: Lover of Everything Pure (Soft Rose Accent Box) --><div class="p-6 bg-rose-50 rounded-xl shadow-lg reveal-box stagger-1 border border-rose-200">
                    <h3 class="text-xl font-bold text-highlight-text mb-3 flex items-center">
                        Nature & Animal Lover 🌳🐾
                    </h3>
                    <p class="text-gray-900 font-body">
                        Aapka **nature lover** hona aur **dogs** se itna pyaar karna... yeh sabse pyaari cheez hai. Aapka dil bahut bada hai. 🐕‍🦺
                    </p>
                </div>

                <!-- Trait 3: The Best Compliments (FIX: bg-black with white text) --><div class="p-6 bg-black text-white rounded-xl shadow-xl reveal-box stagger-2">
                    <h3 class="text-xl font-bold text-yellow-300 mb-3 flex items-center">
                        Meri Saari Training Apke Haath Mein 🎓
                    </h3>
                    <p class="font-body text-lg space-y-2">
                        <span class="block">Mujhe **samjhana**, **daatna**, **chedna** (tease), aur **chilaana**🤧 - yeh sab toh aapka special right hai! 😅</span>
                    </p>
                </div>

                <!-- Trait 4: Height (Standard Cool Box) --><div class="p-6 bg-box-background rounded-xl shadow-lg reveal-box stagger-3">
                    <h3 class="text-xl font-bold text-highlight-text mb-3 flex items-center">
                        The Perfect Height 📏
                    </h3>
                    <p class="text-gray-900 font-body text-lg">
                        <span class="font-bold">Height:</span> 5,4. Bilkul perfect, taaki mera chota sa baccha meri pitai lga ske! 🥰
                    </p>
                </div>
            </div>
        </section>

        <!-- Section 4: Habits (A little balance!) --><section class="mb-12">
            <h2 class="text-4xl font-script text-princess-navy text-center mb-8 reveal-box">
                ✨ Good vs. Bad Habits (Humesha Meri Wali Hi Jeetegi!) 😇😈
            </h2>

            <div class="grid md:grid-cols-2 gap-6 max-w-4xl mx-auto">
                <!-- Good Habits (Richer Green Box) --><div class="p-6 bg-green-100 rounded-xl shadow-lg border-2 border-green-400 reveal-box">
                    <h3 class="text-xl font-bold text-green-700 mb-3 flex items-center">
                        Good Habits (Jo Dil Jeet Leti Hain) ✅
                    </h3>
                    <ul class="space-y-3 text-gray-900">
                        <li class="flex items-start"><span class="text-xl mr-2 mt-1">❤️</span> Hmesha **mera khyal rkhna**. Aapka care karne ka tareeka sabse best hai.</li>
                        <li class="flex items-start"><span class="text-xl mr-2 mt-1">🗣️</span> Daily **har chiz share Krna** aur har baar sab **batana**. Transparency ki queen!</li>
                        <li class="flex items-start"><span class="text-xl mr-2 mt-1">🧠</span> Glt hone par **daatna** aur pyaar se **smjhana**. My personal mentor.</li>
                    </ul>
                </div>

                <!-- Bad Habits (Richer Red Box) --><div class="p-6 bg-red-100 rounded-xl shadow-lg border-2 border-red-400 reveal-box stagger-1">
                    <h3 class="text-xl font-bold text-red-700 mb-3 flex items-center">
                        Bad Habits (Jo mujhe bilkul pasand nhi hai) ❌
                    </h3>
                    <ul class="space-y-3 text-gray-900">
                        <li class="flex items-start"><span class="text-xl mr-2 mt-1">🤕</span> **Apna dyan nhi rkhna**. Iske liye toh aapko daant padegi!</li>
                        <li class="flex items-start"><span class="text-xl mr-2 mt-1">👂</span> Meri **baat nhi sunna**, **chize bhul jana**, aur jo mai khu voh bhul jana. 🤦‍♂️</li>
                    </ul>
                </div>
            </div>
        </section>

        <div class="section-divider max-w-2xl mx-auto my-12 reveal-box stagger-2"></div>

        <!-- Section 5: The Most Favourite Moment (FIX: bg-black with white text) --><section class="mb-12">
            <h2 class="text-4xl font-script text-princess-navy text-center mb-8 reveal-box">
                🌟 The Moment That Changed Everything 💖
            </h2>

            <div class="max-w-xl mx-auto p-8 bg-black text-white rounded-2xl shadow-2xl reveal-box stagger-3">
                <div class="text-center space-y-4">
                    <p class="text-2xl font-script text-yellow-300">
                        Mandir Ka voh pal jab...
                    </p>
                    <p class="text-lg font-body">
                        <span class="text-4xl mr-2">⏳</span> **itne time ke baad**... jab maine 5 saal baad aapko wapis **Mandir mein dekha tha**.
                    </p>
                    <p class="text-lg font-body">
                        Woh pal... woh feeling... shabdo mein bayan karna mushkil hai. Uske baad, Radha Rani Ji se bahut **request kri thi aur roya tha**...
                    </p>
                    <div class="section-divider my-6 bg-princess-gold w-1/2 mx-auto"></div>
                    <p class="text-2xl font-bold text-yellow-300">
                        Aur fir mila: **Radha Rani Ka Aashirwad** 🙏
                    </p>
                    <p class="text-lg italic pt-2">
                        Thank you, Kanha Ji, for bringing my Laxmi Ji into my life. ❤️
                    </p>
                </div>
            </div>
        </section>

        <!-- FOOTER / END NOTE --><footer class="text-center mt-20 p-6 reveal-box stagger-1">
            <p class="text-xl font-script text-highlight-text">
                Bas Yahi Hai Meri Duniya...
            </p>
            <p class="text-sm text-gray-900 mt-2">
                Aapke baare mein aur likhne ke liye yeh page hamesha updated rahega.
            </p>
            <p class="text-4xl mt-4">💫</p>
        </footer>
    </main>

    <script>
        // Use Intersection Observer for the smooth slide-up effect
        document.addEventListener("DOMContentLoaded", () => {
            const revealBoxes = document.querySelectorAll('.reveal-box');

            const observer = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('is-visible');
                        observer.unobserve(entry.target); // Stop observing once revealed
                    }
                });
            }, {
                rootMargin: '0px',
                threshold: 0.1 // Reveal when 10% of the element is visible
            });

            revealBoxes.forEach(box => {
                observer.observe(box);
            });
        });
    </script>
</body>
</html>

