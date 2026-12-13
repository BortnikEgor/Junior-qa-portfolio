<div align="center">

<h1>🧪 TEST CASE TC-005</h1>
<h2>REGISTRATION FORM VALIDATION — ВАЛИДАЦИЯ ФОРМЫ РЕГИСТРАЦИИ</h2>
<p><strong>Verification of registration form validation — Проверка валидации формы регистрации</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>
<table>
<tr><td>Test Case ID — Идентификатор</td><td>TC-005</td></tr>
<tr><td>Test Case Title — Название</td><td>Registration Form Validation — Валидация формы регистрации</td></tr>
<tr><td>Module — Модуль</td><td>Installation and Registration — Установка и регистрация</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>
<p>Verify that the registration form validates required fields and rejects invalid or incomplete data.<br>Проверить, что форма регистрации проверяет обязательные поля и отклоняет некорректные или неполные данные.</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>
<ol>
<li>The application is installed and launched.<br>Приложение установлено и запущено.</li>
<li>The user is not logged in.<br>Пользователь не авторизован.</li>
<li>The registration form is open.<br>Открыта форма регистрации.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>
<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>Email</td><td>Invalid email format — Некорректный формат электронной почты</td></tr>
<tr><td>Password</td><td>Empty or invalid password — Пустой или некорректный пароль</td></tr>
<tr><td>Required fields</td><td>Empty fields — Незаполненные поля</td></tr>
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
<tr><td>1</td><td>Open the registration form.<br>Открыть форму регистрации.</td><td>The registration form is displayed.<br>Форма регистрации отображается.</td></tr>
<tr><td>2</td><td>Leave required fields empty.<br>Оставить обязательные поля пустыми.</td><td>The application indicates that required fields must be completed.<br>Приложение указывает на необходимость заполнить обязательные поля.</td></tr>
<tr><td>3</td><td>Enter an invalid email address.<br>Ввести некорректный адрес электронной почты.</td><td>The email field displays a validation message or rejects the value.<br>Поле электронной почты отображает сообщение валидации или отклоняет значение.</td></tr>
<tr><td>4</td><td>Enter a password that does not meet the requirements.<br>Ввести пароль, не соответствующий требованиям.</td><td>The application indicates the password requirements.<br>Приложение указывает требования к паролю.</td></tr>
<tr><td>5</td><td>Submit the form with invalid or incomplete data.<br>Отправить форму с некорректными или неполными данными.</td><td>The account is not created and validation feedback is displayed.<br>Аккаунт не создаётся, отображаются сообщения валидации.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>
<p>The application prevents registration with invalid or incomplete data and clearly indicates the fields that require correction.<br>Приложение не позволяет зарегистрироваться с некорректными или неполными данными и указывает поля, которые необходимо исправить.</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>
<p>The registration form correctly validated the entered data and displayed feedback for invalid or incomplete fields. Registration was not completed with invalid data.<br>Форма регистрации корректно проверила введённые данные и отобразила сообщения для некорректных или незаполненных полей. Регистрация с некорректными данными не была выполнена.</p>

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

