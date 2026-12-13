<div align="center">

<h1>🧪 TEST CASE TC-036</h1>
<h2>PUSH NOTIFICATION PERMISSIONS — РАЗРЕШЕНИЯ НА PUSH-УВЕДОМЛЕНИЯ</h2>
<p><strong>Verification of push notification permission settings — Проверка настроек разрешений на push-уведомления</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-MEDIUM-yellow?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-036</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Push Notification Permissions — Разрешения на push-уведомления</td></tr>
<tr><td>Module — Модуль</td><td>Push Notifications — Push-уведомления</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>Medium — Средний</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the application requests notification permissions correctly and that the user can manage notification permissions through iOS settings.
<br>
Проверить, что приложение корректно запрашивает разрешение на уведомления и пользователь может управлять разрешениями через настройки iOS.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The device notification settings are accessible.<br>Настройки уведомлений устройства доступны.</li>
<li>The application supports push notifications.<br>Приложение поддерживает push-уведомления.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Notification permission</td><td>Allow or Don't Allow — Разрешить или Не разрешать</td></tr>
<tr><td>Device settings</td><td>iOS notification settings — Настройки уведомлений iOS</td></tr>
</table>

---

<h2>📱 5. TEST ENVIRONMENT — ТЕСТОВАЯ СРЕДА</h2>

<table>
<tr><td>Device — Устройство</td><td>iPhone 14 Pro Max</td></tr>
<tr><td>Operating System — Операционная система</td><td>iOS 27.2.1</td></tr>
<tr><td>Application — Приложение</td><td>Sports Direct Mobile App</td></tr>
<tr><td>Testing Date — Дата тестирования</td><td>13.12.2026</td></tr>
<tr><td>Execution Date — Дата выполнения</td><td>13.12.2026</td></tr>
</table>

---

<h2>🚀 6. TEST STEPS — ШАГИ ТЕСТИРОВАНИЯ</h2>

<table>
<tr><th>Step</th><th>Action — Действие</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>1</td><td>Launch the Sports Direct application.<br>Запустить приложение Sports Direct.</td><td>The application opens successfully.<br>Приложение успешно открывается.</td></tr>
<tr><td>2</td><td>Locate the notification permission request or notification settings.<br>Найти запрос разрешения на уведомления или настройки уведомлений.</td><td>The notification permission request or settings are accessible.<br>Запрос разрешения или настройки уведомлений доступны.</td></tr>
<tr><td>3</td><td>Review the notification permission options.<br>Проверить варианты разрешений на уведомления.</td><td>The available permission options are displayed.<br>Отображаются доступные варианты разрешений.</td></tr>
<tr><td>4</td><td>Grant notification permission or review the current permission state.<br>Разрешить уведомления или проверить текущее состояние разрешения.</td><td>The selected permission state is accepted by iOS.<br>Выбранное состояние разрешения принимается iOS.</td></tr>
<tr><td>5</td><td>Open iOS Settings and locate Sports Direct notification settings.<br>Открыть настройки iOS и найти настройки уведомлений Sports Direct.</td><td>The application notification settings are displayed.<br>Отображаются настройки уведомлений приложения.</td></tr>
<tr><td>6</td><td>Review the current notification permission state.<br>Проверить текущее состояние разрешения на уведомления.</td><td>The displayed permission state corresponds to the selected setting.<br>Отображаемое состояние разрешения соответствует выбранной настройке.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The application requests notification permissions correctly. The selected permission state is reflected in iOS settings and can be reviewed by the user.
<br>
Приложение корректно запрашивает разрешение на уведомления. Выбранное состояние разрешения отображается в настройках iOS и доступно для проверки пользователем.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The notification permission settings were accessible and displayed the current permission state correctly.
<br>
Настройки разрешений на уведомления были доступны и корректно отображали текущее состояние разрешения.
</p>

---

<h2>🏁 9. EXECUTION STATUS — СТАТУС ВЫПОЛНЕНИЯ</h2>

<div align="center">
<img src="https://img.shields.io/badge/TEST%20RESULT-PASS-brightgreen?style=for-the-badge">
<p><strong>PASS — ТЕСТ ПРОЙДЕН</strong></p>
</div>

---

<h2>📎 10. EVIDENCE — ДОКАЗАТЕЛЬСТВА</h2>

<p>Not Attached — Скриншоты не приложены.</p>

<div align="center">
<strong>SPORTS DIRECT MOBILE APP TESTING</strong><br>
<sub>Manual Testing Project — Проект ручного тестирования</sub>
</div>
