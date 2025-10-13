<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AKFA PLAST - Дорожная карта проекта </title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/frappe-gantt@0.6.0/dist/frappe-gantt.min.css">
    <style>
        body {
            background-color: #f5f5f5;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
        }
        .header {
            background: linear-gradient(135deg, #1a1a1a 0%, #dc3545 100%);
            color: white;
            padding: 4rem 2rem;
            margin-bottom: 2rem;
            border-radius: 0.3rem;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }
        .header h1 {
            font-size: 3.5rem;
            font-weight: 300;
        }
        .section-title {
            padding-bottom: 0.5rem;
            border-bottom: 3px solid #dc3545;
            margin-bottom: 2rem;
            margin-top: 3rem;
            font-size: 2rem;
            font-weight: 500;
        }
        .kanban-board {
            display: flex;
            justify-content: space-between;
            gap: 1.5rem;
        }
        .kanban-column {
            background-color: #e9ecef;
            border-radius: 8px;
            padding: 15px;
            flex: 1;
            min-height: 400px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        .kanban-column h3 {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid #ccc;
        }
        .kanban-card {
            background-color: white;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 1rem;
            box-shadow: 0 3px 6px rgba(0,0,0,0.12);
            border-left: 5px solid #dc3545;
            transition: transform 0.2s;
        }
        .kanban-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 12px rgba(0,0,0,0.15);
        }
        .kanban-card.status-done { border-left-color: #6c757d; }
        .kanban-card.status-in-progress { border-left-color: #343a40; }
        .kanban-card.status-to-do { border-left-color: #dc3545; }

        .kanban-card h5 {
            font-size: 1rem;
            margin-bottom: 0.5rem;
        }
        .kanban-card p {
            font-size: 0.9rem;
            color: #6c757d;
        }
        .gantt-container {
            width: 100%;
            overflow: scroll;
        }
        #gantt {
            min-height: 500px;
        }
        .gantt .bar-progress {
            fill: #dc3545 !important;
        }
        .gantt .bar-label {
            font-size: 14px;
            font-weight: 500;
        }
        .timeline {
            position: relative;
            max-width: 1200px;
            margin: 0 auto;
            padding: 40px 0;
        }
        .timeline::after {
            content: '';
            position: absolute;
            width: 6px;
            background-color: #dc3545;
            top: 0;
            bottom: 0;
            left: 50%;
            margin-left: -3px;
        }
        .timeline-container {
            padding: 10px 40px;
            position: relative;
            background-color: inherit;
            width: 50%;
        }
        .timeline-container.left {
            left: 0;
        }
        .timeline-container.right {
            left: 50%;
        }
        .timeline-container::after {
            content: '';
            position: absolute;
            width: 25px;
            height: 25px;
            right: -17px;
            background-color: white;
            border: 4px solid #dc3545;
            top: 35px;
            border-radius: 50%;
            z-index: 1;
        }
        .right::after {
            left: -16px;
        }
        .timeline-content {
            padding: 20px 30px;
            background-color: white;
            position: relative;
            border-radius: 6px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        .nav-pills .nav-link.active {
            background-color: #dc3545;
        }
        .nav-pills .nav-link {
            color: #dc3545;
            font-weight: 500;
        }
        .nav-pills .nav-link:hover {
            background-color: rgba(220, 53, 69, 0.1);
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 2.5rem;
            }
            .header {
                padding: 2rem 1rem;
            }
            .timeline::after {
                left: 31px;
            }
            .timeline-container {
                width: 100%;
                padding-left: 70px;
                padding-right: 25px;
            }
            .timeline-container.left, .timeline-container.right {
                left: 0%;
            }
            .right::after, .timeline-container::after {
                left: 15px;
            }
            .kanban-board {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container-fluid p-4">
        <div class="header text-center">
            <h1>Проект AKFA PLAST </h1>
            <p class="lead">Комплексная дорожная карта от начала до внедрения системы и аналитики</p>
        </div>

        <ul class="nav nav-pills mb-3 justify-content-center" id="pills-tab" role="tablist">
            <li class="nav-item" role="presentation">
                <button class="nav-link active" id="pills-roadmap-tab" data-bs-toggle="pill" data-bs-target="#pills-roadmap" type="button" role="tab" aria-controls="pills-roadmap" aria-selected="true">Дорожная карта проекта</button>
            </li>
            <li class="nav-item" role="presentation">
                <button class="nav-link" id="pills-gantt-tab" data-bs-toggle="pill" data-bs-target="#pills-gantt" type="button" role="tab" aria-controls="pills-gantt" aria-selected="false">Диаграмма Ганта</button>
            </li>
            <li class="nav-item" role="presentation">
                <button class="nav-link" id="pills-kanban-tab" data-bs-toggle="pill" data-bs-target="#pills-kanban" type="button" role="tab" aria-controls="pills-kanban" aria-selected="false">Канбан-доска</button>
            </li>
            <li class="nav-item" role="presentation">
                <button class="nav-link" id="pills-summary-tab" data-bs-toggle="pill" data-bs-target="#pills-summary" type="button" role="tab" aria-controls="pills-summary" aria-selected="false">Сводка</button>
            </li>
        </ul>

        <div class="tab-content" id="pills-tabContent">
            <div class="tab-pane fade show active" id="pills-roadmap" role="tabpanel" aria-labelledby="pills-roadmap-tab">
                <h2 class="section-title text-center">Дорожная карта проекта</h2>
                <div class="timeline">
                    <!-- Timeline items will be injected by JavaScript -->
                </div>
            </div>
            <div class="tab-pane fade" id="pills-gantt" role="tabpanel" aria-labelledby="pills-gantt-tab">
                <h2 class="section-title text-center">Диаграмма Ганта</h2>
                <div class="gantt-container">
                    <div id="gantt"></div>
                </div>
            </div>
            <div class="tab-pane fade" id="pills-kanban" role="tabpanel" aria-labelledby="pills-kanban-tab">
                <h2 class="section-title text-center">Канбан-доска</h2>
                <div class="kanban-board">
                    <!-- Kanban columns will be injected by JavaScript -->
                </div>
            </div>
            <div class="tab-pane fade" id="pills-summary" role="tabpanel" aria-labelledby="pills-summary-tab">
                <h2 class="section-title text-center">Сводка по проекту</h2>
                <div class="row">
                    <div class="col-md-6">
                        <canvas id="taskStatusChart"></canvas>
                    </div>
                     <div class="col-md-6">
                        <canvas id="taskCategoryChart"></canvas>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/frappe-gantt@0.6.0/dist/frappe-gantt.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            // --- DATA ---
            const tasks = [
                { id: 'task1', name: 'Старт проекта и встреча с Akfaplast', start: '2025-09-06', end: '2025-09-09', progress: 100, dependencies: '', custom_class: 'bar-milestone', category: 'Планирование' },
                { id: 'task2', name: 'Просмотр отчетов Akfa Plast и сравнение по мерам с P007', start: '2025-09-15', end: '2025-09-24', progress: 100, dependencies: 'task1', category: 'Анализ' },
                { id: 'task3', name: 'Показ шаблона для Akfa Plast по приложению P007', start: '2025-09-21', end: '2025-09-26', progress: 100, dependencies: 'task2', category: 'Презентация' },
                { id: 'task4', name: 'Поездка в Навои по проделанным работам', start: '2025-10-06', end: '2025-10-08', progress: 50, dependencies: 'task3', category: 'Командировка' },
                { id: 'task5', name: 'Разработка нового листа в P007 для Akfa Plast', start: '2025-10-10', end: '2025-11-15', progress: 30, dependencies: 'task4', category: 'Разработка' },
                { id: 'task6', name: 'Презентация по проекту для завода Akfa Plast', start: '2025-11-20', end: '2025-11-23', progress: 0, dependencies: 'task5', custom_class: 'bar-milestone', category: 'Презентация' },
                { id: 'task7', name: 'Тестирование, обучение и общее завершение проекта', start: '2025-11-30', end: '2025-12-05', progress: 0, dependencies: 'task6', category: 'Завершение' }
            ];

            const roadmapPhases = [
                {
                    title: "Этап 1: Старт проекта",
                    date: "Сентябрь 2025",
                    description: "Начальные встречи с командой Akfa Plast, интеграция основных систем (SAP и Qlik Sense), очистка данных и первичный просмотр отчетов. Этот этап закладывает основу для всего проекта и определяет направление дальнейшей работы.",
                    tasks: ["Старт проекта и встреча с Akfaplast (06.09.2025)", "Интеграция с SAP", "Очистка данных и просмотр отчетов"]
                },
                {
                    title: "Этап 2: Разработка в P007",
                    date: "Октябрь - Ноябрь 2025",
                    description: "Разработка будет вестись в соответствии с приложением P007. Будет создан новый лист отдельно для AKFAPLAST с учетом всех специфических требований и метрик завода.",
                    tasks: ["Совместный просмотр решений вопросов по фильтрам для каждого завода", "Разработка нового листа в P007", "Командировка в Навои для координации работ"]
                },
                {
                    title: "Этап 3: Завершение проекта и внедрение в Akfa Plast",
                    date: "Конец ноября - начало декабря 2025",
                    description: "Финальная презентация разработанного решения для руководства и сотрудников завода, комплексное тестирование системы, обучение пользователей и официальное внедрение аналитики в Akfa Plast.",
                    tasks: ["Презентация проекта для завода", "Тестирование и валидация", "Обучение персонала", "Внедрение системы"]
                }
            ];

            const kanbanTasks = [
                { title: 'Сверка отчетов по Akfa Plast с Qlik Sense', status: 'done', period: '29.09.2025 - 24.10.2025' },
                { title: 'Визуализация (драфт для Akfa Plast)', status: 'done', period: '21.09.2025 - 26.09.2025' },
                { title: 'Командировка в Навои по вопросам', status: 'in-progress', period: '06.10.2025 - 08.10.2025' },
                { title: 'Интеграция SAP с Qlik Sense', status: 'to-do', period: '06.10.2025 - 15.10.2025' },
                { title: 'Разработка Akfaplast в P007 в новом листе', status: 'to-do', period: '10.10.2025 - 15.11.2025' },
                { title: 'Этап тестирование и валидации', status: 'to-do', period: '25.11.2025 - 05.12.2025' }
            ];

            // --- RENDER FLAGS ---
            let ganttRendered = false;
            let kanbanRendered = false;
            let summaryRendered = false;

            // --- RENDER FUNCTIONS ---
            function renderRoadmap() {
                const timelineContainer = document.querySelector('.timeline');
                if (timelineContainer && timelineContainer.childElementCount === 0) {
                    roadmapPhases.forEach((phase, index) => {
                        const side = index % 2 === 0 ? 'left' : 'right';
                        const phaseEl = document.createElement('div');
                        phaseEl.className = `timeline-container ${side}`;
                        phaseEl.innerHTML = `
                            <div class="timeline-content">
                                <h2>${phase.title}</h2>
                                <small class="text-muted">${phase.date}</small>
                                <p>${phase.description}</p>
                                <ul>${phase.tasks.map(t => `<li>${t}</li>`).join('')}</ul>
                            </div>
                        `;
                        timelineContainer.appendChild(phaseEl);
                    });
                }
            }

            function renderGantt() {
                if (ganttRendered) return;
                const gantt_tasks = tasks.map(t => ({...t, id: t.id, name: t.name, start: t.start, end: t.end, progress: t.progress, dependencies: t.dependencies, custom_class: t.custom_class }));
                const gantt = new Gantt("#gantt", gantt_tasks, {
                    header_height: 50,
                    column_width: 30,
                    step: 24,
                    view_modes: ['Quarter Day', 'Half Day', 'Day', 'Week', 'Month'],
                    bar_height: 20,
                    bar_corner_radius: 3,
                    arrow_curve: 5,
                    padding: 18,
                    view_mode: 'Week',
                    date_format: 'YYYY-MM-DD',
                    language: 'ru', 
                    custom_popup_html: function(task) {
                        return `
                            <div class="gantt-popup">
                                <h5>${task.name}</h5>
                                <p><strong>Продолжительность:</strong> ${task.start} - ${task.end}</p>
                                <p><strong>Прогресс:</strong> ${task.progress}%</p>
                            </div>
                        `;
                    }
                });
                ganttRendered = true;
            }

            function renderKanban() {
                if (kanbanRendered) return;
                const board = document.querySelector('.kanban-board');
                if (!board) return;
                
                board.innerHTML = '';
                
                const columns = {
                    'to-do': { title: 'К выполнению', tasks: [] },
                    'in-progress': { title: 'В процессе', tasks: [] },
                    'done': { title: 'Готово', tasks: [] }
                };

                kanbanTasks.forEach(task => {
                    if (columns[task.status]) {
                        columns[task.status].tasks.push(task);
                    }
                });

                for (const status in columns) {
                    const columnEl = document.createElement('div');
                    columnEl.className = 'kanban-column';
                    let cardsHtml = '';
                    columns[status].tasks.forEach(task => {
                        cardsHtml += `
                            <div class="kanban-card status-${status}">
                                <h5>${task.title}</h5>
                                <p>${task.period}</p>
                            </div>
                        `;
                    });
                    columnEl.innerHTML = `<h3>${columns[status].title}</h3>${cardsHtml}`;
                    board.appendChild(columnEl);
                }
                kanbanRendered = true;
            }
            
            function renderSummaryCharts() {
                if (summaryRendered) return;
                const taskStatusCtx = document.getElementById('taskStatusChart').getContext('2d');
                const taskCategoryCtx = document.getElementById('taskCategoryChart').getContext('2d');

                const statusCounts = tasks.reduce((acc, task) => {
                    let status = 'К выполнению';
                    if (task.progress === 100) status = 'Готово';
                    else if (task.progress > 0) status = 'В процессе';
                    acc[status] = (acc[status] || 0) + 1;
                    return acc;
                }, {});

                new Chart(taskStatusCtx, {
                    type: 'doughnut',
                    data: {
                        labels: Object.keys(statusCounts),
                        datasets: [{
                            data: Object.values(statusCounts),
                            backgroundColor: ['#6c757d', '#343a40', '#dc3545'],
                            borderColor: ['#fff', '#fff', '#fff'],
                            borderWidth: 3
                        }]
                    },
                    options: {
                        responsive: true,
                        plugins: {
                            legend: { 
                                position: 'top',
                                labels: {
                                    font: {
                                        size: 14,
                                        weight: 'bold'
                                    },
                                    padding: 20
                                }
                            },
                            title: { 
                                display: true, 
                                text: 'Обзор статусов задач',
                                font: {
                                    size: 18,
                                    weight: 'bold'
                                },
                                padding: 20
                            }
                        }
                    }
                });
                
                const categoryCounts = tasks.reduce((acc, task) => {
                    acc[task.category] = (acc[task.category] || 0) + 1;
                    return acc;
                }, {});
                
                new Chart(taskCategoryCtx, {
                    type: 'bar',
                     data: {
                        labels: Object.keys(categoryCounts),
                        datasets: [{
                            label: 'Количество задач',
                            data: Object.values(categoryCounts),
                            backgroundColor: [
                                'rgba(220, 53, 69, 0.8)',
                                'rgba(52, 58, 64, 0.8)',
                                'rgba(108, 117, 125, 0.8)',
                                'rgba(33, 37, 41, 0.8)',
                                'rgba(173, 181, 189, 0.8)',
                                'rgba(206, 212, 218, 0.8)'
                            ],
                             borderColor: [
                                'rgba(220, 53, 69, 1)',
                                'rgba(52, 58, 64, 1)',
                                'rgba(108, 117, 125, 1)',
                                'rgba(33, 37, 41, 1)',
                                'rgba(173, 181, 189, 1)',
                                'rgba(206, 212, 218, 1)'
                            ],
                            borderWidth: 2
                        }]
                    },
                    options: {
                        indexAxis: 'y',
                        responsive: true,
                        plugins: {
                            legend: { display: false },
                            title: { 
                                display: true, 
                                text: 'Задачи по категориям',
                                font: {
                                    size: 18,
                                    weight: 'bold'
                                },
                                padding: 20
                            }
                        },
                        scales: {
                            x: {
                                grid: {
                                    color: 'rgba(0, 0, 0, 0.05)'
                                }
                            },
                            y: {
                                grid: {
                                    display: false
                                }
                            }
                        }
                    }
                });

                summaryRendered = true;
            }

            // --- TAB HANDLING ---
            const pills = document.querySelectorAll('#pills-tab button');
            pills.forEach(pill => {
                pill.addEventListener('shown.bs.tab', function (event) {
                    if (event.target.id === 'pills-gantt-tab') {
                        renderGantt();
                    } else if (event.target.id === 'pills-kanban-tab') {
                        renderKanban();
                    } else if (event.target.id === 'pills-summary-tab') {
                        renderSummaryCharts();
                    } else if (event.target.id === 'pills-roadmap-tab') {
                        renderRoadmap();
                    }
                });
            });

            // Initial render
            renderRoadmap();
        });
    </script>
</body>
</html>
