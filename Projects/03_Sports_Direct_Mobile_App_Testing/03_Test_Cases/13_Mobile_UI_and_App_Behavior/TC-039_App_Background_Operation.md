<div align="center">

<h1>🧪 TEST CASE TC-039</h1>
<h2>APP BACKGROUND OPERATION — РАБОТА ПРИЛОЖЕНИЯ В ФОНОВОМ РЕЖИМЕ</h2>
<p><strong>Verification of application behavior when moved to the background and reopened — Проверка поведения приложения при переходе в фоновый режим и повторном открытии</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-COMPATIBILITY%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-MEDIUM-yellow?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-039</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>App Background Operation — Работа приложения в фоновом режиме</td></tr>
<tr><td>Module — Модуль</td><td>Mobile UI and App Behavior — Мобильный интерфейс и поведение приложения</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Compatibility Testing — Тестирование совместимости</td></tr>
<tr><td>Priority — Приоритет</td><td>Medium — Средний</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the application can be moved to the background and reopened without unexpected errors or loss of the authenticated session.
<br>
Проверить, что приложение можно перевести в фоновый режим и повторно открыть без неожиданных ошибок и потери авторизованной сессии.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The application displays an accessible section.<br>В приложении открыт доступный раздел.</li>
<li>An internet connection is available.<br>Доступно подключение к интернету.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Application state</td><td>Background and foreground — Фоновый и активный режим</td></tr>
<tr><td>Session state</td><td>Active — Активна</td></tr>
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
<tr><td>1</td><td>Launch the Sports Direct application and verify the authenticated state.<br>Запустить Sports Direct и убедиться, что пользователь авторизован.</td><td>The authenticated user interface is displayed.<br>Отображается интерфейс авторизованного пользователя.</td></tr>
<tr><td>2</td><td>Open an application section.<br>Открыть раздел приложения.</td><td>The selected section is displayed.<br>Отображается выбранный раздел.</td></tr>
<tr><td>3</td><td>Move the application to the background using the iOS Home gesture.<br>Перевести приложение в фоновый режим с помощью жеста iOS Home.</td><td>The application moves to the background.<br>Приложение переходит в фоновый режим.</td></tr>
<tr><td>4</td><td>Wait briefly and return to the application.<br>Немного подождать и вернуться в приложение.</td><td>The application resumes or reloads correctly.<br>Приложение корректно возобновляет работу или перезагружается.</td></tr>
<tr><td>5</td><td>Verify the displayed section and user session.<br>Проверить отображаемый раздел и пользовательскую сессию.</td><td>The application remains usable, and the user session is retained unless reauthentication is required by the service.<br>Приложение остаётся работоспособным, пользовательская сессия сохраняется, если сервис не требует повторной авторизации.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The application returns from the background correctly. The interface remains functional, and the authenticated session is retained unless the service requires reauthentication.
<br>
Приложение корректно возвращается из фонового режима. Интерфейс остаётся функциональным, авторизованная сессия сохраняется, если сервис не требует повторного входа.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The application returned from the background successfully. The interface remained accessible, and the authenticated user state was retained.
<br>
Приложение успешно вернулось из фонового режима. Интерфейс оставался доступным, авторизованное состояние пользователя сохранилось.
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
