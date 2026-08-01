<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NeonInvest Pro - Premium</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    
    <!-- Firebase SDKs -->
    <script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-database-compat.js"></script>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Hind+Siliguri:wght@300;400;600;700&display=swap');
        
        :root {
            --neon-cyan: #00f3ff;
            --neon-pink: #ff007f;
            --dark-bg: #020617;
        }

        body { 
            font-family: 'Hind Siliguri', sans-serif; 
            background-color: var(--dark-bg); 
            color: #f8fafc; 
            margin: 0; 
            user-select: none;
            overflow-x: hidden;
        }

        .neon-text { 
            color: var(--neon-cyan); 
            text-shadow: 0 0 15px rgba(0, 243, 255, 0.7); 
            font-family: 'Orbitron', sans-serif;
        }

        .glass { 
            background: rgba(15, 23, 42, 0.6); 
            backdrop-filter: blur(15px); 
            border: 1px solid rgba(255, 255, 255, 0.08); 
        }

        /* Lighting Active Button Effect */
        .nav-btn {
            color: #64748b;
            transition: all 0.3s ease;
        }

        .nav-btn.active {
            color: var(--neon-cyan);
            text-shadow: 0 0 15px var(--neon-cyan);
            transform: translateY(-5px);
        }

        .nav-btn.active i {
            filter: drop-shadow(0 0 8px var(--neon-cyan));
        }

        .btn-cyan { background: linear-gradient(135deg, #0891b2, #00f3ff); color: white; }
        .btn-pink { background: linear-gradient(135deg, #be185d, #ff007f); color: white; }

        input, select { 
            background: rgba(15, 23, 42, 0.8) !important; 
            border: 1px solid rgba(0, 243, 255, 0.2) !important; 
            color: white !important; 
            outline: none;
        }

        .page { display: none; min-height: 100vh; padding-bottom: 120px; animation: slideUp 0.4s ease-out; }
        .active-page { display: block; }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .history-card {
            border-left: 4px solid #334155;
            background: rgba(255,255,255,0.03);
        }
    </style>
</head>
<body>

    <!-- Admin PIN Modal -->
    <div id="pin-modal" class="hidden fixed inset-0 bg-black/95 backdrop-blur-xl z-[9999] flex items-center justify-center p-6">
        <div class="glass p-8 rounded-[2.5rem] w-full max-w-sm border-t-4 border-cyan-500">
            <h3 class="text-center text-cyan-400 font-bold mb-6 uppercase tracking-widest text-xs">Security Check</h3>
            <input id="admin-pin-input" type="password" placeholder="••••••" class="w-full p-4 rounded-2xl text-center text-2xl tracking-[0.5em] mb-6">
            <button onclick="checkAdminPin()" class="w-full btn-cyan py-4 rounded-2xl font-bold uppercase">Unlock</button>
            <button onclick="document.getElementById('pin-modal').classList.add('hidden')" class="w-full mt-4 text-slate-500 text-sm">Cancel</button>
        </div>
    </div>

    <!-- Registration -->
    <div id="register-page" class="page active-page p-6">
        <div class="mt-16 text-center mb-10"><h1 class="text-5xl font-bold neon-text uppercase mb-2">NEON</h1><p class="text-slate-500 tracking-[0.3em] text-xs">INVESTMENT PRO</p></div>
        <div class="glass p-8 rounded-[2.5rem] space-y-4">
            <input id="reg-name" type="text" placeholder="Full Name" class="w-full p-4 rounded-2xl">
            <input id="reg-email" type="email" placeholder="Email Address" class="w-full p-4 rounded-2xl">
            <input id="reg-pass" type="password" placeholder="Password" class="w-full p-4 rounded-2xl">
            <input id="reg-refer" type="text" placeholder="Refer Code (Optional)" class="w-full p-4 rounded-2xl">
            <button onclick="handleRegister()" class="w-full btn-cyan py-5 rounded-2xl font-bold text-lg">Create Account</button>
            <p class="text-center text-slate-400 text-sm mt-4">Already have account? <span onclick="showPage('login-page')" class="text-cyan-400 font-bold cursor-pointer">Login</span></p>
        </div>
    </div>

    <!-- Login -->
    <div id="login-page" class="page p-6">
        <div class="mt-20 text-center mb-10"><h1 class="text-4xl font-bold neon-text uppercase">Sign In</h1></div>
        <div class="glass p-8 rounded-[2.5rem] space-y-4">
            <input id="log-email" type="email" placeholder="Email" class="w-full p-4 rounded-2xl">
            <input id="log-pass" type="password" placeholder="Password" class="w-full p-4 rounded-2xl">
            <button onclick="handleLogin()" class="w-full btn-cyan py-5 rounded-2xl font-bold text-lg">Login</button>
            <p class="text-center text-slate-400 text-sm mt-4">New here? <span onclick="showPage('register-page')" class="text-cyan-400 font-bold cursor-pointer">Register</span></p>
        </div>
    </div>

    <!-- Dashboard -->
    <div id="dashboard-page" class="page p-5">
        <div class="flex justify-between items-center py-6 px-2">
            <div>
                <p class="text-xs text-slate-500 font-bold">Welcome back,</p>
                <h2 id="user-name-ui" onclick="adminTrigger()" class="text-2xl font-bold text-white cursor-pointer">User</h2>
            </div>
            <div class="flex gap-2">
                <button onclick="showPage('refer-page')" class="bg-cyan-500/10 w-12 h-12 rounded-2xl flex items-center justify-center text-cyan-400 border border-cyan-500/20"><i class="fas fa-gift"></i></button>
                <button onclick="logout()" class="bg-red-500/10 w-12 h-12 rounded-2xl flex items-center justify-center text-red-500 border border-red-500/20"><i class="fas fa-power-off"></i></button>
            </div>
        </div>

        <div class="glass p-10 rounded-[3rem] relative overflow-hidden mb-8">
            <div class="absolute top-0 right-0 w-32 h-32 bg-cyan-500/10 rounded-full blur-3xl"></div>
            <p class="text-slate-400 text-xs font-bold uppercase tracking-widest">Available Balance</p>
            <h1 id="balance-ui" class="text-5xl font-bold mt-3 text-white">৳০.০০</h1>
            <div class="grid grid-cols-2 gap-4 mt-10">
                <button onclick="showPage('deposit-page')" class="btn-cyan py-4 rounded-2xl font-bold shadow-lg shadow-cyan-500/20">Deposit</button>
                <button onclick="showPage('withdraw-page')" class="bg-slate-800 py-4 rounded-2xl font-bold border border-white/5">Withdraw</button>
            </div>
        </div>

        <div class="grid grid-cols-2 gap-4">
            <div class="glass p-6 rounded-3xl border-b-4 border-cyan-500">
                <p class="text-[10px] text-slate-500 uppercase font-bold">Total Refer</p>
                <h4 id="refer-count-ui" class="text-xl font-bold text-white">০</h4>
            </div>
            <div class="glass p-6 rounded-3xl border-b-4 border-pink-500">
                <p class="text-[10px] text-slate-500 uppercase font-bold">Status</p>
                <h4 class="text-xl font-bold text-green-400">Active</h4>
            </div>
        </div>
    </div>

    <!-- Package Store (New Section) -->
    <div id="plan-store-page" class="page p-6">
        <h2 class="text-2xl font-bold mb-8 text-center neon-text italic">PREMIUM PACKAGES</h2>
        <div class="space-y-4" id="plans-list">
            <!-- Plans load here via JS -->
        </div>
    </div>

    <!-- Deposit -->
    <div id="deposit-page" class="page p-6">
        <button onclick="showPage('dashboard-page')" class="mb-8 text-cyan-400 flex items-center gap-2"><i class="fas fa-chevron-left"></i> Back</button>
        <div class="glass p-8 rounded-[2.5rem] border-t-4 border-cyan-500">
            <div class="bg-cyan-500/10 p-4 rounded-2xl mb-8 text-center border border-cyan-500/20">
                <p class="text-cyan-400 font-bold text-xs uppercase mb-1">BKash Personal</p>
                <p class="text-2xl font-bold tracking-wider">01621640720</p>
                <button onclick="copyNumber()" class="mt-3 text-[10px] bg-cyan-500 text-black px-4 py-1 rounded-full font-bold uppercase">Copy Number</button>
            </div>
            <input id="dep-amount" type="number" placeholder="Min 50 BDT" class="w-full p-5 rounded-2xl mb-4 text-center font-bold">
            <input id="dep-trx" type="text" placeholder="Transaction ID" class="w-full p-5 rounded-2xl mb-6 text-center font-bold">
            <button onclick="handleDeposit()" class="w-full btn-cyan py-5 rounded-2xl font-bold text-lg uppercase">Confirm</button>
        </div>
    </div>

    <!-- Withdraw -->
    <div id="withdraw-page" class="page p-6">
        <button onclick="showPage('dashboard-page')" class="mb-8 text-pink-400 flex items-center gap-2"><i class="fas fa-chevron-left"></i> Back</button>
        <div class="glass p-8 rounded-[2.5rem] border-t-4 border-pink-500">
            <select id="wit-amount" class="w-full p-5 rounded-2xl mb-4 text-center font-bold appearance-none">
                <option value="55">৳৫৫.০০</option>
                <option value="110">৳১১০.০০</option>
                <option value="220">৳২২০.০০</option>
                <option value="440">৳৪৪০.০০</option>
            </select>
            <input id="wit-num" type="text" placeholder="BKash Number" class="w-full p-5 rounded-2xl mb-6 text-center font-bold">
            <button onclick="handleWithdraw()" class="w-full btn-pink py-5 rounded-2xl font-bold text-lg uppercase">Withdraw</button>
        </div>
    </div>

    <!-- Mining -->
    <div id="package-history-page" class="page p-6">
        <h2 class="text-2xl font-bold mb-8 text-center neon-text uppercase">Mining Assets</h2>
        <div id="package-list-history" class="space-y-4"></div>
    </div>

    <!-- History -->
    <div id="history-page" class="page p-6">
        <h2 class="text-2xl font-bold mb-8 text-center neon-text">RECORDS</h2>
        <div class="flex gap-2 mb-6">
            <button onclick="renderHistory('dep')" id="h-dep-btn" class="flex-1 py-3 rounded-xl font-bold bg-cyan-500/20 text-cyan-400 text-xs border border-cyan-500/50">DEPOSITS</button>
            <button onclick="renderHistory('wit')" id="h-wit-btn" class="flex-1 py-3 rounded-xl font-bold bg-slate-800 text-slate-400 text-xs">WITHDRAWS</button>
        </div>
        <div id="history-list" class="space-y-4"></div>
    </div>

    <!-- Refer -->
    <div id="refer-page" class="page p-6">
        <button onclick="showPage('dashboard-page')" class="mb-8 text-cyan-400 flex items-center gap-2"><i class="fas fa-chevron-left"></i> Back</button>
        <div class="glass p-10 rounded-[3rem] text-center border-b-4 border-cyan-500 mt-10">
            <i class="fas fa-gift text-5xl text-cyan-400 mb-6"></i>
            <p class="text-slate-500 text-xs uppercase font-bold mb-2">My Code</p>
            <h3 id="display-ref-code" class="text-3xl font-bold tracking-widest text-white mb-8">---</h3>
            <button onclick="copyReferCode()" class="w-full btn-cyan py-4 rounded-2xl font-bold uppercase">Copy Refer Code</button>
        </div>
    </div>

    <!-- Help/Support -->
    <div id="support-page" class="page p-6">
        <h2 class="text-2xl font-bold mb-12 text-center neon-text uppercase">Help Center</h2>
        <div class="space-y-4">
            <a href="https://t.me/Owner_Rezaul" target="_blank" class="block glass p-6 rounded-3xl flex items-center gap-4">
                <i class="fab fa-telegram-plane text-3xl text-blue-400"></i>
                <span class="font-bold">Telegram Official</span>
            </a>
            <a href="https://wa.me/8801621640720" target="_blank" class="block glass p-6 rounded-3xl flex items-center gap-4">
                <i class="fab fa-whatsapp text-3xl text-green-500"></i>
                <span class="font-bold">WhatsApp Direct</span>
            </a>
        </div>
    </div>

    <!-- Admin Panel -->
    <div id="admin-page" class="page p-4">
        <div class="flex items-center justify-between mb-8">
            <h2 class="text-xl font-bold text-yellow-500 uppercase">Master Panel</h2>
            <button onclick="showPage('dashboard-page')" class="text-xs text-slate-500">EXIT</button>
        </div>
        <div id="ad-dep" class="space-y-4 mb-10"></div>
        <div id="ad-wit" class="space-y-4"></div>
    </div>

    <!-- Premium Navbar with Lighting -->
    <nav id="navbar" class="hidden fixed bottom-6 left-6 right-6 glass h-24 flex justify-around items-center z-[100] rounded-[2.5rem] border border-white/10 px-4">
        <button onclick="showPage('dashboard-page', this)" class="nav-btn active flex flex-col items-center flex-1"><i class="fas fa-home text-xl"></i><span class="text-[9px] mt-1 font-bold">HOME</span></button>
        <button onclick="showPage('plan-store-page', this)" class="nav-btn flex flex-col items-center flex-1"><i class="fas fa-shopping-cart text-xl"></i><span class="text-[9px] mt-1 font-bold">PLANS</span></button>
        <button onclick="showPage('package-history-page', this)" class="nav-btn flex flex-col items-center flex-1"><i class="fas fa-microchip text-xl"></i><span class="text-[9px] mt-1 font-bold">MINING</span></button>
        <button onclick="showPage('history-page', this)" class="nav-btn flex flex-col items-center flex-1"><i class="fas fa-receipt text-xl"></i><span class="text-[9px] mt-1 font-bold">RECORDS</span></button>
        <button onclick="showPage('support-page', this)" class="nav-btn flex flex-col items-center flex-1"><i class="fas fa-headset text-xl"></i><span class="text-[9px] mt-1 font-bold">HELP</span></button>
    </nav>

    <script>
        // --- Firebase Configuration ---
        const firebaseConfig = {
            apiKey: "AIzaSyCvZ-sWwnbna0TnJNweZ1nyHI5QZEh6r8M",
            authDomain: "neon-invest-bd.firebaseapp.com",
            databaseURL: "https://neon-invest-bd-default-rtdb.firebaseio.com",
            projectId: "neon-invest-bd",
            storageBucket: "neon-invest-bd.firebasestorage.app",
            messagingSenderId: "755271166443",
            appId: "1:755271166443:web:5fe85f7156450069c3d1ae"
        };
        firebase.initializeApp(firebaseConfig);
        const fb = firebase.database();

        let currentUser = null;
        let adminClickCount = 0;

        function adminTrigger() {
            adminClickCount++;
            if(adminClickCount >= 5) { adminClickCount = 0; document.getElementById('pin-modal').classList.remove('hidden'); }
            setTimeout(() => adminClickCount = 0, 3000);
        }

        function showPage(pageId, btn = null) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active-page'));
            document.getElementById(pageId).classList.add('active-page');
            
            const nav = document.getElementById('navbar');
            if(pageId === 'register-page' || pageId === 'login-page') nav.classList.add('hidden');
            else nav.classList.remove('hidden');

            if(btn) {
                document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
            }

            if(currentUser) syncUserData();
            if(pageId === 'history-page') renderHistory('dep');
            window.scrollTo(0,0);
        }

        function escapeEmail(email) { return email.replace(/\./g, ','); }

        function syncUserData() {
            fb.ref('users/' + escapeEmail(currentUser.email)).on('value', (snap) => {
                if(snap.exists()) { currentUser = snap.val(); updateUI(); }
            });
        }

        function updateUI() {
            document.getElementById('user-name-ui').innerText = currentUser.name;
            document.getElementById('balance-ui').innerText = '৳' + (currentUser.balance || 0).toFixed(2);
            document.getElementById('display-ref-code').innerText = currentUser.myReferCode;

            const plans = [
                { id: 1, name: 'SILVER PLAN', price: 50, daily: 15 },
                { id: 2, name: 'GOLD PLAN', price: 100, daily: 30 },
                { id: 3, name: 'PLATINUM PLAN', price: 500, daily: 160 }
            ];
            const pCon = document.getElementById('plans-list');
            pCon.innerHTML = '';
            plans.forEach(p => {
                const purchased = currentUser.purchasedPlans || [];
                const isActive = purchased.find(up => up.id === p.id && up.count < 7);
                pCon.innerHTML += `<div class="glass p-6 rounded-3xl flex justify-between items-center border-l-4 border-cyan-500">
                    <div><h4 class="font-bold text-white text-sm uppercase">${p.name}</h4><p class="text-xs text-slate-500 mt-1">Daily: ৳${p.daily}</p></div>
                    <button onclick="buyPlan(${p.id}, ${p.price}, ${p.daily}, '${p.name}')" ${isActive ? 'disabled' : ''} class="px-6 py-3 rounded-2xl text-xs btn-cyan font-bold">${isActive ? 'Running' : '৳' + p.price}</button>
                </div>`;
            });
            renderMiningList();
            renderAdminData();
        }

        function handleRegister() {
            const n = document.getElementById('reg-name').value, e = document.getElementById('reg-email').value, p = document.getElementById('reg-pass').value, r = document.getElementById('reg-refer').value;
            if(!n || !e || !p) return alert("Fill all fields");
            const userKey = escapeEmail(e);
            fb.ref('users/' + userKey).once('value', (snap) => {
                if(snap.exists()) return alert("Email already exists!");
                const newUser = { name: n, email: e, pass: p, myReferCode: n.split(' ')[0].toUpperCase() + Math.floor(100+Math.random()*900), referredBy: r, balance: 0, purchasedPlans: [] };
                fb.ref('users/' + userKey).set(newUser).then(() => { currentUser = newUser; showPage('dashboard-page'); });
            });
        }

        function handleLogin() {
            const e = document.getElementById('log-email').value, p = document.getElementById('log-pass').value;
            fb.ref('users/' + escapeEmail(e)).once('value', (snap) => {
                const u = snap.val();
                if(u && u.pass === p) { currentUser = u; showPage('dashboard-page'); } 
                else alert("Invalid credentials!");
            });
        }

        function handleDeposit() {
            const amt = parseFloat(document.getElementById('dep-amount').value), trx = document.getElementById('dep-trx').value;
            if(amt < 50 || !trx) return alert("Check inputs");
            const req = { userEmail: currentUser.email, userName: currentUser.name, amount: amt, trx, status: 'Pending', date: new Date().toLocaleString('bn-BD') };
            fb.ref('requests/deposits').push(req);
            alert("Deposit submitted!");
            showPage('dashboard-page');
        }

        function handleWithdraw() {
            const amt = parseFloat(document.getElementById('wit-amount').value), num = document.getElementById('wit-num').value;
            if(currentUser.balance < amt) return alert("Insufficient balance");
            if(num.length < 11) return alert("Enter correct number");
            const req = { userEmail: currentUser.email, userName: currentUser.name, amount: amt, num, status: 'Pending', date: new Date().toLocaleString('bn-BD') };
            fb.ref('requests/withdraws').push(req).then(() => {
                fb.ref('users/' + escapeEmail(currentUser.email)).update({ balance: currentUser.balance - amt });
                alert("Withdrawal submitted!");
                showPage('dashboard-page');
            });
        }

        function renderHistory(type) {
            const list = document.getElementById('history-list');
            const dBtn = document.getElementById('h-dep-btn'), wBtn = document.getElementById('h-wit-btn');
            list.innerHTML = '';
            
            if(type === 'dep') {
                dBtn.className = "flex-1 py-3 rounded-xl font-bold bg-cyan-500/20 text-cyan-400 text-xs border border-cyan-500/50";
                wBtn.className = "flex-1 py-3 rounded-xl font-bold bg-slate-800 text-slate-400 text-xs";
                fb.ref('requests/deposits').once('value', snap => {
                    snap.forEach(child => {
                        const d = child.val();
                        if(d.userEmail === currentUser.email) {
                            list.innerHTML += `<div class="glass p-5 rounded-2xl history-card">
                                <div class="flex justify-between items-center mb-2"><span class="font-bold text-white">৳${d.amount}</span><span class="text-[10px] ${d.status === 'Approved' ? 'text-green-500':'text-yellow-500'} font-bold">${d.status}</span></div>
                                <p class="text-[10px] text-slate-500">Trx: ${d.trx} | ${d.date}</p>
                            </div>`;
                        }
                    });
                });
            } else {
                wBtn.className = "flex-1 py-3 rounded-xl font-bold bg-pink-500/20 text-pink-400 text-xs border border-pink-500/50";
                dBtn.className = "flex-1 py-3 rounded-xl font-bold bg-slate-800 text-slate-400 text-xs";
                fb.ref('requests/withdraws').once('value', snap => {
                    snap.forEach(child => {
                        const w = child.val();
                        if(w.userEmail === currentUser.email) {
                            list.innerHTML += `<div class="glass p-5 rounded-2xl history-card border-l-pink-500">
                                <div class="flex justify-between items-center mb-2"><span class="font-bold text-white">৳${w.amount}</span><span class="text-[10px] ${w.status === 'Approved' ? 'text-green-500':'text-yellow-500'} font-bold">${w.status}</span></div>
                                <p class="text-[10px] text-slate-500">No: ${w.num} | ${w.date}</p>
                            </div>`;
                        }
                    });
                });
            }
        }

        function buyPlan(id, price, daily, name) {
            if(currentUser.balance >= price) {
                const purchased = currentUser.purchasedPlans || [];
                purchased.push({ id, name, daily, lastClaim: 0, count: 0 });
                fb.ref('users/' + escapeEmail(currentUser.email)).update({ balance: currentUser.balance - price, purchasedPlans: purchased }).then(() => {
                    alert("Invested Successfully!");
                    if(currentUser.referredBy) {
                        fb.ref('users').once('value', (snaps) => {
                            snaps.forEach(child => { if(child.val().myReferCode === currentUser.referredBy) fb.ref('users/' + child.key).update({ balance: (child.val().balance || 0) + (price * 0.10) }); });
                        });
                    }
                });
            } else alert("Low Balance!");
        }

        function renderMiningList() {
            const packCon = document.getElementById('package-list-history');
            const purchased = currentUser.purchasedPlans || [];
            packCon.innerHTML = purchased.length ? '' : '<p class="text-slate-600 text-center py-20 uppercase text-[10px] font-bold">No active mining plans</p>';
            purchased.forEach((item, index) => {
                const now = Date.now(), next = (item.lastClaim || 0) + (24 * 60 * 60 * 1000);
                const can = now >= next && item.count < 7;
                let action = item.count >= 7 ? '<span class="text-red-500 font-bold text-xs">EXPIRED</span>' : (can ? `<button onclick="claimProfit(${index})" class="btn-cyan px-6 py-2 rounded-xl text-xs font-bold uppercase">Claim</button>` : `<div class="text-cyan-400 text-xs font-bold countdown-timer" data-ms="${next - now}">Wait...</div>`);
                packCon.innerHTML += `<div class="glass p-6 rounded-3xl border-l-4 border-green-500 flex justify-between items-center"><div><h4 class="font-bold text-white text-xs">${item.name}</h4><p class="text-[10px] text-slate-500">Day ${item.count}/7</p></div><div>${action}</div></div>`;
            });
        }

        function claimProfit(idx) {
            const purchased = currentUser.purchasedPlans;
            purchased[idx].lastClaim = Date.now();
            purchased[idx].count++;
            fb.ref('users/' + escapeEmail(currentUser.email)).update({ balance: currentUser.balance + purchased[idx].daily, purchasedPlans: purchased });
        }

        function renderAdminData() {
            fb.ref('requests/deposits').on('value', snap => {
                const con = document.getElementById('ad-dep'); con.innerHTML = '<h3 class="text-xs font-bold text-cyan-400 mb-4 tracking-widest">DEPOSITS</h3>';
                snap.forEach(child => {
                    const d = child.val();
                    if(d.status === 'Pending') con.innerHTML += `<div class="glass p-5 rounded-2xl border-l-4 border-cyan-500 mb-3"><p class="text-xs font-bold">${d.userEmail}</p><p class="text-xl font-bold">৳${d.amount}</p><button onclick="adminAction('dep', '${child.key}', 'Approved', '${d.userEmail}', ${d.amount})" class="w-full bg-green-600 py-2 rounded-xl text-xs font-bold mt-3">APPROVE</button></div>`;
                });
            });
            fb.ref('requests/withdraws').on('value', snap => {
                const con = document.getElementById('ad-wit'); con.innerHTML = '<h3 class="text-xs font-bold text-pink-500 mb-4 tracking-widest">WITHDRAWS</h3>';
                snap.forEach(child => {
                    const w = child.val();
                    if(w.status === 'Pending') con.innerHTML += `<div class="glass p-5 rounded-2xl border-l-4 border-pink-500 mb-3"><p class="text-xs font-bold">${w.num}</p><p class="text-xl font-bold">৳${w.amount}</p><button onclick="adminAction('wit', '${child.key}', 'Approved')" class="w-full bg-green-600 py-2 rounded-xl text-xs font-bold mt-3">PAID</button></div>`;
                });
            });
        }

        function adminAction(type, key, status, userEmail, amount) {
            fb.ref('requests/' + (type === 'dep' ? 'deposits/' : 'withdraws/') + key).update({ status }).then(() => {
                if(status === 'Approved' && type === 'dep') {
                    fb.ref('users/' + escapeEmail(userEmail)).once('value', s => { fb.ref('users/' + escapeEmail(userEmail)).update({ balance: (s.val().balance || 0) + amount }); });
                }
            });
        }

        function checkAdminPin() { if(document.getElementById('admin-pin-input').value === "@rezaulkarim753@") { document.getElementById('pin-modal').classList.add('hidden'); showPage('admin-page'); } else alert("Wrong Pin"); }
        function logout() { location.reload(); }
        function copyNumber() { navigator.clipboard.writeText("01621640720"); alert("Number Copied"); }
        function copyReferCode() { navigator.clipboard.writeText(currentUser.myReferCode); alert("Code Copied"); }

        setInterval(() => {
            document.querySelectorAll('.countdown-timer').forEach(el => {
                let ms = parseInt(el.getAttribute('data-ms'));
                if (ms > 0) {
                    ms -= 1000; el.setAttribute('data-ms', ms);
                    const h = Math.floor(ms/3600000), m = Math.floor((ms%3600000)/60000), s = Math.floor((ms%60000)/1000);
                    el.innerText = `${h}:${m}:${s}`;
                } else renderMiningList();
            });
        }, 1000);
    </script>
</body>
</html>
