<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NutriRisk - AI-Powered Nutrient Risk Analysis</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;0,9..144,600;0,9..144,700;1,9..144,400&family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,600;9..40,700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #0A5F4E;
            --primary-light: #0D7A63;
            --primary-dark: #084A3D;
            --accent: #F4A259;
            --accent-light: #F7B579;
            --text-dark: #1A2F2A;
            --text-medium: #4A5F5A;
            --text-light: #7A8F8A;
            --bg-cream: #FAF8F5;
            --bg-white: #FFFFFF;
            --bg-light-green: #F0F7F5;
            --border-subtle: #E5EBE9;
            --shadow-sm: 0 2px 8px rgba(10, 95, 78, 0.06);
            --shadow-md: 0 4px 16px rgba(10, 95, 78, 0.08);
            --shadow-lg: 0 8px 32px rgba(10, 95, 78, 0.12);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'DM Sans', -apple-system, sans-serif;
            line-height: 1.7;
            color: var(--text-dark);
            background: var(--bg-cream);
            -webkit-font-smoothing: antialiased;
            overflow-x: hidden;
        }

        h1, h2, h3, h4 {
            font-family: 'Fraunces', serif;
            font-weight: 600;
            line-height: 1.2;
            color: var(--text-dark);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Header */
        header {
            position: sticky;
            top: 0;
            background: rgba(250, 248, 245, 0.95);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--border-subtle);
            z-index: 100;
            animation: slideDown 0.6s ease-out;
        }

        @keyframes slideDown {
            from {
                transform: translateY(-100%);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-family: 'Fraunces', serif;
            font-size: 26px;
            font-weight: 700;
            color: var(--primary);
            text-decoration: none;
        }

        .logo-icon {
            width: 36px;
            height: 36px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 700;
            font-size: 18px;
        }

        .nav-links {
            display: flex;
            gap: 32px;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-medium);
            text-decoration: none;
            font-weight: 500;
            font-size: 15px;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        /* Hero Section */
        .hero {
            padding: 100px 0 120px;
            background: linear-gradient(160deg, var(--bg-cream) 0%, var(--bg-light-green) 100%);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -20%;
            width: 800px;
            height: 800px;
            background: radial-gradient(circle, rgba(10, 95, 78, 0.04) 0%, transparent 70%);
            border-radius: 50%;
            animation: pulse 8s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.1); opacity: 0.3; }
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 80px;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .hero-text {
            animation: fadeInUp 0.8s ease-out 0.2s both;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero h1 {
            font-size: 56px;
            margin-bottom: 24px;
            font-weight: 600;
            letter-spacing: -0.02em;
        }

        .hero-subtitle {
            font-size: 20px;
            color: var(--text-medium);
            margin-bottom: 40px;
            line-height: 1.6;
        }

        .cta-buttons {
            display: flex;
            gap: 16px;
            margin-bottom: 32px;
            flex-wrap: wrap;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 14px 32px;
            border-radius: 12px;
            font-weight: 600;
            font-size: 16px;
            text-decoration: none;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            box-shadow: var(--shadow-md);
        }

        .btn-primary:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: var(--shadow-lg);
        }

        .btn-secondary {
            background: var(--text-dark);
            color: white;
            box-shadow: var(--shadow-md);
        }

        .btn-secondary:hover {
            background: #0F1F1C;
            transform: translateY(-2px);
            box-shadow: var(--shadow-lg);
        }

        .trust-badge {
            display: flex;
            align-items: center;
            gap: 12px;
            color: var(--text-medium);
            font-size: 14px;
            animation: fadeInUp 0.8s ease-out 0.6s both;
        }

        .trust-badge svg {
            color: var(--primary);
        }

        .hero-visual {
            display: flex;
            justify-content: center;
            align-items: center;
            animation: fadeInUp 0.8s ease-out 0.4s both;
        }

        .phone-mockup {
            width: 100%;
            max-width: 400px;
            aspect-ratio: 9/19;
            background: linear-gradient(135deg, #1A2F2A 0%, #2A4F4A 100%);
            border-radius: 40px;
            padding: 12px;
            box-shadow: 0 20px 60px rgba(10, 95, 78, 0.3);
            position: relative;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        .phone-screen {
            width: 100%;
            height: 100%;
            background: linear-gradient(180deg, var(--bg-light-green) 0%, white 100%);
            border-radius: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-light);
            font-size: 14px;
            text-align: center;
            padding: 40px 20px;
        }

        /* Features Section */
        .features {
            padding: 100px 0;
            background: var(--bg-white);
        }

        .section-header {
            text-align: center;
            margin-bottom: 64px;
            animation: fadeInUp 0.8s ease-out both;
        }

        .section-tag {
            display: inline-block;
            padding: 6px 16px;
            background: var(--bg-light-green);
            color: var(--primary);
            border-radius: 20px;
            font-size: 13px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            margin-bottom: 16px;
        }

        .section-header h2 {
            font-size: 42px;
            margin-bottom: 16px;
        }

        .section-header p {
            font-size: 18px;
            color: var(--text-medium);
            max-width: 600px;
            margin: 0 auto;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 32px;
        }

        .feature-card {
            background: var(--bg-cream);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid var(--border-subtle);
            transition: all 0.4s ease;
            animation: fadeInUp 0.8s ease-out both;
        }

        .feature-card:nth-child(1) { animation-delay: 0.1s; }
        .feature-card:nth-child(2) { animation-delay: 0.2s; }
        .feature-card:nth-child(3) { animation-delay: 0.3s; }
        .feature-card:nth-child(4) { animation-delay: 0.4s; }

        .feature-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-lg);
            border-color: var(--primary);
        }

        .feature-icon {
            width: 56px;
            height: 56px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 24px;
            color: white;
        }

        .feature-card h3 {
            font-size: 24px;
            margin-bottom: 12px;
        }

        .feature-card p {
            color: var(--text-medium);
            font-size: 16px;
            line-height: 1.7;
        }

        /* Screenshots Section */
        .screenshots {
            padding: 100px 0;
            background: var(--bg-light-green);
        }

        .screenshots-scroll {
            display: flex;
            gap: 24px;
            overflow-x: auto;
            padding: 20px 0;
            scroll-snap-type: x mandatory;
            -webkit-overflow-scrolling: touch;
        }

        .screenshots-scroll::-webkit-scrollbar {
            height: 8px;
        }

        .screenshots-scroll::-webkit-scrollbar-track {
            background: var(--bg-cream);
            border-radius: 4px;
        }

        .screenshots-scroll::-webkit-scrollbar-thumb {
            background: var(--primary);
            border-radius: 4px;
        }

        .screenshot-item {
            flex: 0 0 280px;
            scroll-snap-align: center;
            animation: fadeInUp 0.8s ease-out both;
        }

        .screenshot-item:nth-child(1) { animation-delay: 0.1s; }
        .screenshot-item:nth-child(2) { animation-delay: 0.2s; }
        .screenshot-item:nth-child(3) { animation-delay: 0.3s; }

        .screenshot-frame {
            width: 100%;
            aspect-ratio: 9/19;
            background: white;
            border-radius: 24px;
            box-shadow: var(--shadow-md);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-light);
            font-size: 13px;
            padding: 20px;
            text-align: center;
            transition: transform 0.3s ease;
        }

        .screenshot-frame:hover {
            transform: scale(1.05);
        }

        /* How It Works */
        .how-it-works {
            padding: 100px 0;
            background: var(--bg-white);
        }

        .steps {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 48px;
            margin-top: 64px;
        }

        .step {
            text-align: center;
            animation: fadeInUp 0.8s ease-out both;
        }

        .step:nth-child(1) { animation-delay: 0.1s; }
        .step:nth-child(2) { animation-delay: 0.2s; }
        .step:nth-child(3) { animation-delay: 0.3s; }

        .step-number {
            width: 72px;
            height: 72px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            font-weight: 700;
            margin: 0 auto 24px;
            font-family: 'Fraunces', serif;
        }

        .step h3 {
            font-size: 22px;
            margin-bottom: 12px;
        }

        .step p {
            color: var(--text-medium);
            font-size: 16px;
            line-height: 1.7;
        }

        /* Privacy Section */
        .privacy {
            padding: 100px 0;
            background: linear-gradient(160deg, var(--primary-dark) 0%, var(--primary) 100%);
            color: white;
            position: relative;
            overflow: hidden;
        }

        .privacy::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -20%;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(255, 255, 255, 0.1) 0%, transparent 70%);
            border-radius: 50%;
        }

        .privacy-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .privacy h2 {
            color: white;
            font-size: 42px;
            margin-bottom: 24px;
        }

        .privacy p {
            font-size: 18px;
            line-height: 1.8;
            margin-bottom: 20px;
            opacity: 0.9;
        }

        .privacy-features {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 32px;
            margin-top: 48px;
        }

        .privacy-feature {
            text-align: center;
        }

        .privacy-feature-icon {
            width: 48px;
            height: 48px;
            background: rgba(255, 255, 255, 0.15);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 16px;
            color: var(--accent);
        }

        .privacy-feature h4 {
            color: white;
            font-size: 18px;
            margin-bottom: 8px;
        }

        .privacy-feature p {
            font-size: 14px;
            opacity: 0.8;
        }

        /* Support Section */
        .support {
            padding: 100px 0;
            background: var(--bg-cream);
        }

        .support-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 64px;
            align-items: center;
        }

        .support-text h2 {
            font-size: 42px;
            margin-bottom: 20px;
        }

        .support-text p {
            font-size: 18px;
            color: var(--text-medium);
            margin-bottom: 32px;
            line-height: 1.7;
        }

        .contact-methods {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .contact-method {
            display: flex;
            align-items: center;
            gap: 16px;
            padding: 20px 24px;
            background: white;
            border-radius: 12px;
            border: 1px solid var(--border-subtle);
            transition: all 0.3s ease;
            text-decoration: none;
            color: var(--text-dark);
        }

        .contact-method:hover {
            border-color: var(--primary);
            transform: translateX(8px);
        }

        .contact-icon {
            width: 40px;
            height: 40px;
            background: var(--bg-light-green);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
        }

        .contact-info strong {
            display: block;
            font-size: 16px;
            margin-bottom: 4px;
        }

        .contact-info span {
            font-size: 14px;
            color: var(--text-medium);
        }

        /* FAQ Section */
        .faq {
            padding: 100px 0;
            background: var(--bg-white);
        }

        .faq-list {
            max-width: 800px;
            margin: 0 auto;
        }

        .faq-item {
            border-bottom: 1px solid var(--border-subtle);
            animation: fadeInUp 0.8s ease-out both;
        }

        .faq-item:nth-child(1) { animation-delay: 0.1s; }
        .faq-item:nth-child(2) { animation-delay: 0.2s; }
        .faq-item:nth-child(3) { animation-delay: 0.3s; }
        .faq-item:nth-child(4) { animation-delay: 0.4s; }
        .faq-item:nth-child(5) { animation-delay: 0.5s; }
        .faq-item:nth-child(6) { animation-delay: 0.6s; }

        .faq-question {
            width: 100%;
            text-align: left;
            padding: 24px 0;
            background: none;
            border: none;
            font-family: 'Fraunces', serif;
            font-size: 20px;
            font-weight: 600;
            color: var(--text-dark);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: color 0.3s ease;
        }

        .faq-question:hover {
            color: var(--primary);
        }

        .faq-icon {
            transition: transform 0.3s ease;
            color: var(--primary);
        }

        .faq-item.active .faq-icon {
            transform: rotate(180deg);
        }

        .faq-answer {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.4s ease, padding 0.4s ease;
            color: var(--text-medium);
            line-height: 1.7;
        }

        .faq-item.active .faq-answer {
            max-height: 500px;
            padding-bottom: 24px;
        }

        /* Footer */
        footer {
            background: var(--text-dark);
            color: white;
            padding: 60px 0 32px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 48px;
            margin-bottom: 48px;
        }

        .footer-brand h3 {
            font-size: 28px;
            margin-bottom: 12px;
            color: white;
        }

        .footer-brand p {
            color: rgba(255, 255, 255, 0.7);
            font-size: 14px;
            line-height: 1.7;
        }

        .footer-section h4 {
            font-size: 16px;
            margin-bottom: 16px;
            color: white;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 12px;
        }

        .footer-links a {
            color: rgba(255, 255, 255, 0.7);
            text-decoration: none;
            font-size: 14px;
            transition: color 0.3s ease;
        }

        .footer-links a:hover {
            color: white;
        }

        .footer-bottom {
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            padding-top: 24px;
            text-align: center;
            color: rgba(255, 255, 255, 0.5);
            font-size: 14px;
        }

        /* Responsive */
        @media (max-width: 968px) {
            .hero-content {
                grid-template-columns: 1fr;
                gap: 48px;
            }

            .hero h1 {
                font-size: 42px;
            }

            .hero-visual {
                order: -1;
            }

            .phone-mockup {
                max-width: 300px;
            }

            .features-grid {
                grid-template-columns: 1fr;
            }

            .steps {
                grid-template-columns: 1fr;
                gap: 32px;
            }

            .privacy-features {
                grid-template-columns: 1fr;
            }

            .support-content {
                grid-template-columns: 1fr;
            }

            .footer-content {
                grid-template-columns: 1fr;
            }

            .nav-links {
                display: none;
            }
        }

        @media (max-width: 640px) {
            .hero {
                padding: 60px 0 80px;
            }

            .hero h1 {
                font-size: 36px;
            }

            .hero-subtitle {
                font-size: 18px;
            }

            .section-header h2 {
                font-size: 32px;
            }

            .cta-buttons {
                flex-direction: column;
            }

            .btn {
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="container">
            <a href="#" class="logo">
                <div class="logo-icon">N</div>
                NutriRisk
            </a>
            <ul class="nav-links">
                <li><a href="#features">Features</a></li>
                <li><a href="#how-it-works">How It Works</a></li>
                <li><a href="#support">Support</a></li>
                <li><a href="#faq">FAQ</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Identify Your Hidden Nutrient Risks</h1>
                    <p class="hero-subtitle">AI-powered analysis that evaluates your demographics, lifestyle, medications, and symptoms to estimate vitamin and mineral deficiency risks—backed by medical research.</p>
                    <div class="cta-buttons">
                        <a href="#" class="btn btn-primary">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M17.05 20.28c-.98.95-2.05.8-3.08.35-1.09-.46-2.09-.48-3.24 0-1.44.62-2.2.44-3.06-.35C2.79 15.25 3.51 7.59 9.05 7.31c1.35.07 2.29.74 3.08.8 1.18-.24 2.31-.93 3.57-.84 1.51.12 2.65.72 3.4 1.8-3.12 1.87-2.38 5.98.48 7.13-.57 1.5-1.31 2.99-2.54 4.09l.01-.01zM12.03 7.25c-.15-2.23 1.66-4.07 3.74-4.25.29 2.58-2.34 4.5-3.74 4.25z"/>
                            </svg>
                            Download on App Store
                        </a>
                    </div>
                    <div class="trust-badge">
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4z"/>
                        </svg>
                        HIPAA Compliant • Medical-Grade Security • Science-Backed
                    </div>
                </div>
                <div class="hero-visual">
                    <div class="phone-mockup">
                        <div class="phone-screen" style="padding: 0; overflow: hidden;">
                            <img src="/mnt/user-data/uploads/NR5.png" alt="NutriRisk App" style="width: 100%; height: 100%; object-fit: cover; border-radius: 32px;">
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="features">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">Features</span>
                <h2>Comprehensive Nutrient Intelligence</h2>
                <p>Advanced AI analysis combined with medical research to give you personalized insights into your nutritional health.</p>
            </div>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">
                        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <circle cx="12" cy="12" r="10"/>
                            <path d="M12 6v6l4 2"/>
                        </svg>
                    </div>
                    <h3>AI Nutrient Risk Analysis</h3>
                    <p>Our advanced AI engine analyzes your unique health profile to identify potential vitamin and mineral deficiencies before they become serious health issues.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"/>
                            <line x1="7" y1="7" x2="7.01" y2="7"/>
                        </svg>
                    </div>
                    <h3>Personalized Food & Supplement Guidance</h3>
                    <p>Receive tailored recommendations for foods and supplements that address your specific nutritional gaps, with clear explanations and dosing guidance.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/>
                            <line x1="16" y1="2" x2="16" y2="6"/>
                            <line x1="8" y1="2" x2="8" y2="6"/>
                            <line x1="3" y1="10" x2="21" y2="10"/>
                        </svg>
                    </div>
                    <h3>Medication & Lifestyle Impact Detection</h3>
                    <p>Understand how your medications and daily habits may be affecting nutrient absorption and increasing your risk of deficiencies.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                            <polyline points="14 2 14 8 20 8"/>
                            <line x1="12" y1="18" x2="12" y2="12"/>
                            <line x1="9" y1="15" x2="15" y2="15"/>
                        </svg>
                    </div>
                    <h3>Science-Backed Health Insights</h3>
                    <p>Every recommendation is grounded in peer-reviewed research and clinical guidelines, with references provided for transparency and trust.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Screenshots Section -->
    <section class="screenshots">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">Screenshots</span>
                <h2>See NutriRisk in Action</h2>
                <p>Experience the intuitive interface designed for clarity and actionable insights.</p>
            </div>
            <div class="screenshots-scroll">
                <div class="screenshot-item">
                    <img src="/mnt/user-data/uploads/NR5.png" alt="Comprehensive Nutrient Analysis" style="width: 100%; border-radius: 24px; box-shadow: var(--shadow-md);">
                </div>
                <div class="screenshot-item">
                    <img src="/mnt/user-data/uploads/NR6.png" alt="Diet & Lifestyle Survey" style="width: 100%; border-radius: 24px; box-shadow: var(--shadow-md);">
                </div>
                <div class="screenshot-item">
                    <img src="/mnt/user-data/uploads/NR7.png" alt="Progress & Recommendations" style="width: 100%; border-radius: 24px; box-shadow: var(--shadow-md);">
                </div>
                <div class="screenshot-item">
                    <img src="/mnt/user-data/uploads/NR8.png" alt="Expert Guidance & Insights" style="width: 100%; border-radius: 24px; box-shadow: var(--shadow-md);">
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section id="how-it-works" class="how-it-works">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">How It Works</span>
                <h2>Get Personalized Insights in Minutes</h2>
                <p>Our three-step process makes understanding your nutritional risks simple and accessible.</p>
            </div>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Complete Your Profile</h3>
                    <p>Share your demographics, lifestyle habits, current medications, and any symptoms you're experiencing. Optionally add lab results for enhanced accuracy.</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>AI Analysis</h3>
                    <p>Our advanced AI engine processes your information against thousands of clinical studies to identify potential nutrient deficiency risks specific to you.</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>Get Recommendations</h3>
                    <p>Receive personalized food and supplement suggestions with clear explanations, dosing guidance, and ongoing tracking of your nutritional health.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Privacy & Security -->
    <section class="privacy">
        <div class="container">
            <div class="privacy-content">
                <h2>Your Health Data is Protected</h2>
                <p>We understand that your health information is deeply personal. NutriRisk is built with enterprise-grade security and full HIPAA compliance to ensure your data remains private and secure.</p>
                <p>Your information is encrypted end-to-end, never sold to third parties, and you maintain complete control over your data at all times.</p>
                <div class="privacy-features">
                    <div class="privacy-feature">
                        <div class="privacy-feature-icon">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                                <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
                                <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
                            </svg>
                        </div>
                        <h4>End-to-End Encryption</h4>
                        <p>Military-grade encryption protects all your data</p>
                    </div>
                    <div class="privacy-feature">
                        <div class="privacy-feature-icon">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4z"/>
                            </svg>
                        </div>
                        <h4>HIPAA Compliant</h4>
                        <p>Full compliance with healthcare privacy standards</p>
                    </div>
                    <div class="privacy-feature">
                        <div class="privacy-feature-icon">
                            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                                <circle cx="12" cy="12" r="10"/>
                                <path d="M9 12l2 2 4-4" stroke="white" stroke-width="2" fill="none"/>
                            </svg>
                        </div>
                        <h4>You Own Your Data</h4>
                        <p>Export or delete your information anytime</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Support Section -->
    <section id="support" class="support">
        <div class="container">
            <div class="support-content">
                <div class="support-text">
                    <h2>We're Here to Help</h2>
                    <p>Our support team is dedicated to helping you get the most out of NutriRisk. Whether you have questions about your results, need technical assistance, or want to learn more about our recommendations, we're here for you.</p>
                    <div class="contact-methods">
                        <a href="mailto:Support@NutriRisk.net" class="contact-method">
                            <div class="contact-icon">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                                    <polyline points="22,6 12,13 2,6"/>
                                </svg>
                            </div>
                            <div class="contact-info">
                                <strong>Email Support</strong>
                                <span>Support@NutriRisk.net</span>
                            </div>
                        </a>
                        <a href="#" class="contact-method">
                            <div class="contact-icon">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <circle cx="12" cy="12" r="10"/>
                                    <circle cx="12" cy="12" r="4"/>
                                    <line x1="4.93" y1="4.93" x2="9.17" y2="9.17"/>
                                    <line x1="14.83" y1="14.83" x2="19.07" y2="19.07"/>
                                    <line x1="14.83" y1="9.17" x2="19.07" y2="4.93"/>
                                    <line x1="14.83" y1="9.17" x2="18.36" y2="5.64"/>
                                    <line x1="4.93" y1="19.07" x2="9.17" y2="14.83"/>
                                </svg>
                            </div>
                            <div class="contact-info">
                                <strong>Help Center</strong>
                                <span>Browse articles and guides</span>
                            </div>
                        </a>
                    </div>
                </div>
                <div class="hero-visual">
                    <div class="phone-mockup" style="max-width: 320px;">
                        <div class="phone-screen" style="padding: 0; overflow: hidden;">
                            <img src="/mnt/user-data/uploads/NR8.png" alt="NutriRisk Support" style="width: 100%; height: 100%; object-fit: cover; border-radius: 32px;">
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section id="faq" class="faq">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">FAQ</span>
                <h2>Frequently Asked Questions</h2>
            </div>
            <div class="faq-list">
                <div class="faq-item">
                    <button class="faq-question">
                        Is NutriRisk a replacement for medical advice?
                        <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <polyline points="6 9 12 15 18 9"/>
                        </svg>
                    </button>
                    <div class="faq-answer">
                        No. NutriRisk is an educational tool designed to help you identify potential nutrient deficiency risks. Always consult with your healthcare provider before making changes to your diet or supplement routine, especially if you have existing health conditions or take medications.
                    </div>
                </div>
                <div class="faq-item">
                    <button class="faq-question">
                        How accurate is the AI analysis?
                        <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <polyline points="6 9 12 15 18 9"/>
                        </svg>
                    </button>
                    <div class="faq-answer">
                        Our AI is trained on thousands of peer-reviewed clinical studies and medical guidelines. While highly accurate for risk assessment, it provides probability-based insights rather than definitive diagnoses. For the most accurate results, we recommend including lab data when available and confirming findings with your healthcare provider.
                    </div>
                </div>
                <div class="faq-item">
                    <button class="faq-question">
                        Do I need lab results to use NutriRisk?
                        <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <polyline points="6 9 12 15 18 9"/>
                        </svg>
                    </button>
                    <div class="faq-answer">
                        No, lab results are optional. NutriRisk can provide valuable insights based on your demographics, lifestyle, medications, and symptoms alone. However, adding lab data when available can significantly enhance the accuracy and personalization of your risk assessment.
                    </div>
                </div>
                <div class="faq-item">
                    <button class="faq-question">
                        How is my health data protected?
                        <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <polyline points="6 9 12 15 18 9"/>
                        </svg>
                    </button>
                    <div class="faq-answer">
                        We use enterprise-grade encryption and are fully HIPAA compliant. Your data is encrypted end-to-end, stored securely, and never shared with or sold to third parties. You maintain complete control over your information and can export or delete it at any time.
                    </div>
                </div>
                <div class="faq-item">
                    <button class="faq-question">
                        Can NutriRisk detect all types of nutrient deficiencies?
                        <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <polyline points="6 9 12 15 18 9"/>
                        </svg>
                    </button>
                    <div class="faq-answer">
                        NutriRisk analyzes risk for the most common and clinically significant vitamin and mineral deficiencies, including vitamins D, B12, iron, magnesium, and others. Our database is continuously updated with new research to expand coverage and improve accuracy.
                    </div>
                </div>
                <div class="faq-item">
                    <button class="faq-question">
                        What platforms is NutriRisk available on?
                        <svg class="faq-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <polyline points="6 9 12 15 18 9"/>
                        </svg>
                    </button>
                    <div class="faq-answer">
                        NutriRisk is currently available on iOS through the App Store. We're continuously working to improve the app and add new features based on user feedback.
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-brand">
                    <h3>NutriRisk</h3>
                    <p>AI-powered nutrient risk analysis to help you understand and optimize your nutritional health.</p>
                </div>
                <div class="footer-section">
                    <h4>Product</h4>
                    <ul class="footer-links">
                        <li><a href="#features">Features</a></li>
                        <li><a href="#how-it-works">How It Works</a></li>
                        <li><a href="#screenshots">Screenshots</a></li>
                        <li><a href="#">Download</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h4>Support</h4>
                    <ul class="footer-links">
                        <li><a href="#faq">FAQ</a></li>
                        <li><a href="#support">Contact Us</a></li>
                        <li><a href="#">Help Center</a></li>
                        <li><a href="#">System Status</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h4>Legal</h4>
                    <ul class="footer-links">
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
                        <li><a href="#">HIPAA Notice</a></li>
                        <li><a href="#">Cookie Policy</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                © 2026 NutriRisk. All rights reserved. NutriRisk is not a substitute for professional medical advice.
            </div>
        </div>
    </footer>

    <script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>
        // FAQ Accordion
        document.querySelectorAll('.faq-question').forEach(button => {
            button.addEventListener('click', () => {
                const faqItem = button.parentElement;
                const isActive = faqItem.classList.contains('active');
                
                // Close all FAQ items
                document.querySelectorAll('.faq-item').forEach(item => {
                    item.classList.remove('active');
                });
                
                // Open clicked item if it wasn't active
                if (!isActive) {
                    faqItem.classList.add('active');
                }
            });
        });

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Intersection Observer for scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
