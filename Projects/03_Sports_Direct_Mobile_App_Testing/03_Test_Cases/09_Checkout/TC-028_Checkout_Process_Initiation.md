<div align="center">

<h1>🧪 TEST CASE TC-028</h1>
<h2>CHECKOUT PROCESS INITIATION — НАЧАЛО ПРОЦЕССА ОФОРМЛЕНИЯ ЗАКАЗА</h2>
<p><strong>Verification of initiating the checkout process from the shopping cart — Проверка начала оформления заказа из корзины покупок</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-028</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Checkout Process Initiation — Начало процесса оформления заказа</td></tr>
<tr><td>Module — Модуль</td><td>Checkout — Оформление заказа</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that an authenticated user can initiate the checkout process from a shopping cart containing a product.
<br>
Проверить, что авторизованный пользователь может начать оформление заказа из корзины, содержащей товар.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The shopping cart contains at least one available product.<br>В корзине находится как минимум один доступный товар.</li>
<li>An internet connection is available.<br>Доступно подключение к интернету.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Shopping cart</td><td>Contains an available product — Содержит доступный товар</td></tr>
<tr><td>Checkout action</td><td>Proceed to checkout — Перейти к оформлению заказа</td></tr>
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
<tr><td>1</td><td>Open the shopping cart.<br>Открыть корзину покупок.</td><td>The cart displays the selected product.<br>В корзине отображается выбранный товар.</td></tr>
<tr><td>2</td><td>Review the product and cart total.<br>Проверить товар и общую стоимость корзины.</td><td>The product information and total are displayed correctly.<br>Информация о товаре и общая стоимость отображаются корректно.</td></tr>
<tr><td>3</td><td>Locate the checkout button.<br>Найти кнопку перехода к оформлению заказа.</td><td>The checkout button is available.<br>Кнопка оформления заказа доступна.</td></tr>
<tr><td>4</td><td>Tap the checkout button.<br>Нажать кнопку оформления заказа.</td><td>The application starts the checkout process.<br>Приложение начинает процесс оформления заказа.</td></tr>
<tr><td>5</td><td>Review the opened checkout page.<br>Проверить открывшуюся страницу оформления заказа.</td><td>The checkout page is displayed correctly.<br>Страница оформления заказа отображается корректно.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The checkout process starts successfully from the shopping cart. The checkout page is displayed without errors, and the selected cart contents are retained.
<br>
Процесс оформления заказа успешно начинается из корзины. Страница оформления отображается без ошибок, выбранные товары сохраняются.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The checkout process was initiated successfully. The checkout page opened correctly, and the selected cart contents were retained.
<br>
Процесс оформления заказа успешно запущен. Страница оформления открылась корректно, выбранные товары сохранились.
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
