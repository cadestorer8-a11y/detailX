<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Detail X - Premium Detailers</title>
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
            background: #000;
        }

        .hero {
            background: linear-gradient(135deg, #1a1a1a 0%, #000000 100%);
            color: white;
            padding: 60px 20px 100px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 50% 50%, rgba(220, 20, 60, 0.1) 0%, transparent 50%);
        }

        .logo {
            max-width: 400px;
            width: 100%;
            height: auto;
            margin: 0 auto 40px;
            position: relative;
            animation: fadeIn 1s ease;
        }

        .hero-content {
            position: relative;
            max-width: 900px;
            margin: 0 auto;
        }

        h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            animation: fadeInUp 0.8s ease;
            letter-spacing: 2px;
        }

        .tagline {
            font-size: 1.3rem;
            margin-bottom: 30px;
            opacity: 0.95;
            animation: fadeInUp 0.8s ease 0.2s backwards;
            color: #dc143c;
            font-weight: 600;
        }

        .cta-button {
            display: inline-block;
            padding: 15px 40px;
            background: #dc143c;
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(220, 20, 60, 0.3);
            animation: fadeInUp 0.8s ease 0.4s backwards;
        }

        .cta-button:hover {
            background: #b01030;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(220, 20, 60, 0.5);
        }

        .services {
            padding: 80px 20px;
            background: #0a0a0a;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 50px;
            color: #fff;
            letter-spacing: 1px;
        }

        .service-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 40px;
            max-width: 1000px;
            margin: 0 auto;
        }

        .service-card {
            background: linear-gradient(145deg, #1a1a1a, #0f0f0f);
            padding: 40px 35px;
            border-radius: 15px;
            border: 2px solid #222;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            transition: all 0.4s ease;
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-color: #dc143c;
            box-shadow: 0 15px 40px rgba(220, 20, 60, 0.3);
        }

        .service-icon {
            font-size: 3rem;
            margin-bottom: 20px;
            text-align: center;
        }

        .service-card h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: #dc143c;
            text-align: center;
        }

        .service-card p {
            color: #ccc;
            line-height: 1.8;
            margin-bottom: 15px;
            font-size: 1.05rem;
        }

        .service-card .highlight {
            color: #fff;
            font-weight: 600;
            margin-top: 20px;
        }

        .price {
            text-align: center;
            font-size: 1.4rem;
            color: #dc143c;
            font-weight: bold;
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid #333;
        }

        .price-section {
            margin-top: 25px;
            padding-top: 25px;
            border-top: 1px solid #333;
        }

        .price-title {
            text-align: center;
            font-size: 1.4rem;
            color: #dc143c;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .price-item {
            color: #ccc;
            font-size: 1.05rem;
            padding: 8px 0;
            text-align: center;
        }

        .price-amount {
            color: #dc143c;
            font-weight: bold;
            font-size: 1.15rem;
        }

        .mission {
            padding: 80px 20px;
            background: #000;
        }

        .mission-content {
            max-width: 900px;
            margin: 0 auto;
            text-align: center;
            color: #fff;
        }

        .mission-content h2 {
            margin-bottom: 30px;
        }

        .mission-content p {
            font-size: 1.2rem;
            margin-bottom: 20px;
            color: #ddd;
            line-height: 1.9;
        }

        .mission-highlight {
            color: #dc143c;
            font-weight: 600;
            font-size: 1.3rem;
            margin-top: 30px;
        }

        .contact {
            padding: 80px 20px;
            background: linear-gradient(135deg, #1a1a1a 0%, #000000 100%);
            color: white;
            text-align: center;
        }

        .contact h2 {
            color: white;
            margin-bottom: 30px;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 40px;
            flex-wrap: wrap;
            margin-top: 40px;
        }

        .contact-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }

        .contact-item-icon {
            font-size: 2rem;
            margin-bottom: 10px;
            color: #dc143c;
        }

        .contact-item strong {
            margin-bottom: 5px;
            color: #dc143c;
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

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }
            
            .tagline {
                font-size: 1.1rem;
            }
            
            h2 {
                font-size: 2rem;
            }

            .service-grid {
                grid-template-columns: 1fr;
            }

            .logo {
                max-width: 300px;
            }
        }
    </style>
</head>
<body>
    <section class="hero">
        <img src="https://i.postimg.cc/7YbjjX9h/image.png" alt="Detail X Logo" class="logo">
        <div class="hero-content">
            <p class="tagline">Premium Care for Cars That Deserve It</p>
            <a href="#contact" class="cta-button">Book Your Detail</a>
        </div>
    </section>

    <section class="services">
        <div class="container">
            <h2>Our Services</h2>
            <div class="service-grid">
                <div class="service-card">
                    <div class="service-icon">🚗</div>
                    <h3>Wash with Clay & Seal Treatment</h3>
                    <p>Give your car's paint the love it deserves.</p>
                    <p>When was the last time you treated your car to a proper wax? Has it been months, or even years? Maybe you've just bought a new vehicle and want to start protecting the paint from day one. If that's the case, a professional wash and wax is exactly what you need.</p>
                    <p>Not only will your car look noticeably glossier, but you'll also feel how smooth and sleek the paint becomes once we've finished.</p>
                    <p class="highlight">Many of our clients love this service because it delivers eye-catching results without taking much time. Plus, it provides a strong protective layer that lasts 3–4 months, helping your paint stay vibrant and protected.</p>
                    <div class="price-section">
                        <div class="price-title">Pricing</div>
                        <div class="price-item">Compact (Mini, GTI) - <span class="price-amount">R300</span></div>
                        <div class="price-item">Standard (Camry, Hatchback) - <span class="price-amount">R350</span></div>
                        <div class="price-item">Large (SUV, Bakkie) - <span class="price-amount">R375</span></div>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-icon">✨</div>
                    <h3>Interior Valet</h3>
                    <p class="highlight">Turn Your Interior From "It's a Mess" to "It Looks Brand New"</p>
                    <p>Our Full Interior Cleaning service is designed to restore your cabin to the best possible condition. Seats, carpets, mats, dashboard, door panels, headliner—every surface that can be cleaned will be carefully detailed and deep-cleaned.</p>
                    <p>If it can be revived, we'll take care of it.</p>
                    <p>Will every stain disappear completely? Not always. Some marks depend on how long they've been there, the material they're on, and the type of stain itself. While certain blemishes may not come out 100%, we always work to lighten and improve them as much as possible.</p>
                    <p class="highlight">And don't worry if you think your interior is "too far gone." We've handled hundreds of vehicles of all makes, models, and conditions. With the tools, products, and experience we've built up over the years, it's hard to surprise us.</p>
                    <div class="price-section">
                        <div class="price-title">Pricing</div>
                        <div class="price-item">Compact (Mini, GTI) - <span class="price-amount">R625</span></div>
                        <div class="price-item">Standard (Camry, Hatchback) - <span class="price-amount">R675</span></div>
                        <div class="price-item">Large (SUV, Bakkie) - <span class="price-amount">R730</span></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="mission">
        <div class="container">
            <div class="mission-content">
                <h2>Our Mission</h2>
                <p>Here at Detail X we love cars, we have grown up loving cars. This service we provide is for the people who love their cars also who want to treat them.</p>
                <p>Our service is not just for a quick fix, it's premium care to help ensure your car lasts longer.</p>
                <p class="mission-highlight">We want you driving that same car that just came off the floor so we provide our best efforts to do that for you.</p>
            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <div class="container">
            <h2>Get In Touch</h2>
            <p style="font-size: 1.2rem; margin-bottom: 20px;">Ready to give your vehicle the premium care it deserves?</p>
            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-item-icon">📞</div>
                    <strong>Phone</strong>
                    <p>078 719 8306</p>
                    <p>076 020 2509</p>
                </div>
                <div class="contact-item">
                    <div class="contact-item-icon">📧</div>
                    <strong>Email</strong>
                    <p>detailxpremium@gmail.com</p>
                </div>
                <div class="contact-item">
                    <div class="contact-item-icon">📍</div>
                    <strong>Location</strong>
                    <p>Midrand, Gauteng</p>
                </div>
            </div>
        </div>
    </section>
</body>
</html>
