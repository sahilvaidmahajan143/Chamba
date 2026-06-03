<think>
The user wants me to create a modern news website for their Facebook page called "Chamba". They want:
1. Breaking news section
2. Dark mode
3. Mobile responsive design

Since this is a frontend code request, I'll create a complete HTML/CSS/JS solution. Let me build a modern news website with all these features.

I'll include:
- A header with logo "Chamba"
- Breaking news ticker
- Main news grid
- Dark mode toggle
- Responsive design
- Clean modern UI

Let me write comprehensive code for this.
</think># Modern News Website - "CHAMBA"

Here's a complete news website with all the features you requested:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CHAMBA | Breaking News</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        /* CSS Variables */
        :root {
            --primary: #e63946;
            --dark: #0a0a0a;
            --dark-card: #1a1a1a;
            --dark-text: #f1f1f1;
            --dark-muted: #888;
            --light: #ffffff;
            --light-bg: #f5f5f5;
            --light-card: #ffffff;
            --accent: #ffd700;
            --transition: 0.3s ease;
        }

        /* Reset & Base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: var(--light-bg);
            color: var(--dark);
            transition: var(--transition);
        }

        body.dark-mode {
            background: var(--dark);
            color: var(--dark-text);
        }

        /* Header */
        header {
            background: var(--light-card);
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
            transition: var(--transition);
        }

        body.dark-mode header {
            background: var(--dark-card);
        }

        .header-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-size: 2rem;
            font-weight: 900;
            color: var(--primary);
            text-decoration: none;
            letter-spacing: -1px;
        }

        .logo span {
            color: var(--dark);
        }

        body.dark-mode .logo span {
            color: var(--dark-text);
        }

        .header-actions {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .dark-mode-toggle {
            background: none;
            border: 2px solid var(--dark);
            padding: 10px 15px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            transition: var(--transition);
        }

        body.dark-mode .dark-mode-toggle {
            border-color: var(--dark-text);
            color: var(--dark-text);
        }

        .dark-mode-toggle:hover {
            background: var(--primary);
            border-color: var(--primary);
            color: white;
        }

        /* Breaking News Ticker */
        .breaking-news {
            background: var(--primary);
            color: white;
            padding: 12px 5%;
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .breaking-label {
            background: var(--accent);
            color: var(--dark);
            padding: 5px 15px;
            border-radius: 3px;
            font-weight: 700;
            font-size: 0.85rem;
            text-transform: uppercase;
            white-space: nowrap;
        }

        .ticker-content {
            overflow: hidden;
            flex: 1;
        }

        .ticker-text {
            display: inline-block;
            animation: ticker 30s linear infinite;
            white-space: nowrap;
        }

        @keyframes ticker {
            0% { transform: translateX(100%); }
            100% { transform: translateX(-100%); }
        }

        /* Navigation */
        nav {
            background: var(--light-card);
            border-bottom: 1px solid rgba(0,0,0,0.1);
            transition: var(--transition);
        }

        body.dark-mode nav {
            background: var(--dark-card);
            border-color: rgba(255,255,255,0.1);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 5%;
            display: flex;
            overflow-x: auto;
        }

        .nav-link {
            padding: 15px 25px;
            color: var(--dark);
            text-decoration: none;
            font-weight: 600;
            white-space: nowrap;
            transition: var(--transition);
            border-bottom: 3px solid transparent;
        }

        body.dark-mode .nav-link {
            color: var(--dark-text);
        }

        .nav-link:hover, .nav-link.active {
            color: var(--primary);
            border-bottom-color: var(--primary);
        }

        /* Main Content */
        main {
            max-width: 1400px;
            margin: 0 auto;
            padding: 30px 5%;
        }

        /* Hero Section */
        .hero-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 25px;
            margin-bottom: 40px;
        }

        .featured-news {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            height: 450px;
        }

        .featured-news img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .featured-news:hover img {
            transform: scale(1.05);
        }

        .featured-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.9));
            padding: 30px;
            color: white;
        }

        .category-tag {
            background: var(--primary);
            color: white;
            padding: 5px 12px;
            border-radius: 3px;
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
        }

        .featured-title {
            font-size: 1.8rem;
            margin: 15px 0;
            line-height: 1.3;
        }

        .news-meta {
            font-size: 0.85rem;
            opacity: 0.8;
        }

        /* Sidebar News */
        .sidebar-section {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .sidebar-title {
            font-size: 1.1rem;
            font-weight: 700;
            padding-bottom: 10px;
            border-bottom: 3px solid var(--primary);
        }

        .sidebar-item {
            display: flex;
            gap: 15px;
            padding: 15px;
            background: var(--light-card);
            border-radius: 10px;
            transition: var(--transition);
        }

        body.dark-mode .sidebar-item {
            background: var(--dark-card);
        }

        .sidebar-item:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }

        .sidebar-item img {
            width: 80px;
            height: 60px;
            border-radius: 8px;
            object-fit: cover;
        }

        .sidebar-item-content h4 {
            font-size: 0.95rem;
            line-height: 1.4;
        }

        /* News Grid */
        .section-title {
            font-size: 1.5rem;
            margin-bottom: 25px;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .section-title::after {
            content: '';
            flex: 1;
            height: 3px;
            background: linear-gradient(90deg, var(--primary), transparent);
        }

        .news-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 50px;
        }

        .news-card {
            background: var(--light-card);
            border-radius: 15px;
            overflow: hidden;
            transition: var(--transition);
        }

        body.dark-mode .news-card {
            background: var(--dark-card);
        }

        .news-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .news-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .news-card-content {
            padding: 20px;
        }

        .news-card-content h3 {
            font-size: 1.1rem;
            margin: 10px 0;
            line-height: 1.4;
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: var(--dark-text);
            padding: 50px 5% 20px;
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-logo {
            font-size: 1.8rem;
            font-weight: 900;
            color: var(--primary);
            margin-bottom: 15px;
        }

        .footer-section h4 {
            font-size: 1.1rem;
            margin-bottom: 20px;
            color: var(--accent);
        }

        .footer-section a {
            color: var(--dark-muted);
            text-decoration: none;
            display: block;
            margin-bottom: 10px;
            transition: var(--transition);
        }

        .footer-section a:hover {
            color: var(--primary);
        }

        .social-links {
            display: flex;
            gap: 15px;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            background: var(--dark-card);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--dark-text);
        }

        .social-links a:hover {
            background: var(--primary);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid var(--dark-card);
            color: var(--dark-muted);
        }

        /* Mobile Menu Button */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: var(--dark);
            cursor: pointer;
        }

        body.dark-mode .menu-toggle {
            color: var(--dark-text);
        }

        /* Responsive Design */
        @media (max-width: 968px) {
            .hero-grid {
                grid-template-columns: 1fr;
            }

            .featured-news {
                height: 350px;
            }

            .featured-title {
                font-size: 1.4rem;
            }
        }

        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .nav-container {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: var(--light-card);
            }

            body.dark-mode .nav-container {
                background: var(--dark-card);
            }

            .nav-container.active {
                display: flex;
            }

            .header-top {
                padding: 12px 5%;
            }

            .news-grid {
                grid-template-columns: 1fr;
            }

            .featured-news {
                height: 280px;
            }

            .breaking-news {
                padding: 10px 5%;
            }

            .ticker-text {
                font-size: 0.85rem;
            }
        }

        @media (max-width: 480px) {
            .logo {
                font-size: 1.5rem;
            }

            .dark-mode-toggle {
                padding: 8px 12px;
                font-size: 0.85rem;
            }

            .featured-title {
                font-size: 1.2rem;
            }

            .news-card img {
                height: 180px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-top">
            <a href="#" class="logo">CHAMBA<span>.</span></a>
            <div class="header-actions">
                <button class="dark-mode-toggle" onclick="toggleDarkMode()">
                    <i class="fas fa-moon"></i> Dark
                </button>
                <button class="menu-toggle" onclick="toggleMenu()">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Breaking News -->
    <div class="breaking-news">
        <span class="breaking-label">Breaking</span>
        <div class="ticker-content">
            <div class="ticker-text">
                🔴 Major tech breakthrough announced | 📈 Stock markets reach all-time high | ⚡ New renewable energy record set | 🎯 Important policy change revealed | 🏆 Championship results in
            </div>
        </div>
    </div>

    <!-- Navigation -->
    <nav>
        <div class="nav-container" id="navMenu">
            <a href="#" class="nav-link active">Home</a>
            <a href="#" class="nav-link">Politics</a>
            <a href="#" class="nav-link">Business</a>
            <a href="#" class="nav-link">Technology</a>
            <a href="#" class="nav-link">Sports</a>
            <a href="#" class="nav-link">Entertainment</a>
            <a href="#" class="nav-link">Health</a>
            <a href="#" class="nav-link">Science</a>
        </div>
    </nav>

    <!-- Main Content -->
    <main>
        <!-- Hero Section -->
        <div class="hero-grid">
            <div class="featured-news">
                <img src="https://images.unsplash.com/photo-1504711434969-e33886168f5c?w=800" alt="Featured News">
                <div class="featured-overlay">
                    <span class="category-tag">Technology</span>
                    <h1 class="featured-title">Revolutionary AI Technology Transforms Industries Worldwide</h1>
                    <p class="news-meta">2 hours ago • By Admin</p>
                </div>
            </div>

            <div class="sidebar-section">
                <h3 class="sidebar-title">Latest Updates</h3>
                
                <div class="sidebar-item">
                    <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=200" alt="News">
                    <div class="sidebar-item-content">
                        <h4>Global Markets Rally Hits New Heights</h4>
                    </div>
                </div>

                <div class="sidebar-item">
                    <img src="https://images.unsplash.com/photo-1540575467063-178a50c2df87?w=200" alt="News">
                    <div class="sidebar-item-content">
                        <h4>Innovation Summit Announced for 2024</h4>
                    </div>
                </div>

                <div class="sidebar-item">
                    <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=200" alt="News">
                    <div class="sidebar-item-content">
                        <h4>Digital Revolution Changes Everything</h4>
                    </div>
                </div>
            </div>
        </div>

        <!-- Latest News Grid -->
        <h2 class="section-title">Latest News</h2>
        
        <div class="news-grid">
            <article class="news-card">
                <img src="https://images.unsplash.com/photo-1553729459-efe14a60558e?w=400" alt="News">
                <div class="news-card-content">
                    <span class="category-tag">Business</span>
                    <h3>Startup Raises Record Funding in Latest Round</h3>
                    <p class="news-meta">3 hours ago</p>
                </div>
            </article>

            <article class="news-card">
                <img src="https://images.unsplash.com/photo-1518770660439-4636190af475?w=400" alt="News">
                <div class="news-card-content">
                    <span class="category-tag">Tech</span>
                    <h3>New Smartphone Features Revolutionary Camera System</h3>
                    <p class="news-meta">5 hours ago</p>
                </div>
            </article>

            <article class="news-card">
                <img src="https://images.unsplash.com/photo-1461896836934- voices-of-today?w=400" alt="News">
                <div class="news-card-content">
                    <span class="category-tag">Politics</span>
                    <h3>World Leaders Meet for Historic Summit</h3>
                    <p class="news-meta">6 hours ago</p>
                </div>
            </article>

            <article class="news-card">
                <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=400" alt="News">
                <div class="news-card-content">
                    <span class="category-tag">Health</span>
                    <h3>Medical Breakthrough Offers New Hope for Patients</h3>
                    <p class="news-meta">8 hours ago</p>
                </div>
            </article>

            <article
