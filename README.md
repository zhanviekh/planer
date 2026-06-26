<!DOCTYPE html>
<html lang="fa" dir="rtl">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>برنامه‌ریز هفتگی حرفه‌ای</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
         :root {
            --primary-color: #667eea;
            --secondary-color: #764ba2;
            --success-color: #10b981;
            --danger-color: #ef4444;
            --warning-color: #f59e0b;
            --bg-light: #f3f4f6;
            --bg-dark: #1f2937;
            --text-light: #1f2937;
            --text-dark: #f3f4f6;
            --card-light: #ffffff;
            --card-dark: #374151;
            --shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            min-height: 100vh;
            padding: 20px;
            transition: all 0.3s ease;
        }
        
        body.dark-mode {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: var(--card-light);
            border-radius: 20px;
            box-shadow: var(--shadow);
            overflow: hidden;
            transition: all 0.3s ease;
        }
        
        body.dark-mode .container {
            background: var(--card-dark);
            color: var(--text-dark);
        }
        
        .header {
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }
        
        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
        }
        
        .header-controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .week-nav {
            display: flex;
            align-items: center;
            gap: 10px;
            background: rgba(255, 255, 255, 0.2);
            padding: 10px 20px;
            border-radius: 50px;
            backdrop-filter: blur(10px);
        }
        
        .week-nav button {
            background: white;
            color: var(--primary-color);
            border: none;
            padding: 8px 16px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
        }
        
        .week-nav button:hover {
            transform: scale(1.1);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .week-nav span {
            font-size: 1.1em;
            font-weight: bold;
        }
        
        .theme-toggle {
            background: rgba(255, 255, 255, 0.2);
            border: none;
            padding: 10px 20px;
            border-radius: 50px;
            cursor: pointer;
            color: white;
            font-size: 1.2em;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
        }
        
        .theme-toggle:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: scale(1.05);
        }
        
        .stats-bar {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 25px;
            color: white;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }
        
        .stat-card {
            background: rgba(255, 255, 255, 0.2);
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
        }
        
        .stat-card:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.3);
        }
        
        .stat-value {
            font-size: 2.5em;
            font-weight: bold;
            margin: 10px 0;
        }
        
        .stat-label {
            font-size: 0.9em;
            opacity: 0.9;
        }
        
        .progress-bar {
            width: 100%;
            height: 10px;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 10px;
            overflow: hidden;
            margin-top: 10px;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #10b981 0%, #34d399 100%);
            transition: width 0.5s ease;
            border-radius: 10px;
        }
        
        .add-task-section {
            padding: 30px;
            background: var(--bg-light);
            border-bottom: 2px solid #e5e7eb;
        }
        
        body.dark-mode .add-task-section {
            background: #111827;
            border-bottom-color: #374151;
        }
        
        .add-task-form {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr auto;
            gap: 15px;
            align-items: end;
        }
        
        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        
        .form-group label {
            font-weight: bold;
            color: var(--text-light);
            font-size: 0.9em;
        }
        
        body.dark-mode .form-group label {
            color: var(--text-dark);
        }
        
        .form-group input,
        .form-group select {
            padding: 12px 15px;
            border: 2px solid #e5e7eb;
            border-radius: 10px;
            font-size: 1em;
            transition: all 0.3s ease;
            background: white;
        }
        
        body.dark-mode .form-group input,
        body.dark-mode .form-group select {
            background: #1f2937;
            border-color: #4b5563;
            color: var(--text-dark);
        }
        
        .form-group input:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }
        
        .add-btn {
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1em;
            transition: all 0.3s ease;
            white-space: nowrap;
        }
        
        .add-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
        }
        
        .add-btn:active {
            transform: translateY(0);
        }
        
        .week-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            padding: 30px;
        }
        
        .day-card {
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            overflow: hidden;
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }
        
        body.dark-mode .day-card {
            background: #1f2937;
        }
        
        .day-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }
        
        .day-card.today {
            border-color: var(--primary-color);
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
        }
        
        .day-header {
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            color: white;
            padding: 20px;
            text-align: center;
            position: relative;
        }
        
        .day-header h3 {
            font-size: 1.3em;
            margin-bottom: 5px;
        }
        
        .day-date {
            font-size: 0.9em;
            opacity: 0.9;
        }
        
        .day-progress {
            margin-top: 10px;
            font-size: 0.85em;
        }
        
        .tasks-list {
            padding: 20px;
            min-height: 200px;
            max-height: 500px;
            overflow-y: auto;
        }
        
        .task-item {
            background: var(--bg-light);
            padding: 15px;
            margin-bottom: 10px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            gap: 12px;
            transition: all 0.3s ease;
            animation: slideIn 0.3s ease;
            border-right: 4px solid var(--primary-color);
        }
        
        body.dark-mode .task-item {
            background: #374151;
        }
        
        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }
        
        .task-item.completed {
            background: #d1fae5;
            border-right-color: var(--success-color);
            opacity: 0.7;
        }
        
        body.dark-mode .task-item.completed {
            background: #064e3b;
        }
        
        .task-item.failed {
            background: #fee2e2;
            border-right-color: var(--danger-color);
            opacity: 0.7;
        }
        
        body.dark-mode .task-item.failed {
            background: #7f1d1d;
        }
        
        .task-priority {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            flex-shrink: 0;
        }
        
        .priority-high {
            background: var(--danger-color);
        }
        
        .priority-medium {
            background: var(--warning-color);
        }
        
        .priority-low {
            background: var(--success-color);
        }
        
        .task-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 5px;
        }
        
        .task-text {
            font-weight: 500;
            word-break: break-word;
        }
        
        .task-item.completed .task-text {
            text-decoration: line-through;
            color: #6b7280;
        }
        
        .task-meta {
            display: flex;
            gap: 10px;
            font-size: 0.8em;
            color: #6b7280;
        }
        
        .task-category {
            background: rgba(102, 126, 234, 0.1);
            color: var(--primary-color);
            padding: 2px 8px;
            border-radius: 5px;
            font-size: 0.75em;
        }
        
        .task-actions {
            display: flex;
            gap: 8px;
        }
        
        .task-btn {
            width: 32px;
            height: 32px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1.2em;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .task-btn.complete {
            background: #d1fae5;
            color: var(--success-color);
        }
        
        .task-btn.complete:hover {
            background: var(--success-color);
            color: white;
            transform: scale(1.1);
        }
        
        .task-btn.fail {
            background: #fee2e2;
            color: var(--danger-color);
        }
        
        .task-btn.fail:hover {
            background: var(--danger-color);
            color: white;
            transform: scale(1.1);
        }
        
        .task-btn.delete {
            background: #f3f4f6;
            color: #6b7280;
        }
        
        .task-btn.delete:hover {
            background: var(--danger-color);
            color: white;
            transform: scale(1.1);
        }
        
        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: #9ca3af;
        }
        
        .empty-state-icon {
            font-size: 3em;
            margin-bottom: 10px;
        }
        
        .export-section {
            padding: 20px 30px;
            background: var(--bg-light);
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            border-top: 2px solid #e5e7eb;
        }
        
        body.dark-mode .export-section {
            background: #111827;
            border-top-color: #374151;
        }
        
        .export-btn {
            background: white;
            color: var(--primary-color);
            border: 2px solid var(--primary-color);
            padding: 10px 25px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
        }
        
        body.dark-mode .export-btn {
            background: #1f2937;
        }
        
        .export-btn:hover {
            background: var(--primary-color);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(5px);
        }
        
        .modal.active {
            display: flex;
            animation: fadeIn 0.3s ease;
        }
        
        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }
        
        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
            animation: slideUp 0.3s ease;
        }
        
        body.dark-mode .modal-content {
            background: #1f2937;
            color: var(--text-dark);
        }
        
        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .modal-header h2 {
            color: var(--primary-color);
        }
        
        .close-modal {
            background: none;
            border: none;
            font-size: 2em;
            cursor: pointer;
            color: #6b7280;
            transition: all 0.3s ease;
        }
        
        .close-modal:hover {
            color: var(--danger-color);
            transform: rotate(90deg);
        }
        
        .report-section {
            margin-top: 20px;
        }
        
        .report-item {
            display: flex;
            justify-content: space-between;
            padding: 15px;
            background: var(--bg-light);
            border-radius: 10px;
            margin-bottom: 10px;
        }
        
        body.dark-mode .report-item {
            background: #374151;
        }
        
        @media (max-width: 768px) {
            .header h1 {
                font-size: 1.8em;
            }
            .add-task-form {
                grid-template-columns: 1fr;
            }
            .week-grid {
                grid-template-columns: 1fr;
            }
            .stats-bar {
                grid-template-columns: 1fr;
            }
        }
        
         ::-webkit-scrollbar {
            width: 8px;
        }
        
         ::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 10px;
        }
        
         ::-webkit-scrollbar-thumb {
            background: var(--primary-color);
            border-radius: 10px;
        }
        
         ::-webkit-scrollbar-thumb:hover {
            background: var(--secondary-color);
        }
    </style>
</head>

<body>
    <div class="container">
        <div class="header">
            <h1>📅 برنامه‌ریز هفتگی حرفه‌ای</h1>
            <div class="header-controls">
                <div class="week-nav">
                    <button onclick="previousWeek()">◀ هفته قبل</button>
                    <span id="currentWeek">هفته جاری</span>
                    <button onclick="nextWeek()">هفته بعد ▶</button>
                </div>
                <button class="theme-toggle" onclick="toggleTheme()">🌙 حالت شب</button>
            </div>
        </div>

        <div class="stats-bar">
            <div class="stat-card">
                <div class="stat-label">کل کارها</div>
                <div class="stat-value" id="totalTasks">0</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">انجام شده</div>
                <div class="stat-value" id="completedTasks">0</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">انجام نشده</div>
                <div class="stat-value" id="failedTasks">0</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">درصد پیشرفت</div>
                <div class="stat-value" id="progressPercent">0%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="progressFill" style="width: 0%"></div>
                </div>
            </div>
        </div>

        <div class="add-task-section">
            <form class="add-task-form" onsubmit="addTask(event)">
                <div class="form-group">
                    <label>عنوان کار</label>
                    <input type="text" id="taskInput" placeholder="چه کاری می‌خواهید انجام دهید؟" required>
                </div>
                <div class="form-group">
                    <label>روز هفته</label>
                    <select id="daySelect" required>
                        <option value="0">شنبه</option>
                        <option value="1">یکشنبه</option>
                        <option value="2">دوشنبه</option>
                        <option value="3">سه‌شنبه</option>
                        <option value="4">چهارشنبه</option>
                        <option value="5">پنج‌شنبه</option>
                        <option value="6">جمعه</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>اولویت</label>
                    <select id="prioritySelect" required>
                        <option value="high">بالا</option>
                        <option value="medium">متوسط</option>
                        <option value="low">پایین</option>
                    </select>
                </div>
                <button type="submit" class="add-btn">➕ افزودن</button>
            </form>
        </div>

        <div class="week-grid" id="weekGrid"></div>

        <div class="export-section">
            <button class="export-btn" onclick="exportData()">📥 خروجی JSON</button>
            <button class="export-btn" onclick="importData()">📤 ورودی JSON</button>
            <button class="export-btn" onclick="showReport()">📊 گزارش هفتگی</button>
            <button class="export-btn" onclick="clearWeek()">🗑️ پاک کردن هفته</button>
        </div>
    </div>

    <div class="modal" id="reportModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>📊 گزارش هفتگی</h2>
                <button class="close-modal" onclick="closeModal()">×</button>
            </div>
            <div class="report-section" id="reportContent"></div>
        </div>
    </div>

    <input type="file" id="fileInput" accept=".json" style="display: none" onchange="handleFileImport(event)">

    <script>
        const persianDays = ['شنبه', 'یکشنبه', 'دوشنبه', 'سه‌شنبه', 'چهارشنبه', 'پنج‌شنبه', 'جمعه'];
        let currentWeekOffset = 0;
        let tasks = {};
        let darkMode = false;

        function init() {
            loadData();
            loadTheme();
            renderWeek();
            updateStats();
            updateWeekDisplay();
        }

        function getWeekDates(offset = 0) {
            const today = new Date();
            const currentDay = today.getDay();
            const saturday = new Date(today);
            saturday.setDate(today.getDate() - ((currentDay + 1) % 7) + (offset * 7));

            const dates = [];
            for (let i = 0; i < 7; i++) {
                const date = new Date(saturday);
                date.setDate(saturday.getDate() + i);
                dates.push(date);
            }
            return dates;
        }

        function getWeekKey(offset = 0) {
            const dates = getWeekDates(offset);
            return `week_${dates[0].toISOString().split('T')[0]}`;
        }

        function updateWeekDisplay() {
            const dates = getWeekDates(currentWeekOffset);
            const start = dates[0].toLocaleDateString('fa-IR');
            const end = dates[6].toLocaleDateString('fa-IR');
            document.getElementById('currentWeek').textContent = `${start} تا ${end}`;
        }

        function previousWeek() {
            currentWeekOffset--;
            updateWeekDisplay();
            renderWeek();
            updateStats();
        }

        function nextWeek() {
            currentWeekOffset++;
            updateWeekDisplay();
            renderWeek();
            updateStats();
        }

        function renderWeek() {
            const weekKey = getWeekKey(currentWeekOffset);
            const weekTasks = tasks[weekKey] || {};
            const dates = getWeekDates(currentWeekOffset);
            const today = new Date().toDateString();

            const grid = document.getElementById('weekGrid');
            grid.innerHTML = '';

            for (let i = 0; i < 7; i++) {
                const dayTasks = weekTasks[i] || [];
                const date = dates[i];
                const isToday = date.toDateString() === today;

                const dayCard = document.createElement('div');
                dayCard.className = `day-card ${isToday ? 'today' : ''}`;

                const completed = dayTasks.filter(t => t.status === 'completed').length;
                const failed = dayTasks.filter(t => t.status === 'failed').length;
                const total = dayTasks.length;
                const progress = total > 0 ? Math.round((completed / total) * 100) : 0;

                dayCard.innerHTML = `
                    <div class="day-header">
                        <h3>${persianDays[i]}</h3>
                        <div class="day-date">${date.toLocaleDateString('fa-IR')}</div>
                        <div class="day-progress">
                            ${total > 0 ? `${completed}/${total} انجام شده (${progress}%)` : 'بدون کار'}
                        </div>
                    </div>
                    <div class="tasks-list" id="tasks-${i}">
                        ${dayTasks.length === 0 ? `
                            <div class="empty-state">
                                <div class="empty-state-icon">📝</div>
                                <p>هنوز کاری اضافه نشده</p>
                            </div>
                        ` : ''}
                    </div>
                `;
                
                grid.appendChild(dayCard);
                
                const tasksList = dayCard.querySelector(`#tasks-${i}`);
                dayTasks.forEach(task => {
                    tasksList.appendChild(createTaskElement(task, i));
                });
            }
        }

        function createTaskElement(task, dayIndex) {
            const taskDiv = document.createElement('div');
            taskDiv.className = `task-item ${task.status || ''}`;
            
            taskDiv.innerHTML = `
                <div class="task-priority priority-${task.priority}"></div>
                <div class="task-content">
                    <div class="task-text">${task.text}</div>
                    <div class="task-meta">
                        <span class="task-category">${getPriorityLabel(task.priority)}</span>
                        <span>${new Date(task.createdAt).toLocaleTimeString('fa-IR', {hour: '2-digit', minute: '2-digit'})}</span>
                    </div>
                </div>
                <div class="task-actions">
                    <button class="task-btn complete" onclick="toggleTaskStatus(${dayIndex}, '${task.id}', 'completed')" title="انجام دادم">✓</button>
                    <button class="task-btn fail" onclick="toggleTaskStatus(${dayIndex}, '${task.id}', 'failed')" title="انجام ندادم">✗</button>
                    <button class="task-btn delete" onclick="deleteTask(${dayIndex}, '${task.id}')" title="حذف">🗑</button>
                </div>
            `;
            
            return taskDiv;
        }

        function getPriorityLabel(priority) {
            const labels = {
                'high': 'اولویت بالا',
                'medium': 'اولویت متوسط',
                'low': 'اولویت پایین'
            };
            return labels[priority] || priority;
        }

        function addTask(event) {
            event.preventDefault();
            
            const text = document.getElementById('taskInput').value.trim();
            const dayIndex = document.getElementById('daySelect').value;
            const priority = document.getElementById('prioritySelect').value;
            
            if (!text) return;
            
            const weekKey = getWeekKey(currentWeekOffset);
            if (!tasks[weekKey]) {
                tasks[weekKey] = {};
            }
            if (!tasks[weekKey][dayIndex]) {
                tasks[weekKey][dayIndex] = [];
            }
            
            const task = {
                id: Date.now().toString(),
                text: text,
                priority: priority,
                status: null,
                createdAt: new Date().toISOString()
            };
            
            tasks[weekKey][dayIndex].push(task);
            saveData();
            renderWeek();
            updateStats();
            
            document.getElementById('taskInput').value = '';
        }

        function toggleTaskStatus(dayIndex, taskId, status) {
            const weekKey = getWeekKey(currentWeekOffset);
            const task = tasks[weekKey][dayIndex].find(t => t.id === taskId);
            
            if (task) {
                task.status = task.status === status ? null : status;
                saveData();
                renderWeek();
                updateStats();
            }
        }

        function deleteTask(dayIndex, taskId) {
            const weekKey = getWeekKey(currentWeekOffset);
            tasks[weekKey][dayIndex] = tasks[weekKey][dayIndex].filter(t => t.id !== taskId);
            saveData();
            renderWeek();
            updateStats();
        }

        function updateStats() {
            const weekKey = getWeekKey(currentWeekOffset);
            const weekTasks = tasks[weekKey] || {};
            
            let total = 0;
            let completed = 0;
            let failed = 0;
            
            Object.values(weekTasks).forEach(dayTasks => {
                total += dayTasks.length;
                completed += dayTasks.filter(t => t.status === 'completed').length;
                failed += dayTasks.filter(t => t.status === 'failed').length;
            });
            
            const progress = total > 0 ? Math.round((completed / total) * 100) : 0;
            
            document.getElementById('totalTasks').textContent = total;
            document.getElementById('completedTasks').textContent = completed;
            document.getElementById('failedTasks').textContent = failed;
            document.getElementById('progressPercent').textContent = `${progress}%`;
            document.getElementById('progressFill').style.width = `${progress}%`;
        }

        function saveData() {
            localStorage.setItem('weeklyPlannerTasks', JSON.stringify(tasks));
        }

        function loadData() {
            const saved = localStorage.getItem('weeklyPlannerTasks');
            if (saved) {
                tasks = JSON.parse(saved);
            }
        }

        function toggleTheme() {
            darkMode = !darkMode;
            document.body.classList.toggle('dark-mode');
            localStorage.setItem('darkMode', darkMode);
            
            const btn = document.querySelector('.theme-toggle');
            btn.textContent = darkMode ? '☀️ حالت روز' : '🌙 حالت شب';
        }

        function loadTheme() {
            darkMode = localStorage.getItem('darkMode') === 'true';
            if (darkMode) {
                document.body.classList.add('dark-mode');
                document.querySelector('.theme-toggle').textContent = '☀️ حالت روز';
            }
        }

        function exportData() {
            const dataStr = JSON.stringify(tasks, null, 2);
            const dataBlob = new Blob([dataStr], {type: 'application/json'});
            const url = URL.createObjectURL(dataBlob);
            const link = document.createElement('a');
            link.href = url;
            link.download = `weekly-planner-${new Date().toISOString().split('T')[0]}.json`;
            link.click();
            URL.revokeObjectURL(url);
        }

        function importData() {
            document.getElementById('fileInput').click();
        }

        function handleFileImport(event) {
            const file = event.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const imported = JSON.parse(e.target.result);
                    tasks = {...tasks, ...imported};
                    saveData();
                    renderWeek();
                    updateStats();
                    alert('داده‌ها با موفقیت وارد شدند!');
                } catch (error) {
                    alert('خطا در خواندن فایل!');
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        function showReport() {
            const weekKey = getWeekKey(currentWeekOffset);
            const weekTasks = tasks[weekKey] || {};
            
            let totalTasks = 0;
            let completedTasks = 0;
            let failedTasks = 0;
            let pendingTasks = 0;
            let byPriority = { high: 0, medium: 0, low: 0 };
            let byDay = {};
            
            Object.entries(weekTasks).forEach(([day, dayTasks]) => {
                byDay[persianDays[day]] = {
                    total: dayTasks.length,
                    completed: dayTasks.filter(t => t.status === 'completed').length,
                    failed: dayTasks.filter(t => t.status === 'failed').length
                };
                
                dayTasks.forEach(task => {
                    totalTasks++;
                    byPriority[task.priority]++;
                    if (task.status === 'completed') completedTasks++;
                    else if (task.status === 'failed') failedTasks++;
                    else pendingTasks++;
                });
            });
            
            const progress = totalTasks > 0 ? Math.round((completedTasks / totalTasks) * 100) : 0;
            
            const reportContent = document.getElementById('reportContent');
            reportContent.innerHTML = `
                <div class="report-item">
                    <span>کل کارها:</span>
                    <strong>${totalTasks}</strong>
                </div>
                <div class="report-item">
                    <span>انجام شده:</span>
                    <strong style="color: var(--success-color)">${completedTasks}</strong>
                </div>
                <div class="report-item">
                    <span>انجام نشده:</span>
                    <strong style="color: var(--danger-color)">${failedTasks}</strong>
                </div>
                <div class="report-item">
                    <span>در انتظار:</span>
                    <strong style="color: var(--warning-color)">${pendingTasks}</strong>
                </div>
                <div class="report-item">
                    <span>درصد پیشرفت:</span>
                    <strong>${progress}%</strong>
                </div>
                <h3 style="margin-top: 20px; color: var(--primary-color)">بر اساس اولویت:</h3>
                <div class="report-item">
                    <span>اولویت بالا:</span>
                    <strong style="color: var(--danger-color)">${byPriority.high}</strong>
                </div>
                <div class="report-item">
                    <span>اولویت متوسط:</span>
                    <strong style="color: var(--warning-color)">${byPriority.medium}</strong>
                </div>
                <div class="report-item">
                    <span>اولویت پایین:</span>
                    <strong style="color: var(--success-color)">${byPriority.low}</strong>
                </div>
                <h3 style="margin-top: 20px; color: var(--primary-color)">بر اساس روز:</h3>
                ${Object.entries(byDay).map(([day, stats]) => `
                    <div class="report-item">
                        <span>${day}:</span>
                        <strong>${stats.completed}/${stats.total}</strong>
                    </div>
                `).join('')}
            `;
            
            document.getElementById('reportModal').classList.add('active');
        }

        function closeModal() {
            document.getElementById('reportModal').classList.remove('active');
        }

        function clearWeek() {
            if (confirm('آیا مطمئن هستید که می‌خواهید تمام کارهای این هفته را پاک کنید؟')) {
                const weekKey = getWeekKey(currentWeekOffset);
                delete tasks[weekKey];
                saveData();
                renderWeek();
                updateStats();
            }
        }

        window.onclick = function(event) {
            const modal = document.getElementById('reportModal');
            if (event.target === modal) {
                closeModal();
            }
        }

        init();
    </script>
</body>

</html>
