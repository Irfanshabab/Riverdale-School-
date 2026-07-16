<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Riverdale School | Lalbagh, Dhaka</title>
    <style>
        :root {
            --primary-blue: #0A3C7D;
            --secondary-blue: #1554A3;
            --accent-gold: #F1C40F;
            --light-bg: #F8FAFC;
            --dark-text: #1E293B;
            --border-color: #E2E8F0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            color: var(--dark-text);
            background-color: #ffffff;
            line-height: 1.6;
        }

        /* Top Bar */
        .top-bar {
            background-color: #062852;
            color: white;
            padding: 8px 5%;
            font-size: 14px;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
        }

        .top-bar a {
            color: var(--accent-gold);
            text-decoration: none;
        }

        /* Header Navigation */
        header {
            background-color: var(--primary-blue);
            color: white;
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-area h1 {
            margin: 0;
            font-size: 24px;
            letter-spacing: 1px;
        }

        .logo-area p {
            margin: 0;
            font-size: 12px;
            color: var(--accent-gold);
        }

        nav {
            display: flex;
            align-items: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent-gold);
        }

        .cta-btn {
            background-color: var(--accent-gold);
            color: var(--primary-blue);
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            margin-left: 25px;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(10, 60, 125, 0.85), rgba(21, 84, 163, 0.85)), url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?q=80&w=1200') no-repeat center center/cover;
            height: 65vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            text-align: center;
            padding: 0 20px;
        }

        .hero h2 {
            font-size: 48px;
            margin-bottom: 15px;
            font-weight: 700;
        }

        .hero p {
            font-size: 22px;
            max-width: 700px;
            margin-bottom: 30px;
            color: #E2E8F0;
        }

        /* Section Global Settings */
        section {
            padding: 60px 0;
        }

        .container {
            width: 85%;
            margin: 0 auto;
            max-width: 1200px;
        }

        .section-title {
            text-align: center;
            font-size: 32px;
            color: var(--primary-blue);
            margin-bottom: 40px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background-color: var(--accent-gold);
            margin: 10px auto 0 auto;
            border-radius: 2px;
        }

        /* Intro Grid */
        .intro-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 40px;
            align-items: center;
        }

        .principal-quote {
            background-color: var(--light-bg);
            border-left: 5px solid var(--accent-gold);
            padding: 20px;
            font-style: italic;
            margin-top: 20px;
        }

        /* Features/Why Choose Us Cards */
        .bg-light {
            background-color: var(--light-bg);
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .card {
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border-top: 4px solid var(--primary-blue);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        /* Custom Lists */
        .custom-list {
            list-style: none;
            padding: 0;
        }

        .custom-list li {
            padding-left: 25px;
            position: relative;
            margin-bottom: 12px;
        }

        .custom-list li::before {
            content: "✓";
            position: absolute;
            left: 0;
            color: var(--primary-blue);
            font-weight: bold;
        }

        /* Admissions Section details */
        .admission-box {
            background-color: white;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05);
        }

        /* Footer Layout */
        footer {
            background-color: var(--primary-blue);
            color: white;
            padding: 60px 5% 20px 5%;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
        }

        footer h4 {
            color: var(--accent-gold);
            font-size: 18px;
            margin-bottom: 20px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            padding-bottom: 10px;
        }

        footer p, footer li {
            color: #CBD5E1;
            font-size: 15px;
            margin-bottom: 10px;
        }

        .footer-bottom {
            text-align: center;
            margin-top: 40px;
            border-top: 1px solid rgba(255,255,255,0.1);
            padding-top: 20px;
            font-size: 14px;
            color: #94A3B8;
        }

        /* Responsive */
        @media(max-width: 768px) {
            .intro-grid {
                grid-template-columns: 1fr;
            }
            header {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }
            nav {
                flex-wrap: wrap;
                justify-content: center;
                gap: 10px;
            }
            nav a {
                margin: 0 10px;
            }
            .cta-btn {
                margin-left: 0;
                margin-top: 10px;
            }
            .hero h2 {
                font-size: 32px;
            }
        }
    </style>
</head>
<body>

    <!-- Top contact info bar -->
    <div class="top-bar">
        <div>📍 Dhakeswari Road & Noor Fatah Lane, Lalbagh, Dhaka</div>
        <div>📞 Hotline: 01712-511289 | 📧 <a href="mailto:riverdalesc12@gmail.com">riverdalesc12@gmail.com</a></div>
    </div>

    <!-- Main Navigation Header -->
    <header>
        <div class="logo-area">
            <div>
                <h1>RIVERDALE SCHOOL</h1>
                <p>Seek Knowledge, lots of creative activities, games</p>
            </div>
        </div>
        <nav>
            <a href="#about">About Us</a>
            <a href="#why-us">Features</a>
            <a href="#academics">Academics</a>
            <a href="#admissions">Admissions</a>
            <a href="#contact" class="cta-btn">Admission Open 2026</a>
        </nav>
    </header>

    <!-- Hero Banner Presentation -->
    <div class="hero">
        <h2>Where learning begins and leaders are made!</h2>
        <p>Providing robust foundations from Pre-Play Group up to O Levels utilizing global Edexcel and Cambridge Curriculums.</p>
    </div>

    <!-- About Section -->
    <section id="about">
        <div class="container">
            <div class="intro-grid">
                <div>
                    <h2 class="section-title" style="text-align: left; justify-content: start;">Welcome to Our School</h2>
                    <p>Welcome to Riverdale School, where learning begins with curiosity and grows with confidence. We aim to build students who are knowledgeable, disciplined, creative, and morally strong—ready to lead the future confidently.</p>
                    <p>Our academic strategies balance structure with rich co-curricular opportunities, allowing every child to grow their distinct talents safely.</p>
                    <div class="principal-quote">
                        "We are committed to providing high-quality education."<br>
                        <strong>— Farzana Rahman Rosy</strong>
                    </div>
                </div>
                <div class="bg-light" style="padding: 20px; border-radius: 8px; border: 1px solid var(--border-color);">
                    <h3 style="color: var(--primary-blue); margin-top: 0;">Our Vision</h3>
                    <p style="font-size: 15px;">To build a generation of lifelong learners who think critically, act responsibly, and serve humanity with compassion and integrity.</p>
                    <h3 style="color: var(--primary-blue);">Our Mission</h3>
                    <p style="font-size: 15px;">To offer a balanced education in academics, character, and creativity while fostering a caring, disciplined environment.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Us Grid Section -->
    <section id="why-us" class="bg-light">
        <div class="container">
            <h2 class="section-title">Why Choose Riverdale School?</h2>
            <div class="grid-3">
                <div class="card">
                    <h3>Nurturing Atmosphere</h3>
                    <p>We supply a safe, joyful, and nurturing learning space centered around personal growth, complete with well-ventilated, spacious classrooms.</p>
                </div>
                <div class="card">
                    <h3>Modern Infrastructure</h3>
                    <p>Equipped with specialized computer and science laboratories, rich library resources, and smart multimedia classrooms to adapt to future demands.</p>
                </div>
                <div class="card">
                    <h3>Secured & Certified</h3>
                    <p>Complete campus CCTV Surveillance protection paired with expert faculty, regular student health checks, and professional counseling support.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Academics & Curriculum Tracks -->
    <section id="academics">
        <div class="container">
            <h2 class="section-title">Academic Framework</h2>
            <div class="intro-grid">
                <div>
                    <h3>Dual Curriculum Modules</h3>
                    <p>Riverdale School offers a comprehensive educational span from **Pre-Play Group all the way to O Levels**. Our courses actively incorporate structures from:</p>
                    <ul class="custom-list">
                        <li><strong>Edexcel Curriculum tracks</strong> for global benchmarking.</li>
                        <li><strong>Cambridge Curriculum tracks</strong> ensuring international standards.</li>
                        <li>Robust emergency preparation networks, including active safety training partnerships.</li>
                    </ul>
                </div>
                <div>
                    <div class="card" style="background-color: var(--primary-blue); color: white; border: none;">
                        <h3 style="color: var(--accent-gold); margin-top: 0;">Co-Curriculars</h3>
                        <p>We inspire students to explore balanced life skills through active club operations:</p>
                        <ul style="padding-left: 20px; font-size: 15px; color: #E2E8F0;">
                            <li>Debate & Quiz Panels</li>
                            <li>Art, Crafts, and Music</li>
                            <li>Sports & Active Games</li>
                            <li>Environmental Awareness</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Admissions Portal Block -->
    <section id="admissions" class="bg-light">
        <div class="container" style="max-width: 800px;">
            <h2 class="section-title">Admissions Session 2026-2027</h2>
            <div class="admission-box">
                <h3 style="margin-top: 0; text-align: center; color: #DC2626;">Applications Are Formally Open!</h3>
                <p>Enrollments are proceeding for the upcoming school calendar session. Parents are encouraged to review requirements early:</p>
                
                <h4>Required Initial Documentation:</h4>
                <ul class="custom-list">
                    <li>Official Birth Certificate copy.</li>
                    <li>Recent student passport-sized photographs.</li>
                    <li>Academic transcripts/report cards from prior institutions (if applicable).</li>
                </ul>
                
                <p style="background: #FEF2F2; padding: 15px; border-radius: 6px; font-size: 14px; color: #991B1B; border: 1px solid #FEE2E2;">
                    <strong>Note:</strong> Final registration placements depend on an formal admission evaluation test and interview scheduling.
                </p>
            </div>
        </div>
    </section>

    <!-- Footer Information Directory -->
    <footer id="contact">
        <div class="container footer-grid">
            <div>
                <h4>Main Campus #01</h4>
                <p>32 No. Dhakeswari Road,<br>Lalbagh, Dhaka</p>
                <p>📞 01712-511289<br>📞 01552-356559</p>
            </div>
            <div>
                <h4>Main Campus #02</h4>
                <p>21, Noor Fatah Lane,<br>Lalbagh, Dhaka</p>
                <p>📞 01570-202778<br>📞 01705-142314</p>
            </div>
            <div>
                <h4>Kakrail Branch</h4>
                <p>81/D Kakrail, Battery Goli,<br>Dhaka</p>
                <p>📞 01821-467266</p>
            </div>
            <div>
                <h4>Administration Info</h4>
                <p>🕒 Office Hours: 9:00 AM - 3:00 PM</p>
                <p>📧 riverdalesc12@gmail.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Riverdale School. All Educational Rights Reserved.
        </div>
    </footer>

</body>
</html>
