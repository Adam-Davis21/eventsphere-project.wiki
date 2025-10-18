Welcome to the eventsphere-project wiki!
'''html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EventSphere - MVP Prototype</title>
    <!-- Tailwind CSS for rapid styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts for a professional look -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* Custom styles to complement Tailwind */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f1f5f9; /* slate-100 */
        }
        .page { display: none; }
        .page.active {
            display: block;
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .modal-backdrop { background-color: rgba(0, 0, 0, 0.6); }
        .hero-bg {
             background-image: url('https://i.pinimg.com/736x/c3/10/31/c31031b201e7f2919c53e92f9749cccd.jpg');
             background-size: cover;
             background-position: center;
        }
        .nav-link {
            transition: color 0.3s;
        }
    </style>
</head>
<body class="antialiased text-slate-800">

    <!-- ===================================== -->
    <!-- =========== MAIN NAV BAR ============ -->
    <!-- ===================================== -->
    <nav id="main-nav" class="bg-white/80 backdrop-blur-md shadow-sm sticky top-0 z-40">
        <div class="max-w-6xl mx-auto px-4">
            <div class="flex justify-between items-center h-16">
                <!-- Logo -->
                <a href="#" data-page="home-page" class="nav-page-link text-2xl font-bold text-teal-600">EventSphere</a>
                
                <!-- Desktop Menu -->
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#" data-page="home-page" class="nav-page-link nav-link text-slate-600 hover:text-teal-600">Home</a>
                    <a href="#" data-page="dashboard-page" class="nav-page-link nav-link text-slate-600 hover:text-teal-600">Dashboard</a>
                    <a href="#" data-page="about-page" class="nav-page-link nav-link text-slate-600 hover:text-teal-600">About</a>
                    <a href="#" data-page="contact-page" class="nav-page-link nav-link text-slate-600 hover:text-teal-600">Contact</a>
                </div>

                <!-- Login Button (Desktop) -->
                <div class="hidden md:block">
                     <button id="nav-login-btn" class="bg-teal-600 text-white font-semibold py-2 px-5 rounded-lg hover:bg-teal-700 transition duration-300 shadow-sm">Login</button>
                </div>

                <!-- Mobile Menu Button -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-button" class="text-slate-600 hover:text-teal-600 focus:outline-none">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden">
            <a href="#" data-page="home-page" class="nav-page-link block py-2 px-4 text-sm text-slate-600 hover:bg-teal-50">Home</a>
            <a href="#" data-page="dashboard-page" class="nav-page-link block py-2 px-4 text-sm text-slate-600 hover:bg-teal-50">Dashboard</a>
            <a href="#" data-page="about-page" class="nav-page-link block py-2 px-4 text-sm text-slate-600 hover:bg-teal-50">About</a>
            <a href="#" data-page="contact-page" class="nav-page-link block py-2 px-4 text-sm text-slate-600 hover:bg-teal-50">Contact</a>
            <div class="px-4 py-2">
                 <button id="mobile-nav-login-btn" class="w-full bg-teal-600 text-white font-semibold py-2 px-5 rounded-lg hover:bg-teal-700 transition duration-300 shadow-sm">Login</button>
            </div>
        </div>
    </nav>


    <!-- Main Application Container -->
    <div id="app" class="max-w-6xl mx-auto p-4 md:p-8">

        <!-- ===================================== -->
        <!-- =========== HOME PAGE =============== -->
        <!-- ===================================== -->
        <div id="home-page" class="page">
             <header class="hero-bg text-white text-center py-24 md:py-40 rounded-xl md:-mt-8">
                <div class="bg-black/50 p-6 md:p-8 rounded-xl inline-block mx-4">
                    <h1 class="text-3xl md:text-6xl font-bold mb-4">EVENTSPHERE</h1>
                    <p class="text-md md:text-xl mb-8">Your all-in-one event planning dashboard.</p>
                    <button id="explore-btn" class="bg-teal-500 text-white font-bold py-3 px-8 rounded-lg text-lg hover:bg-teal-600 transition duration-300">Get Started</button>
                </div>
            </header>
        </div>
        
        <!-- Placeholder Pages -->
        <div id="about-page" class="page text-center py-20"><h1 class="text-4xl font-bold">About Us</h1><p class="mt-4 text-slate-500">Information about EventSphere coming soon.</p></div>
        <div id="contact-page" class="page text-center py-20"><h1 class="text-4xl font-bold">Contact Us</h1><p class="mt-4 text-slate-500">Contact details coming soon.</p></div>


        <!-- ===================================== -->
        <!-- =========== LOGIN PAGE ============== -->
        <!-- ===================================== -->
        <div id="login-page" class="page">
            <div class="bg-white p-6 sm:p-8 rounded-xl shadow-lg max-w-md mx-auto">
                 <div class="bg-teal-800 text-white p-6 sm:p-8 rounded-lg">
                    <h1 class="text-3xl font-bold text-center mb-2">Login</h1>
                    <p class="text-center text-teal-200 mb-8">Sign in to continue</p>
                    <form id="login-form">
                        <div class="mb-4">
                            <label for="login-email" class="block text-sm font-medium text-teal-100 mb-1">Email</label>
                            <input type="email" id="login-email" value="host@test.com" class="w-full px-4 py-2 border bg-teal-700 border-teal-600 text-white rounded-lg focus:outline-none focus:ring-2 focus:ring-teal-400" required>
                        </div>
                        <div class="mb-6">
                            <label for="login-password" class="block text-sm font-medium text-teal-100 mb-1">Password</label>
                            <input type="password" id="login-password" value="password123" class="w-full px-4 py-2 border bg-teal-700 border-teal-600 text-white rounded-lg focus:outline-none focus:ring-2 focus:ring-teal-400" required>
                        </div>
                        <button type="submit" class="w-full bg-teal-500 font-semibold py-2.5 rounded-lg hover:bg-teal-600 transition duration-300">Login</button>
                    </form>
                    <p class="text-center text-sm text-teal-200 mt-6">
                        Don't have an account? <a href="#" id="show-register-link" class="font-medium text-white hover:underline">Sign Up</a>
                    </p>
                </div>
            </div>
        </div>

        <!-- ===================================== -->
        <!-- ========= REGISTRATION PAGE ========= -->
        <!-- ===================================== -->
        <div id="register-page" class="page">
            <div class="bg-white p-6 sm:p-8 rounded-xl shadow-lg max-w-md mx-auto">
                 <div class="bg-teal-800 text-white p-6 sm:p-8 rounded-lg">
                    <h1 class="text-3xl font-bold text-center mb-2">Create New Account</h1>
                    <p class="text-center text-teal-200 mb-8">Join EventSphere today!</p>
                    <form id="register-form">
                         <div class="mb-4">
                            <label for="register-name" class="block text-sm font-medium text-teal-100 mb-1">Full Name</label>
                            <input type="text" id="register-name" class="w-full px-4 py-2 border bg-teal-700 border-teal-600 text-white rounded-lg" required>
                        </div>
                        <div class="mb-4">
                            <label for="register-email" class="block text-sm font-medium text-teal-100 mb-1">Email</label>
                            <input type="email" id="register-email" class="w-full px-4 py-2 border bg-teal-700 border-teal-600 text-white rounded-lg" required>
                        </div>
                        <div class="mb-6">
                            <label for="register-password" class="block text-sm font-medium text-teal-100 mb-1">Password</label>
                            <input type="password" id="register-password" class="w-full px-4 py-2 border bg-teal-700 border-teal-600 text-white rounded-lg" required>
                        </div>
                        <button type="submit" class="w-full bg-teal-500 font-semibold py-2.5 rounded-lg hover:bg-teal-600 transition">Sign Up</button>
                    </form>
                    <p class="text-center text-sm text-teal-200 mt-6">
                        Already registered? <a href="#" id="show-login-link" class="font-medium text-white hover:underline">Login</a>
                    </p>
                </div>
            </div>
        </div>

        <!-- ===================================== -->
        <!-- ========= DASHBOARD PAGE ============ -->
        <!-- ===================================== -->
        <div id="dashboard-page" class="page">
            <header class="flex flex-col md:flex-row justify-between items-center mb-8 gap-4">
                <div>
                    <h1 class="text-3xl font-bold text-slate-900">Events Dashboard</h1>
                    <p class="text-slate-500" id="welcome-message"></p>
                </div>
                <div class="flex items-center self-stretch md:self-center">
                    <button id="logout-btn" class="text-sm font-medium text-slate-600 hover:text-teal-600 mr-6">Logout</button>
                    <button id="show-create-event-modal-btn" class="bg-teal-600 text-white font-semibold py-2 px-5 rounded-lg hover:bg-teal-700 transition duration-300 shadow-sm">
                        + Create Event
                    </button>
                </div>
            </header>
            <main id="event-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Event cards will be injected here by JavaScript -->
            </main>
        </div>

    </div> <!-- End App Container -->

    <!-- ===================================== -->
    <!-- ====== CREATE EVENT MODAL =========== -->
    <!-- ===================================== -->
    <div id="create-event-modal" class="modal-backdrop fixed inset-0 z-50 flex items-center justify-center hidden p-4">
        <div class="bg-white p-8 rounded-xl shadow-2xl w-full max-w-lg">
            <h2 class="text-2xl font-bold mb-6">Create a New Event</h2>
            <form id="create-event-form">
                <div class="mb-4">
                    <label for="new-event-name" class="block text-sm font-medium text-slate-600 mb-1">Event Name</label>
                    <input type="text" id="new-event-name" class="w-full px-4 py-2 border border-slate-300 rounded-lg" required>
                </div>
                 <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
                    <div>
                        <label for="new-event-date" class="block text-sm font-medium text-slate-600 mb-1">Event Date</label>
                        <input type="date" id="new-event-date" class="w-full px-4 py-2 border border-slate-300 rounded-lg" required>
                    </div>
                    <div>
                        <label for="new-event-time" class="block text-sm font-medium text-slate-600 mb-1">Event Time</label>
                        <input type="time" id="new-event-time" class="w-full px-4 py-2 border border-slate-300 rounded-lg" required>
                    </div>
                </div>
                <div class="mb-6">
                    <label for="new-event-description" class="block text-sm font-medium text-slate-600 mb-1">Description</label>
                    <textarea id="new-event-description" rows="3" class="w-full px-4 py-2 border border-slate-300 rounded-lg"></textarea>
                </div>
                <div class="flex justify-end gap-4">
                    <button type="button" id="cancel-create-event-btn" class="text-slate-600 font-medium py-2 px-4 rounded-lg hover:bg-slate-100">Cancel</button>
                    <button type="submit" class="bg-teal-600 text-white font-semibold py-2 px-4 rounded-lg hover:bg-teal-700">Create Event</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ===================================== -->
    <!-- ====== EVENT DETAILS MODAL ========== -->
    <!-- ===================================== -->
    <div id="event-details-modal" class="modal-backdrop fixed inset-0 z-50 flex items-center justify-center hidden p-4">
        <div class="bg-slate-50 p-6 md:p-8 rounded-xl shadow-2xl w-full max-w-5xl max-h-[90vh] flex flex-col">
            <header class="mb-6 flex justify-between items-center flex-shrink-0">
                <div>
                    <h1 id="event-detail-title" class="text-2xl md:text-3xl font-bold text-slate-900"></h1>
                    <p id="event-detail-info" class="text-slate-500"></p>
                </div>
                <button id="close-details-modal-btn" class="text-4xl font-light text-slate-400 hover:text-slate-800 transition-colors">&times;</button>
            </header>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 overflow-y-auto flex-grow">
                <!-- Guest List Section -->
                <div class="bg-white p-6 rounded-xl shadow-lg">
                    <h2 class="text-xl font-bold mb-4 flex items-center">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" /></svg>
                        Guest List
                    </h2>
                    <form id="add-guest-form" class="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-4">
                        <input type="text" id="guest-name" placeholder="Guest Name" class="col-span-1 px-3 py-2 border border-slate-300 rounded-lg text-sm" required>
                        <input type="email" id="guest-email" placeholder="Guest Email" class="col-span-1 px-3 py-2 border border-slate-300 rounded-lg text-sm" required>
                        <button type="submit" class="col-span-full sm:col-span-2 bg-teal-500 text-white font-semibold py-2 px-3 rounded-lg text-sm hover:bg-teal-600">Add Guest</button>
                    </form>
                    <ul id="guest-list" class="space-y-3 pr-2">
                        <!-- Guest items will be injected here -->
                    </ul>
                </div>

                <!-- Task Checklist Section -->
                <div class="bg-white p-6 rounded-xl shadow-lg">
                    <h2 class="text-xl font-bold mb-4 flex items-center">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01" /></svg>
                        Checklist
                    </h2>
                    <form id="add-task-form" class="flex gap-2 mb-4">
                        <input type="text" id="task-text" placeholder="New Task Description" class="flex-grow px-3 py-2 border border-slate-300 rounded-lg text-sm" required>
                        <button type="submit" class="bg-teal-500 text-white font-semibold py-2 px-3 rounded-lg text-sm hover:bg-teal-600">+</button>
                    </form>
                    <ul id="task-list" class="space-y-3 pr-2">
                        <!-- Task items will be injected here -->
                    </ul>
                </div>
            </div>
        </div>
    </div>


    <!-- ===================================== -->
    <!-- =========== JAVASCRIPT ============== -->
    <!-- ===================================== -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            
            // =====================================
            // =========== STATE & DATA ============
            // =====================================
            
            let state = {
                currentUser: null,
                currentPage: 'home-page',
                currentEventId: null,
            };

            const db = {
                init() {
                    if (!localStorage.getItem('users')) {
                        localStorage.setItem('users', JSON.stringify([
                            { id: 1, name: 'Test Host', email: 'host@test.com', password: 'password123' }
                        ]));
                    }
                    if (!localStorage.getItem('events')) {
                         localStorage.setItem('events', JSON.stringify([
                            { id: 101, userId: 1, name: 'Annual Tech Summit', date: '2025-10-26', time: '09:00', description: 'A summit for tech enthusiasts.' },
                            { id: 102, userId: 1, name: 'Project Alpha Launch', date: '2025-11-15', time: '18:30', description: 'Celebrating the launch of Project Alpha.' }
                        ]));
                    }
                    if (!localStorage.getItem('guests')) {
                        localStorage.setItem('guests', JSON.stringify([
                            { id: 201, eventId: 101, name: 'Alice Smith', email: 'alice@test.com', rsvp: 'Attending' },
                        ]));
                    }
                    if (!localStorage.getItem('tasks')) {
                        localStorage.setItem('tasks', JSON.stringify([
                            { id: 301, eventId: 101, text: 'Book keynote speaker', done: true },
                        ]));
                    }
                },
                getData: (key) => JSON.parse(localStorage.getItem(key) || '[]'),
                saveData: (key, data) => localStorage.setItem(key, JSON.stringify(data)),
            };

            // =====================================
            // =========== UI & RENDERING ==========
            // =====================================
            
            const ui = {
                pages: document.querySelectorAll('.page'),
                mainNav: document.getElementById('main-nav'),
                mobileMenu: document.getElementById('mobile-menu'),
                createModal: document.getElementById('create-event-modal'),
                detailsModal: document.getElementById('event-details-modal'),
                
                showPage(pageId) {
                    this.pages.forEach(page => page.classList.remove('active'));
                    const activePage = document.getElementById(pageId);
                    if (activePage) activePage.classList.add('active');
                    state.currentPage = pageId;

                    if (pageId === 'login-page' || pageId === 'register-page') {
                        this.mainNav.style.display = 'none';
                    } else {
                        this.mainNav.style.display = 'block';
                    }
                    // Hide mobile menu on page change
                    this.mobileMenu.classList.add('hidden');
                },

                showCreateModal() { this.createModal.classList.remove('hidden'); },
                hideCreateModal() { this.createModal.classList.add('hidden'); },
                showDetailsModal() { this.detailsModal.classList.remove('hidden'); },
                hideDetailsModal() { this.detailsModal.classList.add('hidden'); },

                renderDashboard() {
                    const eventList = document.getElementById('event-list');
                    if (!state.currentUser) { handleLogout(); return; }
                    const currentUserData = db.getData('users').find(u => u.email === state.currentUser);
                    if (!currentUserData) { handleLogout(); return; }


                    document.getElementById('welcome-message').textContent = `Welcome back, ${currentUserData.name}!`;
                    const userEvents = db.getData('events').filter(event => event.userId === currentUserData.id);
                    eventList.innerHTML = '';

                    if (userEvents.length === 0) {
                        eventList.innerHTML = `<p class="col-span-full text-center text-slate-500 py-10">You have no events. Create one to get started!</p>`;
                        return;
                    }

                    userEvents.forEach(event => {
                        const card = document.createElement('div');
                        card.className = 'event-card bg-white p-6 rounded-xl shadow-md hover:shadow-xl hover:-translate-y-1 transition-all duration-300 cursor-pointer';
                        card.dataset.eventId = event.id;
                        card.innerHTML = `
                            <div class="flex justify-between items-start">
                                <div>
                                    <h3 class="font-bold text-lg mb-1 truncate">${event.name}</h3>
                                    <p class="text-slate-500 text-sm">${new Date(event.date + 'T00:00:00').toLocaleDateString('en-US', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' })}</p>
                                </div>
                                <button data-delete-event-id="${event.id}" class="delete-event-btn text-2xl font-light text-slate-400 hover:text-red-500 transition-colors">&times;</button>
                            </div>
                        `;
                        eventList.appendChild(card);
                    });
                },

                renderEventDetails(eventId) {
                    state.currentEventId = eventId;
                    const event = db.getData('events').find(e => e.id === eventId);
                    if (!event) { return; }

                    document.getElementById('event-detail-title').textContent = event.name;
                    const eventDateTime = new Date(event.date + 'T' + event.time);
                    document.getElementById('event-detail-info').textContent = `${eventDateTime.toDateString()} at ${eventDateTime.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})} - ${event.description}`;

                    this.renderGuestList(eventId);
                    this.renderTaskList(eventId);
                    this.showDetailsModal();
                },

                renderGuestList(eventId) {
                    const guestList = document.getElementById('guest-list');
                    const eventGuests = db.getData('guests').filter(g => g.eventId === eventId);
                    guestList.innerHTML = '';

                    if (eventGuests.length === 0) {
                        guestList.innerHTML = `<li class="text-center text-sm text-slate-400 p-4">No guests added yet.</li>`;
                    } else {
                         eventGuests.forEach(guest => {
                            const li = document.createElement('li');
                            li.className = 'flex items-center justify-between bg-slate-100 p-3 rounded-lg flex-wrap';
                            li.innerHTML = `
                                <div class="mb-2 w-full sm:w-auto sm:mb-0">
                                    <p class="font-medium">${guest.name}</p>
                                    <p class="text-xs text-slate-500">${guest.email}</p>
                                </div>
                                <div class="flex items-center gap-2 w-full sm:w-auto">
                                    <select data-guest-id="${guest.id}" class="rsvp-status flex-grow text-sm border-0 rounded-md bg-slate-200 focus:ring-0">
                                        <option value="Pending" ${guest.rsvp === 'Pending' ? 'selected' : ''}>Pending</option>
                                        <option value="Attending" ${guest.rsvp === 'Attending' ? 'selected' : ''}>Attending</option>
                                        <option value="Declined" ${guest.rsvp === 'Declined' ? 'selected' : ''}>Declined</option>
                                    </select>
                                    <button data-guest-id="${guest.id}" class="delete-guest-btn text-xl font-light text-slate-400 hover:text-red-500">&times;</button>
                                </div>
                            `;
                            guestList.appendChild(li);
                        });
                    }
                },
                
                renderTaskList(eventId) {
                    const taskList = document.getElementById('task-list');
                    const eventTasks = db.getData('tasks').filter(t => t.eventId === eventId);
                    taskList.innerHTML = '';
                    
                    if (eventTasks.length === 0) {
                        taskList.innerHTML = `<li class="text-center text-sm text-slate-400 p-4">No tasks added yet.</li>`;
                    } else {
                        eventTasks.forEach(task => {
                            const li = document.createElement('li');
                            li.className = 'flex items-center justify-between bg-slate-100 p-3 rounded-lg';
                            li.innerHTML = `
                                <div class="flex items-center overflow-hidden mr-2">
                                    <input type="checkbox" data-task-id="${task.id}" class="task-checkbox mr-3 h-4 w-4 rounded border-gray-300 text-teal-600 focus:ring-teal-500 flex-shrink-0" ${task.done ? 'checked' : ''}>
                                    <span class="truncate ${task.done ? 'line-through text-slate-400' : ''}">${task.text}</span>
                                </div>
                                <button data-task-id="${task.id}" class="delete-task-btn text-xl font-light text-slate-400 hover:text-red-500 flex-shrink-0">&times;</button>
                            `;
                            taskList.appendChild(li);
                        });
                    }
                }
            };
            
            // =====================================
            // ============= LOGIC =================
            // =====================================
            
            function handleRegister(e) {
                e.preventDefault();
                const name = document.getElementById('register-name').value;
                const email = document.getElementById('register-email').value;
                const password = document.getElementById('register-password').value;
                const users = db.getData('users');

                if (users.some(u => u.email === email)) {
                    alert('An account with this email already exists.');
                    return;
                }
                const newUser = { id: Date.now(), name, email, password };
                users.push(newUser);
                db.saveData('users', users);
                alert('Account created successfully! Please log in.');
                ui.showPage('login-page');
            }

            function handleLogin(e) {
                e.preventDefault();
                const email = document.getElementById('login-email').value;
                const password = document.getElementById('login-password').value;
                const user = db.getData('users').find(u => u.email === email && u.password === password);

                if (user) {
                    state.currentUser = user.email;
                    localStorage.setItem('currentUser', user.email);
                    ui.renderDashboard();
                    ui.showPage('dashboard-page');
                } else {
                    alert('Invalid credentials. Please try again.');
                }
            }
            
            function handleLogout() {
                state.currentUser = null;
                localStorage.removeItem('currentUser');
                document.getElementById('login-form').reset();
                ui.showPage('home-page');
            }
            
            function handleCreateEvent(e) {
                e.preventDefault();
                const newEvent = {
                    id: Date.now(),
                    userId: db.getData('users').find(u => u.email === state.currentUser).id,
                    name: document.getElementById('new-event-name').value,
                    date: document.getElementById('new-event-date').value,
                    time: document.getElementById('new-event-time').value,
                    description: document.getElementById('new-event-description').value,
                };
                const events = db.getData('events');
                events.push(newEvent);
                db.saveData('events', events);
                document.getElementById('create-event-form').reset();
                ui.hideCreateModal();
                ui.renderDashboard();
            }

            function handleDeleteEvent(eventId) {
                if (!confirm('Are you sure you want to delete this event and all its data?')) return;
                db.saveData('events', db.getData('events').filter(e => e.id !== eventId));
                db.saveData('guests', db.getData('guests').filter(g => g.eventId !== eventId));
                db.saveData('tasks', db.getData('tasks').filter(t => t.eventId !== eventId));
                ui.renderDashboard();
            }

            function handleAddGuest(e) {
                e.preventDefault();
                const name = document.getElementById('guest-name').value;
                const email = document.getElementById('guest-email').value;
                if (!name || !email) return;

                const newGuest = {
                    id: Date.now(), eventId: state.currentEventId, name, email, rsvp: 'Pending'
                };
                const guests = db.getData('guests');
                guests.push(newGuest);
                db.saveData('guests', guests);
                document.getElementById('add-guest-form').reset();
                ui.renderGuestList(state.currentEventId);
            }
            
            function handleUpdateGuest(guestId, newRsvp) {
                const guests = db.getData('guests');
                const guest = guests.find(g => g.id === guestId);
                if (guest) {
                    guest.rsvp = newRsvp;
                    db.saveData('guests', guests);
                }
            }

            function handleDeleteGuest(guestId) {
                db.saveData('guests', db.getData('guests').filter(g => g.id !== guestId));
                ui.renderGuestList(state.currentEventId);
            }

            function handleAddTask(e) {
                e.preventDefault();
                const text = document.getElementById('task-text').value;
                if (!text) return;
                const newTask = {
                    id: Date.now(), eventId: state.currentEventId, text, done: false
                };
                const tasks = db.getData('tasks');
                tasks.push(newTask);
                db.saveData('tasks', tasks);
                document.getElementById('add-task-form').reset();
                ui.renderTaskList(state.currentEventId);
            }
            
            function handleUpdateTask(taskId, isDone) {
                const tasks = db.getData('tasks');
                const task = tasks.find(t => t.id === taskId);
                if (task) {
                    task.done = isDone;
                    db.saveData('tasks', tasks);
                    ui.renderTaskList(state.currentEventId);
                }
            }

            function handleDeleteTask(taskId) {
                db.saveData('tasks', db.getData('tasks').filter(t => t.id !== taskId));
                ui.renderTaskList(state.currentEventId);
            }
            
            // =====================================
            // ========= EVENT LISTENERS ===========
            // =====================================
            
            document.getElementById('login-form').addEventListener('submit', handleLogin);
            document.getElementById('register-form').addEventListener('submit', handleRegister);
            document.getElementById('show-register-link').addEventListener('click', (e) => { e.preventDefault(); ui.showPage('register-page'); });
            document.getElementById('show-login-link').addEventListener('click', (e) => { e.preventDefault(); ui.showPage('login-page'); });
            document.getElementById('logout-btn').addEventListener('click', handleLogout);
            document.getElementById('show-create-event-modal-btn').addEventListener('click', ui.showCreateModal.bind(ui));
            document.getElementById('cancel-create-event-btn').addEventListener('click', ui.hideCreateModal.bind(ui));
            document.getElementById('create-event-form').addEventListener('submit', handleCreateEvent);
            document.getElementById('close-details-modal-btn').addEventListener('click', ui.hideDetailsModal.bind(ui));
            
            document.querySelectorAll('.nav-page-link').forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const pageId = e.target.dataset.page;
                    if (pageId === 'dashboard-page' && !state.currentUser) {
                        ui.showPage('login-page');
                    } else {
                        ui.showPage(pageId);
                    }
                });
            });

            document.getElementById('explore-btn').addEventListener('click', () => {
                if (!state.currentUser) {
                    ui.showPage('login-page');
                } else {
                    ui.showPage('dashboard-page');
                }
            });

            document.getElementById('nav-login-btn').addEventListener('click', () => ui.showPage('login-page'));
            document.getElementById('mobile-nav-login-btn').addEventListener('click', () => ui.showPage('login-page'));
            document.getElementById('mobile-menu-button').addEventListener('click', () => {
                ui.mobileMenu.classList.toggle('hidden');
            });


            document.getElementById('add-guest-form').addEventListener('submit', handleAddGuest);
            document.getElementById('add-task-form').addEventListener('submit', handleAddTask);
            
            document.getElementById('event-list').addEventListener('click', (e) => {
                const card = e.target.closest('.event-card');
                const deleteBtn = e.target.closest('.delete-event-btn');

                if (deleteBtn) {
                    e.stopPropagation();
                    if (confirm('Are you sure you want to delete this event?')) {
                        handleDeleteEvent(parseInt(deleteBtn.dataset.deleteEventId));
                    }
                } else if (card) {
                    ui.renderEventDetails(parseInt(card.dataset.eventId));
                }
            });

            document.getElementById('guest-list').addEventListener('click', (e) => {
                if (e.target.closest('.delete-guest-btn')) {
                    handleDeleteGuest(parseInt(e.target.closest('.delete-guest-btn').dataset.guestId));
                }
            });
             document.getElementById('guest-list').addEventListener('change', (e) => {
                if (e.target.classList.contains('rsvp-status')) {
                    handleUpdateGuest(parseInt(e.target.dataset.guestId), e.target.value);
                }
            });

            document.getElementById('task-list').addEventListener('click', (e) => {
                const deleteBtn = e.target.closest('.delete-task-btn');
                const checkbox = e.target.closest('.task-checkbox');

                if (deleteBtn) {
                    handleDeleteTask(parseInt(deleteBtn.dataset.taskId));
                }
                if (checkbox) {
                    handleUpdateTask(parseInt(checkbox.dataset.taskId), checkbox.checked);
                }
            });

            // =====================================
            // =========== INITIALIZE ==============
            // =====================================
            
            function initApp() {
                db.init();
                const loggedInUser = localStorage.getItem('currentUser');
                if (loggedInUser) {
                    state.currentUser = loggedInUser;
                    ui.showPage('dashboard-page');
                    ui.renderDashboard();
                } else {
                    ui.showPage('home-page');
                }
            }
            
            initApp();
        });
    </script>
</body>
</html>

'''
'''javascript
document.addEventListener('DOMContentLoaded', () => {
            
            // =====================================
            // =========== STATE & DATA ============
            // =====================================
            
            let state = {
                currentUser: null,
                currentPage: 'home-page',
                currentEventId: null,
            };

            const db = {
                init() {
                    if (!localStorage.getItem('users')) {
                        localStorage.setItem('users', JSON.stringify([
                            { id: 1, name: 'Test Host', email: 'host@test.com', password: 'password123' }
                        ]));
                    }
                    if (!localStorage.getItem('events')) {
                         localStorage.setItem('events', JSON.stringify([
                            { id: 101, userId: 1, name: 'Annual Tech Summit', date: '2025-10-26', time: '09:00', description: 'A summit for tech enthusiasts.' },
                            { id: 102, userId: 1, name: 'Project Alpha Launch', date: '2025-11-15', time: '18:30', description: 'Celebrating the launch of Project Alpha.' }
                        ]));
                    }
                    if (!localStorage.getItem('guests')) {
                        localStorage.setItem('guests', JSON.stringify([
                            { id: 201, eventId: 101, name: 'Alice Smith', email: 'alice@test.com', rsvp: 'Attending' },
                        ]));
                    }
                    if (!localStorage.getItem('tasks')) {
                        localStorage.setItem('tasks', JSON.stringify([
                            { id: 301, eventId: 101, text: 'Book keynote speaker', done: true },
                        ]));
                    }
                },
                getData: (key) => JSON.parse(localStorage.getItem(key) || '[]'),
                saveData: (key, data) => localStorage.setItem(key, JSON.stringify(data)),
            };

            // =====================================
            // =========== UI & RENDERING ==========
            // =====================================
            
            const ui = {
                pages: document.querySelectorAll('.page'),
                mainNav: document.getElementById('main-nav'),
                mobileMenu: document.getElementById('mobile-menu'),
                createModal: document.getElementById('create-event-modal'),
                detailsModal: document.getElementById('event-details-modal'),
                
                showPage(pageId) {
                    this.pages.forEach(page => page.classList.remove('active'));
                    const activePage = document.getElementById(pageId);
                    if (activePage) activePage.classList.add('active');
                    state.currentPage = pageId;

                    if (pageId === 'login-page' || pageId === 'register-page') {
                        this.mainNav.style.display = 'none';
                    } else {
                        this.mainNav.style.display = 'block';
                    }
                    // Hide mobile menu on page change
                    this.mobileMenu.classList.add('hidden');
                },

                showCreateModal() { this.createModal.classList.remove('hidden'); },
                hideCreateModal() { this.createModal.classList.add('hidden'); },
                showDetailsModal() { this.detailsModal.classList.remove('hidden'); },
                hideDetailsModal() { this.detailsModal.classList.add('hidden'); },

                renderDashboard() {
                    const eventList = document.getElementById('event-list');
                    if (!state.currentUser) { handleLogout(); return; }
                    const currentUserData = db.getData('users').find(u => u.email === state.currentUser);
                    if (!currentUserData) { handleLogout(); return; }


                    document.getElementById('welcome-message').textContent = `Welcome back, ${currentUserData.name}!`;
                    const userEvents = db.getData('events').filter(event => event.userId === currentUserData.id);
                    eventList.innerHTML = '';

                    if (userEvents.length === 0) {
                        eventList.innerHTML = `<p class="col-span-full text-center text-slate-500 py-10">You have no events. Create one to get started!</p>`;
                        return;
                    }

                    userEvents.forEach(event => {
                        const card = document.createElement('div');
                        card.className = 'event-card bg-white p-6 rounded-xl shadow-md hover:shadow-xl hover:-translate-y-1 transition-all duration-300 cursor-pointer';
                        card.dataset.eventId = event.id;
                        card.innerHTML = `
                            <div class="flex justify-between items-start">
                                <div>
                                    <h3 class="font-bold text-lg mb-1 truncate">${event.name}</h3>
                                    <p class="text-slate-500 text-sm">${new Date(event.date + 'T00:00:00').toLocaleDateString('en-US', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' })}</p>
                                </div>
                                <button data-delete-event-id="${event.id}" class="delete-event-btn text-2xl font-light text-slate-400 hover:text-red-500 transition-colors">&times;</button>
                            </div>
                        `;
                        eventList.appendChild(card);
                    });
                },

                renderEventDetails(eventId) {
                    state.currentEventId = eventId;
                    const event = db.getData('events').find(e => e.id === eventId);
                    if (!event) { return; }

                    document.getElementById('event-detail-title').textContent = event.name;
                    const eventDateTime = new Date(event.date + 'T' + event.time);
                    document.getElementById('event-detail-info').textContent = `${eventDateTime.toDateString()} at ${eventDateTime.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})} - ${event.description}`;

                    this.renderGuestList(eventId);
                    this.renderTaskList(eventId);
                    this.showDetailsModal();
                },

                renderGuestList(eventId) {
                    const guestList = document.getElementById('guest-list');
                    const eventGuests = db.getData('guests').filter(g => g.eventId === eventId);
                    guestList.innerHTML = '';

                    if (eventGuests.length === 0) {
                        guestList.innerHTML = `<li class="text-center text-sm text-slate-400 p-4">No guests added yet.</li>`;
                    } else {
                         eventGuests.forEach(guest => {
                            const li = document.createElement('li');
                            li.className = 'flex items-center justify-between bg-slate-100 p-3 rounded-lg flex-wrap';
                            li.innerHTML = `
                                <div class="mb-2 w-full sm:w-auto sm:mb-0">
                                    <p class="font-medium">${guest.name}</p>
                                    <p class="text-xs text-slate-500">${guest.email}</p>
                                </div>
                                <div class="flex items-center gap-2 w-full sm:w-auto">
                                    <select data-guest-id="${guest.id}" class="rsvp-status flex-grow text-sm border-0 rounded-md bg-slate-200 focus:ring-0">
                                        <option value="Pending" ${guest.rsvp === 'Pending' ? 'selected' : ''}>Pending</option>
                                        <option value="Attending" ${guest.rsvp === 'Attending' ? 'selected' : ''}>Attending</option>
                                        <option value="Declined" ${guest.rsvp === 'Declined' ? 'selected' : ''}>Declined</option>
                                    </select>
                                    <button data-guest-id="${guest.id}" class="delete-guest-btn text-xl font-light text-slate-400 hover:text-red-500">&times;</button>
                                </div>
                            `;
                            guestList.appendChild(li);
                        });
                    }
                },
                
                renderTaskList(eventId) {
                    const taskList = document.getElementById('task-list');
                    const eventTasks = db.getData('tasks').filter(t => t.eventId === eventId);
                    taskList.innerHTML = '';
                    
                    if (eventTasks.length === 0) {
                        taskList.innerHTML = `<li class="text-center text-sm text-slate-400 p-4">No tasks added yet.</li>`;
                    } else {
                        eventTasks.forEach(task => {
                            const li = document.createElement('li');
                            li.className = 'flex items-center justify-between bg-slate-100 p-3 rounded-lg';
                            li.innerHTML = `
                                <div class="flex items-center overflow-hidden mr-2">
                                    <input type="checkbox" data-task-id="${task.id}" class="task-checkbox mr-3 h-4 w-4 rounded border-gray-300 text-teal-600 focus:ring-teal-500 flex-shrink-0" ${task.done ? 'checked' : ''}>
                                    <span class="truncate ${task.done ? 'line-through text-slate-400' : ''}">${task.text}</span>
                                </div>
                                <button data-task-id="${task.id}" class="delete-task-btn text-xl font-light text-slate-400 hover:text-red-500 flex-shrink-0">&times;</button>
                            `;
                            taskList.appendChild(li);
                        });
                    }
                }
            };
            
            // =====================================
            // ============= LOGIC =================
            // =====================================
            
            function handleRegister(e) {
                e.preventDefault();
                const name = document.getElementById('register-name').value;
                const email = document.getElementById('register-email').value;
                const password = document.getElementById('register-password').value;
                const users = db.getData('users');
                const errorEl = document.getElementById('register-error');

                if (users.some(u => u.email === email)) {
                    errorEl.textContent = 'An account with this email already exists.';
                    return;
                }
                const newUser = { id: Date.now(), name, email, password };
                users.push(newUser);
                db.saveData('users', users);
                errorEl.textContent = '';
                document.getElementById('login-success').textContent = 'Account created! Please log in.';
                ui.showPage('login-page');
            }

            function handleLogin(e) {
                e.preventDefault();
                const email = document.getElementById('login-email').value;
                const password = document.getElementById('login-password').value;
                const user = db.getData('users').find(u => u.email === email && u.password === password);
                const errorEl = document.getElementById('login-error');

                if (user) {
                    errorEl.textContent = '';
                    document.getElementById('login-success').textContent = '';
                    state.currentUser = user.email;
                    localStorage.setItem('currentUser', user.email);
                    ui.renderDashboard();
                    ui.showPage('dashboard-page');
                } else {
                    errorEl.textContent = 'Invalid credentials. Please try again.';
                }
            }
            
            function handleLogout() {
                state.currentUser = null;
                localStorage.removeItem('currentUser');
                document.getElementById('login-form').reset();
                ui.showPage('home-page');
            }
            
            function handleCreateEvent(e) {
                e.preventDefault();
                const newEvent = {
                    id: Date.now(),
                    userId: db.getData('users').find(u => u.email === state.currentUser).id,
                    name: document.getElementById('new-event-name').value,
                    date: document.getElementById('new-event-date').value,
                    time: document.getElementById('new-event-time').value,
                    description: document.getElementById('new-event-description').value,
                };
                const events = db.getData('events');
                events.push(newEvent);
                db.saveData('events', events);
                document.getElementById('create-event-form').reset();
                ui.hideCreateModal();
                ui.renderDashboard();
            }

            function handleDeleteEvent(eventId) {
                db.saveData('events', db.getData('events').filter(e => e.id !== eventId));
                db.saveData('guests', db.getData('guests').filter(g => g.eventId !== eventId));
                db.saveData('tasks', db.getData('tasks').filter(t => t.eventId !== eventId));
                ui.renderDashboard();
            }

            function handleAddGuest(e) {
                e.preventDefault();
                const name = document.getElementById('guest-name').value;
                const email = document.getElementById('guest-email').value;
                if (!name || !email) return;

                const newGuest = {
                    id: Date.now(), eventId: state.currentEventId, name, email, rsvp: 'Pending'
                };
                const guests = db.getData('guests');
                guests.push(newGuest);
                db.saveData('guests', guests);
                document.getElementById('add-guest-form').reset();
                ui.renderGuestList(state.currentEventId);
            }
            
            function handleUpdateGuest(guestId, newRsvp) {
                const guests = db.getData('guests');
                const guest = guests.find(g => g.id === guestId);
                if (guest) {
                    guest.rsvp = newRsvp;
                    db.saveData('guests', guests);
                }
            }

            function handleDeleteGuest(guestId) {
                db.saveData('guests', db.getData('guests').filter(g => g.id !== guestId));
                ui.renderGuestList(state.currentEventId);
            }

            function handleAddTask(e) {
                e.preventDefault();
                const text = document.getElementById('task-text').value;
                if (!text) return;
                const newTask = {
                    id: Date.now(), eventId: state.currentEventId, text, done: false
                };
                const tasks = db.getData('tasks');
                tasks.push(newTask);
                db.saveData('tasks', tasks);
                document.getElementById('add-task-form').reset();
                ui.renderTaskList(state.currentEventId);
            }
            
            function handleUpdateTask(taskId, isDone) {
                const tasks = db.getData('tasks');
                const task = tasks.find(t => t.id === taskId);
                if (task) {
                    task.done = isDone;
                    db.saveData('tasks', tasks);
                    ui.renderTaskList(state.currentEventId);
                }
            }

            function handleDeleteTask(taskId) {
                db.saveData('tasks', db.getData('tasks').filter(t => t.id !== taskId));
                ui.renderTaskList(state.currentEventId);
            }
            
            // =====================================
            // ========= EVENT LISTENERS ===========
            // =====================================
            
            document.getElementById('login-form').addEventListener('submit', handleLogin);
            document.getElementById('register-form').addEventListener('submit', handleRegister);
            document.getElementById('show-register-link').addEventListener('click', (e) => { e.preventDefault(); ui.showPage('register-page'); });
            document.getElementById('show-login-link').addEventListener('click', (e) => { e.preventDefault(); ui.showPage('login-page'); });
            document.getElementById('logout-btn').addEventListener('click', handleLogout);
            document.getElementById('show-create-event-modal-btn').addEventListener('click', ui.showCreateModal.bind(ui));
            document.getElementById('cancel-create-event-btn').addEventListener('click', ui.hideCreateModal.bind(ui));
            document.getElementById('create-event-form').addEventListener('submit', handleCreateEvent);
            document.getElementById('close-details-modal-btn').addEventListener('click', ui.hideDetailsModal.bind(ui));
            
            document.querySelectorAll('.nav-page-link').forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const pageId = e.target.dataset.page;
                    if (pageId === 'dashboard-page' && !state.currentUser) {
                        ui.showPage('login-page');
                    } else {
                        ui.showPage(pageId);
                    }
                });
            });

            document.getElementById('explore-btn').addEventListener('click', () => {
                if (!state.currentUser) {
                    ui.showPage('login-page');
                } else {
                    ui.showPage('dashboard-page');
                }
            });

            document.getElementById('nav-login-btn').addEventListener('click', () => ui.showPage('login-page'));
            document.getElementById('mobile-nav-login-btn').addEventListener('click', () => ui.showPage('login-page'));
            document.getElementById('mobile-menu-button').addEventListener('click', () => {
                ui.mobileMenu.classList.toggle('hidden');
            });


            document.getElementById('add-guest-form').addEventListener('submit', handleAddGuest);
            document.getElementById('add-task-form').addEventListener('submit', handleAddTask);
            
            document.getElementById('event-list').addEventListener('click', (e) => {
                const card = e.target.closest('.event-card');
                const deleteBtn = e.target.closest('.delete-event-btn');

                if (deleteBtn) {
                    e.stopPropagation();
                    handleDeleteEvent(parseInt(deleteBtn.dataset.deleteEventId));
                } else if (card) {
                    ui.renderEventDetails(parseInt(card.dataset.eventId));
                }
            });

            document.getElementById('guest-list').addEventListener('click', (e) => {
                if (e.target.closest('.delete-guest-btn')) {
                    handleDeleteGuest(parseInt(e.target.closest('.delete-guest-btn').dataset.guestId));
                }
            });
             document.getElementById('guest-list').addEventListener('change', (e) => {
                if (e.target.classList.contains('rsvp-status')) {
                    handleUpdateGuest(parseInt(e.target.dataset.guestId), e.target.value);
                }
            });

            document.getElementById('task-list').addEventListener('click', (e) => {
                const deleteBtn = e.target.closest('.delete-task-btn');
                const checkbox = e.target.closest('.task-checkbox');

                if (deleteBtn) {
                    handleDeleteTask(parseInt(deleteBtn.dataset.taskId));
                }
                if (checkbox) {
                    handleUpdateTask(parseInt(checkbox.dataset.taskId), checkbox.checked);
                }
            });

            // =====================================
            // =========== INITIALIZE ==============
            // =====================================
            
            function initApp() {
                db.init();
                const loggedInUser = localStorage.getItem('currentUser');
                if (loggedInUser) {
                    state.currentUser = loggedInUser;
                    ui.showPage('dashboard-page');
                    ui.renderDashboard();
                } else {
                    ui.showPage('home-page');
                }
            }
            
            initApp();
        });
'''