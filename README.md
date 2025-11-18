<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Join the free 7-Day Frequency Shift Challenge and learn how to manifest using sound frequencies and neuroscience. 1,200+ students transformed.">
    <title>Free 7-Day Frequency Shift Challenge | Transform Your Reality</title>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Header */
        header {
            text-align: center;
            padding: 40px 20px 20px;
        }

        .logo {
            font-size: 28px;
            font-weight: 700;
            color: white;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 10px;
        }

        .tagline {
            color: rgba(255, 255, 255, 0.9);
            font-size: 16px;
            font-weight: 300;
        }

        /* Hero Section */
        .hero {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
            margin-top: 30px;
        }

        .hero-content {
            padding: 60px 40px;
            text-align: center;
        }

        .hero h1 {
            font-size: 48px;
            font-weight: 800;
            color: #1a1a1a;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .hero h1 .highlight {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero .subheadline {
            font-size: 22px;
            color: #555;
            margin-bottom: 30px;
            font-weight: 400;
            line-height: 1.5;
        }

        .hero .subheadline strong {
            color: #667eea;
            font-weight: 600;
        }

        /* Stats Bar */
        .stats {
            display: flex;
            justify-content: center;
            gap: 50px;
            margin: 40px 0;
            flex-wrap: wrap;
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 42px;
            font-weight: 800;
            color: #667eea;
            display: block;
        }

        .stat-label {
            font-size: 14px;
            color: #666;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Form Section */
        .form-container {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 50px 40px;
            text-align: center;
        }

        .form-container h2 {
            color: white;
            font-size: 32px;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .form-container p {
            color: rgba(255, 255, 255, 0.95);
            font-size: 18px;
            margin-bottom: 30px;
        }

        .signup-form {
            max-width: 500px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .signup-form input {
            width: 100%;
            padding: 18px 20px;
            font-size: 16px;
            border: none;
            border-radius: 10px;
            background: white;
            transition: all 0.3s;
        }

        .signup-form input:focus {
            outline: none;
            box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.3);
        }

        .signup-form input::placeholder {
            color: #999;
        }

        .cta-button {
            width: 100%;
            padding: 20px;
            font-size: 20px;
            font-weight: 700;
            color: #764ba2;
            background: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 10px;
        }

        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }

        .cta-button:active {
            transform: translateY(0);
        }

        .guarantee {
            color: rgba(255, 255, 255, 0.9);
            font-size: 14px;
            margin-top: 15px;
        }

        /* Benefits Section */
        .benefits {
            padding: 60px 40px;
            background: white;
        }

        .benefits h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 50px;
            color: #1a1a1a;
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 50px;
        }

        .benefit-card {
            padding: 30px;
            background: #f8f9fa;
            border-radius: 15px;
            transition: all 0.3s;
        }

        .benefit-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }

        .benefit-icon {
            font-size: 48px;
            margin-bottom: 15px;
        }

        .benefit-card h3 {
            font-size: 22px;
            margin-bottom: 10px;
            color: #667eea;
        }

        .benefit-card p {
            color: #666;
            line-height: 1.6;
        }

        /* Timeline Section */
        .timeline {
            padding: 60px 40px;
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
        }

        .timeline h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 50px;
            color: #1a1a1a;
        }

        .timeline-items {
            max-width: 800px;
            margin: 0 auto;
        }

        .timeline-item {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .day-number {
            flex-shrink: 0;
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            font-weight: 700;
        }

        .day-content h3 {
            color: #667eea;
            margin-bottom: 5px;
            font-size: 20px;
        }

        .day-content p {
            color: #666;
            font-size: 15px;
        }

        /* Testimonials */
        .testimonials {
            padding: 60px 40px;
            background: white;
        }

        .testimonials h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 50px;
            color: #1a1a1a;
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .testimonial-card {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 15px;
            border-left: 4px solid #667eea;
        }

        .testimonial-text {
            color: #333;
            font-style: italic;
            margin-bottom: 15px;
            line-height: 1.7;
        }

        .testimonial-author {
            font-weight: 600;
            color: #667eea;
        }

        /* FAQ Section */
        .faq {
            padding: 60px 40px;
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
        }

        .faq h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 50px;
            color: #1a1a1a;
        }

        .faq-container {
            max-width: 800px;
            margin: 0 auto;
        }

        .faq-item {
            background: white;
            padding: 25px;
            margin-bottom: 15px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .faq-item:hover {
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .faq-question {
            font-weight: 600;
            color: #667eea;
            font-size: 18px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .faq-answer {
            color: #666;
            margin-top: 15px;
            line-height: 1.7;
            display: none;
        }

        .faq-item.active .faq-answer {
            display: block;
        }

        .faq-toggle {
            font-size: 24px;
            color: #667eea;
        }

        /* Final CTA */
        .final-cta {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 80px 40px;
            text-align: center;
            color: white;
        }

        .final-cta h2 {
            font-size: 42px;
            margin-bottom: 20px;
            font-weight: 800;
        }

        .final-cta p {
            font-size: 20px;
            margin-bottom: 40px;
            opacity: 0.95;
        }

        .final-cta .cta-button {
            max-width: 400px;
            margin: 0 auto;
        }

        /* Footer */
        footer {
            background: #1a1a1a;
            color: white;
            text-align: center;
            padding: 40px 20px;
        }

        .social-links {
            margin-bottom: 20px;
        }

        .social-links a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-size: 18px;
            transition: color 0.3s;
        }

        .social-links a:hover {
            color: #667eea;
        }

        footer p {
            color: rgba(255, 255, 255, 0.7);
            font-size: 14px;
        }

        /* Success Message */
        .success-message {
            display: none;
            background: #10b981;
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            margin-top: 20px;
            font-weight: 600;
        }

        .success-message.show {
            display: block;
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 32px;
            }

            .hero .subheadline {
                font-size: 18px;
            }

            .stats {
                gap: 30px;
            }

            .stat-number {
                font-size: 32px;
            }

            .form-container h2 {
                font-size: 26px;
            }

            .benefits h2,
            .timeline h2,
            .testimonials h2,
            .faq h2 {
                font-size: 28px;
            }

            .final-cta h2 {
                font-size: 32px;
            }

            .final-cta p {
                font-size: 18px;
            }

            .hero-content,
            .form-container,
            .benefits,
            .timeline,
            .testimonials,
            .faq,
            .final-cta {
                padding: 40px 20px;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">Frequency Shift Method</div>
        <div class="tagline">Transform Your Reality Through Sound & Consciousness</div>
    </header>

    <div class="container">
        <div class="hero">
            <div class="hero-content">
                <h1>Join The Free <span class="highlight">7-Day Frequency Shift Challenge</span></h1>
                <p class="subheadline">
                    Discover why manifestation hasn't worked for you (yet) and learn the <strong>science-backed method</strong> that's helped 1,200+ people transform their reality in just 15 minutes per day.
                </p>

                <div class="stats">
                    <div class="stat-item">
                        <span class="stat-number">1,200+</span>
                        <span class="stat-label">Students Transformed</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-number">100%</span>
                        <span class="stat-label">Free Challenge</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-number">7 Days</span>
                        <span class="stat-label">To Shift Everything</span>
                    </div>
                </div>
            </div>

            <div class="form-container">
                <h2>Save Your Free Spot Now</h2>
                <p>Join the next challenge starting soon. Limited to 500 participants.</p>
                
                <form class="signup-form" id="signupForm">
                    <div class="form-group">
                        <input type="text" id="firstName" name="firstName" placeholder="First Name" required>
                    </div>
                    <div class="form-group">
                        <input type="email" id="email" name="email" placeholder="Email Address" required>
                    </div>
                    <button type="submit" class="cta-button">Yes! Save My Spot (Free)</button>
                </form>

                <div id="successMessage" class="success-message">
                    🎉 Success! Check your email for Day 1 of the challenge.
                </div>

                <p class="guarantee">🔒 Your information is 100% secure. No spam, ever.</p>
            </div>
        </div>

        <!-- Benefits Section -->
        <div class="benefits">
            <h2>What You'll Learn In The 7-Day Challenge</h2>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <div class="benefit-icon">🧠</div>
                    <h3>The Science Behind It</h3>
                    <p>Understand the neuroscience and quantum physics that make frequency shifting work—no woo-woo, just proven methods.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🚫</div>
                    <h3>Your 3 Hidden Blocks</h3>
                    <p>Discover the subconscious patterns sabotaging your manifestations and how to clear them permanently.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🎵</div>
                    <h3>Sound Healing Integration</h3>
                    <p>Learn how to use specific frequencies (432 Hz, 528 Hz, 963 Hz) to reprogram your subconscious mind.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">⚡</div>
                    <h3>15-Minute Daily Practice</h3>
                    <p>Get the exact morning routine that shifts your frequency before the world gets to you—simple, fast, effective.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🎯</div>
                    <h3>Manifestation From Alignment</h3>
                    <p>Stop forcing and start flowing. Learn how to take inspired action that actually works.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">📋</div>
                    <h3>Your 30-Day Blueprint</h3>
                    <p>Leave with a custom roadmap for the next 30 days—exactly what to do, when to do it, how to track progress.</p>
                </div>
            </div>
        </div>

        <!-- Timeline Section -->
        <div class="timeline">
            <h2>Your 7-Day Journey</h2>
            <div class="timeline-items">
                <div class="timeline-item">
                    <div class="day-number">1</div>
                    <div class="day-content">
                        <h3>The Frequency Foundation</h3>
                        <p>Why manifestation hasn't worked for you and what frequency actually means (hint: it's not what you think).</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="day-number">2</div>
                    <div class="day-content">
                        <h3>Identifying Your Current Frequency</h3>
                        <p>Brutal honesty time—discover what frequency you're actually operating at and why it matters.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="day-number">3</div>
                    <div class="day-content">
                        <h3>The 3 Hidden Blocks</h3>
                        <p>Uncover the subconscious patterns stopping your manifestations and learn exactly how to clear them.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="day-number">4</div>
                    <div class="day-content">
                        <h3>Sound Healing Integration</h3>
                        <p>Experience specific frequencies that reprogram your mind—you'll receive 5 healing frequency tracks.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="day-number">5</div>
                    <div class="day-content">
                        <h3>Rapid Frequency Shifting</h3>
                        <p>Master the 15-minute daily practice that changes everything—this is what you'll use forever.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="day-number">6</div>
                    <div class="day-content">
                        <h3>Manifestation From Alignment</h3>
                        <p>Learn how to take inspired action (not forced action) and manifest from flow state.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="day-number">7</div>
                    <div class="day-content">
                        <h3>Your 30-Day Frequency Blueprint</h3>
                        <p>Get your custom roadmap plus live Q&A where I answer your specific questions.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Testimonials -->
        <div class="testimonials">
            <h2>What Students Are Saying</h2>
            <div class="testimonial-grid">
                <div class="testimonial-card">
                    <p class="testimonial-text">"I've been into manifestation for 5 years and nothing worked consistently. This challenge finally showed me WHY. The frequency concept changed everything. I manifested $4,200 in unexpected income within 2 weeks."</p>
                    <p class="testimonial-author">— Sarah M., Life Coach</p>
                </div>
                <div class="testimonial-card">
                    <p class="testimonial-text">"I was skeptical about the 'woo-woo' stuff, but Steve backs everything with science. The neuroscience explanations sold me. I'm sleeping better, thinking clearer, and opportunities are showing up everywhere."</p>
                    <p class="testimonial-author">— Marcus T., Software Engineer</p>
                </div>
                <div class="testimonial-card">
                    <p class="testimonial-text">"The 15-minute daily practice is a game-changer. I used to think I needed hours of meditation. This is simple, fast, and actually works. My anxiety dropped by 80% in the first week."</p>
                    <p class="testimonial-author">— Jennifer K., Entrepreneur</p>
                </div>
            </div>
        </div>

        <!-- FAQ Section -->
        <div class="faq">
            <h2>Frequently Asked Questions</h2>
            <div class="faq-container">
                <div class="faq-item" onclick="toggleFAQ(this)">
                    <div class="faq-question">
                        Is this really free?
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Yes, 100% free. No credit card required. I created this challenge to help as many people as possible discover the Frequency Shift Method. At the end, I'll offer my paid programs, but there's zero obligation.
                    </div>
                </div>
                <div class="faq-item" onclick="toggleFAQ(this)">
                    <div class="faq-question">
                        How much time does this take?
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Each daily lesson takes 10-15 minutes to read. The practices take 15 minutes per day. Total commitment: 30 minutes daily for 7 days. That's it.
                    </div>
                </div>
                <div class="faq-item" onclick="toggleFAQ(this)">
                    <div class="faq-question">
                        What if I miss a day?
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        No problem. All lessons are delivered via email and you have lifetime access. Go at your own pace. The challenge is structured for 7 days, but you can complete it on your schedule.
                    </div>
                </div>
                <div class="faq-item" onclick="toggleFAQ(this)">
                    <div class="faq-question">
                        Do I need any special equipment?
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Nope. Just headphones (for the frequency audio tracks) and a journal. That's it. Everything else is provided digitally.
                    </div>
                </div>
                <div class="faq-item" onclick="toggleFAQ(this)">
                    <div class="faq-question">
                        Is this science-based or spiritual?
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        Both. I combine neuroscience, quantum physics, and ancient wisdom traditions. If you're skeptical of "woo-woo" stuff, you'll appreciate the scientific backing. If you're spiritual, you'll love the depth.
                    </div>
                </div>
                <div class="faq-item" onclick="toggleFAQ(this)">
                    <div class="faq-question">
                        What happens after the 7 days?
                        <span class="faq-toggle">+</span>
                    </div>
                    <div class="faq-answer">
                        You'll have the complete foundation to continue on your own. I'll also offer my paid programs (6-week course, certification, etc.) if you want to go deeper. But there's no obligation—the free challenge is complete on its own.
                    </div>
                </div>
            </div>
        </div>

        <!-- Final CTA -->
        <div class="final-cta">
            <h2>Ready to Shift Your Frequency?</h2>
            <p>Join 1,200+ people who've transformed their reality in just 7 days.</p>
            <a href="#signupForm"><button class="cta-button" onclick="scrollToForm()">Join The Free Challenge Now</button></a>
        </div>
    </div>

    <footer>
        <div class="social-links">
            <a href="https://instagram.com/frequencyshiftmethod" target="_blank">Instagram</a>
            <a href="https://facebook.com/frequencyshiftmethod" target="_blank">Facebook</a>
            <a href="https://youtube.com/@frequencyshiftmethod" target="_blank">YouTube</a>
            <a href="mailto:steve@frequencyshiftmethod.com">Email</a>
        </div>
        <p>&copy; 2025 Frequency Shift Method | Steve Sloan | All Rights Reserved</p>
        <p style="margin-top: 10px;">Orlando, Florida</p>
    </footer>

    <script>
        // Form submission handler
        document.getElementById('signupForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const firstName = document.getElementById('firstName').value;
            const email = document.getElementById('email').value;
            
            // Show success message
            document.getElementById('successMessage').classList.add('show');
            
            // Hide form
            this.style.display = 'none';
            
            // Here you'll integrate with your email service (instructions below)
            console.log('New signup:', { firstName, email });
            
            // For now, we'll just show success. You'll add email service integration later.
        });

        // FAQ toggle
        function toggleFAQ(element) {
            element.classList.toggle('active');
            const toggle = element.querySelector('.faq-toggle');
            toggle.textContent = element.classList.contains('active') ? '−' : '+';
        }

        // Smooth scroll to form
        function scrollToForm() {
            document.getElementById('signupForm').scrollIntoView({ behavior: 'smooth' });
        }
    </script>
</body>
</html>
