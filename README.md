<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crypto Noon</title>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        body { background-color: #0b0808; color: #ffffff; font-family: Tahoma, sans-serif; margin: 0; padding: 10px; padding-bottom: 90px; }
        .header { display: flex; align-items: center; justify-content: space-between; padding: 10px; margin-bottom: 5px; }
        .profile-area { display: flex; align-items: center; gap: 10px; }
        .logo { width: 45px; height: 45px; background: linear-gradient(135deg, #e50914, #8b0000); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; color: #fff; font-size: 18px; box-shadow: 0 0 10px rgba(229, 9, 20, 0.5); }
        .title-text h2 { margin: 0; font-size: 16px; color: #ff3333; }
        .title-text p { margin: 0; font-size: 12px; color: #999; text-align: center; }
        .balance-card { background: linear-gradient(135deg, #170d0d, #0f0707); border: 1px solid #e5091444; border-radius: 16px; padding: 15px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.5); }
        .points-box h3 { margin: 0; font-size: 12px; color: #ff6666; }
        .points-box .num { font-size: 26px; font-weight: bold; color: #fff; }
        .coin-icon { width: 55px; height: 55px; background: radial-gradient(circle, #ffee58 0%, #fdd835 70%, #fbc02d 100%); border: 4px solid #f57f17; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 900; color: #fffde7; font-size: 20px; }
        .section-title { text-align: center; color: #ff3333; margin-bottom: 15px; font-size: 16px; font-weight: bold; }
        .quest-card { background-color: #120909; border: 1px solid #e5091433; border-radius: 12px; padding: 10px 12px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
        .quest-left { display: flex; align-items: center; gap: 10px; font-size: 13px; }
        .reward-badge { background-color: #240c0c; color: #ff6666; padding: 4px 10px; border-radius: 20px; font-size: 12px; border: 1px solid #e5091444; }
        .go-btn { background: linear-gradient(135deg, #e50914, #990000); color: #fff; border: none; padding: 8px 18px; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 13px; }
        .note-box { background-color: #140808; border: 1px solid #e5091433; border-radius: 10px; padding: 10px; font-size: 11px; color: #ff6666; text-align: center; margin-bottom: 15px; }
        .nav-bar { position: fixed; bottom: 0; left: 0; right: 0; background-color: #0b0808; border-top: 1px solid #1f0e0e; display: flex; justify-content: space-around; padding: 10px 0; z-index: 100; }
        .nav-item { text-align: center; color: #666; font-size: 11px; cursor: pointer; }
        .nav-item.active { color: #e50914; }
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
    <div class="section-title">📋 المهام</div>
    <div class="note-box">أكمل المهام التالية لتحصل على نقاط.</div>
    <div class="quest-card">
        <button class="go-btn" onclick="alert('تم الانجاز!')">اذهب الآن</button>
        <div class="quest-left">
            <span class="reward-badge">2+ نقطة</span>
            <span>Task 1</span>
        </div>
    </div>
    <div class="nav-bar">
        <div class="nav-item active">
            <div style="font-size: 16px;">📋</div>
            <div>المهام</div>
        </div>
    </div>
</body>
</html>

