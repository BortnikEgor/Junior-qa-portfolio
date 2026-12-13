<div align="center">

<h1>🧪 TEST CASE TC-040</h1>
<h2>NETWORK INTERRUPTION — ПРЕРЫВАНИЕ СЕТЕВОГО СОЕДИНЕНИЯ</h2>
<p><strong>Verification of application behavior during temporary network interruption — Проверка поведения приложения при временном прерывании сетевого соединения</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-NEGATIVE%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-040</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Network Interruption — Прерывание сетевого соединения</td></tr>
<tr><td>Module — Модуль</td><td>Mobile UI and App Behavior — Мобильный интерфейс и поведение приложения</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Negative Testing — Негативное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the application handles temporary network interruption correctly and informs the user when network-dependent functionality is unavailable.
<br>
Проверить, что приложение корректно обрабатывает временное прерывание сети и информирует пользователя о недоступности функций, требующих подключения к интернету.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>An internet connection is initially available.<br>Изначально доступно подключение к интернету.</li>
<li>The application is open on a section that requires network access.<br>Приложение открыто в разделе, требующем сетевого подключения.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Initial network state</td><td>Connected — Подключено</td></tr>
<tr><td>Interrupted network state</td><td>Disconnected — Отключено</td></tr>
<tr><td>Test action</td><td>Open or refresh network-dependent content — Открыть или обновить сетевое содержимое</td></tr>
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
<tr><td>1</td><td>Launch the application and verify the authenticated state.<br>Запустить приложение и убедиться, что пользователь авторизован.</td><td>The authenticated user interface is displayed.<br>Отображается интерфейс авторизованного пользователя.</td></tr>
<tr><td>2</td><td>Open a section that requires an internet connection.<br>Открыть раздел, требующий подключения к интернету.</td><td>The selected content loads successfully.<br>Выбранное содержимое успешно загружается.</td></tr>
<tr><td>3</td><td>Disable the device network connection using iOS settings or controls.<br>Отключить сетевое соединение устройства через настройки или элементы управления iOS.</td><td>The device loses network connectivity.<br>Устройство теряет подключение к сети.</td></tr>
<tr><td>4</td><td>Attempt to refresh or open network-dependent content.<br>Попытаться обновить или открыть содержимое, требующее подключения к сети.</td><td>The application handles the unavailable connection without crashing.<br>Приложение обрабатывает отсутствие соединения без аварийного завершения.</td></tr>
<tr><td>5</td><td>Review the displayed application response.<br>Проверить отображаемую реакцию приложения.</td><td>An appropriate error message, retry option or offline state is displayed, where supported.<br>Отображается соответствующее сообщение об ошибке, возможность повторной попытки или автономное состояние, если оно поддерживается.</td></tr>
<tr><td>6</td><td>Verify that the application remains accessible.<br>Убедиться, что приложение остаётся доступным.</td><td>The application remains open and usable within available offline functionality.<br>Приложение остаётся открытым и работоспособным в рамках доступных автономных функций.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The application handles network interruption without crashing. Network-dependent operations are handled appropriately, and the user receives relevant feedback.
<br>
Приложение обрабатывает прерывание сети без аварийного завершения. Сетевые операции обрабатываются корректно, пользователь получает соответствующее уведомление.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The application handled the network interruption correctly. It remained accessible and responded appropriately to unavailable network-dependent functionality.
<br>
Приложение корректно обработало прерывание сетевого соединения. Оно оставалось доступным и соответствующим образом реагировало на недоступность сетевых функций.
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
