<div align="center">

<h1>🧪 TEST CASE TC-025</h1>
<h2>ADD PRODUCT TO CART — ДОБАВЛЕНИЕ ТОВАРА В КОРЗИНУ</h2>
<p><strong>Verification of adding a selected product to the shopping cart — Проверка добавления выбранного товара в корзину</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-025</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Add Product to Cart — Добавление товара в корзину</td></tr>
<tr><td>Module — Модуль</td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that an authenticated user can add a selected available product to the shopping cart and that the product is displayed in the cart.
<br>
Проверить, что авторизованный пользователь может добавить выбранный доступный товар в корзину и что товар отображается в корзине.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>A product details page is open.<br>Открыта страница информации о товаре.</li>
<li>All required product options have been selected, if applicable.<br>Все обязательные параметры товара выбраны, если это требуется.</li>
<li>An internet connection is available.<br>Доступно подключение к интернету.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Product</td><td>One available product — Один доступный товар</td></tr>
<tr><td>Product options</td><td>Valid selected options — Корректно выбранные параметры</td></tr>
<tr><td>Quantity</td><td>1</td></tr>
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
<tr><td>1</td><td>Open an available product details page.<br>Открыть страницу доступного товара.</td><td>The product details page is displayed.<br>Отображается страница товара.</td></tr>
<tr><td>2</td><td>Select the required product options, if applicable.<br>Выбрать необходимые параметры товара, если это предусмотрено.</td><td>The required options are selected.<br>Необходимые параметры выбраны.</td></tr>
<tr><td>3</td><td>Locate the Add to Basket or Add to Bag button.<br>Найти кнопку добавления товара в корзину.</td><td>The add-to-cart control is available.<br>Элемент добавления товара в корзину доступен.</td></tr>
<tr><td>4</td><td>Tap the add-to-cart button.<br>Нажать кнопку добавления товара в корзину.</td><td>The application processes the request successfully.<br>Приложение успешно обрабатывает запрос.</td></tr>
<tr><td>5</td><td>Open the shopping cart.<br>Открыть корзину покупок.</td><td>The selected product is displayed in the cart.<br>Выбранный товар отображается в корзине.</td></tr>
<tr><td>6</td><td>Verify the product name and quantity.<br>Проверить название и количество товара.</td><td>The cart displays the correct product and quantity.<br>В корзине отображаются корректный товар и количество.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The selected product is successfully added to the shopping cart. The cart displays the correct product information and quantity.
<br>
Выбранный товар успешно добавляется в корзину. В корзине отображаются корректная информация о товаре и его количество.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The selected product was successfully added to the shopping cart. The product information and quantity were displayed correctly.
<br>
Выбранный товар успешно добавлен в корзину. Информация о товаре и его количество отображались корректно.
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
