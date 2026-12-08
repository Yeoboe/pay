# pay
<!DOCTYPE html>
<html lang="sw">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Salim Fadhili - Ukurasa wa Malipo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #0b0f19;
            color: #f8fafc;
        }
        .glass-card {
            background: rgba(17, 24, 39, 0.85);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        .method-card {
            transition: all 0.2s ease;
        }
        .method-card:hover {
            border-color: rgba(59, 130, 246, 0.5);
            transform: translateY(-2px);
        }
        .tab-active {
            background: #2563eb;
            color: #ffffff;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center p-4 sm:p-6">

    <div class="w-full max-w-lg glass-card rounded-3xl p-6 sm:p-8 shadow-2xl">
        <!-- Header -->
        <div class="text-center mb-6">
            <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl bg-blue-600/20 border border-blue-500/30 text-blue-400 mb-3">
                <i class="fa-solid fa-shield-halved text-2xl"></i>
            </div>
            <h1 class="text-2xl font-extrabold tracking-tight text-white">Salim Fadhili</h1>
            <p class="text-sm text-slate-400 mt-1">Kituo Rasmi cha Malipo ya Moja kwa Moja</p>
            <div class="inline-flex items-center gap-1.5 mt-3 px-3 py-1 rounded-full bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 text-xs font-medium">
                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                Malipo Salama na ya Haraka
            </div>
        </div>

        <!-- Tabs: Simu vs Benki -->
        <div class="grid grid-cols-2 gap-2 p-1.5 bg-slate-900/90 rounded-2xl border border-slate-800 mb-6">
            <button id="btn-mobile" onclick="switchTab('mobile')" class="tab-active py-2.5 px-4 rounded-xl text-sm font-semibold flex items-center justify-center gap-2 transition">
                <i class="fa-solid fa-mobile-screen-button"></i> Mitandao ya Simu
            </button>
            <button id="btn-bank" onclick="switchTab('bank')" class="text-slate-400 hover:text-white py-2.5 px-4 rounded-xl text-sm font-semibold flex items-center justify-center gap-2 transition">
                <i class="fa-solid fa-building-columns"></i> Akaunti za Benki
            </button>
        </div>

        <!-- Mobile Money Section -->
        <div id="section-mobile" class="space-y-4">
            <!-- Mixx by Yas (Tigo Pesa) -->
            <div class="method-card bg-slate-900/70 border border-slate-800 rounded-2xl p-4">
                <div class="flex items-center justify-between mb-2">
                    <div class="flex items-center gap-2.5">
                        <span class="w-3 h-3 rounded-full bg-yellow-400"></span>
                        <span class="font-bold text-white text-sm">Mixx by Yas (Tigo Pesa)</span>
                    </div>
                    <span class="text-xs px-2.5 py-0.5 rounded-md bg-yellow-400/10 text-yellow-300 font-medium">Simu</span>
                </div>
                <div class="flex items-center justify-between bg-slate-950/80 border border-slate-800/80 rounded-xl p-3 mt-2">
                    <div>
                        <p class="text-xs text-slate-400">Namba ya Malipo</p>
                        <p class="text-base sm:text-lg font-bold tracking-wider text-white font-mono">255651466207</p>
                        <p class="text-xs text-slate-400 mt-0.5">Jina: <span class="text-slate-200 font-medium">Salim Fadhili</span></p>
                    </div>
                    <button onclick="copyText('255651466207', 'Namba ya Mixx by Yas (Tigo Pesa)')" class="px-3.5 py-2 rounded-xl bg-blue-600 hover:bg-blue-500 active:scale-95 text-white text-xs font-semibold flex items-center gap-1.5 transition">
                        <i class="fa-regular fa-copy"></i> Nakili
                    </button>
                </div>
            </div>

            <!-- M-Pesa (Vodacom) -->
            <div class="method-card bg-slate-900/70 border border-slate-800 rounded-2xl p-4">
                <div class="flex items-center justify-between mb-2">
                    <div class="flex items-center gap-2.5">
                        <span class="w-3 h-3 rounded-full bg-red-500"></span>
                        <span class="font-bold text-white text-sm">M-Pesa (Vodacom)</span>
                    </div>
                    <span class="text-xs px-2.5 py-0.5 rounded-md bg-red-500/10 text-red-300 font-medium">Simu</span>
                </div>
                <div class="flex items-center justify-between bg-slate-950/80 border border-slate-800/80 rounded-xl p-3 mt-2">
                    <div>
                        <p class="text-xs text-slate-400">Namba ya Malipo</p>
                        <p class="text-base sm:text-lg font-bold tracking-wider text-white font-mono">255742579250</p>
                        <p class="text-xs text-slate-400 mt-0.5">Jina: <span class="text-slate-200 font-medium">Salim Fadhili</span></p>
                    </div>
                    <button onclick="copyText('255742579250', 'Namba ya M-Pesa')" class="px-3.5 py-2 rounded-xl bg-blue-600 hover:bg-blue-500 active:scale-95 text-white text-xs font-semibold flex items-center gap-1.5 transition">
                        <i class="fa-regular fa-copy"></i> Nakili
                    </button>
                </div>
            </div>
        </div>

        <!-- Bank Accounts Section -->
        <div id="section-bank" class="space-y-4 hidden">
            <!-- NMB Bank -->
            <div class="method-card bg-slate-900/70 border border-slate-800 rounded-2xl p-4">
                <div class="flex items-center justify-between mb-2">
                    <div class="flex items-center gap-2.5">
                        <span class="w-3 h-3 rounded-full bg-orange-500"></span>
                        <span class="font-bold text-white text-sm">NMB BANK</span>
                    </div>
                    <span class="text-xs px-2.5 py-0.5 rounded-md bg-orange-500/10 text-orange-300 font-medium">Benki</span>
                </div>
                <div class="flex items-center justify-between bg-slate-950/80 border border-slate-800/80 rounded-xl p-3 mt-2">
                    <div>
                        <p class="text-xs text-slate-400">Namba ya Akaunti</p>
                        <p class="text-base sm:text-lg font-bold tracking-wider text-white font-mono">5161 4800 5320 9738</p>
                        <p class="text-xs text-slate-400 mt-0.5">Jina: <span class="text-slate-200 font-medium">Salim Fadhili</span></p>
                    </div>
                    <button onclick="copyText('5161480053209738', 'Akaunti ya NMB Bank')" class="px-3.5 py-2 rounded-xl bg-blue-600 hover:bg-blue-500 active:scale-95 text-white text-xs font-semibold flex items-center gap-1.5 transition">
                        <i class="fa-regular fa-copy"></i> Nakili
                    </button>
                </div>
            </div>

            <!-- NBC Bank -->
            <div class="method-card bg-slate-900/70 border border-slate-800 rounded-2xl p-4">
                <div class="flex items-center justify-between mb-2">
                    <div class="flex items-center gap-2.5">
                        <span class="w-3 h-3 rounded-full bg-sky-500"></span>
                        <span class="font-bold text-white text-sm">NBC BANK</span>
                    </div>
                    <span class="text-xs px-2.5 py-0.5 rounded-md bg-sky-500/10 text-sky-300 font-medium">Benki</span>
                </div>
                <div class="flex items-center justify-between bg-slate-950/80 border border-slate-800/80 rounded-xl p-3 mt-2">
                    <div>
                        <p class="text-xs text-slate-400">Namba ya Akaunti</p>
                        <p class="text-base sm:text-lg font-bold tracking-wider text-white font-mono">4513 8000 5219 5463</p>
                        <p class="text-xs text-slate-400 mt-0.5">Jina: <span class="text-slate-200 font-medium">Salim Fadhili</span></p>
                    </div>
                    <button onclick="copyText('4513800052195463', 'Akaunti ya NBC Bank')" class="px-3.5 py-2 rounded-xl bg-blue-600 hover:bg-blue-500 active:scale-95 text-white text-xs font-semibold flex items-center gap-1.5 transition">
                        <i class="fa-regular fa-copy"></i> Nakili
                    </button>
                </div>
            </div>
        </div>

        <!-- Divider -->
        <div class="my-6 border-t border-slate-800/80"></div>

        <!-- Payment Confirmation Form -->
        <div>
            <h2 class="text-sm font-bold text-white mb-3 flex items-center gap-2">
                <i class="fa-solid fa-circle-check text-emerald-400"></i>
                Thibitisha Malipo Yako (Tuma Risiti)
            </h2>
            <form onsubmit="sendConfirmation(event)" class="space-y-3">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">Jina Lako</label>
                        <input type="text" id="payer-name" required placeholder="Mfano: Juma Kassim" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/90 border border-slate-800 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">Kiasi Ulicholipa (TZS)</label>
                        <input type="number" id="payer-amount" required placeholder="Mfano: 50000" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/90 border border-slate-800 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-500">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">Njia Uliyotumia</label>
                        <select id="payment-method" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/90 border border-slate-800 text-sm text-white focus:outline-none focus:border-blue-500">
                            <option value="Mixx by Yas (Tigo Pesa)">Mixx by Yas (Tigo Pesa)</option>
                            <option value="M-Pesa (Vodacom)">M-Pesa (Vodacom)</option>
                            <option value="NMB Bank">NMB Bank</option>
                            <option value="NBC Bank">NBC Bank</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs text-slate-400 mb-1">Namba ya Muamala (Hiari)</label>
                        <input type="text" id="tx-id" placeholder="Mfano: CI261208..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/90 border border-slate-800 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-500">
                    </div>
                </div>

                <div>
                    <label class="block text-xs text-slate-400 mb-1">Maelezo ya Malipo</label>
                    <input type="text" id="payment-note" placeholder="Sababu ya malipo..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950/90 border border-slate-800 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-500">
                </div>

                <button type="submit" class="w-full mt-2 py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] text-white font-bold text-sm flex items-center justify-center gap-2 shadow-lg shadow-emerald-600/20 transition">
                    <i class="fa-brands fa-whatsapp text-lg"></i> Tuma Uthibitisho WhatsApp
                </button>
            </form>
        </div>

        <!-- Footer -->
        <p class="text-center text-[11px] text-slate-500 mt-6">
            Hakikisha jina la mpokeaji linaonyesha <strong class="text-slate-300">Salim Fadhili</strong> kabla ya kuthibitisha muamala.
        </p>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 bg-slate-800 border border-slate-700 text-white px-4 py-2.5 rounded-full text-xs font-medium shadow-xl opacity-0 pointer-events-none transition-opacity duration-300 flex items-center gap-2 z-50">
        <i class="fa-solid fa-check-circle text-emerald-400"></i>
        <span id="toast-msg">Imenakiliwa!</span>
    </div>

    <script>
        function switchTab(tab) {
            const mobileSec = document.getElementById('section-mobile');
            const bankSec = document.getElementById('section-bank');
            const btnMobile = document.getElementById('btn-mobile');
            const btnBank = document.getElementById('btn-bank');

            if (tab === 'mobile') {
                mobileSec.classList.remove('hidden');
                bankSec.classList.add('hidden');
                btnMobile.classList.add('tab-active');
                btnMobile.classList.remove('text-slate-400');
                btnBank.classList.remove('tab-active');
                btnBank.classList.add('text-slate-400');
            } else {
                bankSec.classList.remove('hidden');
                mobileSec.classList.add('hidden');
                btnBank.classList.add('tab-active');
                btnBank.classList.remove('text-slate-400');
                btnMobile.classList.remove('tab-active');
                btnMobile.classList.add('text-slate-400');
            }
        }

        function copyText(text, label) {
            navigator.clipboard.writeText(text).then(() => {
                showToast(label + ' imenakiliwa: ' + text);
            }).catch(() => {
                const tempInput = document.createElement('input');
                tempInput.value = text;
                document.body.appendChild(tempInput);
                tempInput.select();
                document.execCommand('copy');
                document.body.removeChild(tempInput);
                showToast(label + ' imenakiliwa!');
            });
        }

        function showToast(message) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-msg');
            toastMsg.textContent = message;
            toast.classList.remove('opacity-0');
            setTimeout(() => {
                toast.classList.add('opacity-0');
            }, 2800);
        }

        function sendConfirmation(e) {
            e.preventDefault();
            const name = document.getElementById('payer-name').value.trim();
            const amount = Number(document.getElementById('payer-amount').value).toLocaleString('en-US');
            const method = document.getElementById('payment-method').value;
            const txId = document.getElementById('tx-id').value.trim() || 'Haijawekwa';
            const note = document.getElementById('payment-note').value.trim() || 'Malipo ya moja kwa moja';

            const whatsappNumber = '255651466207';
            const message = `*UTHIBITISHO WA MALIPO*%0A` +
                            `--------------------------%0A` +
                            `*Mlipaji:* ${encodeURIComponent(name)}%0A` +
                            `*Kiasi:* TZS ${encodeURIComponent(amount)}%0A` +
                            `*Njia:* ${encodeURIComponent(method)}%0A` +
                            `*Muamala ID:* ${encodeURIComponent(txId)}%0A` +
                            `*Maelezo:* ${encodeURIComponent(note)}%0A` +
                            `--------------------------`;

            window.open(`https://wa.me/${whatsappNumber}?text=${message}`, '_blank');
        }
    </script>
</body>
</html>
