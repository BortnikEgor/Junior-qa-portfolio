<div align="center">

<h1>🧪 TEST CASE TC-009</h1>
<h2>USER LOGOUT — ВЫХОД ПОЛЬЗОВАТЕЛЯ ИЗ АККАУНТА</h2>
<p><strong>Verification of user logout functionality — Проверка функции выхода пользователя из аккаунта</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-009</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>User Logout — Выход пользователя из аккаунта</td></tr>
<tr><td>Module — Модуль</td><td>Login and Account Management — Вход и управление аккаунтом</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that an authenticated user can successfully log out of the Sports Direct application.
<br>
Проверить, что авторизованный пользователь может успешно выйти из приложения Sports Direct.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The account section is accessible.<br>Раздел аккаунта доступен.</li>
<li>An internet connection is available.<br>Доступно подключение к интернету.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User account</td><td>Authenticated user account — Авторизованная учётная запись пользователя</td></tr>
<tr><td>Action</td><td>Sign Out / Log Out — Выход из аккаунта</td></tr>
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
<tr>
<td>1</td>
<td>Open the account section of the application.<br>Открыть раздел аккаунта приложения.</td>
<td>The account information of the authenticated user is displayed.<br>Отображается информация об аккаунте авторизованного пользователя.</td>
</tr>
<tr>
<td>2</td>
<td>Locate the Sign Out or Log Out option.<br>Найти опцию Sign Out или Log Out.</td>
<td>The logout option is available.<br>Опция выхода из аккаунта доступна.</td>
</tr>
<tr>
<td>3</td>
<td>Select the logout option.<br>Выбрать опцию выхода из аккаунта.</td>
<td>The application processes the logout request.<br>Приложение обрабатывает запрос на выход.</td>
</tr>
<tr>
<td>4</td>
<td>Open the account section again.<br>Повторно открыть раздел аккаунта.</td>
<td>The application displays the unauthenticated state and provides the option to sign in.<br>Приложение отображает состояние без авторизации и предоставляет возможность войти в аккаунт.</td>
</tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The user is successfully logged out. Account-specific functions are no longer accessible until the user signs in again.
<br>
Пользователь успешно выходит из аккаунта. Функции, доступные авторизованному пользователю, становятся недоступны до повторного входа.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The logout operation completed successfully. The application displayed the unauthenticated account state.
<br>
Выход из аккаунта выполнен успешно. Приложение отобразило состояние пользователя без авторизации.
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

