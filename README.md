<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LPOTEL Digital Solutions - Your Loyal Partner in Digital Innovation</title>
    <!-- Load Tailwind CSS --><script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Configure Tailwind for custom colors and Inter font --><script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'lpotel-dark-blue': '#22408D', // Brand Blue (Accent)
                        'lpotel-green': '#3FA139',    // Brand Green (Primary Action)
                        'lpotel-light-blue': '#4D6BBF', 
                        'lpotel-light-green': '#65C25F',
                        // --- BRIGHT THEME COLORS ---
                        'lpotel-bg-light': '#F3F4F6', // Main Body Background (Light Gray)
                        'lpotel-text-dark': '#1F2937', // Dark Text for High Contrast
                        'lpotel-card-bg': '#FFFFFF', // Pure White for Cards/Header
                        'lpotel-input-bg': '#E5E7EB', // Slightly darker input background
                        'lpotel-button-text': '#1F1F1F', // Dark text for buttons (from old bg-dark)
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        headline: ['Montserrat', 'sans-serif'], 
                    },
                }
            }
        }
    </script>
    
    <!-- Load Inter font and Montserrat --><link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&family=Montserrat:wght@700;900&display=swap" rel="stylesheet">
    
    <style>
        /* Base styles - INVERTED FOR BRIGHTNESS */
        body {
            font-family: 'Inter', sans-serif;
            background-color:#F3F4F6; /* lpotel-bg-light */
            color: #1F2937; /* lpotel-text-dark */
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #E5E7EB; /* Light gray track */
        }
        ::-webkit-scrollbar-thumb {
            background: #3FA139; /* lpotel-green */
            border-radius: 4px;
        }
        /* Button animation */
        .btn-primary {
            transition: all 0.3s ease;
        }
        .btn-primary:hover {
            /* Stronger shadow for better lift on bright background */
            box-shadow: 0 6px 20px rgba(63, 161, 57, 0.5); 
            transform: translateY(-2px);
        }
        /* Adjusting form input focus ring to match new colors */
        .focus-ring-lpotel:focus {
            border-color: #3FA139; /* lpotel-green */
            box-shadow: 0 0 0 3px rgba(63, 161, 57, 0.5); 
            outline: none;
        }

        /* Styles for the background SVG shapes */
        .bg-shape {
            position: absolute;
            z-index: 0; /* Ensures it's behind content */
            pointer-events: none; /* Allows clicks to pass through */
            overflow: hidden; /* Prevent shapes from extending too far */
        }

        /* Specific styles for Hero section background shape */
        .hero-bg-shape {
            top: 0;
            left: 0;
            width: 100%;
            height: 100%; /* Covers the hero section */
            opacity: 0.1; /* Subtle effect */
        }

        /* Specific styles for footer background shape */
        .footer-bg-shape {
            bottom: 0;
            left: 0;
            width: 100%;
            height: 200px; /* Adjust height as needed */
            opacity: 0.08; /* Very subtle */
        }

        /* Add relative positioning to sections that need these absolute shapes */
        #home, footer {
            position: relative;
        }

        /* Ensure content is above the shapes */
        #home > *, footer > * {
            position: relative;
            z-index: 1;
        }

    </style>
</head>
<body>

    <!-- Notification Modal/Message Box --><div id="notification-modal" class="hidden fixed inset-0 bg-black bg-opacity-75 z-50 flex items-center justify-center p-4" onclick="document.getElementById('notification-modal').classList.add('hidden')">
        <div class="bg-lpotel-card-bg border-t-4 border-lpotel-green rounded-lg shadow-2xl p-6 max-w-sm mx-auto transform transition-all duration-300 scale-100" onclick="event.stopPropagation()">
            <h3 class="text-xl font-bold text-lpotel-green mb-3" id="notification-title">Success!</h3>
            <p class="text-lpotel-text-dark mb-4" id="notification-message">Your request has been submitted.</p>
            <button class="w-full bg-lpotel-green text-lpotel-button-text font-semibold py-2 rounded-lg hover:bg-lpotel-light-green transition" onclick="document.getElementById('notification-modal').classList.add('hidden')">
                Close
            </button>
        </div>
    </div>
    
    <!-- Navigation Bar (Light background with soft shadow) --><header class="sticky top-0 z-40 bg-lpotel-card-bg/95 backdrop-blur-sm shadow-md border-b border-gray-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            
            <!-- Company Name in Navigation (Styled with Fonts) --><a href="#" class="text-2xl font-extrabold tracking-tight text-lpotel-text-dark flex items-center">
                <span class="font-headline text-lpotel-dark-blue text-3xl font-black mr-1">LPOTEL</span> 
                <span class="font-headline text-lpotel-text-dark text-xl font-bold hidden sm:inline">DIGITAL SOLUTIONS</span>
            </a>
            
            <!-- Navigation Links (Hidden on mobile) --><nav class="hidden md:flex space-x-8">
                <a href="#home" class="text-lpotel-text-dark hover:text-lpotel-green transition duration-200">Home</a>
                <a href="#services" class="text-lpotel-text-dark hover:text-lpotel-green transition duration-200">Services</a>
                <a href="#appointment" class="text-lpotel-text-dark hover:text-lpotel-green transition duration-200">Book Now</a>
                <a href="#contact" class="text-lpotel-text-dark hover:text-lpotel-green transition duration-200">Contact</a>
            </nav>
            
            <!-- Mobile Menu Button (Hamburger) --><button id="mobile-menu-button" class="md:hidden text-lpotel-text-dark hover:text-lpotel-green focus:outline-none">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
            </button>
        </div>
        
        <!-- Mobile Menu (Dropdown) --><div id="mobile-menu" class="hidden md:hidden bg-lpotel-card-bg/90 shadow-xl border-t border-gray-200">
            <nav class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#home" class="block px-3 py-2 rounded-md text-base font-medium text-lpotel-text-dark hover:bg-gray-100">Home</a>
                <a href="#services" class="block px-3 py-2 rounded-md text-base font-medium text-lpotel-text-dark hover:bg-gray-100">Services</a>
                <a href="#appointment" class="block px-3 py-2 rounded-md text-base font-medium text-lpotel-text-dark hover:bg-gray-100">Book Now</a>
                <a href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-lpotel-text-dark hover:bg-gray-100">Contact</a>
            </nav>
        </div>
    </header>

    <main>
        
        <!-- Hero Section (Company Name Styled with Fonts) --><section id="home" class="py-20 md:py-32 text-center max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 bg-lpotel-bg-light relative overflow-hidden">
            <!-- Background Shapes for Hero Section --><svg class="bg-shape hero-bg-shape" viewBox="0 0 1440 320" preserveAspectRatio="none">
                <path fill="#22408D" fill-opacity="0.1" d="M0,192L60,192C120,192,240,192,360,170.7C480,149,600,107,720,112C840,117,960,160,1080,176C1200,192,1320,176,1380,168L1440,160L1440,0L1380,0C1320,0,1200,0,1080,0C960,0,840,0,720,0C600,0,480,0,360,0C240,0,120,0,60,0L0,0Z"></path>
                <path fill="#3FA139" fill-opacity="0.08" d="M0,224L60,202.7C120,181,240,139,360,144C480,149,600,203,720,208C840,213,960,171,1080,160C1200,149,1320,171,1380,181.3L1440,192L1440,0L1380,0C1320,0,1200,0,1080,0C960,0,840,0,720,0C600,0,480,0,360,0C240,0,120,0,60,0L0,0Z"></path>
            </svg>
            
            <h1 class="text-5xl md:text-7xl font-extrabold leading-tight mb-6 flex flex-col items-center relative z-10">
                <span class="font-headline text-lpotel-dark-blue text-7xl md:text-8xl font-black">LPOTEL</span>
                <span class="font-headline text-lpotel-green text-3xl md:text-4xl font-bold -mt-2">DIGITAL SOLUTIONS</span>
            </h1>
            <p class="text-xl md:text-2xl text-lpotel-text-dark mb-8 max-w-3xl mx-auto relative z-10">
                Your loyal partner in digital innovation
            </p>
            <a href="#services" class="btn-primary inline-block bg-lpotel-green text-lpotel-button-text font-bold py-3 px-8 rounded-full text-lg hover:bg-lpotel-light-green transition duration-300 shadow-md relative z-10">
                Explore Our Solutions
            </a>
            
        </section>

        <!-- Services Section --><section id="services" class="py-20 bg-lpotel-card-bg border-t border-b border-gray-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-bold text-center mb-12 text-lpotel-text-dark">
                    What We Build
                </h2>
                
                <div class="grid md:grid-cols-2 gap-8">
                    
                    <!-- Service Card: Website Design & Development --><div class="bg-lpotel-card-bg p-8 rounded-3xl shadow-xl border border-gray-200 hover:shadow-2xl hover:border-lpotel-light-green transition duration-300">
                        <div class="text-lpotel-green mb-4">
                            <!-- SVG Icon: Laptop/Monitor --><svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1l-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
                        </div>
                        <h3 class="text-2xl font-semibold text-lpotel-text-dark mb-3">Website Design & Development</h3>
                        <p class="text-gray-600">
                            From blazing-fast landing pages to complex e-commerce platforms, we craft responsive, user-centric websites that perform flawlessly on every device and drive business results.
                        </p>
                        <a href="#appointment" class="mt-4 text-lpotel-light-blue hover:text-lpotel-dark-blue inline-flex items-center font-medium transition">
                            Start a Website Project &rarr;
                        </a>
                    </div>
                    
                    <!-- Service Card: App Design & Building --><div class="bg-lpotel-card-bg p-8 rounded-3xl shadow-xl border border-gray-200 hover:shadow-2xl hover:border-lpotel-light-green transition duration-300">
                        <div class="text-lpotel-green mb-4">
                            <!-- SVG Icon: Mobile Phone --><svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z"></path></svg>
                        </div>
                        <h3 class="text-2xl font-semibold text-lpotel-text-dark mb-3">Custom App Design & Building</h3>
                        <p class="text-gray-600">
                            We design intuitive, high-impact mobile and desktop applications. Our process ensures a seamless user experience (UX) and beautiful user interface (UI) from concept to launch.
                        </p>
                        <a href="#appointment" class="mt-4 text-lpotel-light-blue hover:text-lpotel-dark-blue inline-flex items-center font-medium transition">
                            Develop a Custom App &rarr;
                        </a>
                    </div>

                </div>
            </div>
        </section>

        <!-- Appointment Booking Section (Alternating background for depth) --><section id="appointment" class="py-20 bg-lpotel-bg-light">
            <div class="max-w-xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-bold text-center mb-4 text-lpotel-text-dark">
                    Book an Appointment
                </h2>
                <p class="text-center text-gray-600 mb-8">
                    Schedule a free consultation with one of our lead designers to discuss your digital vision.
                </p>
                
                <!-- Card for the form is pure white --><div class="bg-lpotel-card-bg p-8 rounded-3xl shadow-xl border border-gray-200">
                    <form id="appointmentForm" onsubmit="handleFormSubmission(event, 'Appointment Booked', 'Thank you for booking a design consultation! We will confirm your details and time slot shortly.')">
                        
                        <div class="mb-4">
                            <label for="name" class="block text-lpotel-text-dark font-medium mb-2">Your Full Name</label>
                            <input type="text" id="name" name="name" required class="w-full p-3 rounded-xl bg-lpotel-input-bg border border-gray-300 focus-ring-lpotel text-lpotel-text-dark">
                        </div>

                        <div class="mb-4">
                            <label for="email" class="block text-lpotel-text-dark font-medium mb-2">Email Address</label>
                            <input type="email" id="email" name="email" required class="w-full p-3 rounded-xl bg-lpotel-input-bg border border-gray-300 focus-ring-lpotel text-lpotel-text-dark">
                        </div>

                        <div class="mb-4">
                            <label for="service_type" class="block text-lpotel-text-dark font-medium mb-2">Service Interest</label>
                            <select id="service_type" name="service_type" required class="w-full p-3 rounded-xl bg-lpotel-input-bg border border-gray-300 focus-ring-lpotel text-lpotel-text-dark">
                                <option value="" disabled selected>Select a Service</option>
                                <option value="Website Design">Website Design & Strategy</option>
                                <option value="App Building">App Development & UI/UX</option>
                                <option value="General Inquiry">General Digital Consultation</option>
                            </select>
                        </div>
                        
                        <div class="mb-6">
                            <label for="notes" class="block text-lpotel-text-dark font-medium mb-2">Project Brief/Notes</label>
                            <textarea id="notes" name="notes" rows="4" class="w-full p-3 rounded-xl bg-lpotel-input-bg border border-gray-300 focus-ring-lpotel text-lpotel-text-dark" placeholder="Tell us about your project..."></textarea>
                        </div>

                        <button type="submit" class="btn-primary w-full bg-lpotel-green text-lpotel-button-text font-bold py-3 rounded-xl text-lg hover:bg-lpotel-light-green transition duration-300 shadow-md">
                            Book My Consultation
                        </button>
                    </form>
                </div>
            </div>
        </section>
        
        <!-- Contact / Other Options Section (Alternating background for depth) --><section id="contact" class="py-20 bg-lpotel-card-bg border-t border-gray-200">
            <div class="max-w-xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-bold text-center mb-4 text-lpotel-text-dark">
                    General Inquiry / Other Options
                </h2>
                <p class="text-center text-gray-600 mb-8">
                    Have a different need? Get in touch with our operations team directly.
                </p>
                
                <!-- Card for the form is white --><div class="bg-lpotel-card-bg p-8 rounded-3xl shadow-xl border border-gray-200">
                    <form id="inquiryForm" onsubmit="handleFormSubmission(event, 'Inquiry Sent', 'We have received your message and will respond to your inquiry within 24 hours.')">
                        
                        <div class="mb-4">
                            <label for="contact_name" class="block text-lpotel-text-dark font-medium mb-2">Name</label>
                            <input type="text" id="contact_name" name="contact_name" required class="w-full p-3 rounded-xl bg-lpotel-input-bg border border-gray-300 focus-ring-lpotel text-lpotel-text-dark">
                        </div>

                        <div class="mb-4">
                            <label for="contact_email" class="block text-lpotel-text-dark font-medium mb-2">Email</label>
                            <input type="email" id="contact_email" name="contact_email" required class="w-full p-3 rounded-xl bg-lpotel-input-bg border border-gray-300 focus-ring-lpotel text-lpotel-text-dark">
                        </div>
                        
                        <div class="mb-6">
                            <label for="message" class="block text-lpotel-text-dark font-medium mb-2">Your Message</label>
                            <textarea id="message" name="message" rows="5" required class="w-full p-3 rounded-xl bg-lpotel-input-bg border border-gray-300 focus-ring-lpotel text-lpotel-text-dark" placeholder="I am interested in X or Y..."></textarea>
                        </div>

                        <button type="submit" class="btn-primary w-full bg-lpotel-green text-lpotel-button-text font-bold py-3 rounded-xl text-lg hover:bg-lpotel-light-green transition duration-300 shadow-md">
                            Send Message
                        </button>
                    </form>
                </div>
            </div>
        </section>

    </main>
    
    <!-- Footer --><footer class="bg-lpotel-card-bg border-t border-gray-200 mt-10 relative overflow-hidden">
        <!-- Background Shape for Footer --><svg class="bg-shape footer-bg-shape" viewBox="0 0 1440 320" preserveAspectRatio="none">
            <path fill="#22408D" fill-opacity="0.06" d="M0,128L60,117.3C120,107,240,85,360,90.7C480,96,600,128,720,133.3C840,139,960,117,1080,106.7C1200,96,1320,96,1380,96L1440,96L1440,320L1380,320C1320,320,1200,320,1080,320C960,320,840,320,720,320C600,320,480,320,360,320C240,320,120,320,60,320L0,320Z"></path>
        </svg>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 md:flex md:justify-between md:items-center text-center relative z-10">
            
            <p class="text-gray-500 text-sm">
                &copy; 2024 LPOTEL Digital Solutions. All rights reserved.
            </p>
            
            <div class="flex justify-center space-x-6 mt-4 md:mt-0">
                <a href="#services" class="text-lpotel-text-dark hover:text-lpotel-green transition">Services</a>
                <a href="#appointment" class="text-lpotel-text-dark hover:text-lpotel-green transition">Careers</a>
                <a href="#contact" class="text-lpotel-text-dark hover:text-lpotel-green transition">Privacy</a>
            </div>
        </div>
    </footer>

    <script>
        // --- JavaScript for Interactive Functionality ---

        /**
         * Generic function to show the custom notification modal 
         * instead of using alert().
         * @param {string} title The title for the modal.
         * @param {string} message The main message content.
         */
        function showNotification(title, message) {
            document.getElementById('notification-title').innerText = title;
            document.getElementById('notification-message').innerText = message;
            document.getElementById('notification-modal').classList.remove('hidden');
        }

        /**
         * Handles form submissions by preventing default action, simulating data sending,
         * and showing a success message.
         * @param {Event} event The form submission event.
         * @param {string} successTitle The title for the success notification.
         * @param {string} successMessage The message for the success notification.
         */
        function handleFormSubmission(event, successTitle, successMessage) {
            event.preventDefault(); // Stop the form from submitting normally
            
            const form = event.target;
            const formData = new FormData(form);
            
            // In a real application, you would send this data to a server here:
            // fetch('/api/submit', { method: 'POST', body: formData });
            
            console.log("Form Data Submitted:");
            for (let [key, value] of formData.entries()) {
                console.log(`${key}: ${value}`);
            }
            
            // 1. Show Success Notification
            showNotification(successTitle, successMessage);
            
            // 2. Clear the form fields
            form.reset();
        }

        // --- Mobile Menu Toggle ---
        document.getElementById('mobile-menu-button').addEventListener('click', () => {
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu when a link is clicked
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                document.getElementById('mobile-menu').classList.add('hidden');
            });
        });
        
    </script>

</body>
</html>
