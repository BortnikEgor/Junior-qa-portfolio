<div align="center">

<h1>🧪 TEST CASE TC-042</h1>
<h2>SESSION AND DATA PERSISTENCE AFTER APP RESTART — СОХРАНЕНИЕ СЕССИИ И ДАННЫХ ПОСЛЕ ПЕРЕЗАПУСКА ПРИЛОЖЕНИЯ</h2>
<p><strong>Verification of authenticated session and application data persistence after restarting the application — Проверка сохранения авторизованной сессии и данных приложения после его перезапуска</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-RECOVERY%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-042</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Session and Data Persistence After App Restart — Сохранение сессии и данных после перезапуска приложения</td></tr>
<tr><td>Module — Модуль</td><td>Mobile UI and App Behavior — Мобильный интерфейс и поведение приложения</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Recovery Testing — Тестирование восстановления</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the application retains the authenticated user session and relevant application data after the application is closed and launched again.
<br>
Проверить, что приложение сохраняет авторизованную пользовательскую сессию и соответствующие данные после закрытия и повторного запуска приложения.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The application contains accessible user or shopping data.<br>В приложении имеются доступные пользовательские данные или данные покупок.</li>
<li>An internet connection is available.<br>Доступно подключение к интернету.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Application state</td><td>Closed and restarted — Закрыто и перезапущено</td></tr>
<tr><td>User data</td><td>Available account data — Доступные данные учётной записи</td></tr>
<tr><td>Session</td><td>Active before restart — Активна до перезапуска</td></tr>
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
<tr><td>1</td><td>Launch the Sports Direct application and verify that the user is logged in.<br>Запустить Sports Direct и убедиться, что пользователь авторизован.</td><td>The authenticated user interface is displayed.<br>Отображается интерфейс авторизованного пользователя.</td></tr>
<tr><td>2</td><td>Open an application section containing user or shopping data.<br>Открыть раздел приложения с пользовательскими данными или данными покупок.</td><td>The selected information is displayed.<br>Отображается выбранная информация.</td></tr>
<tr><td>3</td><td>Close the application completely using the iOS app switcher.<br>Полностью закрыть приложение через переключатель приложений iOS.</td><td>The application is closed.<br>Приложение закрыто.</td></tr>
<tr><td>4</td><td>Launch the Sports Direct application again.<br>Повторно запустить приложение Sports Direct.</td><td>The application starts successfully.<br>Приложение успешно запускается.</td></tr>
<tr><td>5</td><td>Verify the user authentication state.<br>Проверить состояние авторизации пользователя.</td><td>The user session is retained, unless reauthentication is required by the service.<br>Пользовательская сессия сохраняется, если сервис не требует повторной авторизации.</td></tr>
<tr><td>6</td><td>Open the previously reviewed section and check the available data.<br>Открыть ранее просмотренный раздел и проверить доступные данные.</td><td>The relevant application data is available and displayed correctly.<br>Соответствующие данные приложения доступны и отображаются корректно.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The application restarts successfully. The authenticated session and relevant user data remain available, unless the service requires reauthentication or the data is intentionally temporary.
<br>
Приложение успешно перезапускается. Авторизованная сессия и соответствующие пользовательские данные остаются доступными, если сервис не требует повторной авторизации и данные не являются временными.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The application restarted successfully. The authenticated user state and available application data were retained and displayed correctly.
<br>
Приложение успешно перезапустилось. Авторизованное состояние пользователя и доступные данные приложения сохранились и отображались корректно.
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
