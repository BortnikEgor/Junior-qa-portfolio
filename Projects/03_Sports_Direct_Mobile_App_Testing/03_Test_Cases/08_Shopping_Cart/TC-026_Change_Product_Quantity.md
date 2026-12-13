<div align="center">

<h1>🧪 TEST CASE TC-026</h1>
<h2>CHANGE PRODUCT QUANTITY — ИЗМЕНЕНИЕ КОЛИЧЕСТВА ТОВАРА</h2>
<p><strong>Verification of changing the quantity of a product in the shopping cart — Проверка изменения количества товара в корзине</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-026</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Change Product Quantity — Изменение количества товара</td></tr>
<tr><td>Module — Модуль</td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the user can change the quantity of a product in the shopping cart and that the cart updates the quantity and total price accordingly.
<br>
Проверить, что пользователь может изменить количество товара в корзине и что корзина соответствующим образом обновляет количество и общую стоимость.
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
<tr><td>Initial quantity</td><td>1</td></tr>
<tr><td>New quantity</td><td>2</td></tr>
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
<tr><td>2</td><td>Locate the product quantity controls.<br>Найти элементы управления количеством товара.</td><td>The quantity controls are available.<br>Элементы управления количеством доступны.</td></tr>
<tr><td>3</td><td>Increase the product quantity from 1 to 2.<br>Увеличить количество товара с 1 до 2.</td><td>The selected quantity changes to 2.<br>Выбранное количество изменяется на 2.</td></tr>
<tr><td>4</td><td>Wait for the cart to update.<br>Дождаться обновления корзины.</td><td>The cart reflects the updated quantity.<br>Корзина отображает обновлённое количество.</td></tr>
<tr><td>5</td><td>Review the updated total price.<br>Проверить обновлённую общую стоимость.</td><td>The total price is recalculated according to the quantity.<br>Общая стоимость пересчитывается с учётом количества.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The product quantity is updated successfully. The cart displays the new quantity and recalculates the total price correctly.
<br>
Количество товара успешно обновляется. Корзина отображает новое количество и корректно пересчитывает общую стоимость.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The product quantity was changed successfully. The updated quantity and recalculated total price were displayed correctly.
<br>
Количество товара успешно изменено. Обновлённое количество и пересчитанная общая стоимость отображались корректно.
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
