<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Attendance & Analytics System</title>
    <!-- Tailwind CSS for modern styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js for data visualization -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Lucide Icons for a clean icon set -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* Tailwind's gray-50 */
        }
        .sidebar {
            transition: transform 0.3s ease-in-out;
        }
        .main-content {
            transition: margin-left 0.3s ease-in-out;
        }
        .stat-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
        .nav-link.active {
            background-color: #4f46e5; /* Tailwind's indigo-600 */
            color: white;
        }
         /* Custom scrollbar for better aesthetics */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="flex h-screen overflow-hidden">

    <!-- Sidebar Navigation -->
    <aside class="w-64 bg-gray-800 text-white flex-shrink-0 flex flex-col">
        <div class="h-16 flex items-center justify-center px-4 border-b border-gray-700">
            <h1 class="text-xl font-bold tracking-wider">AttendSys</h1>
        </div>
        <nav class="flex-1 px-4 py-6 space-y-2">
            <a href="#" onclick="showContent('dashboard')" class="nav-link active flex items-center px-4 py-2.5 rounded-lg hover:bg-gray-700 transition-colors">
                <i data-lucide="layout-dashboard" class="w-5 h-5 mr-3"></i>
                Dashboard
            </a>
            <a href="#" onclick="showContent('students')" class="nav-link flex items-center px-4 py-2.5 rounded-lg hover:bg-gray-700 transition-colors">
                <i data-lucide="users" class="w-5 h-5 mr-3"></i>
                Students
            </a>
            <a href="#" onclick="showContent('classes')" class="nav-link flex items-center px-4 py-2.5 rounded-lg hover:bg-gray-700 transition-colors">
                <i data-lucide="book-open" class="w-5 h-5 mr-3"></i>
                Classes
            </a>
            <a href="#" onclick="showContent('reports')" class="nav-link flex items-center px-4 py-2.5 rounded-lg hover:bg-gray-700 transition-colors">
                <i data-lucide="pie-chart" class="w-5 h-5 mr-3"></i>
                Analytics
            </a>
             <a href="#" onclick="showContent('live')" class="nav-link flex items-center px-4 py-2.5 rounded-lg hover:bg-gray-700 transition-colors">
                <i data-lucide="activity" class="w-5 h-5 mr-3"></i>
                Live Monitor
            </a>
        </nav>
        <div class="px-4 py-4 border-t border-gray-700">
             <a href="#" class="flex items-center px-4 py-2.5 rounded-lg text-gray-400 hover:bg-gray-700 hover:text-white transition-colors">
                <i data-lucide="settings" class="w-5 h-5 mr-3"></i>
                Settings
            </a>
            <a href="#" class="flex items-center px-4 py-2.5 rounded-lg text-gray-400 hover:bg-gray-700 hover:text-white transition-colors">
                <i data-lucide="log-out" class="w-5 h-5 mr-3"></i>
                Logout
            </a>
        </div>
    </aside>

    <!-- Main Content Area -->
    <main class="flex-1 overflow-y-auto">
        <header class="bg-white shadow-sm sticky top-0 z-10">
            <div class="px-6 py-4 flex items-center justify-between">
                <h2 id="page-title" class="text-2xl font-semibold text-gray-800">Dashboard</h2>
                <div class="flex items-center space-x-4">
                    <div class="relative">
                        <i data-lucide="search" class="absolute left-3 top-1/2 -translate-y-1/2 w-5 h-5 text-gray-400"></i>
                        <input type="text" placeholder="Search..." class="pl-10 pr-4 py-2 w-64 border rounded-lg focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                    </div>
                     <i data-lucide="bell" class="w-6 h-6 text-gray-500 cursor-pointer"></i>
                    <img src="https://placehold.co/40x40/E2E8F0/4A5568?text=Admin" alt="Admin" class="w-10 h-10 rounded-full">
                </div>
            </div>
        </header>

        <div class="p-6 space-y-6">

            <!-- Dashboard Content -->
            <div id="dashboard-content">
                <!-- Stat Cards -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="stat-card bg-white p-6 rounded-xl shadow-md transition-all duration-300">
                        <div class="flex items-center justify-between">
                            <div>
                                <p class="text-sm font-medium text-gray-500">Overall Attendance</p>
                                <p class="text-3xl font-bold text-gray-800">92.5%</p>
                            </div>
                            <div class="p-3 bg-indigo-100 rounded-full">
                                <i data-lucide="trending-up" class="w-6 h-6 text-indigo-600"></i>
                            </div>
                        </div>
                    </div>
                    <div class="stat-card bg-white p-6 rounded-xl shadow-md transition-all duration-300">
                        <div class="flex items-center justify-between">
                            <div>
                                <p class="text-sm font-medium text-gray-500">Students Present</p>
                                <p class="text-3xl font-bold text-gray-800">2,150</p>
                            </div>
                             <div class="p-3 bg-green-100 rounded-full">
                                <i data-lucide="user-check" class="w-6 h-6 text-green-600"></i>
                            </div>
                        </div>
                    </div>
                    <div class="stat-card bg-white p-6 rounded-xl shadow-md transition-all duration-300">
                         <div class="flex items-center justify-between">
                            <div>
                                <p class="text-sm font-medium text-gray-500">Students Absent</p>
                                <p class="text-3xl font-bold text-gray-800">172</p>
                            </div>
                            <div class="p-3 bg-red-100 rounded-full">
                                <i data-lucide="user-x" class="w-6 h-6 text-red-600"></i>
                            </div>
                        </div>
                    </div>
                    <div class="stat-card bg-white p-6 rounded-xl shadow-md transition-all duration-300">
                         <div class="flex items-center justify-between">
                            <div>
                                <p class="text-sm font-medium text-gray-500">Low Attendance Alerts</p>
                                <p class="text-3xl font-bold text-gray-800">18</p>
                            </div>
                            <div class="p-3 bg-yellow-100 rounded-full">
                                <i data-lucide="alert-triangle" class="w-6 h-6 text-yellow-600"></i>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Charts -->
                <div class="grid grid-cols-1 lg:grid-cols-5 gap-6 mt-6">
                    <div class="lg:col-span-3 bg-white p-6 rounded-xl shadow-md">
                        <h3 class="text-lg font-semibold text-gray-700 mb-4">Weekly Attendance Trend</h3>
                        <canvas id="weeklyAttendanceChart"></canvas>
                    </div>
                    <div class="lg:col-span-2 bg-white p-6 rounded-xl shadow-md">
                        <h3 class="text-lg font-semibold text-gray-700 mb-4">Attendance by Department</h3>
                        <canvas id="departmentAttendanceChart"></canvas>
                    </div>
                </div>
            </div>

            <!-- Students Content -->
            <div id="students-content" class="hidden">
                 <div class="bg-white p-6 rounded-xl shadow-md">
                    <h3 class="text-xl font-semibold text-gray-700 mb-4">Student Management</h3>
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm text-left text-gray-500">
                            <thead class="text-xs text-gray-700 uppercase bg-gray-50">
                                <tr>
                                    <th scope="col" class="px-6 py-3">Student ID</th>
                                    <th scope="col" class="px-6 py-3">Name</th>
                                    <th scope="col" class="px-6 py-3">Department</th>
                                    <th scope="col" class="px-6 py-3">Overall Attendance</th>
                                    <th scope="col" class="px-6 py-3">Status</th>
                                    <th scope="col" class="px-6 py-3">Action</th>
                                </tr>
                            </thead>
                            <tbody id="student-table-body">
                                <!-- Student data will be dynamically inserted here -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- Classes Content -->
            <div id="classes-content" class="hidden">
                 <div class="bg-white p-6 rounded-xl shadow-md">
                    <h3 class="text-xl font-semibold text-gray-700 mb-4">Class Overview</h3>
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm text-left text-gray-500">
                            <thead class="text-xs text-gray-700 uppercase bg-gray-50">
                                <tr>
                                    <th scope="col" class="px-6 py-3">Course Code</th>
                                    <th scope="col" class="px-6 py-3">Course Name</th>
                                    <th scope="col" class="px-6 py-3">Faculty</th>
                                    <th scope="col" class="px-6 py-3">Department</th>
                                    <th scope="col" class="px-6 py-3">Today's Attendance</th>
                                </tr>
                            </thead>
                             <tbody id="class-table-body">
                                <!-- Class data will be dynamically inserted here -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- Reports/Analytics Content -->
            <div id="reports-content" class="hidden">
                <div class="bg-white p-6 rounded-xl shadow-md">
                    <h3 class="text-xl font-semibold text-gray-700 mb-4">Detailed Analytics</h3>
                    <p class="text-gray-600">This section would contain advanced filters, date range selectors, and options to export reports in PDF or CSV formats. You could visualize trends over months, compare different classes, or identify chronically absent students.</p>
                </div>
            </div>
            
            <!-- Live Monitor Content -->
            <div id="live-content" class="hidden">
                <div class="bg-white p-6 rounded-xl shadow-md">
                    <h3 class="text-xl font-semibold text-gray-700 mb-4">Live Attendance Monitor</h3>
                    <p class="text-gray-600 mb-4">Simulating live attendance marking. In a real system, this would update in real-time as students scan QR codes or use RFID cards.</p>
                    <div id="live-feed" class="h-80 overflow-y-auto bg-gray-900 text-green-400 font-mono p-4 rounded-lg">
                        <!-- Live feed entries will be added here -->
                    </div>
                </div>
            </div>

        </div>
    </main>

    <script>
        // Initialize Lucide Icons
        lucide.createIcons();

        // Mock Data for demonstration
        const mockStudents = [
            { id: 'STU001', name: 'Aarav Sharma', dept: 'Computer Science', attendance: 95, status: 'Good' },
            { id: 'STU002', name: 'Riya Patel', dept: 'Mechanical Eng.', attendance: 88, status: 'Good' },
            { id: 'STU003', name: 'Vikram Singh', dept: 'Civil Eng.', attendance: 92, status: 'Good' },
            { id: 'STU004', name: 'Ananya Gupta', dept: 'Computer Science', attendance: 74, status: 'At Risk' },
            { id: 'STU005', name: 'Rohan Mehta', dept: 'Electrical Eng.', attendance: 65, status: 'Poor' },
            { id: 'STU006', name: 'Priya Reddy', dept: 'Computer Science', attendance: 98, status: 'Good' },
        ];
        
        const mockClasses = [
            { code: 'CS101', name: 'Intro to Programming', faculty: 'Dr. A. Kumar', dept: 'Computer Science', attendance: '96%' },
            { code: 'ME203', name: 'Thermodynamics', faculty: 'Prof. S. Verma', dept: 'Mechanical Eng.', attendance: '91%' },
            { code: 'CE301', name: 'Structural Analysis', faculty: 'Dr. M. Desai', dept: 'Civil Eng.', attendance: '88%' },
            { code: 'EE105', name: 'Basic Electronics', faculty: 'Prof. R. Iyer', dept: 'Electrical Eng.', attendance: '93%' },
        ];

        // Navigation Logic
        const contentDivs = document.querySelectorAll('main > .p-6 > div');
        const navLinks = document.querySelectorAll('.nav-link');
        const pageTitle = document.getElementById('page-title');

        function showContent(id) {
            contentDivs.forEach(div => {
                div.classList.add('hidden');
            });
            document.getElementById(id + '-content').classList.remove('hidden');

            navLinks.forEach(link => {
                link.classList.remove('active');
            });
            const activeLink = document.querySelector(.nav-link[onclick="showContent('${id}')"]);
            activeLink.classList.add('active');

            pageTitle.textContent = activeLink.textContent.trim();
        }

        // Chart.js Initialization on DOM load
        document.addEventListener('DOMContentLoaded', () => {
            // Weekly Attendance Chart
            const weeklyCtx = document.getElementById('weeklyAttendanceChart').getContext('2d');
            new Chart(weeklyCtx, {
                type: 'bar',
                data: {
                    labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'],
                    datasets: [{
                        label: 'Attendance %',
                        data: [91, 93, 95, 94, 92, 88],
                        backgroundColor: 'rgba(79, 70, 229, 0.8)',
                        borderColor: 'rgba(79, 70, 229, 1)',
                        borderWidth: 1,
                        borderRadius: 5
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: false,
                            min: 80,
                            max: 100
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        }
                    }
                }
            });

            // Department Attendance Chart
            const departmentCtx = document.getElementById('departmentAttendanceChart').getContext('2d');
            new Chart(departmentCtx, {
                type: 'doughnut',
                data: {
                    labels: ['Computer Sci', 'Mechanical', 'Civil', 'Electrical'],
                    datasets: [{
                        label: 'Attendance',
                        data: [94, 91, 89, 93],
                        backgroundColor: [
                            'rgba(79, 70, 229, 0.8)',
                            'rgba(34, 197, 94, 0.8)',
                            'rgba(234, 179, 8, 0.8)',
                            'rgba(239, 68, 68, 0.8)',
                        ],
                        borderColor: '#fff',
                        borderWidth: 2
                    }]
                },
                 options: {
                    responsive: true,
                    maintainAspectRatio: false,
                }
            });

            // Populate Student Table
            const studentTableBody = document.getElementById('student-table-body');
            mockStudents.forEach(student => {
                const statusColor = student.status === 'Good' ? 'bg-green-100 text-green-800' :
                                    student.status === 'At Risk' ? 'bg-yellow-100 text-yellow-800' :
                                    'bg-red-100 text-red-800';
                
                const row = `
                    <tr class="bg-white border-b hover:bg-gray-50">
                        <td class="px-6 py-4 font-medium text-gray-900">${student.id}</td>
                        <td class="px-6 py-4">${student.name}</td>
                        <td class="px-6 py-4">${student.dept}</td>
                        <td class="px-6 py-4">${student.attendance}%</td>
                        <td class="px-6 py-4">
                            <span class="px-2 py-1 text-xs font-medium rounded-full ${statusColor}">${student.status}</span>
                        </td>
                        <td class="px-6 py-4">
                            <button class="font-medium text-indigo-600 hover:underline">View</button>
                        </td>
                    </tr>
                `;
                studentTableBody.innerHTML += row;
            });
            
            // Populate Class Table
            const classTableBody = document.getElementById('class-table-body');
            mockClasses.forEach(cls => {
                const row = `
                    <tr class="bg-white border-b hover:bg-gray-50">
                        <td class="px-6 py-4 font-medium text-gray-900">${cls.code}</td>
                        <td class="px-6 py-4">${cls.name}</td>
                        <td class="px-6 py-4">${cls.faculty}</td>
                        <td class="px-6 py-4">${cls.dept}</td>
                        <td class="px-6 py-4 font-semibold">${cls.attendance}</td>
                    </tr>
                `;
                classTableBody.innerHTML += row;
            });
            
            // Simulate Live Feed
            const liveFeed = document.getElementById('live-feed');
            setInterval(() => {
                const randomStudent = mockStudents[Math.floor(Math.random() * mockStudents.length)];
                const randomClass = mockClasses[Math.floor(Math.random() * mockClasses.length)];
                const time = new Date().toLocaleTimeString();
                const logEntry = document.createElement('p');
                logEntry.innerHTML = [${time}] <span class="text-yellow-400">SUCCESS:</span> Attendance marked for ${randomStudent.name} (${randomStudent.id}) in ${randomClass.code}.;
                liveFeed.prepend(logEntry);
                if (liveFeed.children.length > 50) {
                    liveFeed.removeChild(liveFeed.lastChild);
                }
            }, 2000);
        });
    </script>
</body>
</html># SIH-PROJECT-BY-RUNTIME-TERRORS
