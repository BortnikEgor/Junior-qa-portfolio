<div align="center">

<h1>🧪 TEST CASE TC-032</h1>
<h2>ORDER SUMMARY VERIFICATION</h2>
<p><strong>Проверка итоговой информации о заказе</strong></p>

<img src="https://img.shields.io/badge/PROJECT-HI--TECH-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL_TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

<p>Manual Testing — Ручное тестирование | Functional Testing — Функциональное тестирование</p>

</div>

<hr>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td width="35%"><b>Test Case ID — ID тест-кейса</b></td><td>TC-032</td></tr>
<tr><td><b>Title — Название</b></td><td>Order Summary Verification — Проверка итоговой информации о заказе</td></tr>
<tr><td><b>Project — Проект</b></td><td>Hi-Tech E-commerce Website Testing</td></tr>
<tr><td><b>Module — Модуль</b></td><td>Checkout — Оформление заказа</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий</td></tr>
<tr><td><b>Test Status — Статус тест-кейса</b></td><td>Pass — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>To verify that the order summary displays the correct products, quantities, prices and total amount before order submission.</p>

<p>Проверить, что итоговая информация о заказе правильно отображает товары, их количество, цены и общую сумму перед отправкой заказа.</p>

<h2>🔐 03. PRECONDITIONS — ПРЕДВАРИТЕЛЬНЫЕ УСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible. — Сайт Hi-Tech доступен.</li>
<li>The shopping cart contains at least one product. — В корзине находится хотя бы один товар.</li>
<li>The checkout process is available. — Процесс оформления заказа доступен.</li>
<li>The order summary is displayed during checkout, if provided. — Во время оформления отображается итоговая информация о заказе, если она предусмотрена.</li>
</ol>

<h2>📦 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Website URL — Адрес сайта</b></td><td>https://hi-tech.md/</td></tr>
<tr><td><b>Page — Страница</b></td><td>Checkout — Оформление заказа</td></tr>
<tr><td><b>Cart Contents — Содержимое корзины</b></td><td>One or More Products — Один или несколько товаров</td></tr>
<tr><td><b>Data to Verify — Проверяемые данные</b></td><td>Product Names, Quantities, Prices and Total — Названия товаров, количество, цены и общая сумма</td></tr>
</table>

<h2>💻 05. TEST ENVIRONMENT — ТЕСТОВОЕ ОКРУЖЕНИЕ</h2>

<table>
<tr><td width="35%"><b>Application — Приложение</b></td><td>Hi-Tech E-commerce Website</td></tr>
<tr><td><b>Website URL — Адрес сайта</b></td><td><a href="https://hi-tech.md/">https://hi-tech.md/</a></td></tr>
<tr><td><b>Operating System — Операционная система</b></td><td>macOS</td></tr>
<tr><td><b>Browser — Браузер</b></td><td>Google Chrome</td></tr>
<tr><td><b>Browser Version — Версия браузера</b></td><td>Not Recorded — Не зафиксирована</td></tr>
<tr><td><b>Device — Устройство</b></td><td>Desktop — Настольное устройство</td></tr>
<tr><td><b>Screen Resolution — Разрешение экрана</b></td><td>Not Recorded — Не зафиксировано</td></tr>
<tr><td><b>Test Date — Дата тестирования</b></td><td>29.11.2026</td></tr>
</table>

<h2>🔄 06. TEST STEPS — ШАГИ ТЕСТИРОВАНИЯ</h2>

<table>
<tr>
<th align="center" width="8%">Step — Шаг</th>
<th align="left" width="46%">Action — Действие</th>
<th align="left">Expected Result — Ожидаемый результат</th>
</tr>
<tr>
<td align="center">1</td>
<td>Open the Hi-Tech website. — Открыть сайт Hi-Tech.</td>
<td>The homepage is displayed. — Главная страница отображается.</td>
</tr>
<tr>
<td align="center">2</td>
<td>Add one or more products to the shopping cart. — Добавить один или несколько товаров в корзину.</td>
<td>The selected products are added to the cart. — Выбранные товары добавлены в корзину.</td>
</tr>
<tr>
<td align="center">3</td>
<td>Proceed to the checkout process. — Перейти к процессу оформления заказа.</td>
<td>The checkout interface is displayed. — Интерфейс оформления заказа отображается.</td>
</tr>
<tr>
<td align="center">4</td>
<td>Navigate to the order summary section. — Перейти к разделу итоговой информации о заказе.</td>
<td>The order summary is displayed. — Итоговая информация о заказе отображается.</td>
</tr>
<tr>
<td align="center">5</td>
<td>Check the product names and quantities. — Проверить названия товаров и их количество.</td>
<td>The order summary contains the selected products with correct quantities. — В итоговой информации указаны выбранные товары с правильным количеством.</td>
</tr>
<tr>
<td align="center">6</td>
<td>Check the prices and total amount. — Проверить цены и общую сумму.</td>
<td>The displayed prices and total amount correspond to the order contents. — Отображаемые цены и общая сумма соответствуют содержимому заказа.</td>
</tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The order summary displays correct product information, quantities, prices and total amount before the order is submitted.</p>

<p>Итоговая информация о заказе правильно отображает товары, их количество, цены и общую сумму до отправки заказа.</p>

<h2>📝 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p><strong>Pass — Пройден.</strong></p>

<p>The order summary was displayed correctly. Product names, quantities and prices corresponded to the contents of the shopping cart. The total amount was calculated and displayed correctly. No discrepancies were observed during the test execution.</p>

<p>Итоговая информация о заказе отобразилась корректно. Названия товаров, их количество и цены соответствовали содержимому корзины. Общая сумма была правильно рассчитана и отображена. Во время выполнения теста расхождений не обнаружено.</p>

<p>All test steps were completed successfully. The actual result matched the expected result.</p>

<p>Все шаги тестирования выполнены успешно. Фактический результат соответствует ожидаемому результату.</p>

<h2>📊 09. EXECUTION STATUS — РЕЗУЛЬТАТ ВЫПОЛНЕНИЯ</h2>

<table>
<tr><td width="35%"><b>Execution Status — Статус выполнения</b></td><td>Pass — Пройден</td></tr>
<tr><td><b>Actual Result — Фактический результат</b></td><td>Successful — Успешный</td></tr>
<tr><td><b>Defect ID — ID дефекта</b></td><td>N/A — Дефекты не обнаружены</td></tr>
<tr><td><b>Evidence — Доказательства</b></td><td>Not Attached — Не приложены</td></tr>
<tr><td><b>Execution Date — Дата выполнения</b></td><td>29.11.2026</td></tr>
<tr><td><b>Failed Steps — Неуспешные шаги</b></td><td>0</td></tr>
<tr><td><b>Passed Steps — Успешные шаги</b></td><td>6/6</td></tr>
</table>

<hr>

<div align="center">

<h3>END OF TEST CASE TC-032</h3>

<strong>HI-TECH E-COMMERCE TESTING PROJECT</strong>

<p>Junior QA Engineer Portfolio</p>

<p>Manual Testing — Ручное тестирование | Functional Testing — Функциональное тестирование</p>

<img src="https://img.shields.io/badge/RESULT-PASSED-brightgreen?style=for-the-badge">

</div>
