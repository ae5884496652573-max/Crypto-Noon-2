<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crypto Noon</title>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        body {
            background-color: #0b0808;
            color: #ffffff;
            font-family: Tahoma, sans-serif;
            margin: 0;
            padding: 10px;
            padding-bottom: 90px;
        }
        .header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 10px;
            margin-bottom: 5px;
        }
        .profile-area {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .logo {
            width: 45px;
            height: 45px;
            background: linear-gradient(135deg, #e50914, #8b0000);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: #fff;
            font-size: 18px;
            box-shadow: 0 0 10px rgba(229, 9, 20, 0.5);
        }
        .title-text h2 { margin: 0; font-size: 16px; color: #ff3333; }
        .title-text p { margin: 0; font-size: 12px; color: #999; text-align: center; }
        
        .balance-card {
            background: linear-gradient(135deg, #170d0d, #0f0707);
            border: 1px solid #e5091444;
            border-radius: 16px;
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
        }
        .points-box h3 { margin: 0; font-size: 12px; color: #ff6666; }
        .points-box .num { font-size: 26px; font-weight: bold; color: #fff; }
        
        .coin-icon {
            width: 55px;
            height: 55px;
            background: radial-gradient(circle, #ffee58 0%, #fdd835 70%, #fbc02d 100%);
            border: 4px solid #f57f17;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            color: #fffde7;
            font-size: 20px;
            text-shadow: 2px 2px 0px #b71c1c, -1px -1px 0px #e65100, 0px 4px 6px rgba(0, 0, 0, 0.8);
            box-shadow: 0 0 15px rgba(253, 216, 53, 0.6), inset 0 3px 6px rgba(255, 255, 255, 0.8);
        }
        
        .section-title {
            text-align: center;
            color: #ff3333;
            margin-bottom: 15px;
            font-size: 16px;
            font-weight: bold;
        }
        
        .card-box {
            background-color: #120909;
            border: 1px solid #e5091433;
            border-radius: 14px;
            padding: 15px;
            margin-bottom: 15px;
            text-align: center;
        }

        .quest-card {
            background-color: #120909;
            border: 1px solid #e5091433;
            border-radius: 12px;
            padding: 10px 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }
        .quest-left {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 13px;
        }
        .reward-badge {
            background-color: #240c0c;
            color: #ff6666;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 12px;
            border: 1px solid #e5091444;
        }
        .go-btn {
            background: linear-gradient(135deg, #e50914, #990000);
            color: #fff;
            border: none;
            padding: 8px 18px;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            font-size: 13px;
            box-shadow: 0 2px 8px rgba(229, 9, 20, 0.4);
        }
        .timer-btn {
            background: linear-gradient(135deg, #555, #333);
            color: #ffcc00;
            border: none;
            padding: 8px 12px;
            border-radius: 8px;
            font-weight: bold;
            font-size: 11px;
            cursor: default;
        }
        .claim-btn {
            background: linear-gradient(135deg, #ff9800, #e65100);
            color: #fff;
            border: none;
            padding: 8px 14px;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            font-size: 12px;
            box-shadow: 0 2px 8px rgba(255, 152, 0, 0.4);
        }
        .done-btn {
            background-color: #222;
            color: #777;
            border: 1px solid #444;
            padding: 8px 18px;
            border-radius: 8px;
            font-weight: bold;
            font-size: 12px;
            cursor: default;
        }
        
        .note-box {
            background-color: #140808;
            border: 1px solid #e5091433;
            border-radius: 10px;
            padding: 10px;
            font-size: 11px;
            color: #ff6666;
            text-align: center;
            margin-bottom: 15px;
            line-height: 1.6;
        }

        .info-banner {
            background-color: #140808;
            border: 1px solid #e5091444;
            border-radius: 10px;
            padding: 10px;
            text-align: center;
            color: #ff6666;
            font-size: 12px;
            margin-bottom: 15px;
        }

        .referral-progress-box {
            background-color: #140808;
            border: 1px solid #e5091444;
            border-radius: 12px;
            padding: 12px;
            margin-bottom: 15px;
            text-align: right;
        }
        .progress-bar-container {
            width: 100%;
            background-color: #240c0c;
            border-radius: 10px;
            height: 10px;
            overflow: hidden;
            margin-top: 8px;
            border: 1px solid #e5091433;
        }
        .progress-bar-fill {
            height: 100%;
            background: linear-gradient(90deg, #e50914, #ff6666);
            width: 0%;
            transition: width 0.4s ease;
        }

        .tiers-container {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 15px;
        }
        .tier-card {
            background-color: #120909;
            border: 1px solid #e5091444;
            border-radius: 14px;
            padding: 12px 8px;
            text-align: center;
        }
        .tier-card p {
            margin: 0 0 5px 0;
            font-size: 12px;
            color: #ff9999;
        }
        .tier-card h3 {
            margin: 0 0 10px 0;
            font-size: 22px;
            color: #fff;
        }
        .tier-btn {
            background: linear-gradient(135deg, #e50914, #990000);
            color: #fff;
            border: none;
            width: 100%;
            padding: 6px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            cursor: pointer;
        }

        .page-content {
            display: none;
        }
        .page-content.active-page {
            display: block;
        }

        .nav-bar {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background-color: #0b0808;
            border-top: 1px solid #1f0e0e;
            display: flex;
            justify-content: space-around;
            padding: 10px 0;
            z-index: 100;
        }
        .nav-item {
            text-align: center;
            color: #666;
            font-size: 11px;
            cursor: pointer;
        }
        .nav-item.active {
            color: #e50914;
        }
        
        .copy-box-wrapper {
            display: flex;
            background: #080505;
            border: 1px solid #e5091444;
            border-radius: 10px;
            overflow: hidden;
            margin: 10px 0;
            align-items: center;
        }
        input[type="text"] {
            width: 100%;
            padding: 10px;
            background: transparent;
            border: none;
            color: #fff;
            text-align: right;
            font-size: 12px;
            outline: none;
        }
        .copy-icon-btn {
            background: linear-gradient(135deg, #e50914, #990000);
            border: none;
            color: #fff;
            padding: 10px 15px;
            cursor: pointer;
            font-size: 16px;
        }
    </style>
</head>
<body>

    <div class="header">
        <div class="profile-area">
            <div class="logo">CN</div>
            <div class="title-text">
                <h2>Crypto Noon</h2>
                <p>بوت</p>
            </div>
        </div>
    </div>

    <div class="balance-card">
        <div class="points-box">
            <h3>رصيد نقاطك</h3>
            <div class="num" id="userPointsDisplay">0 نقاط</div>
        </div>
        <div class="coin-icon">CN</div>
    </div>

    <!-- صفحة المهام -->
    <div id="page-tasks" class="page-content active-page">
        <div class="section-title">📋 المهام</div>
        <div style="text-align: center; font-size: 12px; color: #aaa; margin-bottom: 10px;">أكمل المهام التالية لتحصل على نقاط (تتجدد المهام كل 24 ساعة)</div>
        
        <div class="note-box">
            ملاحظة: اضغط "اذهب الآن" وانتظر 30 ثانية في الرابط، ثم عُد لتظهر لك خيار "اضغط للاستلام".
        </div>

        <div id="tasksListContainer"></div>
    </div>

    <!-- صفحة دعوة الأصدقاء -->
    <div id="page-referral" class="page-content">
        <div class="section-title">👥 دعوة الأصدقاء</div>
        
        <div class="referral-progress-box">
            <div style="display: flex; justify-content: space-between; font-size: 12px; color: #ff9999;">
                <span>عدد الدعوات: <strong id="currentRefNum" style="color: #fff;">0</strong> / 50</span>
                <span id="refProgressText">متبقي 50 دعوة</span>
            </div>
            <div class="progress-bar-container">
                <div class="progress-bar-fill" id="refProgressBar" style="width: 0%;"></div>
            </div>
        </div>

        <div class="info-banner">
            ⏰ يتم تجديد الحد الأقصى للدعوات كل 24 ساعة
        </div>

        <div class="tiers-container">
            <div class="tier-card">
                <p>ادعِ 5 أصدقاء</p>
                <h3>5</h3>
                <button class="tier-btn" onclick="claimReward(5, 5)">5 نقاط</button>
            </div>
            <div class="tier-card">
                <p>ادعِ 10 أصدقاء</p>
                <h3>10</h3>
                <button class="tier-btn" onclick="claimReward(10, 12)">12 نقطة</button>
            </div>
            <div class="tier-card">
                <p>ادعِ 15 صديق</p>
                <h3>15</h3>
                <button class="tier-btn" onclick="claimReward(15, 13)">13 نقطة</button>
            </div>
            <div class="tier-card">
                <p>ادعِ 20 صديق</p>
                <h3>20</h3>
                <button class="tier-btn" onclick="claimReward(20, 25)">25 نقاط</button>
            </div>
        </div>

        <div class="card-box">
            <p style="font-size: 13px; color: #ff6666; margin-top: 0;">ادعُ أصدقاءك واحصل على نقاط رائعة!</p>
            <p style="font-size: 11px; color: #aaa; text-align: right; margin-bottom: 2px;">رابط دعوتك الخاص</p>
            <div class="copy-box-wrapper">
                <input type="text" readonly value="" id="refLink">
                <button class="copy-icon-btn" onclick="copyRef()">📋</button>
            </div>
            <button class="go-btn" style="width: 100%; margin-top: 5px; background: #800000;" onclick="copyRef()">مشاركة الرابط</button>
        </div>

        <div class="card-box" style="text-align: right; font-size: 11px; line-height: 1.8; color: #ccc;">
            <div style="color: #ff3333; font-weight: bold; margin-bottom: 5px;">ملاحظات:</div>
            • يجب أن يكون صديقك جديداً ولم يستخدم البوت من قبل.<br>
            • سيتم احتساب النقاط بعد التأكد من صحة الدعوة.
        </div>
    </div>

    <!-- صفحة السحب -->
    <div id="page-withdraw" class="page-content">
        <div class="section-title">💰 السحب</div>
        <div style="text-align: center; font-size: 12px; color: #aaa; margin-bottom: 10px;">اسحب أرباحك بسهولة وأمان</div>

        <div class="card-box" style="text-align: right; font-size: 11px; line-height: 1.8; color: #ccc;">
            <div style="color: #ff3333; font-weight: bold; margin-bottom: 5px;">شروط السحب:</div>
            • الحد الأدنى للسحب: 0.10 USDT (يساوي 100 نقطة)<br>
            • يتم دفع طلبات السحب كل يوم جمعة لمراجعة الحسابات.<br>
            • يجب إكمال جميع المهام ودعوة 15 صديقاً على الأقل لتفعيل السحب.
        </div>

        <div class="card-box" id="withdrawLockedBox">
            <div style="display: flex; justify-content: space-between; font-size: 12px; margin-bottom: 10px;">
                <span style="color: #ff6666;">حالة الشروط</span>
                <span id="conditionsStatus">0 / 15 دعوة (0 / 100 نقطة)</span>
            </div>
            <button class="go-btn" style="width: 100%; background: linear-gradient(135deg, #8b0000, #400);" onclick="tryWithdraw()">🔒 السحب غير متاح</button>
        </div>

        <div class="card-box" id="withdrawActiveBox" style="display: none; border-color: #00ff6644;">
            <div style="color: #00ff66; font-weight: bold; font-size: 13px; margin-bottom: 8px;">🎉 مبروك! استوفيت كافة الشروط</div>
            <p style="font-size: 11px; color: #ccc; text-align: right; margin-bottom: 2px;">أدخل عنوان محفظة LTC الخاصة بك:</p>
            <div class="copy-box-wrapper">
                <input type="text" id="ltcWalletInput" placeholder="LTC Wallet Address..." style="text-align: left; direction: ltr;">
            </div>
            <button class="go-btn" style="width: 100%; margin-top: 10px; background: linear-gradient(135deg, #00aa44, #004411);" onclick="submitWithdraw()">تأكيد وإرسال السحب</button>
        </div>
    </div>

    <!-- شريط التنقل السفلي -->
    <div class="nav-bar">
        <div class="nav-item" id="nav-referral" onclick="switchPage('referral')">
            <div style="font-size: 16px;">👥</div>
            <div>دعوة الأصدقاء</div>
        </div>
        <div class="nav-item" id="nav-tasks" onclick="switchPage('tasks')">
            <div style="font-size: 16px;">📋</div>
            <div>المهام</div>
        </div>
        <div class="nav-item" id="nav-withdraw" onclick="switchPage('withdraw')">
            <div style="font-size: 16px;">💰</div>
            <div>السحب</div>
        </div>
    </div>

    <script>
        let tg = window.Telegram.WebApp;
        tg.expand();

        let userId = (tg.initDataUnsafe && tg.initDataUnsafe.user && tg.initDataUnsafe.user.id) ? tg.initDataUnsafe.user.id : 'user_' + Math.floor(Math.random() * 1000000);
        let refLinkVal = `https://t.me/CryptoNoon_bot?start=${userId}`;
        document.getElementById('refLink').value = refLinkVal;

        let lastResetTime = localStorage.getItem(`cn_reset_time_${userId}`);
        let currentTime = new Date().getTime();
        let twentyFourHours = 24 * 60 * 60 * 1000;

        if (!lastResetTime || (currentTime - lastResetTime >= twentyFourHours)) {
            localStorage.setItem(`cn_reset_time_${userId}`, currentTime);
            for (let i = 1; i <= 26; i++) {
                localStorage.removeItem(`task_state_${userId}_${i}`);
            }
            localStorage.setItem(`user_refs_${userId}`, '0');
        }

        let userReferrals = parseInt(localStorage.getItem(`user_refs_${userId}`)) || 0; 
        let userPoints = parseInt(localStorage.getItem(`cn_points_${userId}`)) || 0;    

        const tasksData = [
            { id: 1, name: "Task 1", url: "https://cryptonoon1620.blogspot.com/2026/07/crypto-noon.html", reward: 2 },
            { id: 2, name: "Task 2", url: "https://www.effectivecpmnetwork.com/e1jv2pcy?key=77476a8369e329e1fa7ad6b0ae311ba1", reward: 2 },
            { id: 3, name: "Task 3", url: "https://cryptonoon1620.blogspot.com/2026/07/blog-post.html", reward: 2 },
            { id: 4, name: "Task 4", url: "https://www.effectivecpmnetwork.com/terq9a3knf?key=7a439631c15e62f5d4888121bf680877", reward: 2 },
            { id: 5, name: "Task 5", url: "https://cryptonoon1620.blogspot.com/2026/07/titulo-gana-litecoin-ltc-gratis-cada-24.html", reward: 2 },
            { id: 6, name: "Task 6", url: "https://www.effectivecpmnetwork.com/w0u75hpnp3?key=f8394ea18f3a85a12298d2957018b97d", reward: 2 },
            { id: 7, name: "Task 7", url: "https://cryptonoon1620.blogspot.com/2026/07/usdt.html", reward: 2 },
            { id: 8, name: "Task 8", url: "https://www.effectivecpmnetwork.com/j3xv3g89p0?key=b2cc5150bbf296c877ddc3b288fec6a0", reward: 2 },
            { id: 9, name: "Task 9", url: "https://cryptonoon1620.blogspot.com/2026/06/usdt-24-crypto-noon.html", reward: 2 },
            { id: 10, name: "Task 10", url: "https://www.effectivecpmnetwork.com/hu5guhh3u9?key=ba1544dab1fec964178780783a4a5190", reward: 2 },
            { id: 11, name: "Task 11", url: "https://cryptonoon1620.blogspot.com/2026/06/usdt.html", reward: 2 },
            { id: 12, name: "Task 12", url: "https://www.effectivecpmnetwork.com/h5wyif9di?key=641c0529816c11fd32dc9e45c8fae79f", reward: 2 },
            { id: 13, name: "Task 13", url: "https://cryptonoon1620.blogspot.com/2026/06/ltc.html", reward: 2 },
            { id: 14, name: "Task 14", url: "https://www.effectivecpmnetwork.com/pemsfhpi5?key=81b5bc182d0e7d2fcec176be1c616de1", reward: 2 },
            { id: 15, name: "Task 15", url: "https://www.effectivecpmnetwork.com/xqb3qn9u4y?key=f894c62084b213c3217d727e0a486771", reward: 2 },
            { id: 16, name: "Task 16", url: "https://www.effectivecpmnetwork.com/r0rja3wf75?key=3417547a6a65b4a22c818a23b8b23a7e", reward: 2 },
            { id: 17, name: "Task 17", url: "https://www.effectivecpmnetwork.com/ae3a455nh?key=37e28d5e64dfbb4e19333f02371c60c5", reward: 2 },
            { id: 18, name: "Task 18", url: "https://www.effectivecpmnetwork.com/ns0jm5q4j?key=7eb99e524eab56a0b81a052f402b6955", reward: 2 },
            { id: 19, name: "Task 19", url: "https://www.effectivecpmnetwork.com/hkk75b737?key=7f5b6b3e36bc30e21ae7f39359511d59", reward: 2 },
            { id: 20, name: "Task 20", url: "https://www.effectivecpmnetwork.com/xg72z66vc?key=01df2103694bafb9aa384cdcfc5bfce6", reward: 2 },
            { id: 21, name: "Task 21", url: "https://www.effectivecpmnetwork.com/xvp3c8hne?key=48617207cfe61c9343393efb8a1fea69", reward: 2 },
            { id: 22, name: "Task 22", url: "https://www.effectivecpmnetwork.com/icqhaii7ey?key=dd164c2d22476a976bd4e7f0d388c950", reward: 2 },
            { id: 23, name: "Task 23", url: "https://www.effectivecpmnetwork.com/hmbuzgyrk?key=ea132f5736904c5804a0fe84eaedb2cb", reward: 2 },
            { id: 24, name: "Task 24", url: "https://www.effectivecpmnetwork.com/xe20c05b?key=8b26036cd5da361c818e25029eb3cafc", reward: 2 },
            { id: 25, name: "Task 25", url: "https://www.effectivecpmnetwork.com/vyfm3c2a?key=0c1a0ee2d0a6d7b45fa82f8bd6d390ee", reward: 2 },
            { id: 26, name: "Task 26", url: "https://www.effectivecpmnetwork.com/e7awg98hn?key=dd81476a2a21061829d19c2b9fc16340", reward: 2 }
        ];

        function updateUI() {
            document.getElementById('userPointsDisplay').innerText = userPoints + " نقاط";
            localStorage.setItem(`cn_points_${userId}`, userPoints);
            updateReferralProgress();
        }

        function updateReferralProgress() {
            document.getElementById('currentRefNum').innerText = userReferrals;
            let percentage = (userReferrals / 50) * 100;
            if (percentage > 100) percentage = 100;
            document.getElementById('refProgressBar').style.width = percentage + "%";
            
            let remaining = 50 - userReferrals;
            if (remaining > 0) {
                document.getElementById('refProgressText').innerText = `متبقي ${remaining} دعوة`;
            } else {
                document.getElementById('refProgressText').innerText = `أتممت المطلوب بنجاح! 🎉`;
            }
        }

        function renderTasks() {
            let container = document.getElementById('tasksListContainer');
            container.innerHTML = "";

            tasksData.forEach(task => {
                let taskState = localStorage.getItem(`task_state_${userId}_${task.id}`) || 'go'; 
                let btnHTML = "";

                if (taskState === 'go') {
                    btnHTML = `<button class="go-btn" onclick="startTask(${task.id}, '${task.url}')">اذهب الآن</button>`;
                } else if (taskState === 'waiting') {
                    btnHTML = `<button class="timer-btn" id="timer_btn_${task.id}">انتظر 30 ثانية...</button>`;
                } else if (taskState === 'claim') {
                    btnHTML = `<button class="claim-btn" onclick="claimTask(${task.id}, ${task.reward})">اضغط للاستلام</button>`;
                } else {
                    btnHTML = `<button class="done-btn">تم الاستلام ✔</button>`;
                }

                container.innerHTML += `
                    <div class="quest-card">
                        ${btnHTML}
                        <div class="quest-left">
                            <span class="reward-badge">${task.reward}+ نقطة</span>
                            <span>${task.name}</span>
                        </div>
                    </div>
                `;
            });
        }

        function startTask(id, url) {
            window.open(url, '_blank');
            localStorage.setItem(`task_state_${userId}_${id}`, 'waiting');
            renderTasks();
            
            let timeLeft = 30;
            let btnElement = document.getElementById(`timer_btn_${id}`);
            
            let countdown = setInterval(() => {
                timeLeft--;
                if (btnElement) {
                    btnElement.innerText = `انتظر ${timeLeft} ثانية...`;
                }
                if (timeLeft <= 0) {
                    clearInterval(countdown);
                    localStorage.setItem(`task_state_${userId}_${id}`, 'claim');
                    renderTasks();
                }
            }, 1000);
        }

        function claimTask(id, reward) {
            userPoints += reward;
            updateUI();
            localStorage.setItem(`task_state_${userId}_${id}`, 'done');
            renderTasks();
            alert(`تم إضافة ${reward} نقطة إلى رصيدك بنجاح!`);
        }

        function switchPage(pageName) {
            document.querySelectorAll('.page-content').forEach(p => p.classList.remove('active-page'));
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));

            if (pageName === 'tasks') {
                document.getElementById('page-tasks').classList.add('active-page');
                document.getElementById('nav-tasks').classList.add('active');
            } else if (pageName === 'referral') {
                document.getElementById('page-referral').classList.add('active-page');
                document.getElementById('nav-referral').classList.add('active');
            } else if (pageName === 'withdraw') {
                document.getElementById('page-withdraw').classList.add('active-page');
                document.getElementById('nav-withdraw').classList.add('active');
                checkWithdrawUnlock();
            }
        }

        function copyRef() {
            var copyText = document.getElementById("refLink");
            copyText.select();
            navigator.clipboard.writeText(copyText.value);
            alert("تم نسخ رابط الدعوة الخاص بك بنجاح!");
        }

        function claimReward(requiredCount, rewardPoints) {
            if (userReferrals >= requiredCount) {
                userPoints += rewardPoints;
                updateUI();
                alert(`تم إضافة النقاط بنجاح! تم إضافة ${rewardPoints} نقطة إلى رصيدك.`);
            } else {
                let remaining = requiredCount - userReferrals;
                alert(`لم يتم الاكتمال! لديك حالياً ${userReferrals} دعوات، يتبقى لك ${remaining} دعوات إضافية لتصل إلى ${requiredCount} وتستلم الجائزة.`);
            }
        }

        function checkWithdrawUnlock() {
            let lockedBox = document.getElementById('withdrawLockedBox');
            let activeBox = document.getElementById('withdrawActiveBox');
            
            if (userReferrals >= 15 && userPoints >= 100) {
                lockedBox.style.display = 'none';
                activeBox.style.display = 'block';
            } else {
                lockedBox.style.display = 'block';
                activeBox.style.display = 'none';
                document.getElementById('conditionsStatus').innerText = `${userReferrals} / 15 دعوة (${userPoints} / 100 نقطة)`;
            }
        }

        function tryWithdraw() {
            alert("يجب إكمال المهام وجمع 100 نقطة على الأقل ودعوة 15 صديقاً أولاً لفتح السحب!");
        }

        function submitWithdraw() {
            let ltcAddress = document.getElementById('ltcWalletInput').value.trim();
            if (ltcAddress === "") {
                alert("الرجاء إدخال عنوان محفظة LTC صحيح!");
                return;
            }
            alert("تم إرسال طلب السحب بنجاح وسيتم المراجعة والدفع يوم الجمعة القادم!");
        }

        updateUI();
        renderTasks();
        switchPage('tasks');
    </script>
</body>
</html>

