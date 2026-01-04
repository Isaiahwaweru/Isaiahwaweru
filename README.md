<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BlueWave Guest Transfers | Moving Guests the Coastal Way</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary-blue: #1a6da1;
            --secondary-blue: #2a8cc7;
            --accent-teal: #1bb6c1;
            --light-blue: #e8f4fc;
            --sand: #f5f1e6;
            --dark: #333;
            --white: #ffffff;
        }

        body {
            color: var(--dark);
            line-height: 1.6;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header & Navigation */
        header {
            background-color: rgba(255, 255, 255, 0.95);
            box-shadow: 0 2px 15px rgba(0, 0, 0, 0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            color: var(--primary-blue);
            font-size: 28px;
        }

        .logo-text {
            font-size: 26px;
            font-weight: 700;
            color: var(--primary-blue);
        }

        .logo-text span {
            color: var(--accent-teal);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            font-size: 16px;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary-blue);
        }

        .cta-button {
            background-color: var(--primary-blue);
            color: white;
            padding: 10px 25px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            border: 2px solid var(--primary-blue);
        }

        .cta-button:hover {
            background-color: transparent;
            color: var(--primary-blue);
        }

        .mobile-menu {
            display: none;
            font-size: 24px;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(26, 109, 161, 0.85), rgba(27, 182, 193, 0.8)), url('https://images.unsplash.com/photo-1519046904884-53103b34b206?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 180px 0 120px;
            margin-top: 70px;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .hero p {
            font-size: 20px;
            max-width: 700px;
            margin: 0 auto 40px;
        }

        .hero-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn-secondary {
            background-color: transparent;
            color: white;
            border: 2px solid white;
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
        }

        .btn-secondary:hover {
            background-color: white;
            color: var(--primary-blue);
        }

        /* Services Section */
        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 36px;
            color: var(--primary-blue);
            margin-bottom: 15px;
        }

        .section-title p {
            color: #666;
            max-width: 700px;
            margin: 0 auto;
        }

        .services {
            padding: 80px 0;
            background-color: var(--light-blue);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .service-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }

        .service-icon {
            height: 200px;
            background-color: var(--secondary-blue);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 60px;
        }

        .service-content {
            padding: 25px;
        }

        .service-content h3 {
            color: var(--primary-blue);
            margin-bottom: 15px;
            font-size: 22px;
        }

        /* How It Works */
        .how-it-works {
            padding: 80px 0;
            background-color: var(--sand);
        }

        .steps {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-top: 40px;
        }

        .step {
            flex: 1;
            min-width: 250px;
            text-align: center;
            padding: 0 20px;
            margin-bottom: 30px;
        }

        .step-number {
            width: 60px;
            height: 60px;
            background-color: var(--accent-teal);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            font-weight: bold;
            margin: 0 auto 20px;
        }

        /* Fleet Section */
        .fleet {
            padding: 80px 0;
        }

        .fleet-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .vehicle-card {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
        }

        .vehicle-image {
            height: 200px;
            background-color: #ddd;
            background-size: cover;
            background-position: center;
        }

        .vehicle-1 { background-image: url('https://images.unsplash.com/photo-1549399542-7e3f8b79c341?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80'); }
        .vehicle-2 { background-image: url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80'); }
        .vehicle-3 { background-image: url('https://images.unsplash.com/photo-1553440569-bcc63803a83d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80'); }

        .vehicle-info {
            padding: 20px;
            background-color: white;
        }

        .vehicle-info h4 {
            color: var(--primary-blue);
            margin-bottom: 10px;
        }

        /* Booking Form */
        .booking {
            padding: 80px 0;
            background-color: var(--light-blue);
        }

        .booking-form {
            max-width: 800px;
            margin: 0 auto;
            background-color: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
        }

        .form-row {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 20px;
        }

        .form-group {
            flex: 1;
            min-width: 250px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--dark);
        }

        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }

        /* Footer */
        footer {
            background-color: var(--primary-blue);
            color: white;
            padding: 60px 0 30px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            font-size: 20px;
            margin-bottom: 20px;
            color: var(--light-blue);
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
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: white;
        }

        .contact-info {
            margin-bottom: 15px;
        }

        .contact-info i {
            margin-right: 10px;
            color: var(--accent-teal);
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }

        .social-links a:hover {
            background-color: var(--accent-teal);
            transform: translateY(-3px);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #ddd;
            font-size: 14px;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 40px;
            }
            
            .nav-links {
                display: none;
            }
            
            .mobile-menu {
                display: block;
            }
            
            .header-container .cta-button {
                display: none;
            }
        }

        @media (max-width: 768px) {
            .hero {
                padding: 150px 0 80px;
            }
            
            .hero h1 {
                font-size: 32px;
            }
            
            .hero p {
                font-size: 18px;
            }
            
            .section-title h2 {
                font-size: 30px;
            }
            
            .booking-form {
                padding: 25px;
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <div class="logo-icon">
                    <i class="fas fa-water"></i>
                </div>
                <div class="logo-text">Blue<span>Wave</span></div>
            </div>
            
            <div class="mobile-menu">
                <i class="fas fa-bars"></i>
            </div>
            
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#how-it-works">How It Works</a></li>
                <li><a href="#fleet">Our Fleet</a></li>
                <li><a href="#booking">Book Now</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            
            <a href="#booking" class="cta-button">Book a Transfer</a>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <h1>Moving Guests the Coastal Way</h1>
            <p>Experience seamless, comfortable, and reliable transportation along the coast. Whether you're arriving at the airport, heading to your resort, or exploring coastal attractions, BlueWave gets you there in style.</p>
            <div class="hero-buttons">
                <a href="#booking" class="cta-button">Book Now</a>
                <a href="#services" class="btn-secondary">Our Services</a>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title">
                <h2>Our Transfer Services</h2>
                <p>We specialize in coastal guest transportation with a focus on comfort, reliability, and scenic routes.</p>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-plane-arrival"></i>
                    </div>
                    <div class="service-content">
                        <h3>Airport Transfers</h3>
                        <p>Timely pickups and drop-offs at all major coastal airports. Flight tracking ensures we're always on time, even if your flight is delayed.</p>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-hotel"></i>
                    </div>
                    <div class="service-content">
                        <h3>Resort Shuttles</h3>
                        <p>Regular shuttle services between hotels, resorts, and popular coastal attractions. Scheduled or on-demand transfers available.</p>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-umbrella-beach"></i>
                    </div>
                    <div class="service-content">
                        <h3>Coastal Exploration</h3>
                        <p>Day trips and sightseeing transfers along the coastline. Visit beaches, lighthouses, and seaside villages with our knowledgeable drivers.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works Section -->
    <section class="how-it-works" id="how-it-works">
        <div class="container">
            <div class="section-title">
                <h2>How BlueWave Works</h2>
                <p>Getting where you need to go along the coast is simple with our three-step process.</p>
            </div>
            
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Book Your Trip</h3>
                    <p>Book online, via phone, or through our app. Provide your pickup location, destination, and travel time.</p>
                </div>
                
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>Meet Your Driver</h3>
                    <p>Your professional driver will meet you at the designated location with a clean, comfortable vehicle.</p>
                </div>
                
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>Enjoy the Ride</h3>
                    <p>Relax as we take you along scenic coastal routes to your destination. Sit back and enjoy the view.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Fleet Section -->
    <section class="fleet" id="fleet">
        <div class="container">
            <div class="section-title">
                <h2>Our Coastal Fleet</h2>
                <p>Travel in comfort and style with our modern, well-maintained vehicles perfect for coastal journeys.</p>
            </div>
            
            <div class="fleet-grid">
                <div class="vehicle-card">
                    <div class="vehicle-image vehicle-1"></div>
                    <div class="vehicle-info">
                        <h4>Luxury Sedans</h4>
                        <p>Perfect for 1-3 passengers. Premium comfort for airport transfers and business travel along the coast.</p>
                    </div>
                </div>
                
                <div class="vehicle-card">
                    <div class="vehicle-image vehicle-2"></div>
                    <div class="vehicle-info">
                        <h4>Premium Vans</h4>
                        <p>Spacious vehicles for groups of up to 8. Ideal for families or small groups heading to resorts.</p>
                    </div>
                </div>
                
                <div class="vehicle-card">
                    <div class="vehicle-image vehicle-3"></div>
                    <div class="vehicle-info">
                        <h4>Coastal Shuttles</h4>
                        <p>Comfortable shuttles for larger groups. Perfect for hotel transfers and coastal tour groups.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Booking Form -->
    <section class="booking" id="booking">
        <div class="container">
            <div class="section-title">
                <h2>Book Your Coastal Transfer</h2>
                <p>Fill out the form below to reserve your ride. We'll confirm your booking within 30 minutes.</p>
            </div>
            
            <div class="booking-form">
                <form id="transferForm">
                    <div class="form-row">
                        <div class="form-group">
                            <label for="pickup">Pickup Location</label>
                            <input type="text" id="pickup" class="form-control" placeholder="Airport, Hotel, or Address" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="destination">Destination</label>
                            <input type="text" id="destination" class="form-control" placeholder="Hotel, Resort, or Address" required>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label for="date">Pickup Date</label>
                            <input type="date" id="date" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="time">Pickup Time</label>
                            <input type="time" id="time" class="form-control" required>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label for="passengers">Number of Passengers</label>
                            <select id="passengers" class="form-control" required>
                                <option value="">Select</option>
                                <option value="1">1 Passenger</option>
                                <option value="2">2 Passengers</option>
                                <option value="3">3 Passengers</option>
                                <option value="4">4 Passengers</option>
                                <option value="5-8">5-8 Passengers</option>
                                <option value="9+">9+ Passengers</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="vehicle">Preferred Vehicle Type</label>
                            <select id="vehicle" class="form-control">
                                <option value="">Any Available</option>
                                <option value="sedan">Luxury Sedan</option>
                                <option value="van">Premium Van</option>
                                <option value="shuttle">Coastal Shuttle</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label for="name">Full Name</label>
                            <input type="text" id="name" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Email Address</label>
                            <input type="email" id="email" class="form-control" required>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label for="phone">Phone Number</label>
                            <input type="tel" id="phone" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="special">Special Requests</label>
                            <input type="text" id="special" class="form-control" placeholder="Luggage, child seats, scenic route, etc.">
                        </div>
                    </div>
                    
                    <div style="text-align: center; margin-top: 30px;">
                        <button type="submit" class="cta-button" style="border: none; cursor: pointer; font-size: 18px; padding: 15px 40px;">Book My Coastal Transfer</button>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>BlueWave Transfers</h3>
                    <p>Moving guests along the coast with comfort, reliability, and scenic routes since 2015.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-tripadvisor"></i></a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#home">Home</a></li>
                        <li><a href="#services">Services</a></li>
                        <li><a href="#fleet">Our Fleet</a></li>
                        <li><a href="#booking">Book Now</a></li>
                        <li><a href="#">FAQ</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Contact Us</h3>
                    <div class="contact-info">
                        <p><i class="fas fa-map-marker-alt"></i> 123 Coastal Highway, Beach City</p>
                        <p><i class="fas fa-phone"></i> (555) 123-4567</p>
                        <p><i class="fas fa-envelope"></i> info@bluewavetransfers.com</p>
                    </div>
                    <p>24/7 Customer Support Available</p>
                </div>
                
                <div class="footer-column">
                    <h3>Service Areas</h3>
                    <ul class="footer-links">
                        <li>Coastal Airport Transfers</li>
                        <li>Resort Shuttle Services</li>
                        <li>Cruise Port Transfers</li>
                        <li>Beach Hopping Tours</li>
                        <li>Event Transportation</li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 BlueWave Guest Transfers. All rights reserved. | Moving Guests the Coastal Way</p>
            </div>
        </div>
    </footer>

    <script>
        // Simple form submission handling
        document.getElementById('transferForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for your booking request! We will contact you within 30 minutes to confirm your coastal transfer.');
            this.reset();
        });
        
        // Set minimum date to today for booking form
        const today = new Date().toISOString().split('T')[0];
        document.getElementById('date').setAttribute('min', today);
        
        // Mobile menu toggle
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
            navLinks.style.flexDirection = 'column';
            navLinks.style.position = 'absolute';
            navLinks.style.top = '70px';
            navLinks.style.left = '0';
            navLinks.style.width = '100%';
            navLinks.style.backgroundColor = 'white';
            navLinks.style.padding = '20px';
            navLinks.style.boxShadow = '0 10px 15px rgba(0,0,0,0.1)';
        });
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 70,
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    if(window.innerWidth <= 992) {
                        document.querySelector('.nav-links').style.display = 'none';
                    }
                }
            });
        });
    </script>
</body>
</html>
