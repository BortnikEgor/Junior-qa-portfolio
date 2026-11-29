<div align="center">

<h1>🧪 TEST CASE TC-020</h1>
<h2>SHOPPING CART TOTAL CALCULATION</h2>
<p><strong>Проверка расчёта общей суммы корзины</strong></p>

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
<tr><td><strong>Test Case ID — ID тест-кейса</strong></td><td>TC-020</td></tr>
<tr><td><strong>Title — Название</strong></td><td>Shopping Cart Total Calculation — Проверка расчёта общей суммы корзины</td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td><strong>Test Type — Тип тестирования</strong></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><strong>Priority — Приоритет</strong></td><td>High — Высокий</td></tr>
<tr><td><strong>Test Status — Статус теста</strong></td><td>PASS — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>Verify that the shopping cart total is calculated correctly based on product prices, quantities and applicable discounts or additional charges.</p>
<p>Проверить корректность расчёта общей суммы корзины с учётом цен товаров, их количества, применимых скидок и дополнительных начислений.</p>

<h2>⚙️ 03. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible — Сайт Hi-Tech доступен.</li>
<li>At least one product is available for purchase — Как минимум один товар доступен для покупки.</li>
<li>A product with a displayed price can be selected — Можно выбрать товар с отображаемой ценой.</li>
<li>The shopping cart is available — Корзина покупок доступна.</li>
</ol>

<h2>🧾 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Product — Товар</td><td>Product with a displayed price — Товар с отображаемой ценой</td></tr>
<tr><td>Product Price — Цена товара</td><td>Price displayed on the website — Цена, отображаемая на сайте</td></tr>
<tr><td>Quantity — Количество</td><td>Selected product quantity — Выбранное количество товара</td></tr>
<tr><td>Discounts and Charges — Скидки и начисления</td><td>Applicable discounts or additional charges — Применимые скидки или дополнительные начисления</td></tr>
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
<tr><td>2</td><td>Select a product with a displayed price — Выбрать товар с отображаемой ценой</td><td>The selected product page is displayed — Открывается страница выбранного товара</td></tr>
<tr><td>3</td><td>Add the product to the shopping cart — Добавить товар в корзину</td><td>The product is added successfully — Товар успешно добавлен</td></tr>
<tr><td>4</td><td>Open the shopping cart — Открыть корзину покупок</td><td>The selected product is displayed — Отображается выбранный товар</td></tr>
<tr><td>5</td><td>Check the product price, quantity and displayed total — Проверить цену товара, количество и отображаемую сумму</td><td>The displayed information corresponds to the selected product and quantity — Информация соответствует выбранному товару и его количеству</td></tr>
<tr><td>6</td><td>Calculate the expected total manually and compare it with the displayed total — Рассчитать ожидаемую сумму вручную и сравнить её с отображаемой суммой</td><td>The displayed total matches the calculated amount, considering applicable discounts and charges — Отображаемая сумма совпадает с расчётом с учётом применимых скидок и начислений</td></tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The shopping cart total is calculated correctly based on product prices, quantities, discounts and additional charges, if applicable.</p>
<p>Общая сумма корзины рассчитывается корректно на основании цен товаров, количества, скидок и дополнительных начислений, если они применяются.</p>

<h2>📊 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>The test was completed successfully. The displayed product price, quantity and shopping cart total were checked. The manually calculated amount matched the displayed total, taking applicable discounts and charges into account. No discrepancies were found.</p>
<p>Тестирование завершено успешно. Были проверены цена товара, количество и общая сумма корзины. Сумма, рассчитанная вручную, совпала с отображаемой суммой с учётом применимых скидок и начислений. Расхождений не обнаружено.</p>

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
<strong>END OF TEST CASE TC-020</strong>
<p><sub>HI-TECH E-COMMERCE TESTING PROJECT</sub></p>
<p><sub>Junior QA Engineer Portfolio</sub></p>
</div>
