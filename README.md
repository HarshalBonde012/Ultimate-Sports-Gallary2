<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ultimate Sports Gallery</title>

    <link rel="shortcut icon" href="Sports gallary icon.png" type="image/x-icon">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link
        href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Open+Sans:wght@300;400;600&display=swap"
        rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Open Sans', sans-serif;
            background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
            color: #fff;
            min-height: 100vh;
            padding-bottom: 40px;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 15px;
        }

        header {
            text-align: center;
            padding: 50px 20px 30px;
            background: rgba(0, 0, 0, 0.4);
            margin-bottom: 40px;
            position: relative;
            overflow: hidden;
        }

        header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://images.unsplash.com/photo-1552674605-db6ffd4facb5?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1200&q=80') center/cover no-repeat;
            opacity: 0.2;
            z-index: -1;
        }

        h1 {
            font-family: 'Montserrat', sans-serif;
            font-size: 3.5rem;
            margin-bottom: 15px;
            text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.6);
            color: #fff;
        }

        .tagline {
            font-size: 1.3rem;
            opacity: 0.9;
            max-width: 700px;
            margin: 0 auto 25px;
            font-weight: 300;
        }

        .stats {
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
            margin-top: 30px;
        }

        .stat-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px 25px;
            border-radius: 10px;
            text-align: center;
            min-width: 150px;
            backdrop-filter: blur(5px);
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: #4ecdc4;
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 1rem;
            opacity: 0.8;
        }

        .categories {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 12px;
            margin: 40px 0;
        }

        .category-btn {
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: #fff;
            padding: 12px 25px;
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 500;
            font-size: 1rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .category-btn:hover,
        .category-btn.active {
            background: linear-gradient(45deg, #ff6b6b, #ff8e53);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }

        .category-btn i {
            font-size: 1.2rem;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }

        .gallery-item {
            position: relative;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
            transition: transform 0.4s ease, box-shadow 0.4s ease;
            cursor: pointer;
            height: 280px;
        }

        .gallery-item:hover {
            transform: translateY(-8px) scale(1.02);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.7s ease, filter 0.7s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.15);
            filter: brightness(0.7) saturate(1.3) contrast(1.1);
        }

        .item-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0, 0, 0, 0.9), transparent);
            padding: 25px;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.4s ease;
        }

        .gallery-item:hover .item-overlay {
            opacity: 1;
            transform: translateY(0);
        }

        .item-title {
            font-family: 'Montserrat', sans-serif;
            font-size: 1.4rem;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .item-category {
            font-size: 0.95rem;
            opacity: 0.8;
            display: inline-block;
            background: rgba(255, 255, 255, 0.2);
            padding: 4px 12px;
            border-radius: 20px;
            margin-bottom: 15px;
        }

        .item-desc {
            font-size: 0.95rem;
            line-height: 1.5;
            margin-bottom: 15px;
            opacity: 0.9;
        }

        .item-meta {
            display: flex;
            justify-content: space-between;
            font-size: 0.85rem;
            opacity: 0.7;
        }

        /* Lightbox */
        .lightbox {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.4s ease;
        }

        .lightbox.open {
            opacity: 1;
            pointer-events: all;
        }

        .lightbox-content {
            position: relative;
            max-width: 90%;
            max-height: 90%;
            text-align: center;
        }

        .lightbox-content img {
            max-width: 100%;
            max-height: 80vh;
            border-radius: 8px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
        }

        .lightbox-caption {
            text-align: center;
            margin-top: 20px;
            font-size: 1.4rem;
            font-family: 'Montserrat', sans-serif;
        }

        .lightbox-desc {
            text-align: center;
            margin-top: 10px;
            opacity: 0.8;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .close-btn {
            position: absolute;
            top: -50px;
            right: 0;
            color: #fff;
            font-size: 2.5rem;
            background: none;
            border: none;
            cursor: pointer;
            transition: color 0.3s ease;
        }

        .close-btn:hover {
            color: #ff6b6b;
        }

        .nav-btn {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background: rgba(255, 255, 255, 0.2);
            color: #fff;
            border: none;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            font-size: 1.8rem;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .nav-btn:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-50%) scale(1.1);
        }

        .prev-btn {
            left: 30px;
        }

        .next-btn {
            right: 30px;
        }

        /* Featured section */
        .featured {
            margin: 60px 0;
            text-align: center;
        }

        .section-title {
            font-family: 'Montserrat', sans-serif;
            font-size: 2.2rem;
            margin-bottom: 40px;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            border-radius: 2px;
        }

        .featured-content {
            display: flex;
            gap: 30px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .featured-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            overflow: hidden;
            width: 300px;
            transition: transform 0.4s ease;
            backdrop-filter: blur(5px);
        }

        .featured-card:hover {
            transform: translateY(-10px);
        }

        .featured-img {
            height: 200px;
            overflow: hidden;
        }

        .featured-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .featured-card:hover .featured-img img {
            transform: scale(1.1);
        }

        .featured-text {
            padding: 20px;
        }

        .featured-title {
            font-family: 'Montserrat', sans-serif;
            font-size: 1.3rem;
            margin-bottom: 10px;
        }

        .featured-desc {
            font-size: 0.95rem;
            opacity: 0.8;
            line-height: 1.5;
        }

        /* Footer */
        footer {
            text-align: center;
            margin-top: 80px;
            padding: 30px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 12px 12px 0 0;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 20px;
        }

        .social-links a {
            color: #fff;
            font-size: 1.5rem;
            transition: color 0.3s ease;
        }

        .social-links a:hover {
            color: #4ecdc4;
        }

        .copyright {
            opacity: 0.7;
            font-size: 0.9rem;
        }

        /* Responsive design */
        @media (max-width: 1100px) {
            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2.5rem;
            }

            .tagline {
                font-size: 1.1rem;
            }

            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
                gap: 20px;
            }

            .gallery-item {
                height: 240px;
            }

            .nav-btn {
                width: 50px;
                height: 50px;
                font-size: 1.5rem;
            }

            .stat-item {
                min-width: 120px;
                padding: 12px 20px;
            }

            .stat-number {
                font-size: 2rem;
            }
        }

        @media (max-width: 576px) {
            .categories {
                flex-direction: column;
                align-items: center;
            }

            .category-btn {
                width: 80%;
                justify-content: center;
            }

            .gallery {
                grid-template-columns: 1fr;
            }

            .featured-card {
                width: 100%;
                max-width: 350px;
            }

            .stats {
                gap: 15px;
            }

            .stat-item {
                min-width: calc(50% - 15px);
            }
        }
    </style>
</head>

<body>
    <header>
        <div class="container">
            <h1>Ultimate Sports Gallery</h1>
            <p class="tagline">Experience the power, passion, and precision of world-class athletics through stunning
                visuals</p>

            <div class="stats">
                <div class="stat-item">
                    <div class="stat-number">15+</div>
                    <div class="stat-label">Premium Images</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number">5+</div>
                    <div class="stat-label">Sports Categories</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number">50+</div>
                    <div class="stat-label">Pro Athletes</div>
                </div>
            </div>
        </div>
    </header>

    <div class="container">
        <div class="categories">
            <button class="category-btn active" data-category="all">
                <i class="fas fa-star"></i> All Sports
            </button>
            <button class="category-btn" data-category="football">
                <i class="fas fa-futbol"></i> Football
            </button>
            <button class="category-btn" data-category="basketball">
                <i class="fas fa-basketball-ball"></i> Basketball
            </button>
            <button class="category-btn" data-category="tennis">
                <i class="fas fa-table-tennis"></i> Tennis
            </button>
            <button class="category-btn" data-category="athletics">
                <i class="fas fa-running"></i> Athletics
            </button>
            <button class="category-btn" data-category="extreme">
                <i class="fas fa-mountain"></i> Extreme
            </button>
        </div>

        <div class="gallery">
            <!-- Football -->
            <div class="gallery-item" data-category="football" data-index="0">
                <img src="https://images.unsplash.com/photo-1624280157150-4d1ed8632989?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NzJ8fGZvb3RiYWxsfGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=600"
                    alt="Football Action">
                <div class="item-overlay">
                    <h3 class="item-title">Football Action</h3>
                    <span class="item-category">Football</span>
                    <p class="item-desc">A professional match showing intense competition between two top teams.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 2 days ago</span>
                        <span><i class="fas fa-camera"></i> John Sportsman</span>
                    </div>
                </div>
            </div>

            <div class="gallery-item" data-category="football" data-index="1">
                <img src="https://images.unsplash.com/photo-1587329310686-91414b8e3cb7?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NDB8fGZvb3RiYWxsfGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=600"
                    alt="Football Goal">
                <div class="item-overlay">
                    <h3 class="item-title">Goal Moment</h3>
                    <span class="item-category">Football</span>
                    <p class="item-desc">The decisive moment when a player scores the winning goal in a championship
                        match.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 1 week ago</span>
                        <span><i class="fas fa-camera"></i> Alex Goalgetter</span>
                    </div>
                </div>
            </div>

            <!-- Basketball -->
            <div class="gallery-item" data-category="basketball" data-index="2">
                <img src="https://images.unsplash.com/photo-1573196444192-cc9f26e94408?fm=jpg&q=60&w=3000&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8OHx8YmFza2V0YmFsbCUyMGR1bmt8ZW58MHx8MHx8fDA%3D"
                    alt="Basketball Dunk">
                <div class="item-overlay">
                    <h3 class="item-title">Slam Dunk</h3>
                    <span class="item-category">Basketball</span>
                    <p class="item-desc">A powerful dunk during an intense NBA game, showcasing athleticism and skill.
                    </p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 3 days ago</span>
                        <span><i class="fas fa-camera"></i> Mike Hooper</span>
                    </div>
                </div>
            </div>

            <div class="gallery-item" data-category="basketball" data-index="3">
                <img src="https://images.unsplash.com/photo-1574142233428-93b8c48af5ec?fm=jpg&q=60&w=3000&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8N3x8YmFza2V0YmFsbCUyMG1hdGNofGVufDB8fDB8fHww"
                    alt="Basketball Game">
                <div class="item-overlay">
                    <h3 class="item-title">Game Action</h3>
                    <span class="item-category">Basketball</span>
                    <p class="item-desc">Fast-paced action from a college basketball tournament final.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 5 days ago</span>
                        <span><i class="fas fa-camera"></i> Sarah Lensman</span>
                    </div>
                </div>
            </div>

            <!-- Tennis -->
            <div class="gallery-item" data-category="tennis" data-index="4">
                <img src="https://images.unsplash.com/flagged/photo-1576972405668-2d020a01cbfa?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Nnx8dGVubmlzJTIwc2VydmV8ZW58MHx8MHx8fDA%3D&fm=jpg&q=60&w=3000"
                    alt="Tennis Serve">
                <div class="item-overlay">
                    <h3 class="item-title">Power Serve</h3>
                    <span class="item-category">Tennis</span>
                    <p class="item-desc">A professional tennis player executing a powerful serve at a Grand Slam
                        tournament.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 2 days ago</span>
                        <span><i class="fas fa-camera"></i> Emma Shutter</span>
                    </div>
                </div>
            </div>

            <div class="gallery-item" data-category="tennis" data-index="5">
                <img src="https://images.unsplash.com/photo-1545809074-59472b3f5ecc?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
                    alt="Tennis Match">
                <div class="item-overlay">
                    <h3 class="item-title">Match Point</h3>
                    <span class="item-category">Tennis</span>
                    <p class="item-desc">The intensity of a match point in a closely contested tennis final.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 4 days ago</span>
                        <span><i class="fas fa-camera"></i> Tom Focus</span>
                    </div>
                </div>
            </div>

            <!-- Athletics -->
            <div class="gallery-item" data-category="athletics" data-index="6">
                <img src="https://images.unsplash.com/photo-1502904550040-7534597429ae?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Nnx8cnVubmluZ3xlbnwwfHwwfHx8MA%3D%3D"
                    alt="Running">
                <div class="item-overlay">
                    <h3 class="item-title">Sprint Finish</h3>
                    <span class="item-category">Athletics</span>
                    <p class="item-desc">The dramatic finish of a 100m sprint at an international athletics meet.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 1 week ago</span>
                        <span><i class="fas fa-camera"></i> Carl Runner</span>
                    </div>
                </div>
            </div>

            <div class="gallery-item" data-category="athletics" data-index="7">
                <img src="https://images.unsplash.com/photo-1643095782987-61f784c8dda8?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8bG9uZyUyMGp1bXB8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500"
                    alt="Long Jump">
                <div class="item-overlay">
                    <h3 class="item-title">Long Jump</h3>
                    <span class="item-category">Athletics</span>
                    <p class="item-desc">An athlete in mid-flight during a long jump competition at the Olympics.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 3 days ago</span>
                        <span><i class="fas fa-camera"></i> Lisa Jumper</span>
                    </div>
                </div>
            </div>

            <!-- Extreme Sports -->
            <div class="gallery-item" data-category="extreme" data-index="8">
                <img src="https://images.unsplash.com/photo-1586627161720-ee2849303aee?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8N3x8cm9jayUyMGNsaW1iaW5nfGVufDB8fDB8fHww"
                    alt="Rock Climbing">
                <div class="item-overlay">
                    <h3 class="item-title">Rock Climbing</h3>
                    <span class="item-category">Extreme</span>
                    <p class="item-desc">A climber ascending a challenging rock face in Yosemite National Park.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 5 days ago</span>
                        <span><i class="fas fa-camera"></i> Cliff Hanger</span>
                    </div>
                </div>
            </div>

            <div class="gallery-item" data-category="extreme" data-index="9">
                <img src="https://images.unsplash.com/photo-1636302925872-076517307db5?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTl8fHNub3dib2FyZGluZ3xlbnwwfHwwfHx8MA%3D%3D"
                    alt="Snowboarding">
                <div class="item-overlay">
                    <h3 class="item-title">Snowboarding</h3>
                    <span class="item-category">Extreme</span>
                    <p class="item-desc">A snowboarder catching air during a freestyle competition in the Alps.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 2 weeks ago</span>
                        <span><i class="fas fa-camera"></i> Snowy Vision</span>
                    </div>
                </div>
            </div>

            <!-- More content -->
            <div class="gallery-item" data-category="football" data-index="10">
                <img src="https://images.unsplash.com/photo-1535506197904-e5c09c0e5619?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8Zm9vdGJhbGwlMjBjZWxlYnJhdGlvbnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500"
                    alt="Football Team">
                <div class="item-overlay">
                    <h3 class="item-title">Team Celebration</h3>
                    <span class="item-category">Football</span>
                    <p class="item-desc">A team celebrating after scoring a crucial goal in a championship match.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 4 days ago</span>
                        <span><i class="fas fa-camera"></i> Team Photos</span>
                    </div>
                </div>
            </div>

            <div class="gallery-item" data-category="basketball" data-index="11">
                <img src="https://images.unsplash.com/photo-1533923156502-be31530547c4?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8bmJhJTIwY291cnR8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500"
                    alt="Basketball Court">
                <div class="item-overlay">
                    <h3 class="item-title">Court Action</h3>
                    <span class="item-category">Basketball</span>
                    <p class="item-desc">A dynamic view of basketball action from court level during a professional
                        game.</p>
                    <div class="item-meta">
                        <span><i class="far fa-clock"></i> 6 days ago</span>
                        <span><i class="fas fa-camera"></i> Court Side</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- Featured Section -->
        <div class="featured">
            <h2 class="section-title">Featured Athletes</h2>
            <div class="featured-content">
                <div class="featured-card">
                    <div class="featured-img">
                        <img src="https://images.unsplash.com/photo-1547347298-4074fc3086f0?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1000&q=80"
                            alt="Featured Athlete">
                    </div>
                    <div class="featured-text">
                        <h3 class="featured-title">Alex Johnson</h3>
                        <p class="featured-desc">Professional basketball player with 10 years of experience in the NBA.
                            Known for his incredible shooting accuracy.</p>
                    </div>
                </div>

                <div class="featured-card">
                    <div class="featured-img">
                        <img src="https://images.unsplash.com/photo-1551632811-561732d1e306?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1000&q=80"
                            alt="Featured Athlete">
                    </div>
                    <div class="featured-text">
                        <h3 class="featured-title">Maria Rodriguez</h3>
                        <p class="featured-desc">World champion tennis player with 5 Grand Slam titles. Famous for her
                            powerful serves and strategic play.</p>
                    </div>
                </div>

                <div class="featured-card">
                    <div class="featured-img">
                        <img src="https://images.unsplash.com/photo-1504450758481-7338eba7524a?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1000&q=80"
                            alt="Featured Athlete">
                    </div>
                    <div class="featured-text">
                        <h3 class="featured-title">James Wilson</h3>
                        <p class="featured-desc">Professional footballer playing in the Premier League. Known for his
                            speed and technical skills on the field.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Lightbox -->
    <div class="lightbox">
        <button class="close-btn"><i class="fas fa-times"></i></button>
        <button class="nav-btn prev-btn"><i class="fas fa-chevron-left"></i></button>
        <button class="nav-btn next-btn"><i class="fas fa-chevron-right"></i></button>
        <div class="lightbox-content">
            <img src="" alt="">
            <p class="lightbox-caption"></p>
            <p class="lightbox-desc"></p>
        </div>
    </div>

    <footer>
        <div class="container">
            <div class="social-links">
                <a href="#"><i class="fab fa-facebook"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-youtube"></i></a>
            </div>
            <p class="copyright">© 2023 Ultimate Sports Gallery. All rights reserved.</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function () {
            // Elements
            const categoryButtons = document.querySelectorAll('.category-btn');
            const galleryItems = document.querySelectorAll('.gallery-item');
            const lightbox = document.querySelector('.lightbox');
            const lightboxImg = document.querySelector('.lightbox-content img');
            const lightboxCaption = document.querySelector('.lightbox-caption');
            const lightboxDesc = document.querySelector('.lightbox-desc');
            const closeBtn = document.querySelector('.close-btn');
            const prevBtn = document.querySelector('.prev-btn');
            const nextBtn = document.querySelector('.next-btn');

            // Category filtering
            categoryButtons.forEach(button => {
                button.addEventListener('click', () => {
                    // Remove active class from all buttons
                    categoryButtons.forEach(btn => btn.classList.remove('active'));

                    // Add active class to clicked button
                    button.classList.add('active');

                    const category = button.getAttribute('data-category');

                    // Filter gallery items
                    galleryItems.forEach(item => {
                        const itemCategory = item.getAttribute('data-category');

                        if (category === 'all' || category === itemCategory) {
                            item.style.display = 'block';
                            setTimeout(() => {
                                item.style.opacity = 1;
                                item.style.transform = 'translateY(0)';
                            }, 50);
                        } else {
                            item.style.opacity = 0;
                            item.style.transform = 'translateY(20px)';
                            setTimeout(() => {
                                item.style.display = 'none';
                            }, 400);
                        }
                    });
                });
            });

            // Lightbox functionality
            let currentIndex = 0;
            let filteredItems = [];

            // Open lightbox
            function openLightbox(index) {
                currentIndex = index;
                updateLightbox();
                lightbox.classList.add('open');
                document.body.style.overflow = 'hidden'; // Prevent scrolling
            }

            // Update lightbox content
            function updateLightbox() {
                const item = filteredItems[currentIndex];
                const imgSrc = item.querySelector('img').src;
                const title = item.querySelector('.item-title').textContent;
                const desc = item.querySelector('.item-desc').textContent;

                lightboxImg.src = imgSrc;
                lightboxCaption.textContent = title;
                lightboxDesc.textContent = desc;
            }

            // Close lightbox
            function closeLightbox() {
                lightbox.classList.remove('open');
                document.body.style.overflow = ''; // Enable scrolling
            }

            // Navigate to next image
            function nextImage() {
                currentIndex = (currentIndex + 1) % filteredItems.length;
                updateLightbox();
            }

            // Navigate to previous image
            function prevImage() {
                currentIndex = (currentIndex - 1 + filteredItems.length) % filteredItems.length;
                updateLightbox();
            }

            // Set up gallery item click events
            galleryItems.forEach(item => {
                // Add initial transition styles
                item.style.transition = 'opacity 0.4s ease, transform 0.4s ease';
                item.style.opacity = 1;
                item.style.transform = 'translateY(0)';

                item.addEventListener('click', () => {
                    // Get all visible items
                    filteredItems = Array.from(galleryItems).filter(item =>
                        item.style.display !== 'none'
                    );

                    const index = filteredItems.indexOf(item);
                    openLightbox(index);
                });
            });

            // Set up lightbox control events
            closeBtn.addEventListener('click', closeLightbox);
            nextBtn.addEventListener('click', nextImage);
            prevBtn.addEventListener('click', prevImage);

            // Keyboard navigation
            document.addEventListener('keydown', (e) => {
                if (!lightbox.classList.contains('open')) return;

                if (e.key === 'Escape') closeLightbox();
                if (e.key === 'ArrowRight') nextImage();
                if (e.key === 'ArrowLeft') prevImage();
            });

            // Close lightbox when clicking outside the image
            lightbox.addEventListener('click', (e) => {
                if (e.target === lightbox) closeLightbox();
            });
        });
    </script>
</body>

</html>
