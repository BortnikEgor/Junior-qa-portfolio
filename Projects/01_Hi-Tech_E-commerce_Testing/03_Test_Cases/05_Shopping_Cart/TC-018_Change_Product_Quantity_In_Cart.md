<div align="center">

<h1>🧪 TEST CASE TC-018</h1>
<h2>CHANGE PRODUCT QUANTITY IN CART</h2>
<p><strong>Изменение количества товара в корзине</strong></p>

<p>
<img src="https://img.shields.io/badge/Project-Hi--Tech-blue">
<img src="https://img.shields.io/badge/Type-Functional%20Testing-purple">
<img src="https://img.shields.io/badge/Priority-High-orange">
<img src="https://img.shields.io/badge/Status-PASS-brightgreen">
</p>

</div>

<hr>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td><strong>Test Case ID — ID тест-кейса</strong></td><td>TC-018</td></tr>
<tr><td><strong>Title — Название</strong></td><td>Change Product Quantity in Cart — Изменение количества товара в корзине</td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td><strong>Test Type — Тип тестирования</strong></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><strong>Priority — Приоритет</strong></td><td>High — Высокий</td></tr>
<tr><td><strong>Test Status — Статус теста</strong></td><td>PASS — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>Verify that the user can change the quantity of a product in the shopping cart and that the subtotal and cart total are recalculated correctly.</p>
<p>Проверить, что пользователь может изменить количество товара в корзине и что промежуточная и общая суммы пересчитываются корректно.</p>

<h2>⚙️ 03. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible — Сайт Hi-Tech доступен.</li>
<li>At least one product is available for purchase — Как минимум один товар доступен для покупки.</li>
<li>A product has been added to the shopping cart — Товар добавлен в корзину.</li>
<li>The shopping cart is open — Корзина покупок открыта.</li>
</ol>

<h2>🧾 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Product — Товар</td><td>Product added to the cart — Товар, добавленный в корзину</td></tr>
<tr><td>Initial Quantity — Исходное количество</td><td>1</td></tr>
<tr><td>Updated Quantity — Новое количество</td><td>Increased quantity — Увеличенное количество</td></tr>
</table>

<h2>🖥️ 05. TEST ENVIRONMENT — ТЕСТОВОЕ ОКРУЖЕНИЕ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Application — Приложение</td><td>Hi-Tech E-commerce Website</td></tr>
<tr><td>Website — Веб-сайт</td><td>https://hi-tech.md/</td></tr>
<tr><td>Operating System — ОС</td><td>macOS</td></tr>
<tr><td>Browser — Браузер</td><td>Google Chrome</td></tr>
<tr><td>Browser Version — Версия браузера</td><td>Not Recorded — Не зафиксирована</td></tr>
<tr><td>Device — Устройство</td><td>Desktop — Настольное устройство</td></tr>
<tr><td>Screen Resolution — Разрешение экрана</td><td>Not Recorded — Не зафиксировано</td></tr>
<tr><td>Test Date — Дата тестирования</td><td>29.11.2026</td></tr>
</table>

<h2>🔢 06. TEST STEPS — ШАГИ ТЕСТИРОВАНИЯ</h2>

<table>
<tr><th>Step — Шаг</th><th>Action — Действие</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>1</td><td>Open the Hi-Tech website — Открыть сайт Hi-Tech</td><td>The homepage is displayed — Отображается главная страница</td></tr>
<tr><td>2</td><td>Add a product to the shopping cart — Добавить товар в корзину</td><td>The product is added successfully — Товар успешно добавлен</td></tr>
<tr><td>3</td><td>Open the shopping cart — Открыть корзину покупок</td><td>The selected product is displayed — Отображается выбранный товар</td></tr>
<tr><td>4</td><td>Locate the quantity control — Найти элемент управления количеством товара</td><td>The quantity control is displayed — Элемент управления количеством отображается</td></tr>
<tr><td>5</td><td>Increase the product quantity — Увеличить количество товара</td><td>The product quantity is updated — Количество товара обновлено</td></tr>
<tr><td>6</td><td>Check the updated subtotal and cart total — Проверить обновлённую промежуточную и общую суммы</td><td>The subtotal and cart total are recalculated correctly — Промежуточная и общая суммы пересчитаны корректно</td></tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The product quantity is successfully updated. The subtotal and cart total are recalculated according to the updated quantity and product price.</p>
<p>Количество товара успешно изменено. Промежуточная и общая суммы пересчитываются с учётом нового количества и цены товара.</p>

<h2>📊 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>The test was completed successfully. The product quantity was changed in the shopping cart. The updated quantity was displayed correctly, and the subtotal and cart total were recalculated accordingly. No discrepancies were found.</p>
<p>Тестирование завершено успешно. Количество товара в корзине было изменено. Новое количество отображалось корректно, а промежуточная и общая суммы были пересчитаны соответствующим образом. Расхождений не обнаружено.</p>

<h2>📋 09. EXECUTION STATUS — РЕЗУЛЬТАТ ВЫПОЛНЕНИЯ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Result — Результат</th></tr>
<tr><td>Test Status — Статус теста</td><td>PASS — Пройден</td></tr>
<tr><td>Passed Steps — Успешные шаги</td><td>6</td></tr>
<tr><td>Failed Steps — Неуспешные шаги</td><td>0</td></tr>
<tr><td>Blocked Steps — Заблокированные шаги</td><td>0</td></tr>
<tr><td>Defect ID — ID дефекта</td><td>N/A — Дефекты не обнаружены</td></tr>
<tr><td>Evidence — Доказательства</td><td>Not Attached — Не приложены</td></tr>
</table>

<hr>

<div align="center">
<h3>🟢 TEST RESULT: PASS</h3>
<strong>END OF TEST CASE TC-018</strong>
<p><sub>HI-TECH E-COMMERCE TESTING PROJECT</sub></p>
<p><sub>Junior QA Engineer Portfolio</sub></p>
</div>
