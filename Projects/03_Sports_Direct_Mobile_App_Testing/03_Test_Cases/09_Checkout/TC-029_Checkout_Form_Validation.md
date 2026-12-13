<div align="center">

<h1>🧪 TEST CASE TC-029</h1>
<h2>CHECKOUT FORM VALIDATION — ПРОВЕРКА ВАЛИДАЦИИ ФОРМЫ ОФОРМЛЕНИЯ ЗАКАЗА</h2>
<p><strong>Verification of checkout form validation when required information is missing or invalid — Проверка валидации формы оформления заказа при отсутствии или некорректности обязательных данных</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-NEGATIVE%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-029</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Checkout Form Validation — Проверка валидации формы оформления заказа</td></tr>
<tr><td>Module — Модуль</td><td>Checkout — Оформление заказа</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Negative Testing — Негативное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the checkout form validates required fields and prevents proceeding when mandatory information is missing or invalid.
<br>
Проверить, что форма оформления заказа проверяет обязательные поля и не позволяет продолжить процесс при отсутствии или некорректности обязательной информации.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The checkout page is open.<br>Открыта страница оформления заказа.</li>
<li>The checkout form contains required fields.<br>Форма оформления заказа содержит обязательные поля.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Required fields</td><td>Checkout mandatory fields — Обязательные поля оформления заказа</td></tr>
<tr><td>Invalid input</td><td>Empty or incorrectly formatted data — Пустые данные или данные неверного формата</td></tr>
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
<tr><td>1</td><td>Open the checkout form.<br>Открыть форму оформления заказа.</td><td>The checkout form is displayed.<br>Отображается форма оформления заказа.</td></tr>
<tr><td>2</td><td>Leave one or more required fields empty.<br>Оставить одно или несколько обязательных полей пустыми.</td><td>The required fields remain empty.<br>Обязательные поля остаются незаполненными.</td></tr>
<tr><td>3</td><td>Enter incorrectly formatted data in a field, if applicable.<br>Ввести данные неверного формата в одно из полей, если это применимо.</td><td>The entered invalid data is available for validation.<br>Введённые некорректные данные доступны для проверки.</td></tr>
<tr><td>4</td><td>Attempt to continue to the next checkout step.<br>Попытаться перейти к следующему этапу оформления заказа.</td><td>The application validates the form and prevents continuation.<br>Приложение проверяет форму и блокирует переход дальше.</td></tr>
<tr><td>5</td><td>Review the validation messages.<br>Проверить сообщения валидации.</td><td>Relevant validation messages are displayed near the corresponding fields or in the form.<br>Соответствующие сообщения валидации отображаются рядом с нужными полями или в форме.</td></tr>
<tr><td>6</td><td>Correct the invalid or missing information.<br>Исправить некорректные или отсутствующие данные.</td><td>The form accepts valid information.<br>Форма принимает корректную информацию.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The checkout form identifies missing or invalid required information, displays appropriate validation messages and prevents continuation until the required data is corrected.
<br>
Форма оформления заказа выявляет отсутствующие или некорректные обязательные данные, отображает соответствующие сообщения и блокирует продолжение до исправления информации.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The checkout form validated the entered information correctly. Validation messages were displayed for invalid or missing data, and the form accepted corrected information.
<br>
Форма оформления заказа корректно проверяла введённую информацию. Для некорректных или отсутствующих данных отображались сообщения валидации, исправленные данные принимались формой.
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
