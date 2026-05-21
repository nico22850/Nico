```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kadir Shah | Professional Body Massage Services</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700;900&family=Poppins:wght@300;400;500;600;700&family=Great+Vibes&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --gold: #d4a54a;
            --gold-light: #f0d78c;
            --dark: #1a1a1a;
            --darker: #0d0d0d;
            --warm: #2a1f14;
            --text-light: #e8d5b7;
            --white: #ffffff;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: var(--darker);
            color: var(--text-light);
            overflow-x: hidden;
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--darker);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--gold);
            border-radius: 4px;
        }

        /* Navbar */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            padding: 15px 0;
            transition: all 0.4s ease;
            background: transparent;
        }

        .navbar.scrolled {
            background: rgba(13, 13, 13, 0.95);
            backdrop-filter: blur(20px);
            box-shadow: 0 2px 30px rgba(212, 165, 74, 0.1);
            padding: 10px 0;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--gold);
            text-decoration: none;
            letter-spacing: 1px;
        }

        .logo span {
            font-family: 'Great Vibes', cursive;
            font-size: 2.2rem;
            color: var(--gold-light);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 35px;
            align-items: center;
        }

        .nav-links a {
            color: var(--text-light);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 400;
            letter-spacing: 1px;
            text-transform: uppercase;
            transition: color 0.3s;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gold);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--gold);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-phone {
            display: flex;
            align-items: center;
            gap: 8px;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            color: var(--dark);
            padding: 10px 22px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            transition: all 0.3s;
            letter-spacing: 0.5px;
        }

        .nav-phone:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 25px rgba(212, 165, 74, 0.4);
        }

        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
            gap: 6px;
            z-index: 1001;
        }

        .hamburger span {
            width: 28px;
            height: 2px;
            background: var(--gold);
            transition: all 0.3s;
        }

        .hamburger.active span:nth-child(1) {
            transform: rotate(45deg) translate(6px, 6px);
        }
        .hamburger.active span:nth-child(2) {
            opacity: 0;
        }
        .hamburger.active span:nth-child(3) {
            transform: rotate(-45deg) translate(6px, -6px);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero-bg {
            position: absolute;
            inset: 0;
            background: url('https://image.qwenlm.ai/public_source/a1f6ffaa-e90b-4c53-9d84-90f50fdbd21e/1801c9ac5-0054-454a-8206-9001ab0e0d06.png') center/cover no-repeat;
            filter: brightness(0.25);
            transform: scale(1.1);
            animation: heroZoom 20s ease-in-out infinite alternate;
        }

        @keyframes heroZoom {
            from { transform: scale(1.1); }
            to { transform: scale(1.2); }
        }

        .hero-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, rgba(13,13,13,0.9) 0%, rgba(42,31,20,0.7) 50%, rgba(13,13,13,0.8) 100%);
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 1200px;
            margin: 0 auto;
            padding: 120px 30px 80px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .hero-text {
            animation: fadeInUp 1s ease;
        }

        .hero-badge {
            display: inline-block;
            background: rgba(212, 165, 74, 0.15);
            border: 1px solid rgba(212, 165, 74, 0.3);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 0.8rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--gold-light);
            margin-bottom: 25px;
        }

        .hero-title {
            font-family: 'Playfair Display', serif;
            font-size: 3.8rem;
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 10px;
            color: var(--white);
        }

        .hero-title .highlight {
            color: var(--gold);
            position: relative;
        }

        .hero-subtitle {
            font-family: 'Great Vibes', cursive;
            font-size: 2.5rem;
            color: var(--gold-light);
            margin-bottom: 20px;
        }

        .hero-desc {
            font-size: 1.05rem;
            line-height: 1.8;
            color: rgba(232, 213, 183, 0.8);
            margin-bottom: 35px;
            max-width: 500px;
        }

        .hero-buttons {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .btn-primary {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            color: var(--dark);
            padding: 16px 35px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 35px rgba(212, 165, 74, 0.4);
        }

        .btn-secondary {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: transparent;
            color: var(--gold);
            padding: 16px 35px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 500;
            font-size: 1rem;
            border: 2px solid var(--gold);
            transition: all 0.3s;
            cursor: pointer;
        }

        .btn-secondary:hover {
            background: var(--gold);
            color: var(--dark);
            transform: translateY(-3px);
        }

        .hero-image {
            position: relative;
            animation: fadeInRight 1s ease;
        }

        .hero-image img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.5);
        }

        .hero-image::before {
            content: '';
            position: absolute;
            top: -15px;
            right: -15px;
            width: 100%;
            height: 100%;
            border: 2px solid var(--gold);
            border-radius: 20px;
            z-index: -1;
            opacity: 0.3;
        }

        .floating-card {
            position: absolute;
            background: rgba(26, 26, 26, 0.9);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(212, 165, 74, 0.2);
            border-radius: 15px;
            padding: 15px 20px;
            animation: float 3s ease-in-out infinite;
        }

        .floating-card.card-1 {
            bottom: -20px;
            left: -30px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .floating-card.card-2 {
            top: 20px;
            right: -20px;
            text-align: center;
        }

        .floating-card .card-icon {
            width: 45px;
            height: 45px;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
        }

        .floating-card .card-label {
            font-size: 0.7rem;
            color: rgba(232, 213, 183, 0.6);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .floating-card .card-value {
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--white);
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeInRight {
            from { opacity: 0; transform: translateX(40px); }
            to { opacity: 1; transform: translateX(0); }
        }

        /* Stats Bar */
        .stats-bar {
            background: linear-gradient(135deg, var(--warm), var(--darker));
            border-top: 1px solid rgba(212, 165, 74, 0.15);
            border-bottom: 1px solid rgba(212, 165, 74, 0.15);
            padding: 40px 0;
        }

        .stats-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 30px;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
        }

        .stat-item {
            text-align: center;
            position: relative;
        }

        .stat-item:not(:last-child)::after {
            content: '';
            position: absolute;
            right: 0;
            top: 50%;
            transform: translateY(-50%);
            width: 1px;
            height: 40px;
            background: rgba(212, 165, 74, 0.2);
        }

        .stat-number {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--gold);
            line-height: 1;
        }

        .stat-label {
            font-size: 0.85rem;
            color: rgba(232, 213, 183, 0.6);
            margin-top: 8px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* About Section */
        .about {
            padding: 100px 0;
            position: relative;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 30px;
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-tag {
            display: inline-block;
            color: var(--gold);
            font-size: 0.8rem;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 15px;
            position: relative;
        }

        .section-tag::before,
        .section-tag::after {
            content: '—';
            margin: 0 10px;
            color: rgba(212, 165, 74, 0.4);
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 2.8rem;
            font-weight: 700;
            color: var(--white);
            margin-bottom: 15px;
        }

        .section-desc {
            font-size: 1rem;
            color: rgba(232, 213, 183, 0.6);
            max-width: 600px;
            margin: 0 auto;
            line-height: 1.7;
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .about-image {
            position: relative;
        }

        .about-image img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 15px 50px rgba(0,0,0,0.4);
        }

        .about-image .experience-badge {
            position: absolute;
            bottom: -20px;
            right: -20px;
            width: 130px;
            height: 130px;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 30px rgba(212, 165, 74, 0.3);
        }

        .experience-badge .years {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            font-weight: 900;
            color: var(--dark);
            line-height: 1;
        }

        .experience-badge .years-text {
            font-size: 0.7rem;
            font-weight: 600;
            color: var(--dark);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .about-text h3 {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            color: var(--white);
            margin-bottom: 20px;
        }

        .about-text p {
            color: rgba(232, 213, 183, 0.7);
            line-height: 1.8;
            margin-bottom: 20px;
        }

        .about-features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 30px;
        }

        .about-feature {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.95rem;
            color: var(--text-light);
        }

        .about-feature .check {
            width: 24px;
            height: 24px;
            background: rgba(212, 165, 74, 0.15);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gold);
            font-size: 0.8rem;
            flex-shrink: 0;
        }

        /* Services Section */
        .services {
            padding: 100px 0;
            background: linear-gradient(180deg, var(--darker) 0%, var(--warm) 50%, var(--darker) 100%);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 25px;
        }

        .service-card {
            background: rgba(26, 26, 26, 0.6);
            border: 1px solid rgba(212, 165, 74, 0.1);
            border-radius: 20px;
            padding: 35px 25px;
            text-align: center;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--gold), var(--gold-light));
            transform: scaleX(0);
            transition: transform 0.4s;
        }

        .service-card:hover::before {
            transform: scaleX(1);
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-color: rgba(212, 165, 74, 0.3);
            box-shadow: 0 20px 50px rgba(0,0,0,0.3);
        }

        .service-icon {
            width: 70px;
            height: 70px;
            margin: 0 auto 20px;
            background: rgba(212, 165, 74, 0.1);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            transition: all 0.3s;
        }

        .service-card:hover .service-icon {
            background: linear-gradient(135deg, var(--gold), #b8892e);
            transform: scale(1.1);
        }

        .service-card h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.3rem;
            color: var(--white);
            margin-bottom: 12px;
        }

        .service-card p {
            font-size: 0.9rem;
            color: rgba(232, 213, 183, 0.6);
            line-height: 1.6;
        }

        .service-card .service-price {
            margin-top: 20px;
            padding-top: 15px;
            border-top: 1px solid rgba(212, 165, 74, 0.15);
            font-family: 'Playfair Display', serif;
            font-size: 1.4rem;
            color: var(--gold);
            font-weight: 700;
        }

        .service-card .service-price span {
            font-size: 0.8rem;
            color: rgba(232, 213, 183, 0.5);
            font-family: 'Poppins', sans-serif;
            font-weight: 400;
        }

        /* Pricing Section */
        .pricing {
            padding: 100px 0;
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
            max-width: 800px;
            margin: 0 auto;
        }

        .pricing-card {
            background: linear-gradient(135deg, rgba(26, 26, 26, 0.8), rgba(42, 31, 20, 0.6));
            border: 1px solid rgba(212, 165, 74, 0.15);
            border-radius: 25px;
            padding: 45px 35px;
            text-align: center;
            position: relative;
            overflow: hidden;
            transition: all 0.4s;
        }

        .pricing-card.featured {
            border-color: var(--gold);
            background: linear-gradient(135deg, rgba(212, 165, 74, 0.08), rgba(42, 31, 20, 0.8));
        }

        .pricing-card.featured::before {
            content: 'POPULAR';
            position: absolute;
            top: 20px;
            right: -30px;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            color: var(--dark);
            padding: 5px 40px;
            font-size: 0.7rem;
            font-weight: 700;
            letter-spacing: 2px;
            transform: rotate(45deg);
        }

        .pricing-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 50px rgba(0,0,0,0.3);
        }

        .pricing-card .price-label {
            font-size: 0.85rem;
            color: var(--gold);
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 15px;
        }

        .pricing-card .price {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            font-weight: 900;
            color: var(--white);
            margin-bottom: 5px;
        }

        .pricing-card .price small {
            font-size: 1.2rem;
            color: var(--gold);
        }

        .pricing-card .price-range {
            font-size: 1rem;
            color: var(--gold-light);
            margin-bottom: 25px;
        }

        .pricing-card .price-features {
            list-style: none;
            text-align: left;
            margin-bottom: 30px;
        }

        .pricing-card .price-features li {
            padding: 10px 0;
            border-bottom: 1px solid rgba(212, 165, 74, 0.08);
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.9rem;
            color: rgba(232, 213, 183, 0.7);
        }

        .pricing-card .price-features li .icon {
            color: var(--gold);
        }

        /* Gallery Section */
        .gallery {
            padding: 100px 0;
            background: linear-gradient(180deg, var(--darker), var(--warm), var(--darker));
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }

        .gallery-item {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            aspect-ratio: 4/3;
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-item .gallery-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(to top, rgba(13,13,13,0.8) 0%, transparent 60%);
            display: flex;
            align-items: flex-end;
            padding: 25px;
            opacity: 0;
            transition: opacity 0.3s;
        }

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }

        .gallery-overlay span {
            color: var(--white);
            font-family: 'Playfair Display', serif;
            font-size: 1.2rem;
        }

        /* Benefits Section */
        .benefits {
            padding: 100px 0;
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .benefit-card {
            background: rgba(26, 26, 26, 0.5);
            border: 1px solid rgba(212, 165, 74, 0.08);
            border-radius: 20px;
            padding: 40px 30px;
            text-align: center;
            transition: all 0.3s;
        }

        .benefit-card:hover {
            border-color: rgba(212, 165, 74, 0.2);
            transform: translateY(-5px);
        }

        .benefit-icon {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .benefit-card h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.3rem;
            color: var(--white);
            margin-bottom: 12px;
        }

        .benefit-card p {
            font-size: 0.9rem;
            color: rgba(232, 213, 183, 0.6);
            line-height: 1.7;
        }

        /* Testimonials */
        .testimonials {
            padding: 100px 0;
            background: linear-gradient(180deg, var(--darker), var(--warm), var(--darker));
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .testimonial-card {
            background: rgba(26, 26, 26, 0.6);
            border: 1px solid rgba(212, 165, 74, 0.1);
            border-radius: 20px;
            padding: 35px;
            transition: all 0.3s;
        }

        .testimonial-card:hover {
            border-color: rgba(212, 165, 74, 0.25);
        }

        .testimonial-stars {
            color: var(--gold);
            font-size: 1rem;
            margin-bottom: 15px;
            letter-spacing: 3px;
        }

        .testimonial-text {
            font-size: 0.95rem;
            color: rgba(232, 213, 183, 0.7);
            line-height: 1.7;
            margin-bottom: 20px;
            font-style: italic;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .testimonial-avatar {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: var(--dark);
            font-size: 1.1rem;
        }

        .testimonial-name {
            font-weight: 600;
            color: var(--white);
            font-size: 0.95rem;
        }

        .testimonial-location {
            font-size: 0.8rem;
            color: rgba(232, 213, 183, 0.5);
        }

        /* CTA Section */
        .cta {
            padding: 100px 0;
            position: relative;
            overflow: hidden;
        }

        .cta-bg {
            position: absolute;
            inset: 0;
            background: url('https://image.qwenlm.ai/public_source/a1f6ffaa-e90b-4c53-9d84-90f50fdbd21e/12a733eb8-67c6-4749-aebc-9c570ce87b87.png') center/cover no-repeat;
            filter: brightness(0.2);
        }

        .cta-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, rgba(13,13,13,0.9), rgba(42,31,20,0.7));
        }

        .cta-content {
            position: relative;
            z-index: 2;
            text-align: center;
        }

        .cta-content h2 {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            color: var(--white);
            margin-bottom: 15px;
        }

        .cta-content p {
            font-size: 1.1rem;
            color: rgba(232, 213, 183, 0.7);
            margin-bottom: 40px;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .cta-phone {
            display: inline-flex;
            align-items: center;
            gap: 15px;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            color: var(--dark);
            padding: 20px 45px;
            border-radius: 60px;
            text-decoration: none;
            font-size: 1.5rem;
            font-weight: 700;
            font-family: 'Playfair Display', serif;
            transition: all 0.3s;
            animation: pulse 2s infinite;
        }

        .cta-phone:hover {
            transform: scale(1.05);
            box-shadow: 0 15px 45px rgba(212, 165, 74, 0.4);
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(212, 165, 74, 0.4); }
            50% { box-shadow: 0 0 0 20px rgba(212, 165, 74, 0); }
        }

        /* Contact Section */
        .contact {
            padding: 100px 0;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
        }

        .contact-info {
            padding: 20px 0;
        }

        .contact-info h3 {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            color: var(--white);
            margin-bottom: 20px;
        }

        .contact-info p {
            color: rgba(232, 213, 183, 0.7);
            line-height: 1.8;
            margin-bottom: 30px;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 15px;
            margin-bottom: 25px;
        }

        .contact-item .ci-icon {
            width: 50px;
            height: 50px;
            background: rgba(212, 165, 74, 0.1);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            flex-shrink: 0;
        }

        .contact-item .ci-label {
            font-size: 0.8rem;
            color: rgba(232, 213, 183, 0.5);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .contact-item .ci-value {
            font-size: 1.05rem;
            color: var(--white);
            font-weight: 500;
            margin-top: 3px;
        }

        .contact-item .ci-value a {
            color: var(--gold);
            text-decoration: none;
        }

        .contact-form {
            background: rgba(26, 26, 26, 0.5);
            border: 1px solid rgba(212, 165, 74, 0.1);
            border-radius: 25px;
            padding: 40px;
        }

        .contact-form h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            color: var(--white);
            margin-bottom: 25px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            color: rgba(232, 213, 183, 0.6);
            margin-bottom: 8px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 14px 18px;
            background: rgba(13, 13, 13, 0.6);
            border: 1px solid rgba(212, 165, 74, 0.15);
            border-radius: 12px;
            color: var(--text-light);
            font-family: 'Poppins', sans-serif;
            font-size: 0.95rem;
            transition: border-color 0.3s;
            outline: none;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            border-color: var(--gold);
        }

        .form-group textarea {
            height: 100px;
            resize: vertical;
        }

        .form-group select option {
            background: var(--dark);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .form-submit {
            width: 100%;
            padding: 16px;
            background: linear-gradient(135deg, var(--gold), #b8892e);
            color: var(--dark);
            border: none;
            border-radius: 12px;
            font-family: 'Poppins', sans-serif;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .form-submit:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(212, 165, 74, 0.3);
        }

        /* Footer */
        .footer {
            background: var(--darker);
            border-top: 1px solid rgba(212, 165, 74, 0.1);
            padding: 60px 0 30px;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-brand .logo {
            display: inline-block;
            margin-bottom: 15px;
        }

        .footer-brand p {
            font-size: 0.9rem;
            color: rgba(232, 213, 183, 0.5);
            line-height: 1.7;
            margin-bottom: 20px;
        }

        .footer-social {
            display: flex;
            gap: 10px;
        }

        .footer-social a {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            background: rgba(212, 165, 74, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gold);
            text-decoration: none;
            transition: all 0.3s;
            font-size: 1.1rem;
        }

        .footer-social a:hover {
            background: var(--gold);
            color: var(--dark);
        }

        .footer-col h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.1rem;
            color: var(--white);
            margin-bottom: 20px;
        }

        .footer-col ul {
            list-style: none;
        }

        .footer-col ul li {
            margin-bottom: 10px;
        }

        .footer-col ul li a {
            color: rgba(232, 213, 183, 0.5);
            text-decoration: none;
            font-size: 0.9rem;
            transition: color 0.3s;
        }

        .footer-col ul li a:hover {
            color: var(--gold);
        }

        .footer-bottom {
            border-top: 1px solid rgba(212, 165, 74, 0.08);
            padding-top: 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .footer-bottom p {
            font-size: 0.85rem;
            color: rgba(232, 213, 183, 0.4);
        }

        .footer-bottom a {
            color: var(--gold);
            text-decoration: none;
        }

        /* WhatsApp Float */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background: #25d366;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            color: white;
            text-decoration: none;
            box-shadow: 0 5px 25px rgba(37, 211, 102, 0.4);
            z-index: 999;
            transition: all 0.3s;
            animation: bounce 2s infinite;
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }

        /* Back to top */
        .back-to-top {
            position: fixed;
            bottom: 30px;
            left: 30px;
            width: 45px;
            height: 45px;
            background: rgba(212, 165, 74, 0.2);
            border: 1px solid rgba(212, 165, 74, 0.3);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gold);
            text-decoration: none;
            font-size: 1.2rem;
            z-index: 999;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s;
        }

        .back-to-top.visible {
            opacity: 1;
            visibility: visible;
        }

        .back-to-top:hover {
            background: var(--gold);
            color: var(--dark);
        }

        /* Mobile Menu */
        .mobile-menu {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(13, 13, 13, 0.98);
            z-index: 999;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 30px;
        }

        .mobile-menu.active {
            display: flex;
        }

        .mobile-menu a {
            color: var(--text-light);
            text-decoration: none;
            font-size: 1.5rem;
            font-family: 'Playfair Display', serif;
            transition: color 0.3s;
        }

        .mobile-menu a:hover {
            color: var(--gold);
        }

        /* Animations on scroll */
        .animate-on-scroll {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.6s ease;
        }

        .animate-on-scroll.animated {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive */
        @media (max-width: 1024px) {
            .hero-content {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .hero-image {
                max-width: 500px;
                margin: 0 auto;
            }

            .hero-desc {
                margin: 0 auto 35px;
            }

            .hero-buttons {
                justify-content: center;
            }

            .services-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hamburger {
                display: flex;
            }

            .hero-title {
                font-size: 2.5rem;
            }

            .hero-subtitle {
                font-size: 1.8rem;
            }

            .section-title {
                font-size: 2rem;
            }

            .stats-container {
                grid-template-columns: repeat(2, 1fr);
                gap: 20px;
            }

            .stat-item:not(:last-child)::after {
                display: none;
            }

            .about-grid {
                grid-template-columns: 1fr;
            }

            .services-grid {
                grid-template-columns: 1fr;
            }

            .pricing-grid {
                grid-template-columns: 1fr;
            }

            .gallery-grid {
                grid-template-columns: 1fr;
            }

            .benefits-grid {
                grid-template-columns: 1fr;
            }

            .testimonials-grid {
                grid-template-columns: 1fr;
            }

            .contact-grid {
                grid-template-columns: 1fr;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .footer-grid {
                grid-template-columns: 1fr;
            }

            .footer-bottom {
                flex-direction: column;
                gap: 10px;
                text-align: center;
            }

            .cta-content h2 {
                font-size: 2rem;
            }

            .cta-phone {
                font-size: 1.2rem;
                padding: 16px 35px;
            }

            .floating-card {
                display: none;
            }
        }

        @media (max-width: 480px) {
            .hero-title {
                font-size: 2rem;
            }

            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }

            .btn-primary, .btn-secondary {
                width: 100%;
                justify-content: center;
            }

            .stat-number {
                font-size: 2rem;
            }

            .contact-form {
                padding: 25px;
            }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar" id="navbar">
        <div class="nav-container">
            <a href="#" class="logo"><span>KS</span> Massage</a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#pricing">Pricing</a></li>
                <li><a href="#gallery">Gallery</a></li>
                <li><a href="#contact">Contact</a></li>
                <li><a href="tel:7757806307" class="nav-phone"> 7757806307</a></li>
            </ul>
            <div class="hamburger" id="hamburger">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>

    <!-- Mobile Menu -->
    <div class="mobile-menu" id="mobileMenu">
        <a href="#home" onclick="closeMenu()">Home</a>
        <a href="#about" onclick="closeMenu()">About</a>
        <a href="#services" onclick="closeMenu()">Services</a>
        <a href="#pricing" onclick="closeMenu()">Pricing</a>
        <a href="#gallery" onclick="closeMenu()">Gallery</a>
        <a href="#contact" onclick="closeMenu()">Contact</a>
        <a href="tel:7757806307" onclick="closeMenu()" style="color: var(--gold);">📞 Call Now</a>
    </div>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-bg"></div>
        <div class="hero-overlay"></div>
        <div class="hero-content">
            <div class="hero-text">
                <div class="hero-badge">✨ Professional Body Massage Services</div>
                <h1 class="hero-title">
                    Expert <span class="highlight">Body Massage</span><br>
                    Therapy Services
                </h1>
                <p class="hero-subtitle">by Kadir Shah</p>
                <p class="hero-desc">
                    Experience the ultimate relaxation with professional body massage services in Pachora & across Maharashtra. Home service available. Let your body and mind rejuvenate.
                </p>
                <div class="hero-buttons">
                    <a href="tel:7757806307" class="btn-primary">📞 Book Now — 7757806307</a>
                    <a href="#services" class="btn-secondary">Our Services ↓</a>
                </div>
            </div>
            <div class="hero-image">
                <img src="https://image.qwenlm.ai/public_source/a1f6ffaa-e90b-4c53-9d84-90f50fdbd21e/1f9209555-97fe-42bd-9929-6a9ee05d0484.png" alt="Professional Body Massage">
                <div class="floating-card card-1">
                    <div class="card-icon">🏠</div>
                    <div>
                        <div class="card-label">Service</div>
                        <div class="card-value">Home Available</div>
                    </div>
                </div>
                <div class="floating-card card-2">
                    <div class="card-label">Location</div>
                    <div class="card-value" style="color: var(--gold);">📍 Pachora</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Bar -->
    <div class="stats-bar">
        <div class="stats-container">
            <div class="stat-item animate-on-scroll">
                <div class="stat-number" data-count="500">0</div>
                <div class="stat-label">Happy Clients</div>
            </div>
            <div class="stat-item animate-on-scroll">
                <div class="stat-number" data-count="4">0</div>
                <div class="stat-label">Massage Types</div>
            </div>
            <div class="stat-item animate-on-scroll">
                <div class="stat-number" data-count="100">0</div>
                <div class="stat-label">Home Visits</div>
            </div>
            <div class="stat-item animate-on-scroll">
                <div class="stat-number" data-count="10">0</div>
                <div class="stat-label">Years Experience</div>
            </div>
        </div>
    </div>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">About Me</div>
                <h2 class="section-title">Meet Your Therapist</h2>
                <p class="section-desc">Professional massage therapist dedicated to your well-being and relaxation</p>
            </div>
            <div class="about-grid">
                <div class="about-image animate-on-scroll">
                    <img src="https://image.qwenlm.ai/public_source/a1f6ffaa-e90b-4c53-9d84-90f50fdbd21e/1801c9ac5-0054-454a-8206-9001ab0e0d06.png" alt="Massage Therapy Room">
                    <div class="experience-badge">
                        <div class="years">10+</div>
                        <div class="years-text">Years Exp</div>
                    </div>
                </div>
                <div class="about-text animate-on-scroll">
                    <h3>Kadir Shah — Professional Body Massager</h3>
                    <p>
                        Welcome! I'm Kadir Shah, a professional body massage therapist based in Pachora, Maharashtra. With over a decade of experience, I specialize in providing premium massage services that help relieve stress, reduce muscle tension, and promote overall wellness.
                    </p>
                    <p>
                        I offer a wide range of massage techniques tailored to your specific needs. Whether you prefer a relaxing Swedish massage or a therapeutic deep tissue session, I ensure every treatment is performed with expertise and care. Home service is also available across all Maharashtra.
                    </p>
                    <div class="about-features">
                        <div class="about-feature">
                            <div class="check">✓</div>
                            <span>Certified Therapist</span>
                        </div>
                        <div class="about-feature">
                            <div class="check">✓</div>
                            <span>Home Service</span>
                        </div>
                        <div class="about-feature">
                            <div class="check">✓</div>
                            <span>All Maharashtra</span>
                        </div>
                        <div class="about-feature">
                            <div class="check">✓</div>
                            <span>Affordable Pricing</span>
                        </div>
                        <div class="about-feature">
                            <div class="check">✓</div>
                            <span>Premium Oils</span>
                        </div>
                        <div class="about-feature">
                            <div class="check">✓</div>
                            <span>Flexible Timing</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">Our Services</div>
                <h2 class="section-title">All Types of Body Massage</h2>
                <p class="section-desc">Choose from our range of professional massage therapies designed to relax and heal your body</p>
            </div>
            <div class="services-grid">
                <div class="service-card animate-on-scroll">
                    <div class="service-icon">💆</div>
                    <h3>Full Body Massage</h3>
                    <p>Complete head-to-toe massage therapy that releases tension from every muscle group, leaving you feeling completely refreshed and revitalized.</p>
                    <div class="service-price">₹1500 <span>/ session</span></div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-icon">🤝</div>
                    <h3>Man to Man Massage</h3>
                    <p>Specialized therapeutic massage designed for men, focusing on deep muscle relief, stress reduction, and restoring energy levels effectively.</p>
                    <div class="service-price">₹1500 <span>/ session</span></div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-icon">🔥</div>
                    <h3>Deep Tissue Massage</h3>
                    <p>Intense therapeutic technique targeting deeper layers of muscle tissue. Perfect for chronic pain, sports injuries, and persistent muscle knots.</p>
                    <div class="service-price">₹2000 <span>/ session</span></div>
                </div>
                <div class="service-card animate-on-scroll">
                    <div class="service-icon">🌿</div>
                    <h3>Swedish Massage</h3>
                    <p>Gentle and relaxing massage using long flowing strokes, kneading, and circular movements to promote relaxation and improve blood circulation.</p>
                    <div class="service-price">₹2000 <span>/ session</span></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing Section -->
    <section class="pricing" id="pricing">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">Pricing Plans</div>
                <h2 class="section-title">Affordable Massage Packages</h2>
                <p class="section-desc">Quality massage therapy at competitive prices — choose your plan</p>
            </div>
            <div class="pricing-grid">
                <div class="pricing-card animate-on-scroll">
                    <div class="price-label"> Pachora</div>
                    <div class="price"><small>₹</small>1500</div>
                    <div class="price-range">Starting Price</div>
                    <ul class="price-features">
                        <li><span class="icon">✓</span> Full Body Massage</li>
                        <li><span class="icon">✓</span> Man to Man Massage</li>
                        <li><span class="icon">✓</span> Deep Tissue Massage</li>
                        <li><span class="icon">✓</span> Swedish Massage</li>
                        <li><span class="icon">✓</span> Premium Oils Included</li>
                        <li><span class="icon">✓</span> 60 Minutes Session</li>
                    </ul>
                    <a href="tel:7757806307" class="btn-primary" style="width:100%; justify-content:center;">Book Now</a>
                </div>
                <div class="pricing-card featured animate-on-scroll">
                    <div class="price-label"> Outside Pachora</div>
                    <div class="price"><small>₹</small>2000-3000</div>
                    <div class="price-range">Home Service Available</div>
                    <ul class="price-features">
                        <li><span class="icon">✓</span> All Massage Types</li>
                        <li><span class="icon">✓</span> Home Service</li>
                        <li><span class="icon">✓</span> All Maharashtra</li>
                        <li><span class="icon">✓</span> Equipment Brought</li>
                        <li><span class="icon">✓</span> Flexible Timings</li>
                        <li><span class="icon">✓</span> 60-90 Minutes Session</li>
                    </ul>
                    <a href="tel:7757806307" class="btn-primary" style="width:100%; justify-content:center;">Book Home Service</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery" id="gallery">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">Gallery</div>
                <h2 class="section-title">Our Spa Environment</h2>
                <p class="section-desc">Experience luxury and comfort in our carefully designed therapeutic spaces</p>
            </div>
            <div class="gallery-grid">
                <div class="gallery-item animate-on-scroll">
                    <img src="https://image.qwenlm.ai/public_source/a1f6ffaa-e90b-4c53-9d84-90f50fdbd21e/1801c9ac5-0054-454a-8206-9001ab0e0d06.png" alt="Therapy Room">
                    <div class="gallery-overlay"><span>Therapy Room</span></div>
                </div>
                <div class="gallery-item animate-on-scroll">
                    <img src="https://image.qwenlm.ai/public_source/a1f6ffaa-e90b-4c53-9d84-90f50fdbd21e/1f9209555-97fe-42bd-9929-6a9ee05d0484.png" alt="Deep Tissue Session">
                    <div class="gallery-overlay"><span>Deep Tissue Session</span></div>
                </div>
                <div class="gallery-item animate-on-scroll">
                    <img src="https://image.qwenlm.ai/public_source/a1f6ffaa-e90b-4c53-9d84-90f50fdbd21e/12a733eb8-67c6-4749-aebc-9c570ce87b87.png" alt="Relaxation Setup">
                    <div class="gallery-overlay"><span>Relaxation Setup</span></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefits Section -->
    <section class="benefits" id="benefits">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">Benefits</div>
                <h2 class="section-title">Why Choose Professional Massage?</h2>
                <p class="section-desc">Discover the amazing health benefits of regular massage therapy</p>
            </div>
            <div class="benefits-grid">
                <div class="benefit-card animate-on-scroll">
                    <div class="benefit-icon">😌</div>
                    <h3>Stress Relief</h3>
                    <p>Massage therapy reduces cortisol levels and promotes relaxation, helping you manage daily stress effectively and feel at peace.</p>
                </div>
                <div class="benefit-card animate-on-scroll">
                    <div class="benefit-icon">💪</div>
                    <h3>Pain Management</h3>
                    <p>Targeted massage techniques relieve chronic pain, reduce inflammation, and help recover from sports injuries faster.</p>
                </div>
                <div class="benefit-card animate-on-scroll">
                    <div class="benefit-icon">❤️</div>
                    <h3>Better Circulation</h3>
                    <p>Improve blood flow throughout your body, enhancing oxygen delivery to muscles and promoting faster recovery.</p>
                </div>
                <div class="benefit-card animate-on-scroll">
                    <div class="benefit-icon"></div>
                    <h3>Improved Sleep</h3>
                    <p>Regular massage sessions help regulate sleep patterns, leading to deeper, more restful sleep every night.</p>
                </div>
                <div class="benefit-card animate-on-scroll">
                    <div class="benefit-icon">🧘</div>
                    <h3>Flexibility</h3>
                    <p>Massage loosens tight muscles and increases range of motion, helping you stay flexible and active in daily life.</p>
                </div>
                <div class="benefit-card animate-on-scroll">
                    <div class="benefit-icon">✨</div>
                    <h3>Overall Wellness</h3>
                    <p>Boost your immune system, improve mental clarity, and enhance your overall quality of life with regular sessions.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials" id="testimonials">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">Testimonials</div>
                <h2 class="section-title">What Our Clients Say</h2>
                <p class="section-desc">Real experiences from satisfied clients across Maharashtra</p>
            </div>
            <div class="testimonials-grid">
                <div class="testimonial-card animate-on-scroll">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"Best massage service in Pachora! Kadir bhai is very professional and skilled. My back pain reduced significantly after just two sessions. Highly recommended!"</p>
                    <div class="testimonial-author">
                        <div class="testimonial-avatar">R</div>
                        <div>
                            <div class="testimonial-name">Rajesh Kumar</div>
                            <div class="testimonial-location">Pachora, Maharashtra</div>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card animate-on-scroll">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"Got the home service and it was amazing! Kadir brought all equipment and the session was just as good as any luxury spa. Very convenient and professional."</p>
                    <div class="testimonial-author">
                        <div class="testimonial-avatar">A</div>
                        <div>
                            <div class="testimonial-name">Amit Patil</div>
                            <div class="testimonial-location">Jalgaon, Maharashtra</div>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card animate-on-scroll">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"The deep tissue massage was exactly what I needed. After long hours at the gym, Kadir's expertise in targeting problem areas made all the difference. Will definitely return!"</p>
                    <div class="testimonial-author">
                        <div class="testimonial-avatar">S</div>
                        <div>
                            <div class="testimonial-name">Suresh Deshmukh</div>
                            <div class="testimonial-location">Chalisgaon, Maharashtra</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
        <div class="cta-bg"></div>
        <div class="cta-overlay"></div>
        <div class="container">
            <div class="cta-content">
                <h2>Ready to Feel Amazing?</h2>
                <p>Book your massage session today and experience the difference of professional therapy. Available in Pachora & across Maharashtra with home service.</p>
                <a href="tel:7757806307" class="cta-phone">📞 7757806307</a>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-tag">Contact Us</div>
                <h2 class="section-title">Get In Touch</h2>
                <p class="section-desc">Book your appointment or ask any questions — we're here to help</p>
            </div>
            <div class="contact-grid">
                <div class="contact-info animate-on-scroll">
                    <h3>Contact Information</h3>
                    <p>Feel free to reach out anytime. I'm available for both in-clinic and home service appointments across Maharashtra.</p>

                    <div class="contact-item">
                        <div class="ci-icon">👤</div>
                        <div>
                            <div class="ci-label">Therapist Name</div>
                            <div class="ci-value">Kadir Shah</div>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="ci-icon">📞</div>
                        <div>
                            <div class="ci-label">Phone Number</div>
                            <div class="ci-value"><a href="tel:7757806307">7757806307</a></div>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="ci-icon">📍</div>
                        <div>
                            <div class="ci-label">Location</div>
                            <div class="ci-value">Pachora, Maharashtra, India</div>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="ci-icon">🏠</div>
                        <div>
                            <div class="ci-label">Home Service</div>
                            <div class="ci-value">Available Across Maharashtra</div>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="ci-icon">🕐</div>
                        <div>
                            <div class="ci-label">Working Hours</div>
                            <div class="ci-value">Mon - Sun: 8:00 AM - 10:00 PM</div>
                        </div>
                    </div>
                </div>
                <div class="contact-form animate-on-scroll">
                    <h3> Book Appointment</h3>
                    <form id="bookingForm">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Your Name</label>
                                <input type="text" placeholder="Enter your name" required>
                            </div>
                            <div class="form-group">
                                <label>Phone Number</label>
                                <input type="tel" placeholder="Your phone number" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Service Type</label>
                            <select required>
                                <option value="">Select a service</option>
                                <option>Full Body Massage</option>
                                <option>Man to Man Massage</option>
                                <option>Deep Tissue Massage</option>
                                <option>Swedish Massage</option>
                            </select>
                        </div>
                        <div class="form-row">
                            <div class="form-group">
                                <label>Preferred Date</label>
                                <input type="date" required>
                            </div>
                            <div class="form-group">
                                <label>Preferred Time</label>
                                <select required>
                                    <option value="">Select time</option>
                                    <option>Morning (8AM - 12PM)</option>
                                    <option>Afternoon (12PM - 4PM)</option>
                                    <option>Evening (4PM - 8PM)</option>
                                    <option>Night (8PM - 10PM)</option>
                                </select>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>Service Location</label>
                            <select required>
                                <option value="">Where would you like?</option>
                                <option>At Studio — Pachora</option>
                                <option>Home Service — Pachora</option>
                                <option>Home Service — Outside Pachora</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Special Requests</label>
                            <textarea placeholder="Any specific requirements or health conditions..."></textarea>
                        </div>
                        <button type="submit" class="form-submit">Book Appointment →</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-grid">
                <div class="footer-brand">
                    <a href="#" class="logo"><span>KS</span> Massage</a>
                    <p>Professional body massage services by Kadir Shah in Pachora, Maharashtra. Offering home service across all Maharashtra. Your wellness is our priority.</p>
                    <div class="footer-social">
                        <a href="#" title="Facebook">f</a>
                        <a href="#" title="Instagram">📷</a>
                        <a href="https://wa.me/917757806307" title="WhatsApp"></a>
                    </div>
                </div>
                <div class="footer-col">
                    <h4>Quick Links</h4>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#about">About</a></li>
                        <li><a href="#services">Services</a></li>
                        <li><a href="#pricing">Pricing</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Services</h4>
                    <ul>
                        <li><a href="#services">Full Body Massage</a></li>
                        <li><a href="#services">Man to Man Massage</a></li>
                        <li><a href="#services">Deep Tissue Massage</a></li>
                        <li><a href="#services">Swedish Massage</a></li>
                        <li><a href="#services">Home Service</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Contact</h4>
                    <ul>
                        <li><a href="tel:7757806307">📞 7757806307</a></li>
                        <li><a href="#">📍 Pachora, Maharashtra</a></li>
                        <li><a href="https://wa.me/917757806307">💬 WhatsApp Us</a></li>
                        <li><a href="#">🕐 8AM - 10PM Daily</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>© 2026 Kadir Shah Massage Services. All Rights Reserved.</p>
                <p>Designed with ❤️ in <a href="#">Pachora, Maharashtra</a></p>
            </div>
        </div>
    </footer>

    <!-- WhatsApp Float -->
    <a href="https://wa.me/917757806307?text=Hello%20Kadir%20bhai!%20I%20want%20to%20book%20a%20massage%20session." class="whatsapp-float" target="_blank" title="Chat on WhatsApp">💬</a>

    <!-- Back to Top -->
    <a href="#home" class="back-to-top" id="backToTop">↑</a>

    <script>
        // Navbar scroll effect
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 80) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Hamburger menu
        const hamburger = document.getElementById('hamburger');
        const mobileMenu = document.getElementById('mobileMenu');

        hamburger.addEventListener('click', () => {
            hamburger.classList.toggle('active');
            mobileMenu.classList.toggle('active');
            document.body.style.overflow = mobileMenu.classList.contains('active') ? 'hidden' : '';
        });

        function closeMenu() {
            hamburger.classList.remove('active');
            mobileMenu.classList.remove('active');
            document.body.style.overflow = '';
        }

        // Back to top
        const backToTop = document.getElementById('backToTop');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 500) {
                backToTop.classList.add('visible');
            } else {
                backToTop.classList.remove('visible');
            }
        });

        // Animate on scroll
        const observerOptions = {
            threshold: 0.15,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach((entry, index) => {
                if (entry.isIntersecting) {
                    setTimeout(() => {
                        entry.target.classList.add('animated');
                    }, index * 100);
                    observer.unobserve(entry.target);
                }
            });
        }, observerOptions);

        document.querySelectorAll('.animate-on-scroll').forEach(el => {
            observer.observe(el);
        });

        // Counter animation
        function animateCounters() {
            const counters = document.querySelectorAll('.stat-number[data-count]');
            counters.forEach(counter => {
                const target = parseInt(counter.getAttribute('data-count'));
                const duration = 2000;
                const step = target / (duration / 16);
                let current = 0;

                const updateCounter = () => {
                    current += step;
                    if (current < target) {
                        counter.textContent = Math.floor(current) + '+';
                        requestAnimationFrame(updateCounter);
                    } else {
                        counter.textContent = target + '+';
                    }
                };

                updateCounter();
            });
        }

        const statsObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    animateCounters();
                    statsObserver.unobserve(entry.target);
                }
            });
        }, { threshold: 0.5 });

        const statsBar = document.querySelector('.stats-bar');
        if (statsBar) statsObserver.observe(statsBar);

        // Form submission
        document.getElementById('bookingForm').addEventListener('submit', function(e) {
            e.preventDefault();

            const formData = new FormData(this);
            const name = this.querySelector('input[type="text"]').value;
            const phone = this.querySelector('input[type="tel"]').value;

            const message = `Hello Kadir bhai! %0A%0AI want to book a massage session.%0AName: ${name}%0APhone: ${phone}`;

            window.open(`https://wa.me/917757806307?text=${message}`, '_blank');

            // Show success
            const btn = this.querySelector('.form-submit');
            const originalText = btn.textContent;
            btn.textContent = '✓ Booking Sent!';
            btn.style.background = '#25d366';
            setTimeout(() => {
                btn.textContent = originalText;
                btn.style.background = '';
                this.reset();
            }, 3000);
        });

        // Smooth scroll for all anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    e.preventDefault();
                    const offsetTop = target.offsetTop - 80;
                    window.scrollTo({
                        top: offsetTop,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>
```
