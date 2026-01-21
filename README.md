!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ARG Co. - Innovative Rescue Solutions</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }
        
        /* Navigation */
        nav {
            background-color: #001a4d;
            padding: 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        nav ul {
            list-style: none;
            display: flex;
            align-items: center;
            padding: 0 40px;
            height: 70px;
        }
        
        nav li {
            margin-right: 40px;
        }
        
        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            font-size: 16px;
            transition: color 0.3s ease;
        }
        
        nav a:hover {
            color: #ff8c00;
        }
        
        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #ff8c00;
            margin-right: auto;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #001a4d 0%, #002e8a 100%);
            color: white;
            padding: 120px 40px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 500px;
            height: 500px;
            background-color: #ff8c00;
            border-radius: 50%;
            opacity: 0.1;
        }
        
        .hero h1 {
            font-size: 56px;
            margin-bottom: 20px;
            position: relative;
            z-index: 1;
        }
        
        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
            position: relative;
            z-index: 1;
        }
        
        .cta-button {
            background-color: #ff8c00;
            color: white;
            padding: 15px 40px;
            border: none;
            border-radius: 5px;
            font-size: 18px;
            cursor: pointer;
            transition: background-color 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }
        
        .cta-button:hover {
            background-color: #e67e00;
        }
        
        /* About Section */
        .about {
            padding: 80px 40px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .about h2 {
            color: #001a4d;
            font-size: 42px;
            margin-bottom: 40px;
            text-align: center;
        }
        
        .problem-solution {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-bottom: 60px;
            align-items: start;
        }
        
        .problem-box, .solution-box {
            background-color: #f9f9f9;
            padding: 40px;
            border-radius: 10px;
            border-left: 5px solid #ff8c00;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .problem-box {
            border-left-color: #d32f2f;
        }
        
        .solution-box {
            border-left-color: #388e3c;
        }
        
        .problem-box h3, .solution-box h3 {
            font-size: 28px;
            margin-bottom: 20px;
            color: #001a4d;
        }
        
        .problem-box ul, .solution-box ul {
            list-style-position: inside;
            color: #555;
        }
        
        .problem-box li, .solution-box li {
            margin-bottom: 15px;
            line-height: 1.8;
        }
        
        /* Problem List */
        .problem-icon {
            color: #d32f2f;
            font-weight: bold;
            margin-right: 10px;
        }
        
        .solution-icon {
            color: #388e3c;
            font-weight: bold;
            margin-right: 10px;
        }
        
        /* Services Section */
        .services {
            background-color: #001a4d;
            color: white;
            padding: 80px 40px;
        }
        
        .services h2 {
            font-size: 42px;
            margin-bottom: 60px;
            text-align: center;
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .service-card {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 30px;
            border-radius: 10px;
            border: 2px solid #ff8c00;
            transition: transform 0.3s ease, background-color 0.3s ease;
        }
        
        .service-card:hover {
            transform: translateY(-5px);
            background-color: rgba(255, 140, 0, 0.2);
        }
        
        .service-card h3 {
            color: #ff8c00;
            margin-bottom: 15px;
            font-size: 22px;
        }
        
        .service-card p {
            line-height: 1.8;
        }
        
        /* Team Section */
        .team {
            padding: 80px 40px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .team h2 {
            color: #001a4d;
            font-size: 42px;
            margin-bottom: 60px;
            text-align: center;
        }
        
        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 40px;
        }
        
        .team-member {
            background: linear-gradient(135deg, #f9f9f9 0%, #fff 100%);
            padding: 30px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }
        
        .team-member:hover {
            transform: translateY(-5px);
        }
        
        .member-avatar {
            width: 120px;
            height: 120px;
            background: linear-gradient(135deg, #001a4d 0%, #ff8c00 100%);
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 48px;
            font-weight: bold;
        }
        
        .team-member h3 {
            color: #001a4d;
            margin-bottom: 10px;
            font-size: 22px;
        }
        
        .team-member p {
            color: #666;
            font-size: 14px;
        }
        
        /* Roadmap Section */
        .roadmap {
            background-color: #f9f9f9;
            padding: 80px 40px;
        }
        
        .roadmap h2 {
            color: #001a4d;
            font-size: 42px;
            margin-bottom: 60px;
            text-align: center;
        }
        
        .roadmap-image {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .roadmap-image img {
            width: 100%;
            height: auto;
            border-radius: 8px;
        }
        
        /* Footer */
        footer {
            background-color: #001a4d;
            color: white;
            text-align: center;
            padding: 40px;
            margin-top: 60px;
        }
        
        footer p {
            margin-bottom: 10px;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
                height: auto;
                padding: 20px;
            }
            
            nav li {
                margin-right: 0;
                margin-bottom: 10px;
            }
            
            .logo {
                margin-right: 0;
                margin-bottom: 20px;
            }
            
            .hero h1 {
                font-size: 36px;
            }
            
            .problem-solution {
                grid-template-columns: 1fr;
            }
            
            .services-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <ul>
            <li><div class="logo">ARG Co.</div></li>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About Us</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#team">Team</a></li>
            <li><a href="#roadmap">Roadmap</a></li>
        </ul>
    </nav>
    
    <!-- Hero Section -->
    <section class="hero" id="home">
        <h1>ARG Co.</h1>
        <p>Innovative Rescue Solutions for a Safer Tomorrow</p>
        <button class="cta-button" onclick="document.getElementById('about').scrollIntoView({behavior: 'smooth'})">Learn More</button>
    </section>
    
    <!-- About Section -->
    <section class="about" id="about">
        <h2>About Us</h2>
        
        <div class="problem-solution">
            <div class="problem-box">
                <h3>🚨 The Problem</h3>
                <ul>
                    <li><span class="problem-icon">•</span>Traditional rescue operations struggle in confined or hazardous areas</li>
                    <li><span class="problem-icon">•</span>Valuable items lost in water bodies are difficult to recover</li>
                    <li><span class="problem-icon">•</span>Pet and human rescue missions face accessibility challenges in hard-to-reach locations</li>
                    <li><span class="problem-icon">•</span>Drainage blockage detection requires invasive manual inspection</li>
                    <li><span class="problem-icon">•</span>High operational costs and safety risks for rescue personnel</li>
                </ul>
            </div>
            
            <div class="solution-box">
                <h3>✅ Our Solution</h3>
                <ul>
                    <li><span class="solution-icon">•</span>Advanced hovercraft technology for unrestricted terrain access</li>
                    <li><span class="solution-icon">•</span>Specialized sensors for precise object detection and recovery</li>
                    <li><span class="solution-icon">•</span>Fast deployment for emergency rescue operations</li>
                    <li><span class="solution-icon">•</span>Non-invasive drainage inspection capabilities</li>
                    <li><span class="solution-icon">•</span>Reduced risk to human rescue teams</li>
                </ul>
            </div>
        </div>
        
        <div style="text-align: center; padding: 40px 0; border-top: 2px solid #e0e0e0;">
            <h3 style="color: #001a4d; margin-bottom: 20px; font-size: 24px;">Our Innovation</h3>
            <p style="font-size: 18px; color: #555; line-height: 2;">
                ARG Co. has developed a revolutionary hovercraft system that combines precision engineering with advanced sensor technology. Our solution enables swift, safe, and efficient operations in challenging environments where traditional methods fail.
            </p>
        </div>
    </section>
    
    <!-- Services Section -->
    <section class="services" id="services">
        <h2>Our Services</h2>
        <div class="services-grid">
            <div class="service-card">
                <h3>💎 Object Recovery</h3>
                <p>Recover tiny and valuable objects like diamond rings and precious items that fall into bodies of water with precision and care.</p>
            </div>
            
            <div class="service-card">
                <h3>🚁 Emergency Rescue Operations</h3>
                <p>Swift deployment for rescue missions of pets and humans in areas that are hard for humans to maneuver and access.</p>
            </div>
            
            <div class="service-card">
                <h3>🔍 Drainage System Inspection</h3>
                <p>Detect and identify sewage blockages in drainage pipes without invasive manual inspection methods.</p>
            </div>
            
            <div class="service-card">
                <h3>🎯 Advanced Search & Recovery</h3>
                <p>Utilize IR sensors and real-time transmission for accurate location detection and fast recovery operations.</p>
            </div>
            
            <div class="service-card">
                <h3>🛡️ Airlift Support Operations</h3>
                <p>Expanding capabilities with air lift support for even more comprehensive rescue and recovery solutions.</p>
            </div>
            
            <div class="service-card">
                <h3>📊 Custom Solutions</h3>
                <p>Tailored rescue solutions designed to meet specific operational requirements and environmental challenges.</p>
            </div>
        </div>
    </section>
    
    <!-- Team Section -->
    <section class="team" id="team">
        <h2>Our Team</h2>
        <div class="team-grid">
            <div class="team-member">
                <div class="member-avatar">KA</div>
                <h3>K. Amogh Aditya</h3>
                <p>Co-Founder & Technical Lead</p>
                <p style="margin-top: 10px; font-size: 13px; color: #999;">Specialized in advanced sensor integration and system design</p>
            </div>
            
            <div class="team-member">
                <div class="member-avatar">RR</div>
                <h3>Rimangdawet Raptap</h3>
                <p>Co-Founder & Operations Lead</p>
                <p style="margin-top: 10px; font-size: 13px; color: #999;">Expert in field operations and rescue coordination</p>
            </div>
            
            <div class="team-member">
                <div class="member-avatar">GS</div>
                <h3>Gautam S</h3>
                <p>Co-Founder & Innovation Lead</p>
                <p style="margin-top: 10px; font-size: 13px; color: #999;">Driving innovation and expansion strategies</p>
            </div>
        </div>
    </section>
    
    <!-- Roadmap Section -->
    <section class="roadmap" id="roadmap">
        <h2>2026 Future Roadmap</h2>
        <div class="roadmap-image">
            <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 800 400'%3E%3Crect fill='%23f9f9f9' width='800' height='400'/%3E%3Ctext x='40' y='40' font-size='28' font-weight='bold' fill='%23001a4d'%3E2026 Future Roadmap%3C/text%3E%3C!-- LEVEC 1 --%3E%3Ccircle cx='80' cy='120' r='12' fill='%23ff8c00'/%3E%3Crect x='120' y='100' width='200' height='80' fill='%23fff' stroke='%23ff8c00' stroke-width='2' rx='5'/%3E%3Ctext x='130' y='125' font-size='16' font-weight='bold' fill='%23001a4d'%3ELEVEC 1%3C/text%3E%3Ctext x='130' y='145' font-size='12' fill='%23333'%3ECurrent model gen 1 of LFHV%3C/text%3E%3Ctext x='130' y='160' font-size='12' fill='%23333'%3Eused for rescue operations%3C/text%3E%3C!-- JANMOS 2 --%3E%3Ccircle cx='80' cy='280' r='12' fill='%23ff8c00'/%3E%3Crect x='120' y='260' width='200' height='80' fill='%23fff' stroke='%23ff8c00' stroke-width='2' rx='5'/%3E%3Ctext x='130' y='285' font-size='16' font-weight='bold' fill='%23001a4d'%3EJANMOS 2%3C/text%3E%3Ctext x='130' y='305' font-size='12' fill='%23333'%3EDrone version of LFHV tech%3C/text%3E%3Ctext x='130' y='320' font-size='12' fill='%23333'%3Ethat carries survivors safely%3C/text%3E%3C!-- LEVEC 2 --%3E%3Ccircle cx='500' cy='120' r='12' fill='%23ff8c00'/%3E%3Crect x='540' y='100' width='200' height='80' fill='%23fff' stroke='%23ff8c00' stroke-width='2' rx='5'/%3E%3Ctext x='550' y='125' font-size='16' font-weight='bold' fill='%23001a4d'%3ELEVEC 2%3C/text%3E%3Ctext x='550' y='145' font-size='12' fill='%23333'%3EUpcoming model of LFHV%3C/text%3E%3Ctext x='550' y='160' font-size='12' fill='%23333'%3Egen 2 with IR Sensors%3C/text%3E%3C!-- JANMOS 1 --%3E%3Ccircle cx='500' cy='280' r='12' fill='%23ff8c00'/%3E%3Crect x='540' y='260' width='200' height='80' fill='%23fff' stroke='%23ff8c00' stroke-width='2' rx='5'/%3E%3Ctext x='550' y='285' font-size='16' font-weight='bold' fill='%23001a4d'%3EJANMOS 1%3C/text%3E%3Ctext x='550' y='305' font-size='12' fill='%23333'%3EDrone version of LFHV tech%3C/text%3E%3Ctext x='550' y='320' font-size='12' fill='%23333'%3Efor accurate location transmission%3C/text%3E%3C!-- Connecting lines --%3E%3Cline x1='92' y1='120' x2='120' y2='120' stroke='%23ff8c00' stroke-width='2'/%3E%3Cline x1='92' y1='280' x2='120' y2='280' stroke='%23ff8c00' stroke-width='2'/%3E%3Cline x1='320' y1='120' x2='540' y2='120' stroke='%23ff8c00' stroke-width='2' stroke-dasharray='5,5'/%3E%3Cline x1='320' y1='280' x2='540' y2='280' stroke='%23ff8c00' stroke-width='2' stroke-dasharray='5,5'/%3E%3C/svg%3E" alt="2026 Future Roadmap">
        </div>
        <div style="text-align: center; margin-top: 40px;">
            <p style="font-size: 16px; color: #666;">Our roadmap includes LEVEC models with advanced IR sensors and JANMOS drone variants for enhanced rescue capabilities and autonomous operations.</p>
        </div>
    </section>
    
    <!-- Footer -->
    <footer>
        <p>&copy; 2026 ARG Co. - Innovative Rescue Solutions</p>
        <p>Transforming rescue operations with cutting-edge technology</p>
        <p style="margin-top: 20px; font-size: 14px; color: #999;">www.arg.com</p>
    </footer>
</body>
</html>
