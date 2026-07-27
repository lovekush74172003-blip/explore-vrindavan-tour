#Explore vrindavan tour 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Explore Vrindavan Tour | Experience the Divine Beauty of Braj</title>
    <meta name="description" content="Book affordable and luxury taxi services, hotel bookings, and spiritual tour packages for Vrindavan, Mathura, Gokul, Govardhan, Barsana, Agra and Delhi with Explore Vrindavan Tour.">
    <meta name="keywords" content="Vrindavan Tour, Mathura Vrindavan Tour Packages, Taxi Service in Vrindavan, Braj Darshan, Prem Mandir, Banke Bihari">
    
    <!-- Google Fonts & FontAwesome -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --white: #FFFFFF;
            --saffron: #FF9933;
            --royal-blue: #0B4F9C;
            --gold: #D4AF37;
            --dark: #1E1E1E;
            --light-bg: #F8F9FA;
            --transition: all 0.3s ease-in-out;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: var(--light-bg);
            color: var(--dark);
            overflow-x: hidden;
        }

        h1, h2, h3, h4, .brand-font {
            font-family: 'Playfair Display', serif;
        }

        /* Utility Classes */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            color: var(--royal-blue);
            margin-bottom: 10px;
            font-weight: 700;
        }

        .section-subtitle {
            text-align: center;
            color: var(--saffron);
            font-weight: 600;
            margin-bottom: 50px;
            font-size: 1.1rem;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* Buttons */
        .btn {
            display: inline-block;
            padding: 12px 28px;
            border-radius: 50px;
            font-weight: 600;
            text-decoration: none;
            cursor: pointer;
            transition: var(--transition);
            border: none;
            font-size: 1rem;
            text-align: center;
        }

        .btn-saffron {
            background-color: var(--saffron);
            color: var(--white);
            box-shadow: 0 4px 15px rgba(255, 153, 51, 0.4);
        }

        .btn-saffron:hover {
            background-color: #e88522;
            transform: translateY(-3px);
        }

        .btn-gold {
            background-color: var(--gold);
            color: var(--white);
            box-shadow: 0 4px 15px rgba(212, 175, 55, 0.4);
        }

        .btn-gold:hover {
            background-color: #bfa030;
            transform: translateY(-3px);
        }

        .btn-whatsapp {
            background-color: #25D366;
            color: var(--white);
            box-shadow: 0 4px 15px rgba(37, 211, 102, 0.4);
        }

        .btn-whatsapp:hover {
            background-color: #1ebe5d;
            transform: translateY(-3px);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--white);
            color: var(--white);
        }

        .btn-outline:hover {
            background: var(--white);
            color: var(--royal-blue);
            transform: translateY(-3px);
        }

        /* Sticky Navigation */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            background: rgba(11, 79, 156, 0.95);
            backdrop-filter: blur(10px);
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            transition: var(--transition);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
        }

        .logo {
            color: var(--white);
            font-size: 1.5rem;
            font-weight: 700;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo span {
            color: var(--saffron);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 25px;
            align-items: center;
        }

        .nav-links a {
            color: var(--white);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: var(--transition);
        }

        .nav-links a:hover {
            color: var(--saffron);
        }

        .menu-toggle {
            display: none;
            color: var(--white);
            font-size: 1.8rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(11, 79, 156, 0.5), rgba(0, 0, 0, 0.7)), url('https://images.unsplash.com/photo-1607151814332-bc69aa1ef4bb?auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
            display: flex;
            align-items: center;
            text-align: center;
            color: var(--white);
            padding-top: 80px;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            color: var(--white);
            text-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }

        .hero h1 span {
            color: var(--saffron);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            color: #f1f1f1;
        }

        .hero-btns {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
        }

        /* About Us */
        .about-section {
            padding: 100px 0;
            background: var(--white);
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about-text h3 {
            font-size: 2rem;
            color: var(--royal-blue);
            margin-bottom: 20px;
        }

        .about-text p {
            color: #555;
            line-height: 1.8;
            margin-bottom: 25px;
        }

        .features-list {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            list-style: none;
        }

        .features-list li {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 500;
            color: var(--dark);
        }

        .features-list i {
            color: var(--saffron);
            font-size: 1.2rem;
        }

        .about-img img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }

        /* Why Choose Us */
        .why-us {
            padding: 100px 0;
            background: var(--light-bg);
        }

        .why-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .why-card {
            background: var(--white);
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            transition: var(--transition);
            border-bottom: 4px solid var(--saffron);
        }

        .why-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 35px rgba(11, 79, 156, 0.1);
        }

        .why-card i {
            font-size: 2.5rem;
            color: var(--royal-blue);
            margin-bottom: 20px;
        }

        .why-card h4 {
            font-size: 1.2rem;
            margin-bottom: 10px;
            color: var(--dark);
        }

        .why-card p {
            color: #666;
            font-size: 0.9rem;
            line-height: 1.6;
        }

        /* Popular Destinations */
        .destinations {
            padding: 100px 0;
            background: var(--white);
        }

        .dest-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .dest-card {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            height: 350px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        .dest-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .dest-card:hover img {
            transform: scale(1.1);
        }

        .dest-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            display: flex;
            align-items: flex-end;
            padding: 25px;
        }

        .dest-overlay h4 {
            color: var(--white);
            font-size: 1.4rem;
        }

        /* Tour Packages */
        .packages {
            padding: 100px 0;
            background: var(--light-bg);
        }

        .packages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .package-card {
            background: var(--white);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            display: flex;
            flex-direction: column;
            transition: var(--transition);
            border: 1px solid rgba(0,0,0,0.05);
        }

        .package-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(11, 79, 156, 0.15);
        }

        .package-header {
            background: var(--royal-blue);
            color: var(--white);
            padding: 25px;
            text-align: center;
        }

        .package-header h3 {
            font-size: 1.5rem;
            margin-bottom: 5px;
        }

        .package-header .duration {
            color: var(--saffron);
            font-weight: 600;
            font-size: 0.95rem;
        }

        .package-body {
            padding: 25px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .package-body ul {
            list-style: none;
            margin-bottom: 25px;
        }

        .package-body ul li {
            padding: 8px 0;
            border-bottom: 1px solid #eee;
            color: #555;
            font-size: 0.95rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .package-body ul li i {
            color: var(--saffron);
            font-size: 0.8rem;
        }

        .package-footer {
            text-align: center;
        }

        .price {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--royal-blue);
            margin-bottom: 15px;
        }

        /* Taxi Booking */
        .taxi-section {
            padding: 100px 0;
            background: var(--white);
        }

        .taxi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 30px;
        }

        .taxi-card {
            background: var(--light-bg);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            text-align: center;
            padding: 25px;
            transition: var(--transition);
        }

        .taxi-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
        }

        .taxi-card img {
            width: 100%;
            height: 160px;
            object-fit: contain;
            margin-bottom: 15px;
        }

        .taxi-card h4 {
            font-size: 1.3rem;
            color: var(--royal-blue);
            margin-bottom: 15px;
        }

        .taxi-features {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px;
            margin-bottom: 20px;
        }

        .taxi-feature-badge {
            background: rgba(11, 79, 156, 0.1);
            color: var(--royal-blue);
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 500;
        }

        /* Hotel Booking */
        .hotel-section {
            padding: 100px 0;
            background: var(--light-bg);
        }

        .hotel-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .hotel-card {
            background: var(--white);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            transition: var(--transition);
        }

        .hotel-card:hover {
            transform: translateY(-5px);
        }

        .hotel-img {
            height: 200px;
            width: 100%;
            object-fit: cover;
        }

        .hotel-content {
            padding: 20px;
            text-align: center;
        }

        .hotel-content h4 {
            font-size: 1.2rem;
            color: var(--royal-blue);
            margin-bottom: 10px;
        }

        .hotel-content p {
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }

        /* Gallery */
        .gallery-section {
            padding: 100px 0;
            background: var(--white);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .gallery-item {
            border-radius: 15px;
            overflow: hidden;
            height: 250px;
            position: relative;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        /* Customer Reviews */
        .reviews-section {
            padding: 100px 0;
            background: var(--light-bg);
        }

        .reviews-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .review-card {
            background: var(--white);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            position: relative;
        }

        .stars {
            color: #FFD700;
            margin-bottom: 15px;
            font-size: 1.1rem;
        }

        .review-card p {
            color: #555;
            font-style: italic;
            line-height: 1.6;
            margin-bottom: 20px;
        }

        .reviewer {
            font-weight: 600;
            color: var(--royal-blue);
        }

        /* FAQ Section */
        .faq-section {
            padding: 100px 0;
            background: var(--white);
        }

        .faq-container {
            max-width: 800px;
            margin: 0 auto;
        }

        .faq-item {
            background: var(--light-bg);
            border-radius: 10px;
            margin-bottom: 15px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.03);
        }

        .faq-question {
            padding: 20px;
            font-weight: 600;
            color: var(--royal-blue);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .faq-answer {
            padding: 0 20px 20px 20px;
            color: #555;
            line-height: 1.6;
            display: none;
        }

        .faq-item.active .faq-answer {
            display: block;
        }

        .faq-question i {
            transition: var(--transition);
        }

        .faq-item.active .faq-question i {
            transform: rotate(180deg);
        }

        /* Contact Section */
        .contact-section {
            padding: 100px 0;
            background: var(--light-bg);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
        }

        .contact-info h3 {
            font-size: 2rem;
            color: var(--royal-blue);
            margin-bottom: 20px;
        }

        .contact-info p {
            color: #666;
            margin-bottom: 30px;
            line-height: 1.6;
        }

        .contact-details {
            list-style: none;
            margin-bottom: 30px;
        }

        .contact-details li {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 15px;
            color: var(--dark);
            font-weight: 500;
        }

        .contact-details i {
            color: var(--saffron);
            font-size: 1.2rem;
        }

        .contact-form {
            background: var(--white);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.08);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
            transition: var(--transition);
        }

        .form-control:focus {
            border-color: var(--royal-blue);
            box-shadow: 0 0 5px rgba(11, 79, 156, 0.2);
        }

        textarea.form-control {
            resize: vertical;
            height: 120px;
        }

        /* Footer */
        footer {
            background: var(--royal-blue);
            color: var(--white);
            padding: 60px 0 20px 0;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-col h4 {
            font-size: 1.3rem;
            margin-bottom: 20px;
            color: var(--saffron);
        }

        .footer-col p {
            color: #ddd;
            line-height: 1.6;
            margin-bottom: 20px;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 10px;
        }

        .footer-links a {
            color: #ddd;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--saffron);
            padding-left: 5px;
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: #ccc;
            font-size: 0.9rem;
        }

        /* Floating WhatsApp Icon */
