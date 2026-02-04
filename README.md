# Ffff.html<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Prabina Tiffin Services</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        /* --- STYLING --- */
        :root {
            --primary: #FF512F;
            --primary-dark: #DD2476;
            --student: #FF9800;
            --worker: #2196F3;
            --bg: #F0F2F5;
            --text-main: #2D3436;
            --white: #ffffff;
            --location-bg: #e8f5e9;
            --location-text: #2e7d32;
            --pay-color: #5f27cd;
            --alert-bg: #fff3cd;
            --alert-text: #856404;
        }

        body { font-family: 'Poppins', sans-serif; margin: 0; padding: 0; background-color: var(--bg); color: var(--text-main); padding-bottom: 80px; }
        
        /* HEADER */
        header { background: linear-gradient(to right, var(--primary), var(--primary-dark)); padding: 15px 20px; color: white; border-bottom-left-radius: 20px; border-bottom-right-radius: 20px; box-shadow: 0 4px 15px rgba(221, 36, 118, 0.3); text-align: center; }
        .brand-name { font-size: 22px; font-weight: 700; margin: 0; }
        .location-tag { font-size: 12px; background: rgba(255,255,255,0.2); padding: 2px 10px; border-radius: 10px; display: inline-block; margin-top: 5px; }

        /* SLIDESHOW */
        .slider-container { width: 100%; overflow: hidden; margin-bottom: 20px; margin-top: -10px; }
        .slider-wrapper { display: flex; transition: transform 0.5s ease-in-out; width: 100%; }
        .slide { min-width: 100%; height: 220px; }
        .slide img { width: 100%; height: 100%; object-fit: cover; border-radius: 0 0 20px 20px; }

        /* CARDS */
        .card { background: var(--white); margin: 15px; padding: 20px; border-radius: 20px; box-shadow: 0 5px 20px rgba(0,0,0,0.05); animation: floatUp 0.5s ease; }
        @keyframes floatUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

        /* LOCATION CARD */
        .location-card { background-color: var(--location-bg); border: 1px dashed var(--location-text); }
        .location-title { color: var(--location-text); font-weight: 700; display: flex; align-items: center; gap: 5px; margin-bottom: 5px; }
        .location-text { font-size: 13px; color: #333; line-height: 1.5; }

        /* TIFFIN ALERT BOX */
        .tiffin-alert {
            background-color: var(--alert-bg);
            color: var(--alert-text);
            padding: 10px;
            border-radius: 10px;
            font-size: 12px;
            border-left: 4px solid #ffeeba;
            margin-top: 10px;
            line-height: 1.5;
        }

        h2 { font-size: 18px; margin-top: 0; font-weight: 700; }
        .menu-item { display: flex; justify-content: space-between; border-bottom: 1px dashed #eee; padding: 12px 0; font-size: 14px; }
        .price { font-weight: 700; color: var(--primary); background: #ffe0e6; padding: 4px 10px; border-radius: 10px; font-size: 13px; }

        /* SUBSCRIPTION PASS */
        .pass-card { border-radius: 20px; padding: 20px; color: white; position: relative; overflow: hidden; margin-top: 10px; text-align: center; }
        .student-pass { background: linear-gradient(135deg, #FF9966, #FF5E62); }
        .worker-pass { background: linear-gradient(135deg, #56CCF2, #2F80ED); }
        .pass-price { font-size: 32px; font-weight: 700; margin: 10px 0; }
        .shine { position: absolute; top: 0; left: -100%; width: 50%; height: 100%; background: linear-gradient(to right, rgba(255,255,255,0) 0%, rgba(255,255,255,0.3) 50%, rgba(255,255,255,0) 100%); transform: skewX(-25deg); animation: shine 6s infinite; }
        @keyframes shine { 0% { left: -100%; } 20% { left: 200%; } 100% { left: 200%; } }

        /* PAYMENT SECTION */
        .payment-box { margin-top: 15px; background: #f9f9f9; padding: 15px; border-radius: 15px; border: 1px solid #eee; }
        .pay-number { font-size: 18px; font-weight: bold; color: #333; letter-spacing: 1px; margin-bottom: 10px; display: block; }
        .btn-pay { display: flex; align-items: center; justify-content: center; width: 100%; background-color: var(--pay-color); color: white; padding: 12px; border-radius: 50px; text-decoration: none; font-weight: 600; margin-bottom: 10px; box-shadow: 0 4px 10px rgba(95, 39, 205, 0.3); }
        .btn-wa { display: block; width: 100%; background-color: #25D366; color: white; text-align: center; padding: 12px; border-radius: 50px; text-decoration: none; font-weight: 600; box-shadow: 0 4px 10px rgba(37, 211, 102, 0.4); font-size: 14px; }

        /* NAV */
        .bottom-nav { position: fixed; bottom: 0; width: 100%; background: white; padding: 10px 0; display: flex; justify-content: space-around; border-top-left-radius: 20px; border-top-right-radius: 20px; box-shadow: 0 -5px 20px rgba(0,0,0,0.05); z-index: 100; }
        .nav-item { text-align: center; flex: 1; color: #b2bec3; font-size: 11px; cursor: pointer; }
        .nav-item.active { color: var(--primary); transform: translateY(-3px); font-weight: bold; }
        .nav-icon { font-size: 20px; display: block; margin-bottom: 3px; }
        .page { display: none; } 
        .page.active { display: block; }
    </style>
</head>
<body>

    <header>
        <div class="brand-name">Prabina Tiffin Services</div>
        <div class="location-tag">📍 Niyamagiri Vedanta Nagar</div>
    </header>

    <div id="home" class="page active">
        <div class="slider-container">
            <div class="slider-wrapper" id="slider">
                <div class="slide"><img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80"></div>
                <div class="slide"><img src="https://images.unsplash.com/photo-1626804475297-411d8c6b3846?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80"></div>
            </div>
        </div>

        <div class="card">
            <h2>🏠 Ghar ka Khana</h2>
            <p>Fresh, hygienic, and tasty meals delivered daily in Niyamagiri Vedanta Nagar.</p>
        </div>

        <div style="display: flex; gap: 15px; padding: 0 15px;">
            <div onclick="showPage('students', document.getElementById('nav-student'))" style="flex:1; background: white; padding: 15px; border-radius: 15px; text-align: center; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                <div style="font-size: 30px;">🎒</div>
                <div style="font-size: 13px; font-weight: bold; margin-top: 5px; color: var(--student);">For Students</div>
            </div>
            <div onclick="showPage('workers', document.getElementById('nav-worker'))" style="flex:1; background: white; padding: 15px; border-radius: 15px; text-align: center; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
                <div style="font-size: 30px;">🏭</div>
                <div style="font-size: 13px; font-weight: bold; margin-top: 5px; color: var(--worker);">For Workers</div>
            </div>
        </div>
    </div>

    <div id="students" class="page">
        <div class="card location-card">
            <div class="location-title">📍 Pickup Point</div>
            <div class="location-text">
                <strong>Location:</strong> Niyamagiri Vedanta Nagar Bus Stand.<br>
            </div>
            
            <div class="tiffin-alert">
                ⚠️ <strong>IMPORTANT:</strong><br>
                Please bring your own tiffin. <strong>Stick a label with your NAME</strong> on the tiffin box before depositing it.
            </div>
        </div>

        <div class="card">
            <h2 style="color: var(--student);">🎒 Student Menu</h2>
            <div class="menu-item"><span>🥕 Kids Veg Thali</span><span class="price">₹70</span></div>
            <div class="menu-item"><span>🥚 Egg Rice Bowl</span><span class="price">₹80</span></div>
        </div>

        <div class="card">
            <h2>📅 Monthly Subscription</h2>
            <div class="pass-card student-pass">
                <div class="shine"></div>
                <h3>Junior Pass</h3>
                <div class="pass-price">₹1800</div>
                <p style="font-size:12px;">26 Days • Mon-Sat</p>
            </div>
            
            <div class="payment-box">
                <div style="text-align: center; margin-bottom: 10px;">
                    <span style="font-size: 12px; color: #777;">Pay to Number:</span>
                    <span class="pay-number">9348854171</span>
                </div>
                <a href="upi://pay?pa=9348854171@ybl&pn=PrabinaTiffin&am=1800&cu=INR" class="btn-pay">
                    💸 Pay ₹1800 on PhonePe
                </a>
                <a href="https://wa.me/919348854171?text=Hi%20Prabina%20Tiffin,%20I%20have%20paid%20Rs%201800%20for%20Student%20Pass.%20Here%20is%20my%20screenshot." class="btn-wa">
                    📩 Send Screenshot on WhatsApp
                </a>
            </div>
        </div>
    </div>

    <div id="workers" class="page">
        <div class="card location-card">
            <div class="location-title">📍 Delivery Hub</div>
            <div class="location-text">
                <strong>Location:</strong> Niyamagiri Vedanta Nagar Bus Stand.<br>
            </div>

            <div class="tiffin-alert">
                ⚠️ <strong>IMPORTANT:</strong><br>
                Please bring your own tiffin. <strong>Stick a label with your NAME</strong> on the tiffin box before depositing it.
            </div>
        </div>

        <div class="card">
            <h2 style="color: var(--worker);">🏭 Worker Menu</h2>
            <div class="menu-item"><span>🥘 Power Veg Thali</span><span class="price">₹90</span></div>
            <div class="menu-item"><span>🍚 5 Roti + Dal Fry</span><span class="price">₹80</span></div>
        </div>

        <div class="card">
            <h2>📅 Monthly Subscription</h2>
            <div class="pass-card worker-pass">
                <div class="shine"></div>
                <h3>Shift Pass</h3>
                <div class="pass-price">₹2400</div>
                <p style="font-size:12px;">26 Days • Extra Portions</p>
            </div>

            <div class="payment-box">
                <div style="text-align: center; margin-bottom: 10px;">
                    <span style="font-size: 12px; color: #777;">Pay to Number:</span>
                    <span class="pay-number">9348854171</span>
                </div>
                <a href="upi://pay?pa=9348854171@ybl&pn=PrabinaTiffin&am=2400&cu=INR" class="btn-pay">
                    💸 Pay ₹2400 on PhonePe
                </a>
                <a href="https://wa.me/919348854171?text=Hi%20Prabina%20Tiffin,%20I%20have%20paid%20Rs%202400%20for%20Worker%20Pass.%20Here%20is%20my%20screenshot." class="btn-wa">
                    📩 Send Screenshot on WhatsApp
                </a>
            </div>
        </div>
    </div>

    <nav class="bottom-nav">
        <div class="nav-item active" id="nav-home" onclick="showPage('home', this)">
            <span class="nav-icon">🏠</span> Home
        </div>
        <div class="nav-item" id="nav-student" onclick="showPage('students', this)">
            <span class="nav-icon">🎒</span> Students
        </div>
        <div class="nav-item" id="nav-worker" onclick="showPage('workers', this)">
            <span class="nav-icon">🏭</span> Workers
        </div>
    </nav>

    <script>
        function showPage(pageId, element) {
            document.querySelectorAll('.page').forEach(page => page.classList.remove('active'));
            document.getElementById(pageId).classList.add('active');
            document.querySelectorAll('.nav-item').forEach(item => item.classList.remove('active'));
            if(element) element.classList.add('active');
            window.scrollTo(0, 0);
        }
        
        let slideIndex = 0;
        const slides = document.querySelectorAll('.slide');
        const slider = document.getElementById('slider');
        function showSlides() {
            slideIndex++;
            if (slideIndex >= slides.length) slideIndex = 0;
            slider.style.transform = `translateX(-${slideIndex * 100}%)`;
        }
        setInterval(showSlides, 3000);
    </script>
</body>
</html>
