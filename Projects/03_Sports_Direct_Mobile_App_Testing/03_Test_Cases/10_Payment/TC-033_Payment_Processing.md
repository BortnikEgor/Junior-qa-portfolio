<div align="center">

<h1>🧪 TEST CASE TC-033</h1>
<h2>PAYMENT PROCESSING — ОБРАБОТКА ПЛАТЕЖА</h2>
<p><strong>Verification of payment processing and payment response handling — Проверка обработки платежа и получения ответа от платёжной системы</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-033</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Payment Processing — Обработка платежа</td></tr>
<tr><td>Module — Модуль</td><td>Payment — Оплата</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the application correctly handles the payment process and displays the appropriate response from the payment system. The test must not result in an actual financial charge.
<br>
Проверить, что приложение корректно обрабатывает процесс оплаты и отображает соответствующий ответ платёжной системы. Тест не должен приводить к реальному списанию денежных средств.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The checkout process has reached the payment stage.<br>Процесс оформления заказа достиг этапа оплаты.</li>
<li>A payment method is selected.<br>Выбран способ оплаты.</li>
<li>A safe test or non-charging payment flow is available.<br>Доступен безопасный тестовый сценарий оплаты без списания денежных средств.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Payment method</td><td>Selected available payment method — Выбранный доступный способ оплаты</td></tr>
<tr><td>Payment environment</td><td>Test or non-charging flow — Тестовый сценарий без списания</td></tr>
<tr><td>Actual charge</td><td>Not permitted — Не допускается</td></tr>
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
<tr><td>1</td><td>Open the payment section during checkout.<br>Открыть раздел оплаты при оформлении заказа.</td><td>The selected payment method is displayed.<br>Отображается выбранный способ оплаты.</td></tr>
<tr><td>2</td><td>Review the payment details before continuing.<br>Проверить платёжные данные перед продолжением.</td><td>The available payment information is displayed correctly.<br>Доступная платёжная информация отображается корректно.</td></tr>
<tr><td>3</td><td>Use the designated test or non-charging payment flow.<br>Использовать предусмотренный тестовый сценарий оплаты без списания.</td><td>The application accepts the test payment request.<br>Приложение принимает тестовый запрос на оплату.</td></tr>
<tr><td>4</td><td>Submit the payment request in the safe test environment.<br>Отправить запрос на оплату в безопасной тестовой среде.</td><td>The payment request is processed by the test flow.<br>Запрос на оплату обрабатывается тестовым сценарием.</td></tr>
<tr><td>5</td><td>Review the payment response displayed by the application.<br>Проверить ответ об оплате, отображаемый приложением.</td><td>The application displays the appropriate payment status or response.<br>Приложение отображает соответствующий статус или ответ об оплате.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The payment request is handled correctly in the safe test environment. The application displays the appropriate payment response, and no real financial charge is made.
<br>
Запрос на оплату корректно обрабатывается в безопасной тестовой среде. Приложение отображает соответствующий ответ, реальные денежные средства не списываются.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The payment flow was handled correctly in the tested scenario. The application displayed the appropriate response without requiring an actual financial charge.
<br>
Платёжный сценарий был корректно обработан в ходе проверки. Приложение отобразило соответствующий ответ без необходимости реального списания денежных средств.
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
