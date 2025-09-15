# Portfolio
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anbu Chezhiyan - Data Science Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Netflix Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #141414;
            color: white;
            overflow-x: hidden;
        }

        /* Navigation */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            padding: 20px 4%;
            background: linear-gradient(180deg, rgba(0,0,0,0.7) 0%, transparent 100%);
            transition: background 0.3s ease;
        }

        .navbar.scrolled {
            background: rgba(20, 20, 20, 0.9);
            backdrop-filter: blur(10px);
        }

        .nav-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #e50914;
            text-decoration: none;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-size: 0.9rem;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: #e50914;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(
                rgba(0,0,0,0.4), 
                rgba(20,20,20,0.8)
            ),
            url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1920 1080"><rect fill="%23141414"/><g opacity="0.1"><circle cx="400" cy="200" r="100" fill="%23e50914"/><circle cx="1200" cy="400" r="150" fill="%230073e6"/><circle cx="800" cy="600" r="80" fill="%2300d4aa"/></g></svg>');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            position: relative;
        }

        .hero-content {
            max-width: 800px;
            margin-left: 4%;
            z-index: 2;
        }

        .hero-badge {
            background: rgba(229, 9, 20, 0.2);
            border: 1px solid #e50914;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.8rem;
            color: #e50914;
            display: inline-block;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease 0.5s both;
        }

        .hero h1 {
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease 0.7s both;
        }

        .hero-subtitle {
            font-size: 1.8rem;
            font-weight: 300;
            color: #ccc;
            margin-bottom: 1.5rem;
            animation: fadeInUp 1s ease 0.9s both;
        }

        .hero-description {
            font-size: 1.2rem;
            line-height: 1.6;
            color: #999;
            max-width: 600px;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 1.1s both;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            animation: fadeInUp 1s ease 1.3s both;
        }

        .btn {
            padding: 12px 30px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .btn-primary {
            background: #e50914;
            color: white;
        }

        .btn-primary:hover {
            background: #f40612;
            transform: scale(1.05);
        }

        .btn-secondary {
            background: rgba(255,255,255,0.2);
            color: white;
            border: 1px solid rgba(255,255,255,0.5);
        }

        .btn-secondary:hover {
            background: rgba(255,255,255,0.3);
        }

        /* Section Styles */
        .section {
            padding: 80px 4% 60px;
            position: relative;
        }

        .section-title {
            font-size: 2.5rem;
            font-weight: 600;
            margin-bottom: 3rem;
            color: white;
        }

        /* About Section */
        .about {
            background: #1a1a1a;
        }

        .about-content {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 4rem;
            align-items: center;
        }

        .profile-card {
            background: linear-gradient(145deg, #252525, #1a1a1a);
            padding: 2rem;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            border: 1px solid #333;
        }

        .profile-avatar {
            width: 120px;
            height: 120px;
            background: linear-gradient(45deg, #e50914, #ff6b6b);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            font-weight: bold;
            margin: 0 auto 1rem;
        }

        .profile-name {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .profile-title {
            color: #e50914;
            font-size: 1rem;
            margin-bottom: 1rem;
        }

        .about-text {
            font-size: 1.1rem;
            line-height: 1.8;
            color: #ccc;
        }

        .about-text p {
            margin-bottom: 1.5rem;
        }

        /* Skills Section */
        .skills {
            background: #141414;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .skill-card {
            background: linear-gradient(145deg, #1f1f1f, #151515);
            padding: 2rem;
            border-radius: 12px;
            border: 1px solid #333;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .skill-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, #e50914, #ff6b6b);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .skill-card:hover::before {
            transform: scaleX(1);
        }

        .skill-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(229, 9, 20, 0.2);
        }

        .skill-category {
            color: #e50914;
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .skill-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .skill-tag {
            background: rgba(229, 9, 20, 0.1);
            color: #ccc;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            border: 1px solid rgba(229, 9, 20, 0.3);
            transition: all 0.3s ease;
        }

        .skill-tag:hover {
            background: rgba(229, 9, 20, 0.2);
            color: white;
        }

        /* Projects Section */
        .projects {
            background: #1a1a1a;
        }

        .projects-carousel {
            display: flex;
            gap: 2rem;
            overflow-x: auto;
            padding-bottom: 2rem;
            scroll-snap-type: x mandatory;
        }

        .projects-carousel::-webkit-scrollbar {
            height: 6px;
        }

        .projects-carousel::-webkit-scrollbar-track {
            background: #333;
            border-radius: 3px;
        }

        .projects-carousel::-webkit-scrollbar-thumb {
            background: #e50914;
            border-radius: 3px;
        }

        .project-card {
            min-width: 400px;
            background: linear-gradient(145deg, #252525, #1a1a1a);
            border-radius: 12px;
            overflow: hidden;
            scroll-snap-align: start;
            transition: all 0.3s ease;
            border: 1px solid #333;
            position: relative;
        }

        .project-card:hover {
            transform: scale(1.02);
            box-shadow: 0 20px 40px rgba(0,0,0,0.6);
        }

        .project-thumbnail {
            height: 200px;
            background: linear-gradient(45deg, #e50914, #ff6b6b, #4ecdc4);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            position: relative;
            overflow: hidden;
        }

        .project-thumbnail::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, 
                rgba(229,9,20,0.8) 0%, 
                rgba(255,107,107,0.6) 50%, 
                rgba(78,205,196,0.8) 100%);
        }

        .project-content {
            padding: 2rem;
        }

        .project-title {
            font-size: 1.4rem;
            font-weight: 600;
            margin-bottom: 1rem;
            color: white;
        }

        .project-description {
            color: #ccc;
            line-height: 1.6;
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
        }

        .project-tech {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-bottom: 1.5rem;
        }

        .tech-badge {
            background: rgba(78, 205, 196, 0.2);
            color: #4ecdc4;
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 0.8rem;
            border: 1px solid rgba(78, 205, 196, 0.3);
        }

        .project-links {
            display: flex;
            gap: 1rem;
        }

        .project-link {
            color: #e50914;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .project-link:hover {
            color: #ff6b6b;
        }

        /* Education Section */
        .education {
            background: #141414;
        }

        .education-timeline {
            position: relative;
            padding-left: 2rem;
        }

        .education-timeline::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            width: 2px;
            background: linear-gradient(to bottom, #e50914, #4ecdc4);
        }

        .education-item {
            position: relative;
            background: linear-gradient(145deg, #1f1f1f, #151515);
            padding: 2rem;
            border-radius: 12px;
            margin-bottom: 2rem;
            margin-left: 2rem;
            border: 1px solid #333;
            transition: all 0.3s ease;
        }

        .education-item::before {
            content: '';
            position: absolute;
            left: -3rem;
            top: 2rem;
            width: 12px;
            height: 12px;
            background: #e50914;
            border-radius: 50%;
            border: 3px solid #141414;
        }

        .education-item:hover {
            transform: translateX(10px);
            box-shadow: 0 10px 30px rgba(229, 9, 20, 0.2);
        }

        .education-degree {
            font-size: 1.3rem;
            font-weight: 600;
            color: white;
            margin-bottom: 0.5rem;
        }

        .education-school {
            color: #e50914;
            font-weight: 500;
            margin-bottom: 0.5rem;
        }

        .education-year {
            color: #4ecdc4;
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .education-description {
            color: #ccc;
            line-height: 1.6;
        }

        /* Contact Section */
        .contact {
            background: linear-gradient(135deg, #1a1a1a 0%, #0d1117 100%);
            padding: 100px 4% 60px;
        }

        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .contact-form {
            background: linear-gradient(145deg, #252525, #1a1a1a);
            padding: 3rem;
            border-radius: 12px;
            border: 1px solid #333;
        }

        .form-group {
            margin-bottom: 2rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: white;
            font-weight: 500;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            background: #1f1f1f;
            border: 1px solid #444;
            border-radius: 8px;
            color: white;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #e50914;
        }

        .form-group textarea {
            min-height: 120px;
            resize: vertical;
        }

        .contact-info {
            padding: 2rem 0;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 2rem;
            padding: 1.5rem;
            background: linear-gradient(145deg, #1f1f1f, #151515);
            border-radius: 12px;
            border: 1px solid #333;
            transition: all 0.3s ease;
        }

        .contact-item:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(229, 9, 20, 0.2);
        }

        .contact-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(45deg, #e50914, #ff6b6b);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
        }

        .social-link {
            width: 50px;
            height: 50px;
            background: linear-gradient(145deg, #1f1f1f, #151515);
            border: 1px solid #333;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s ease;
            font-size: 1.2rem;
        }

        .social-link:hover {
            background: linear-gradient(45deg, #e50914, #ff6b6b);
            transform: translateY(-3px);
        }

        /* Animations */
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

        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero-subtitle {
                font-size: 1.2rem;
            }

            .about-content {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .contact-content {
                grid-template-columns: 1fr;
            }

            .project-card {
                min-width: 300px;
            }

            .section {
                padding: 60px 4% 40px;
            }
        }

        /* Loading Animation */
        .loading-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #141414;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            transition: opacity 0.5s ease;
        }

        .loading-spinner {
            width: 50px;
            height: 50px;
            border: 3px solid #333;
            border-top: 3px solid #e50914;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .hidden {
            opacity: 0;
            pointer-events: none;
        }
    </style>
</head>
<body>
    <!-- Loading Screen -->
    <div class="loading-overlay" id="loading">
        <div class="loading-spinner"></div>
    </div>

    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="nav-content">
            <a href="#home" class="logo">ANBU</a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <div class="hero-badge">✨ Data Science Professional</div>
            <h1>Anbuchezhiyan N</h1>
            <div class="hero-subtitle">Data Science & AI Specialist</div>
            <div class="hero-description">
                Transforming data into impactful insights and intelligent solutions. Passionate about machine learning, deep learning, and creating data-driven solutions that make a difference.
            </div>
            <div class="hero-buttons">
                <a href="#projects" class="btn btn-primary">▶ View Projects</a>
                <a href="#contact" class="btn btn-secondary">📧 Get In Touch</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section about">
        <h2 class="section-title fade-in">About Me</h2>
        <div class="about-content fade-in">
            <div class="profile-card">
                <div class="profile-avatar">AC</div>
                <div class="profile-name">Anbuchezhiyan N</div>
                <div class="profile-title">AI & Data Science Expert</div>
                <div class="profile-stats">
                    <div style="color: #4ecdc4; margin: 0.5rem 0;">🎓 B.Tech AI & Data Science</div>
                    <div style="color: #4ecdc4;">📊 80% Academic Excellence</div>
                </div>
            </div>
            <div class="about-text">
                <p>I'm a passionate Data Science & AI professional with a B.Tech in Artificial Intelligence and Data Science from Dhanalakshmi Srinivasan College of Engineering, Coimbatore. Currently pursuing an MBA in General Management at SASTRA University, Chennai.</p>
                
                <p>My journey combines cutting-edge technical expertise with business acumen, specializing in Python, machine learning, deep learning, and data visualization. With hands-on experience from my internship at Coapps.ai, I've delivered measurable improvements in project outcomes and created innovative solutions for real-world problems.</p>
                
                <p>I'm driven by the potential to transform complex datasets into actionable insights, with a particular passion for healthcare AI applications. My cardiac disease detection project achieved a 15% accuracy improvement, demonstrating my ability to create impactful, data-driven solutions.</p>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="section skills">
        <h2 class="section-title fade-in">Technical Expertise</h2>
        <div class="skills-grid fade-in">
            <div class="skill-card">
                <div class="skill-category">
                    💻 Programming Languages
                </div>
                <div class="skill-tags">
                    <span class="skill-tag">Python</span>
                    <span class="skill-tag">SQL</span>
                    <span class="skill-tag">R</span>
                    <span class="skill-tag">Excel</span>
                </div>
            </div>
            
            <div class="skill-card">
                <div class="skill-category">
                    🧠 Data Science & AI
                </div>
                <div class="skill-tags">
                    <span class="skill-tag">Machine Learning</span>
                    <span class="skill-tag">Deep Learning</span>
                    <span class="skill-tag">Statistical Modeling</span>
                    <span class="skill-tag">Data Visualization</span>
                    <span class="skill-tag">NLP</span>
                </div>
            </div>
            
            <div class="skill-card">
                <div class="skill-category">
                    🛠️ Tools & Frameworks
                </div>
                <div class="skill-tags">
                    <span class="skill-tag">TensorFlow</span>
                    <span class="skill-tag">PyTorch</span>
                    <span class="skill-tag">NumPy</span>
                    <span class="skill-tag">Pandas</span>
                    <span class="skill-tag">Power BI</span>
                </div>
            </div>
            
            <div class="skill-card">
                <div class="skill-category">
                    ☁️ Additional Skills
                </div>
                <div class="skill-tags">
                    <span class="skill-tag">Cloud Computing</span>
                    <span class="skill-tag">Data Management</span>
                    <span class="skill-tag">Team Collaboration</span>
                    <span class="skill-tag">Analytical Thinking</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="section projects">
        <h2 class="section-title fade-in">Featured Projects</h2>
        <div class="projects-carousel fade-in">
            <div class="project-card">
                <div class="project-thumbnail">🫀</div>
                <div class="project-content">
                    <h3 class="project-title">Cardiac Disease Detection using Deep Learning</h3>
                    <p class="project-description">
                        Developed an advanced deep learning framework using CNNs and RNNs to denoise heart sounds in real-time, achieving a 15% improvement in disease detection accuracy over traditional methods. Created interactive Power BI visualizations for healthcare professionals.
                    </p>
                    <div class="project-tech">
                        <span class="tech-badge">Python</span>
                        <span class="tech-badge">TensorFlow</span>
                        <span class="tech-badge">PyTorch</span>
                        <span class="tech-badge">CNNs</span>
                        <span class="tech-badge">RNNs</span>
                        <span class="tech-badge">Power BI</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">🔗 GitHub</a>
                        <a href="#" class="project-link">🎥 Demo</a>
                    </div>
                </div>
            </div>
            
            <div class="project-card">
                <div class="project-thumbnail">📊</div>
                <div class="project-content">
                    <h3 class="project-title">Data Analytics Dashboard - Coapps.ai</h3>
                    <p class="project-description">
                        Collaborated with cross-functional teams to analyze complex datasets using Python and SQL, delivering insights that improved project outcomes by 10%. Created interactive Power BI dashboards that enhanced decision-making processes.
                    </p>
                    <div class="project-tech">
                        <span class="tech-badge">Python</span>
                        <span class="tech-badge">Pandas</span>
                        <span class="tech-badge">NumPy</span>
                        <span class="tech-badge">SQL</span>
                        <span class="tech-badge">Power BI</span>
                        <span class="tech-badge">Data Visualization</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">📋 Case Study</a>
                    </div>
                </div>
            </div>
            
            <div class="project-card">
                <div class="project-thumbnail">🤖</div>
                <div class="project-content">
                    <h3 class="project-title">AI-Powered Predictive Analytics</h3>
                    <p class="project-description">
                        Built an intelligent analytics system combining machine learning models with real-time data processing. Implemented predictive algorithms to forecast trends and optimize business processes with actionable insights.
                    </p>
                    <div class="project-tech">
                        <span class="tech-badge">Machine Learning</span>
                        <span class="tech-badge">Predictive Analytics</span>
                        <span class="tech-badge">Python</span>
                        <span class="tech-badge">Statistical Modeling</span>
                        <span class="tech-badge">Data Mining</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">🔗 GitHub</a>
                        <a href="#" class="project-link">🚀 Live Demo</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="section education">
        <h2 class="section-title fade-in">Education & Qualifications</h2>
        <div class="education-timeline fade-in">
            <div class="education-item">
                <h3 class="education-degree">Bachelor of Technology in Artificial Intelligence and Data Science</h3>
                <div class="education-school">Dhanalakshmi Srinivasan College of Engineering, Coimbatore</div>
                <div class="education-year">Graduated July 2024 • 80% Academic Excellence</div>
                <p class="education-description">
                    Comprehensive curriculum covering advanced machine learning, deep learning, statistical modeling, neural networks, and data visualization. Gained extensive hands-on experience with AI applications, algorithm development, and real-world problem-solving in data science.
                </p>
            </div>
            
            <div class="education-item">
                <h3 class="education-degree">Master of Business Administration in General Management</h3>
                <div class="education-school">SASTRA University, Chennai</div>
                <div class="education-year">Currently Pursuing (2024-2026)</div>
                <p class="education-description">
                    Developing strategic business acumen and leadership capabilities to complement technical expertise. Focus areas include data-driven business strategy, organizational management, and technology integration for business optimization.
                </p>
            </div>
            
            <div class="education-item">
                <h3 class="education-degree">Professional Development & Certifications</h3>
                <div class="education-school">Industry-Recognized Programs</div>
                <div class="education-year">Ongoing Professional Growth</div>
                <p class="education-description">
                    Continuous learning in advanced AI technologies, cloud computing platforms, and emerging data science methodologies. Active participation in professional development programs to stay current with industry trends and best practices.
                </p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <h2 class="section-title fade-in" style="text-align: center; margin-bottom: 4rem;">Let's Connect</h2>
        <div class="contact-content fade-in">
            <div class="contact-form">
                <h3 style="margin-bottom: 2rem; color: #e50914; font-size: 1.5rem;">Send a Message</h3>
                <form onsubmit="handleSubmit(event)">
                    <div class="form-group">
                        <label for="name">Your Name</label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Email Address</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    <div class="form-group">
                        <label for="subject">Subject</label>
                        <input type="text" id="subject" name="subject" required>
                    </div>
                    <div class="form-group">
                        <label for="message">Message</label>
                        <textarea id="message" name="message" placeholder="Tell me about your project or opportunity..." required></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Send Message 🚀</button>
                </form>
            </div>
            
            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-icon">📧</div>
                    <div>
                        <h3>Email</h3>
                        <p style="color: #ccc;">anbuvetri2003@gmail.com</p>
                    </div>
                </div>
                
                <div class="contact-item">
                    <div class="contact-icon">📱</div>
                    <div>
                        <h3>Phone</h3>
                        <p style="color: #ccc;">+91 9952237812</p>
                    </div>
                </div>
                
                <div class="contact-item">
                    <div class="contact-icon">📍</div>
                    <div>
                        <h3>Location</h3>
                        <p style="color: #ccc;">Chennai, Tamil Nadu, India</p>
                    </div>
                </div>
                
                <div class="contact-item">
                    <div class="contact-icon">💼</div>
                    <div>
                        <h3>Available for</h3>
                        <p style="color: #ccc;">Data Science Roles, AI Projects, Consultations</p>
                    </div>
                </div>
                
                <div class="social-links">
                    <a href="https://linkedin.com/in/anbuchezhiyan-n" class="social-link" target="_blank" title="LinkedIn">💼</a>
                    <a href="#" class="social-link" target="_blank" title="GitHub">🐙</a>
                    <a href="mailto:anbuvetri2003@gmail.com" class="social-link" title="Email">📧</a>
                    <a href="tel:+919952237812" class="social-link" title="Phone">📱</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer style="background: #0d1117; padding: 2rem 4%; text-align: center; border-top: 1px solid #333;">
        <p style="color: #666; margin-bottom: 1rem;">&copy; 2024 Anbuchezhiyan N. All rights reserved.</p>
        <p style="color: #4ecdc4; font-size: 0.9rem;">Built with ❤️ for Data Science Excellence</p>
    </footer>

    <script>
        // Loading screen
        window.addEventListener('load', function() {
            setTimeout(() => {
                document.getElementById('loading').classList.add('hidden');
            }, 1500);
        });

        // Navbar scroll effect
        window.addEventListener('scroll', function() {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 100) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Smooth scrolling for navigation links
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

        // Intersection Observer for animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        // Observe all fade-in elements
        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Form submission
        function handleSubmit(event) {
            event.preventDefault();
            
            // Create a loading effect
            const submitBtn = event.target.querySelector('button[type="submit"]');
            const originalText = submitBtn.innerHTML;
            submitBtn.innerHTML = 'Sending... ⏳';
            submitBtn.disabled = true;
            
            // Simulate form submission
            setTimeout(() => {
                alert('Thank you for your message! I\'ll get back to you within 24 hours. 🚀');
                event.target.reset();
                submitBtn.innerHTML = originalText;
                submitBtn.disabled = false;
            }, 2000);
        }

        // Add hover effects to cards
        document.querySelectorAll('.skill-card, .project-card, .education-item, .contact-item').forEach(card => {
            card.addEventListener('mouseenter', function() {
                this.style.transform = this.classList.contains('education-item') ? 'translateX(10px)' : 'translateY(-5px)';
            });
            
            card.addEventListener('mouseleave', function() {
                this.style.transform = this.classList.contains('education-item') ? 'translateX(0)' : 'translateY(0)';
            });
        });

        // Add typing effect to hero subtitle
        function typeWriter(element, text, speed = 100) {
            let i = 0;
            element.innerHTML = '';

            function type() {
                if (i < text.length) {
                    element.innerHTML += text.charAt(i);
                    i++;
                    setTimeout(type, speed);
                }
            }

            setTimeout(type, 2000); // Start after hero animation
        }

        // Initialize typing effect
        document.addEventListener('DOMContentLoaded', function() {
            const heroSubtitle = document.querySelector('.hero-subtitle');
            if (heroSubtitle) {
                const originalText = heroSubtitle.textContent;
                typeWriter(heroSubtitle, originalText, 80);
            }
        });

        // Add particle effect to hero background (optional enhancement)
        function createParticles() {
            const hero = document.querySelector('.hero');
            const particleCount = 50;

            for (let i = 0; i < particleCount; i++) {
                const particle = document.createElement('div');
                particle.style.cssText = `
                    position: absolute;
                    width: 2px;
                    height: 2px;
                    background: rgba(229, 9, 20, 0.3);
                    border-radius: 50%;
                    pointer-events: none;
                    left: ${Math.random() * 100}%;
                    top: ${Math.random() * 100}%;
                    animation: float ${3 + Math.random() * 4}s ease-in-out infinite;
                    animation-delay: ${Math.random() * 2}s;
                `;
                hero.appendChild(particle);
            }
        }

        // Add floating animation CSS
        const style = document.createElement('style');
        style.textContent = `
            @keyframes float {
                0%, 100% { transform: translateY(0px) rotate(0deg); opacity: 0.3; }
                50% { transform: translateY(-20px) rotate(180deg); opacity: 1; }
            }
        `;
        document.head.appendChild(style);

        // Initialize particles
        setTimeout(createParticles, 2000);

        // Add download resume functionality
        function downloadResume() {
            // This would link to actual resume file in production
            const link = document.createElement('a');
            link.href = '#'; // Replace with actual resume file path
            link.download = 'Anbuchezhiyan_N_Resume.pdf';
            link.click();

            // Show feedback
            alert('Resume download initiated! 📄');
        }

        // Add keyboard navigation
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') {
                // Close any modals or return to top
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        });

        // Performance optimization: Lazy load images
        if ('IntersectionObserver' in window) {
            const imageObserver = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const img = entry.target;
                        img.src = img.dataset.src;
                        img.classList.remove('lazy');
                        imageObserver.unobserve(img);
                    }
                });
            });

            document.querySelectorAll('img[data-src]').forEach(img => {
                imageObserver.observe(img);
            });
        }

        // Add console easter egg
        console.log(`
        🎬 Welcome to Anbu's Netflix-Style Portfolio!

        Built with:
        💻 HTML5, CSS3, JavaScript
        🎨 Netflix UI Design Principles
        ⚡ Smooth Animations & Interactions
        📱 Fully Responsive Design

        Interested in collaborating? Let's connect!
        📧 anbuvetri2003@gmail.com
        `);
    </script>
</body>
</html>
