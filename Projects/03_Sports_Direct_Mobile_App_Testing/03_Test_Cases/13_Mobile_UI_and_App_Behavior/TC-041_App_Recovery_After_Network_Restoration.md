<div align="center">

<h1>🧪 TEST CASE TC-041</h1>
<h2>APP RECOVERY AFTER NETWORK RESTORATION — ВОССТАНОВЛЕНИЕ ПРИЛОЖЕНИЯ ПОСЛЕ ВОЗОБНОВЛЕНИЯ СЕТИ</h2>
<p><strong>Verification of application recovery after internet connectivity is restored — Проверка восстановления работы приложения после возобновления интернет-соединения</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-RECOVERY%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-041</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>App Recovery After Network Restoration — Восстановление приложения после возобновления сети</td></tr>
<tr><td>Module — Модуль</td><td>Mobile UI and App Behavior — Мобильный интерфейс и поведение приложения</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Recovery Testing — Тестирование восстановления</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the application restores network-dependent functionality after the device internet connection is re-established.
<br>
Проверить, что приложение восстанавливает функции, требующие подключения к сети, после повторного подключения устройства к интернету.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The device has experienced a temporary network interruption.<br>На устройстве произошло временное прерывание сетевого соединения.</li>
<li>The application remains open.<br>Приложение остаётся открытым.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Initial network state</td><td>Disconnected — Отключено</td></tr>
<tr><td>Restored network state</td><td>Connected — Подключено</td></tr>
<tr><td>Test action</td><td>Reload network-dependent content — Повторная загрузка сетевого содержимого</td></tr>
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
<tr><td>1</td><td>Verify that the device network connection is unavailable.<br>Убедиться, что сетевое соединение устройства отсутствует.</td><td>The device is disconnected from the internet.<br>Устройство отключено от интернета.</td></tr>
<tr><td>2</td><td>Restore the device network connection.<br>Восстановить сетевое соединение устройства.</td><td>The device reconnects to the internet.<br>Устройство повторно подключается к интернету.</td></tr>
<tr><td>3</td><td>Return to the Sports Direct application.<br>Вернуться в приложение Sports Direct.</td><td>The application remains accessible.<br>Приложение остаётся доступным.</td></tr>
<tr><td>4</td><td>Refresh the previously unavailable content.<br>Обновить содержимое, которое ранее было недоступно.</td><td>The application sends a new request to load the content.<br>Приложение отправляет новый запрос на загрузку содержимого.</td></tr>
<tr><td>5</td><td>Review the loaded content.<br>Проверить загруженное содержимое.</td><td>Network-dependent content loads successfully.<br>Содержимое, требующее подключения к сети, успешно загружается.</td></tr>
<tr><td>6</td><td>Verify the authenticated user state.<br>Убедиться, что пользователь остаётся авторизованным.</td><td>The authenticated session remains active.<br>Авторизованная сессия остаётся активной.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
After network connectivity is restored, the application successfully reloads network-dependent content and remains functional. The authenticated session is retained.
<br>
После восстановления сетевого соединения приложение успешно загружает сетевое содержимое и продолжает работать. Авторизованная сессия сохраняется.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
After network restoration, the application resumed normal operation. Network-dependent content loaded successfully, and the authenticated session remained active.
<br>
После восстановления сети приложение возобновило нормальную работу. Сетевое содержимое успешно загрузилось, авторизованная сессия осталась активной.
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
