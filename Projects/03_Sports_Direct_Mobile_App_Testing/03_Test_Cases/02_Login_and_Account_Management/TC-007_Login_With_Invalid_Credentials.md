<div align="center">

<h1>🧪 TEST CASE TC-007</h1>
<h2>LOGIN WITH INVALID CREDENTIALS — ВХОД С НЕКОРРЕКТНЫМИ УЧЁТНЫМИ ДАННЫМИ</h2>
<p><strong>Verification of login validation with invalid credentials — Проверка валидации входа с некорректными учётными данными</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>
<table>
<tr><td>Test Case ID — Идентификатор</td><td>TC-007</td></tr>
<tr><td>Test Case Title — Название</td><td>Login with Invalid Credentials — Вход с некорректными учётными данными</td></tr>
<tr><td>Module — Модуль</td><td>Login and Account Management — Вход и управление аккаунтом</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Negative Testing — Негативное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>
<p>Verify that the application rejects invalid login credentials and prevents unauthorized access.<br>Проверить, что приложение отклоняет некорректные учётные данные и предотвращает несанкционированный доступ.</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>
<ol>
<li>The application is installed and launched.<br>Приложение установлено и запущено.</li>
<li>The user is logged out.<br>Пользователь вышел из аккаунта.</li>
<li>The login form is open.<br>Открыта форма входа.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>
<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>Email</td><td>Unregistered or invalid email address — Незарегистрированный или некорректный адрес электронной почты</td></tr>
<tr><td>Password</td><td>Incorrect password — Неверный пароль</td></tr>
</table>

---

<h2>📱 5. TEST ENVIRONMENT — ТЕСТОВАЯ СРЕДА</h2>
<table>
<tr><td>Device — Устройство</td><td>iPhone 14 Pro Max</td></tr>
<tr><td>Operating System — ОС</td><td>iOS 27.2.1</td></tr>
<tr><td>Application — Приложение</td><td>Sports Direct Mobile App</td></tr>
<tr><td>Testing Date — Дата тестирования</td><td>13.12.2026</td></tr>
<tr><td>Execution Date — Дата выполнения</td><td>13.12.2026</td></tr>
</table>

---

<h2>🚀 6. TEST STEPS — ШАГИ ТЕСТИРОВАНИЯ</h2>
<table>
<tr><th>Step</th><th>Action — Действие</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>1</td><td>Open the login form.<br>Открыть форму входа.</td><td>The login form is displayed.<br>Отображается форма входа.</td></tr>
<tr><td>2</td><td>Enter an invalid or unregistered email address.<br>Ввести некорректный или незарегистрированный адрес электронной почты.</td><td>The email value is entered into the field.<br>Значение вводится в поле электронной почты.</td></tr>
<tr><td>3</td><td>Enter an incorrect password.<br>Ввести неверный пароль.</td><td>The password is entered into the field.<br>Пароль вводится в соответствующее поле.</td></tr>
<tr><td>4</td><td>Submit the login form.<br>Отправить форму входа.</td><td>The application rejects the credentials and displays an error message.<br>Приложение отклоняет учётные данные и отображает сообщение об ошибке.</td></tr>
<tr><td>5</td><td>Check the current account state.<br>Проверить текущее состояние аккаунта.</td><td>The user remains unauthenticated.<br>Пользователь остаётся неавторизованным.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>
<p>The application rejects invalid credentials, displays appropriate feedback and does not grant access to the account.<br>Приложение отклоняет некорректные учётные данные, отображает соответствующее сообщение и не предоставляет доступ к аккаунту.</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>
<p>The application rejected the invalid credentials, displayed an error message and did not authorize the user.<br>Приложение отклонило некорректные учётные данные, отобразило сообщение об ошибке и не авторизовало пользователя.</p>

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

