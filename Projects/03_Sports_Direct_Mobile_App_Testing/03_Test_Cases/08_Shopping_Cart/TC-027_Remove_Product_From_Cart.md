<div align="center">

<h1>🧪 TEST CASE TC-027</h1>
<h2>REMOVE PRODUCT FROM CART — УДАЛЕНИЕ ТОВАРА ИЗ КОРЗИНЫ</h2>
<p><strong>Verification of removing a product from the shopping cart — Проверка удаления товара из корзины покупок</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-027</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Remove Product from Cart — Удаление товара из корзины</td></tr>
<tr><td>Module — Модуль</td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the user can remove a selected product from the shopping cart and that the cart updates accordingly.
<br>
Проверить, что пользователь может удалить выбранный товар из корзины и что содержимое корзины обновляется соответствующим образом.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The shopping cart contains at least one product.<br>В корзине находится как минимум один товар.</li>
<li>An internet connection is available.<br>Доступно подключение к интернету.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Cart contents</td><td>One available product — Один доступный товар</td></tr>
<tr><td>Action</td><td>Remove product — Удалить товар</td></tr>
<tr><td>Expected cart state</td><td>Product removed — Товар удалён</td></tr>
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
<tr><td>1</td><td>Open the shopping cart.<br>Открыть корзину покупок.</td><td>The cart displays the added product.<br>В корзине отображается добавленный товар.</td></tr>
<tr><td>2</td><td>Locate the remove or delete control for the product.<br>Найти элемент удаления товара.</td><td>The remove control is available.<br>Элемент удаления доступен.</td></tr>
<tr><td>3</td><td>Tap the remove or delete control.<br>Нажать элемент удаления товара.</td><td>The application processes the removal request.<br>Приложение обрабатывает запрос на удаление.</td></tr>
<tr><td>4</td><td>Confirm the removal if confirmation is requested.<br>Подтвердить удаление, если приложение запрашивает подтверждение.</td><td>The selected product is removed from the cart.<br>Выбранный товар удаляется из корзины.</td></tr>
<tr><td>5</td><td>Review the updated shopping cart.<br>Проверить обновлённую корзину покупок.</td><td>The removed product is no longer displayed, and the cart total is updated.<br>Удалённый товар больше не отображается, общая стоимость корзины обновлена.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The selected product is removed from the shopping cart. The cart contents and total price are updated correctly.
<br>
Выбранный товар удаляется из корзины. Содержимое корзины и общая стоимость обновляются корректно.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The selected product was successfully removed from the shopping cart. The cart contents and total price were updated correctly.
<br>
Выбранный товар успешно удалён из корзины. Содержимое корзины и общая стоимость обновились корректно.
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
