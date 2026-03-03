# Aprendemasarmenia
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#7c3aed">
    <title>Aprende Más</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        html, body { height: 100%; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif; background: #f3f4f6; }
        body { display: flex; flex-direction: column; }
        .app-container { display: flex; flex-direction: column; height: 100vh; width: 100%; background: white; }
        .header { background: linear-gradient(135deg, #7c3aed 0%, #2563eb 100%); color: white; padding: 16px; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 8px rgba(0,0,0,0.1); position: sticky; top: 0; z-index: 50; }
        .header-title { display: flex; align-items: center; gap: 12px; font-weight: 600; }
        .header-title-text { font-size: 18px; font-weight: bold; }
        .header-icon { width: 32px; height: 32px; background: rgba(255,255,255,0.2); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 18px; }
        .user-avatar { width: 32px; height: 32px; background: rgba(255,255,255,0.3); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; }
        .logout-btn { background: rgba(255,255,255,0.2); border: none; color: white; padding: 8px 12px; border-radius: 6px; cursor: pointer; font-size: 12px; }
        .nav { display: flex; gap: 4px; background: white; border-bottom: 1px solid #e5e7eb; overflow-x: auto; padding: 0 8px; }
        .nav-btn { flex-shrink: 0; padding: 12px 16px; border: none; background: none; cursor: pointer; font-size: 13px; font-weight: 500; color: #6b7280; border-bottom: 2px solid transparent; }
        .nav-btn.active { color: #7c3aed; border-bottom-color: #7c3aed; }
        .content { flex: 1; overflow-y: auto; padding: 16px; }
        .screen { display: none; }
        .screen.active { display: block; }
        .login-screen { display: flex; align-items: center; justify-content: center; min-height: 100vh; background: linear-gradient(135deg, #7c3aed 0%, #2563eb 100%); padding: 20px; }
        .login-card { background: white; border-radius: 16px; padding: 32px 24px; max-width: 400px; width: 100%; box-shadow: 0 10px 40px rgba(0,0,0,0.2); }
        .login-header { text-align: center; margin-bottom: 32px; }
        .login-logo { width: 56px; height: 56px; background: linear-gradient(135deg, #7c3aed 0%, #2563eb 100%); border-radius: 12px; display: flex; align-items: center; justify-content: center; margin: 0 auto 16px; color: white; font-size: 28px; }
        .login-header h1 { font-size: 28px; color: #111827; font-weight: bold; margin-bottom: 8px; }
        .login-header p { color: #6b7280; font-size: 14px; }
        .login-form { display: flex; flex-direction: column; gap: 16px; margin-bottom: 24px; }
        .login-input { padding: 12px 16px; border: 1px solid #d1d5db; border-radius: 8px; font-size: 14px; outline: none; }
        .login-input:focus { border-color: #7c3aed; box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.1); }
        .login-buttons { display: flex; flex-direction: column; gap: 12px; }
        .btn { padding: 12px 16px; border: none; border-radius: 8px; font-weight: 600; font-size: 14px; cursor: pointer; }
        .btn-primary { background: linear-gradient(135deg, #7c3aed 0%, #2563eb 100%); color: white; }
        .btn-secondary { background: linear-gradient(135deg, #2563eb 0%, #1e40af 100%); color: white; }
        .stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 20px; }
        @media (min-width: 768px) { .stats-grid { grid-template-columns: repeat(4, 1fr); } }
        .stat-card { background: white; border-radius: 12px; padding: 16px; border: 1px solid #e5e7eb; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
        .stat-label { font-size: 12px; color: #6b7280; font-weight: 500; margin-bottom: 8px; }
        .stat-value { font-size: 24px; font-weight: bold; color: #111827; }
        .stat-subtitle { font-size: 11px; color: #9ca3af; margin-top: 4px; }
        .item { background: white; border-radius: 12px; padding: 16px; margin-bottom: 12px; border: 1px solid #e5e7eb; box-shadow: 0 1px 3px rgba(0,0,0,0.05); }
        .item-header { display: flex; align-items: center; gap: 12px; margin-bottom: 8px; }
        .item-avatar { font-size: 28px; width: 40px; text-align: center; }
        .item-title { font-weight: 600; color: #111827; font-size: 14px; }
        .item-subtitle { font-size: 12px; color: #6b7280; margin-top: 2px; }
        .item-actions { display: flex; gap: 8px; margin-top: 12px; padding-top: 12px; border-top: 1px solid #f3f4f6; }
        .item-btn { flex: 1; padding: 8px; border: none; border-radius: 6px; font-size: 12px; font-weight: 600; cursor: pointer; }
        .btn-blue { background: #dbeafe; color: #1e40af; }
        .btn-green { background: #dcfce7; color: #16a34a; }
        .badge { display: inline-block; padding: 4px 8px; border-radius: 4px; font-size: 11px; font-weight: 600; }
        .badge-confirmed { background: #fef3c7; color: #b45309; }
        .badge-completed { background: #dbeafe; color: #1e40af; }
        .badge-paid { background: #dcfce7; color: #16a34a; }
        .modal { display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); z-index: 100; align-items: flex-end; }
        .modal.active { display: flex; }
        .modal-content { background: white; width: 100%; border-radius: 20px 20px 0 0; padding: 24px 16px; max-height: 90vh; overflow-y: auto; }
        .modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; font-weight: 600; color: #111827; font-size: 18px; }
        .close-btn { background: none; border: none; font-size: 24px; color: #6b7280; cursor: pointer; }
        .form-group { margin-bottom: 16px; }
        .form-label { display: block; font-size: 12px; font-weight: 600; color: #374151; margin-bottom: 6px; }
        .form-input { width: 100%; padding: 12px; border: 1px solid #d1d5db; border-radius: 8px; font-size: 14px; outline: none; }
        .form-input:focus { border-color: #7c3aed; box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.1); }
        .section-title { font-size: 18px; font-weight: bold; color: #111827; margin-bottom: 16px; margin-top: 16px; }
        .progress-bar { width: 100%; height: 8px; background: #e5e7eb; border-radius: 4px; overflow: hidden; margin: 8px 0; }
        .progress-fill { height: 100%; background: linear-gradient(90deg, #34d399, #10b981); border-radius: 4px; }
        .empty-state { text-align: center; padding: 40px 20px; color: #6b7280; }
        .empty-state-icon { font-size: 48px; margin-bottom: 16px; }
        @media (max-width: 640px) {
            .header { padding: 12px; }
            .header-title-text { font-size: 16px; }
            .content { padding: 12px; }
            .nav { padding: 0 4px; }
            .nav-btn { padding: 10px 12px; font-size: 11px; }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <div id="loginScreen" class="screen active">
            <div class="login-screen">
                <div class="login-card">
                    <div class="login-header">
                        <div class="login-logo">📚</div>
                        <h1>Aprende Más</h1>
                        <p>Sistema integral de clases particulares</p>
                        <p style="font-size: 11px; color: #9ca3af; margin-top: 4px;">Armenia, Quindío 🇨🇴</p>
                    </div>
                    <div class="login-form">
                        <input type="email" id="loginEmail" class="login-input" placeholder="Correo electrónico">
                        <input type="password" id="loginPassword" class="login-input" placeholder="Contraseña">
                    </div>
                    <div class="login-buttons">
                        <button class="btn btn-primary" onclick="login('parent')">👨‍👩‍👧 Ingresa como Padre/Madre</button>
                        <button class="btn btn-secondary" onclick="login('tutor')">👩‍🏫 Ingresa como Tutora</button>
                    </div>
                    <div style="margin-top: 20px; padding: 12px; background: #ede9fe; border-radius: 8px; text-align: center;">
                        <p style="font-size: 11px; color: #6b7280; margin-bottom: 4px;">📱 Demostración</p>
                        <p style="font-size: 11px; color: #374151;">Usa cualquier correo y contraseña para acceder</p>
                    </div>
                </div>
            </div>
        </div>

        <div id="appScreen" class="screen">
            <div class="header">
                <div class="header-title">
                    <div class="header-icon">📚</div>
                    <div class="header-title-text">Aprende Más</div>
                </div>
                <div class="header-user">
                    <div class="user-avatar" id="userInitial">U</div>
                    <button class="logout-btn" onclick="logout()">Salir</button>
                </div>
            </div>

            <div class="nav">
                <button class="nav-btn active" onclick="switchTab('dashboard')">📊 Panel</button>
                <button class="nav-btn" onclick="switchTab('classes')">📅 Clases</button>
                <button class="nav-btn" onclick="switchTab('students')">👨‍👩‍👧 Estudiantes</button>
                <button class="nav-btn" onclick="switchTab('progress')">📈 Progreso</button>
                <button class="nav-btn" onclick="switchTab('invoices')">💳 Pagos</button>
            </div>

            <div class="content">
                <div id="dashboard-tab" class="tab-content">
                    <h2 class="section-title">¡Bienvenido! 👋</h2>
                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-label">Estudiantes</div>
                            <div class="stat-value" id="statStudents">2</div>
                            <div class="stat-subtitle">Activos</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-label">Clases</div>
                            <div class="stat-value" id="statClasses">5</div>
                            <div class="stat-subtitle">Este mes</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-label">Ingresos</div>
                            <div class="stat-value" id="statRevenue">$175K</div>
                            <div class="stat-subtitle">Recaudado</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-label">Calificación</div>
                            <div class="stat-value">⭐4.8</div>
                            <div class="stat-subtitle">Promedio</div>
                        </div>
                    </div>
                    <h2 class="section-title">Próximas Clases</h2>
                    <div id="upcomingClasses"></div>
                </div>

                <div id="classes-tab" class="tab-content" style="display: none;">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px;">
                        <h2 class="section-title" style="margin: 0;">Mis Clases</h2>
                        <button class="btn btn-primary" onclick="openModal('addClass')" style="padding: 8px 12px; font-size: 12px;">+ Agendar</button>
                    </div>
                    <div id="classesList"></div>
                </div>

                <div id="students-tab" class="tab-content" style="display: none;">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px;">
                        <h2 class="section-title" style="margin: 0;">Estudiantes</h2>
                        <button class="btn btn-primary" onclick="openModal('addStudent')" style="padding: 8px 12px; font-size: 12px;">+ Nuevo</button>
                    </div>
                    <div id="studentsList"></div>
                </div>

                <div id="progress-tab" class="tab-content" style="display: none;">
                    <h2 class="section-title">Seguimiento de Progreso</h2>
                    <div id="progressList"></div>
                </div>

                <div id="invoices-tab" class="tab-content" style="display: none;">
                    <h2 class="section-title">Facturas y Pagos</h2>
                    <div id="invoicesList"></div>
                </div>
            </div>
        </div>
    </div>

    <div id="modalOverlay" class="modal" onclick="closeModal()">
        <div class="modal-content" onclick="event.stopPropagation()">
            <div class="modal-header">
                <span id="modalTitle">Modal</span>
                <button class="close-btn" onclick="closeModal()">✕</button>
            </div>
            <div id="modalBody"></div>
        </div>
    </div>

    <script>
        let currentUser = null;
        let userRole = null;
        let students = [
            { id: 1, name: 'Juan Pérez', age: 6, photo: '👦', email: 'juan@email.com', phone: '3001234567' },
            { id: 2, name: 'María García', age: 7, photo: '👧', email: 'maria@email.com', phone: '3007654321' }
        ];
        let classes = [
            { id: 1, studentId: 1, subject: 'Matemáticas', date: '2026-03-08', time: '10:00', price: 35000, status: 'confirmada', tutor: 'María López' },
            { id: 2, studentId: 2, subject: 'Lectura', date: '2026-03-09', time: '14:00', price: 35000, status: 'completada', tutor: 'Carmen González' },
            { id: 3, studentId: 1, subject: 'Escritura', date: '2026-03-10', time: '15:00', price: 35000, status: 'confirmada', tutor: 'Laura Rodríguez' }
        ];
        let invoices = [
            { id: 'FAC001', amount: 35000, date: '2026-03-08', status: 'pagada', studentId: 1 },
            { id: 'FAC002', amount: 35000, date: '2026-03-09', status: 'pagada', studentId: 2 }
        ];
        let progress = [
            { studentId: 1, subject: 'Matemáticas', percentage: 75, comment: 'Excelente progreso' },
            { studentId: 2, subject: 'Lectura', percentage: 80, comment: 'Muy buena comprensión' }
        ];

        function login(role) {
            const email = document.getElementById('loginEmail').value;
            const password = document.getElementById('loginPassword').value;
            if (!email || !password) {
                alert('Por favor completa todos los campos');
                return;
            }
            currentUser = email;
            userRole = role;
            document.getElementById('userInitial').textContent = email.charAt(0).toUpperCase();
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('appScreen').style.display = 'flex';
            document.getElementById('appScreen').style.flexDirection = 'column';
            updateDashboard();
            renderClasses();
            renderStudents();
            renderProgress();
            renderInvoices();
        }

        function logout() {
            currentUser = null;
            userRole = null;
            document.getElementById('loginScreen').style.display = 'flex';
            document.getElementById('appScreen').style.display = 'none';
            document.getElementById('loginEmail').value = '';
            document.getElementById('loginPassword').value = '';
        }

        function switchTab(tabName) {
            document.querySelectorAll('.tab-content').forEach(el => el.style.display = 'none');
            document.getElementById(tabName + '-tab').style.display = 'block';
            document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
        }

        function updateDashboard() {
            document.getElementById('statStudents').textContent = students.length;
            document.getElementById('statClasses').textContent = classes.length;
            const revenue = invoices.filter(i => i.status === 'pagada').reduce((sum, i) => sum + i.amount, 0);
            document.getElementById('statRevenue').textContent = '$' + (revenue / 1000).toFixed(0) + 'K';
            const upcomingHtml = classes.filter(c => c.status !== 'cancelada').slice(0, 3).map(cls => {
                const student = students.find(s => s.id === cls.studentId);
                return `<div class="item"><div class="item-header"><div class="item-avatar">${student.photo}</div><div><div class="item-title">${student.name}</div><div class="item-subtitle">${cls.subject} • ${cls.date}</div></div></div><span class="badge badge-confirmed">${cls.status}</span></div>`;
            }).join('');
            document.getElementById('upcomingClasses').innerHTML = upcomingHtml || '<div class="empty-state"><div class="empty-state-icon">📅</div>No hay clases próximas</div>';
        }

        function renderClasses() {
            const html = classes.map(cls => {
                const student = students.find(s => s.id === cls.studentId);
                return `<div class="item"><div class="item-header"><div class="item-avatar">${student.photo}</div><div><div class="item-title">${student.name} - ${cls.subject}</div><div class="item-subtitle">${cls.date} a las ${cls.time}</div><div class="item-subtitle" style="margin-top: 4px;">Con ${cls.tutor}</div></div></div><div style="display: flex; justify-content: space-between; align-items: center; margin-top: 8px;"><span style="font-weight: bold; color: #7c3aed;">$${cls.price.toLocaleString()} COP</span><span class="badge ${cls.status === 'pagada' ? 'badge-paid' : cls.status === 'completada' ? 'badge-completed' : 'badge-confirmed'}">${cls.status}</span></div><div class="item-actions">${cls.status !== 'pagada' ? `<button class="item-btn btn-green" onclick="payClass(${cls.id})">💳 Pagar</button>` : ''}<button class="item-btn btn-blue" onclick="editClass(${cls.id})">✏️ Editar</button></div></div>`;
            }).join('');
            document.getElementById('classesList').innerHTML = html || '<div class="empty-state"><div class="empty-state-icon">📅</div>No hay clases</div>';
        }

        function renderStudents() {
            const html = students.map(student => `<div class="item"><div class="item-header"><div class="item-avatar" style="font-size: 32px;">${student.photo}</div><div><div class="item-title">${student.name}</div><div class="item-subtitle">${student.age} años • ${student.phone}</div><div class="item-subtitle" style="margin-top: 4px; color: #7c3aed;">📧 ${student.email}</div></div></div><div class="item-actions"><button class="item-btn btn-blue" onclick="editStudent(${student.id})">✏️ Ver Detalles</button><button class="item-btn" style="background: #fee2e2; color: #dc2626;" onclick="deleteStudent(${student.id})">🗑️ Eliminar</button></div></div>`).join('');
            document.getElementById('studentsList').innerHTML = html || '<div class="empty-state"><div class="empty-state-icon">👨‍👩‍👧</div>No hay estudiantes</div>';
        }

        function renderProgress() {
            const html = students.map(student => {
                const studentProgress = progress.filter(p => p.studentId === student.id);
                return `<div class="item"><div class="item-header"><div class="item-avatar">${student.photo}</div><div><div class="item-title">${student.name}</div><div class="item-subtitle">${student.age} años</div></div></div>${studentProgress.map(prog => `<div style="margin-top: 12px;"><div style="display: flex; justify-c
