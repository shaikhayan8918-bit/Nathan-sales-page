# Nathan-sales-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>From Broke Photographer to Six-Figure Business Owner</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            overflow-x: hidden;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #ffffff;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 100%);
            scroll-behavior: smooth;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 50%, #2a1a2a 100%);
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><defs><pattern id="grain" width="100" height="100" patternUnits="userSpaceOnUse"><circle cx="25" cy="25" r="0.5" fill="%23ffffff" opacity="0.1"/><circle cx="75" cy="75" r="0.3" fill="%23ffffff" opacity="0.05"/><circle cx="50" cy="10" r="0.4" fill="%23ffffff" opacity="0.08"/></pattern></defs><rect width="100" height="100" fill="url(%23grain)"/></svg>');
            opacity: 0.3;
            animation: float 20s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(1deg); }
        }

        .hero-content {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
            text-align: center;
            position: relative;
            z-index: 2;
        }

        .preheader {
            font-size: 1rem;
            color: #ff6b6b;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 1rem;
            opacity: 0;
            animation: slideUp 1s ease-out 0.5s forwards;
        }

        @keyframes slideUp {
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
            font-size: clamp(2.5rem, 6vw, 4.5rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, #ffffff 0%, #ff6b6b 50%, #ffd93d 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            opacity: 0;
            animation: slideUp 1s ease-out 0.7s forwards;
        }

        .hero .subheader {
            font-size: clamp(1.2rem, 3vw, 1.8rem);
            color: #cccccc;
            margin-bottom: 2rem;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            opacity: 0;
            animation: slideUp 1s ease-out 0.9s forwards;
        }

        .vsl-container {
            margin: 3rem auto;
            max-width: 600px;
            position: relative;
            opacity: 0;
            animation: slideUp 1s ease-out 1.1s forwards;
        }

        .vsl-thumbnail {
            width: 100%;
            height: 350px;
            background: linear-gradient(135deg, #2a2a2a 0%, #3a3a3a 100%);
            border-radius: 20px;
            position: relative;
            cursor: pointer;
            overflow: hidden;
            border: 2px solid #ff6b6b;
            transition: all 0.3s ease;
        }

        .vsl-thumbnail:hover {
            transform: scale(1.02);
            box-shadow: 0 20px 40px rgba(255, 107, 107, 0.3);
        }

        .play-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #ff6b6b 0%, #ff8e8e 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.4);
        }

        .play-button:hover {
            transform: translate(-50%, -50%) scale(1.1);
        }

        .play-button::after {
            content: '';
            width: 0;
            height: 0;
            border-left: 20px solid #ffffff;
            border-top: 12px solid transparent;
            border-bottom: 12px solid transparent;
            margin-left: 3px;
        }

        .cta-primary {
            display: inline-block;
            padding: 1.5rem 3rem;
            background: linear-gradient(135deg, #ff6b6b 0%, #ff8e8e 100%);
            color: #ffffff;
            text-decoration: none;
            font-size: 1.3rem;
            font-weight: bold;
            border-radius: 50px;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.4);
            opacity: 0;
            animation: slideUp 1s ease-out 1.3s forwards;
        }

        .cta-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 107, 107, 0.6);
        }

        /* Section Styles */
        .section {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section h2 {
            font-size: clamp(2rem, 5vw, 3.5rem);
            font-weight: 900;
            margin-bottom: 2rem;
            text-align: center;
            background: linear-gradient(135deg, #ffffff 0%, #ff6b6b 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .section p {
            font-size: 1.2rem;
            line-height: 1.8;
            margin-bottom: 1.5rem;
            color: #cccccc;
        }

        /* Problem Section */
        .problem {
            background: linear-gradient(135deg, #1a1a1a 0%, #2a1a1a 100%);
            position: relative;
        }

        .problem-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .problem-card {
            background: rgba(255, 255, 255, 0.05);
            padding: 2rem;
            border-radius: 15px;
            border: 1px solid rgba(255, 107, 107, 0.2);
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
        }

        .problem-card:hover {
            transform: translateY(-5px);
            border-color: rgba(255, 107, 107, 0.5);
        }

        /* Origin Story */
        .origin {
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2a 100%);
        }

        /* Solution Section */
        .solution {
            background: linear-gradient(135deg, #1a1a1a 0%, #2a2a1a 100%);
        }

        .feature-list {
            list-style: none;
            margin: 2rem 0;
        }

        .feature-list li {
            padding: 1rem 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 1.1rem;
            position: relative;
            padding-left: 2rem;
        }

        .feature-list li::before {
            content: '✨';
            position: absolute;
            left: 0;
            top: 1rem;
        }

        /* Product Section */
        .product {
            background: linear-gradient(135deg, #0a0a0a 0%, #2a1a1a 100%);
        }

        .product-features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin: 3rem 0;
        }

        .feature-card {
            background: rgba(255, 255, 255, 0.05);
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            border: 1px solid rgba(255, 107, 107, 0.2);
            transition: all 0.3s ease;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            border-color: rgba(255, 107, 107, 0.5);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        /* Offer Section */
        .offer {
            background: linear-gradient(135deg, #1a1a1a 0%, #2a1a2a 100%);
            text-align: center;
        }

        .price-box {
            background: linear-gradient(135deg, #ff6b6b 0%, #ff8e8e 100%);
            padding: 3rem;
            border-radius: 20px;
            margin: 2rem auto;
            max-width: 500px;
            color: #ffffff;
        }

        .price {
            font-size: 3rem;
            font-weight: 900;
            margin-bottom: 1rem;
        }

        .payment-options {
            font-size: 1.1rem;
            margin-bottom: 2rem;
        }

        /* FAQ Section */
        .faq {
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 100%);
        }

        .faq-item {
            background: rgba(255, 255, 255, 0.05);
            margin: 1rem 0;
            border-radius: 10px;
            overflow: hidden;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .faq-question {
            padding: 1.5rem;
            font-weight: bold;
            cursor: pointer;
            background: rgba(255, 107, 107, 0.1);
        }

        .faq-answer {
            padding: 1.5rem;
            display: none;
        }

        /* Responsive Design */
        @media (max-width: 1024px) {
            .section {
                padding: 3rem 1.5rem;
            }
        }

        @media (max-width: 768px) {
            .hero-content {
                padding: 1rem;
            }
            
            .section {
                padding: 2rem 1rem;
            }
            
            .vsl-thumbnail {
                height: 250px;
            }
            
            .play-button {
                width: 60px;
                height: 60px;
            }
            
            .cta-primary {
                padding: 1rem 2rem;
                font-size: 1.1rem;
            }
        }

        /* Scroll Animations */
        .animate-on-scroll {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease;
        }

        .animate-on-scroll.animated {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <div class="preheader">For Wedding & Portrait Photographers</div>
            <h1>Build Your Six-Figure Photography Business in 90 Days Without Getting Ghosted by Another Inquiry</h1>
            <div class="subheader">Finally stop undercharging, start booking dream clients consistently, and build the sustainable business you deserve</div>
            
            <div class="vsl-container">
                <div class="vsl-thumbnail" onclick="playVideo()">
                    <div class="play-button"></div>
                </div>
            </div>
            
            <a href="#offer" class="cta-primary">Join The Waitlist Now</a>
        </div>
    </section>

    <!-- Problem Section -->
    <section class="section problem">
        <div class="animate-on-scroll">
            <h2>Your Inbox Is Silent... Again</h2>
            <p>You refresh your email for the fifth time today.</p>
            <p>Nothing.</p>
            <p>Meanwhile, other photographers in your area are booking $5,000+ weddings like it's nothing while you're stuck fighting for $1,500 gigs...</p>
            
            <div class="problem-grid">
                <div class="problem-card">
                    <h3>🦗 Empty Inbox Syndrome</h3>
                    <p>Your last inquiry was three weeks ago. Before that? A month. You're starting to wonder if your business is slowly dying.</p>
                </div>
                <div class="problem-card">
                    <h3>👻 The Ghost Treatment</h3>
                    <p>When inquiries do come in, they vanish after seeing your prices. You're left wondering what you did wrong... again.</p>
                </div>
                <div class="problem-card">
                    <h3>💸 The Race to the Bottom</h3>
                    <p>You're copying other photographers' prices, afraid to charge more. But those "low" prices are keeping you broke and burned out.</p>
                </div>
            </div>
            
            <p>You got into photography because you love creating art...</p>
            <p>But now you're trapped in survival mode, watching your passion slowly suffocate under financial stress.</p>
        </div>
    </section>

    <!-- Origin Story -->
    <section class="section origin">
        <div class="animate-on-scroll">
            <h2>I Was Drowning in $800 Wedding Gigs</h2>
            <p>Three years ago, I was you.</p>
            <p>Shooting weddings for $800... driving two hours each way... coming home exhausted with barely enough to cover gas.</p>
            <p>My wife and I had just gotten married, and I saw a future for our family that required more than scraping by.</p>
            <p>I tried everything the "gurus" recommended:</p>
            
            <ul class="feature-list">
                <li>Posted daily on social media (got likes, no bookings)</li>
                <li>Lowered my prices even more (attracted even worse clients)</li>
                <li>Copied successful photographers (got the same mediocre results as everyone else)</li>
                <li>Worked weekends at a day job (burned out completely)</li>
            </ul>
            
            <p>That's when I realized something crucial...</p>
            <p>The problem wasn't my photography. The problem was that I was running my business like a hobby instead of a business.</p>
            <p>I needed a complete system. Not just for taking pretty pictures, but for attracting the right clients, pricing confidently, and closing deals without feeling desperate.</p>
        </div>
    </section>

    <!-- Solution -->
    <section class="section solution">
        <div class="animate-on-scroll">
            <h2>The Business Framework That Changes Everything</h2>
            <p>What I built wasn't just another course...</p>
            <p>It was a complete business transformation system that takes photographers from survival mode to six-figure success.</p>
            
            <p>Here's what makes it different:</p>
            
            <ul class="feature-list">
                <li><strong>Week 1-4: Foundation Reset</strong> → Stop the pricing confusion and build an unshakeable business foundation that attracts premium clients</li>
                <li><strong>Week 5-8: Client Magnet System</strong> → Create a marketing machine that brings qualified leads to YOU instead of you chasing them</li>
                <li><strong>Week 9-12: Conversion Mastery</strong> → Master the sales conversations that turn inquiries into $3,000+ bookings consistently</li>
            </ul>
            
            <p>The results speak for themselves...</p>
            <p>Students regularly go from $1,200 weddings to $4,500+ within 90 days.</p>
            <p>Some quit their day jobs after their first five-figure month.</p>
            <p>Others finally book those destination weddings they've been dreaming about.</p>
        </div>
    </section>

    <!-- Product Introduction -->
    <section class="section product">
        <div class="animate-on-scroll">
            <h2>Introducing: The Photography Business Launch System</h2>
            <p>This isn't another generic course that leaves you hanging...</p>
            <p>It's a complete business transformation program with everything you need to build a six-figure photography business.</p>
            
            <div class="product-features">
                <div class="feature-card">
                    <div class="feature-icon">📹</div>
                    <h3>Weekly Video Trainings</h3>
                    <p>3 months of structured content (60-90 minutes/week) that builds your business step by step</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">📋</div>
                    <h3>Action-Driven Assignments</h3>
                    <p>Weekly tasks that force you to implement (not just consume) so you see real results</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🎯</div>
                    <h3>Live Group Coaching</h3>
                    <p>Bi-monthly calls where you get personal feedback and answers to your specific situation</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🛠️</div>
                    <h3>Proven Tools & Scripts</h3>
                    <p>The exact pricing calculator and sales scripts I use to close $4,000+ weddings</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">👥</div>
                    <h3>Private Community</h3>
                    <p>Connect with other serious photographers who are building real businesses (not just taking pretty pictures)</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">📦</div>
                    <h3>Surprise Swag Box</h3>
                    <p>Physical goodies mailed to your door because building a business should be fun</p>
                </div>
            </div>
            
            <p>Plus, you get full access for an entire year...</p>
            <p>So you can revisit any training, attend multiple cohorts, and keep growing your business long after the initial 90 days.</p>
        </div>
    </section>

    <!-- Offer Structure -->
    <section class="section offer" id="offer">
        <div class="animate-on-scroll">
            <h2>Your Investment in Your Future</h2>
            <p>Let me be straight with you...</p>
            <p>This program has been responsible for over $2.3 million in additional revenue for our students.</p>
            <p>The average student increases their wedding prices by $2,200 within 90 days.</p>
            <p>If you book just ONE additional wedding at your new higher prices, this program pays for itself.</p>
            
            <div class="price-box">
                <div class="price">$3,300</div>
                <div class="payment-options">
                    One-time payment<br>
                    OR<br>
                    3 payments of $1,150
                </div>
                <p><strong>100% Money-Back Guarantee:</strong> If you complete the program and don't see a significant increase in your bookings and prices within 6 months, I'll refund every penny.</p>
            </div>
            
            <p><strong>WARNING:</strong> This program opens enrollment only 3 times per year.</p>
            <p>The next cohort starts in August 2025, and we're already over half sold out.</p>
            <p>When we're full, you'll have to wait until the next enrollment period.</p>
            
            <a href="#waitlist" class="cta-primary">Secure Your Spot Now</a>
        </div>
    </section>

    <!-- FAQ Section -->
    <section class="section faq">
        <div class="animate-on-scroll">
            <h2>Questions You're Probably Asking</h2>
            
            <div class="faq-item">
                <div class="faq-question" onclick="toggleFaq(this)">What if I'm just starting out?</div>
                <div class="faq-answer">Perfect. It's easier to build the right foundation from the beginning than to fix bad habits later. Many of our most successful students were complete beginners.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question" onclick="toggleFaq(this)">What if I don't have time for 90 days of content?</div>
                <div class="faq-answer">The program is designed for busy people. We're talking 1.5 hours per week of video content plus assignments. That's less than most people spend on Netflix. Plus, you have a full year of access.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question" onclick="toggleFaq(this)">Will this work outside the USA?</div>
                <div class="faq-answer">Absolutely. We have successful students in Canada, Australia, Europe, and beyond. The business principles are universal.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question" onclick="toggleFaq(this)">What if I'm not tech-savvy?</div>
                <div class="faq-answer">The platform is mobile-friendly and simple to use. If you can use Facebook, you can access this program. Plus, our community will help you with any technical questions.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question" onclick="toggleFaq(this)">What if I'm already charging decent prices?</div>
                <div class="faq-answer">Then you're ready to charge premium prices. Our students who were already at $2,000 per wedding regularly jump to $4,000-6,000+ using these systems.</div>
            </div>
            
            <a href="#final-cta" class="cta-primary" style="margin-top: 2rem;">Stop Waiting. Start Building.</a>
        </div>
    </section>

    <script>
        // Play Video Function
        function playVideo() {
            alert('Video would play here - replace with actual video embed');
        }

        // FAQ Toggle Function
        function toggleFaq(element) {
            const answer = element.nextElementSibling;
            if (answer.style.display === 'block') {
                answer.style.display = 'none';
            } else {
                answer.style.display = 'block';
            }
        }

        // Scroll Animation Observer
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('animated');
                }
            });
        }, observerOptions);

        // Observe all animate-on-scroll elements
        document.addEventListener('DOMContentLoaded', () => {
            const animateElements = document.querySelectorAll('.animate-on-scroll');
            animateElements.forEach(el => observer.observe(el));
        });

        // Smooth scrolling for anchor links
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
    </script>
</body>
</html>
