<div align="center">

<h1>🧪 TEST CASE TC-019</h1>
<h2>REMOVE PRODUCT FROM CART</h2>
<p><strong>Удаление товара из корзины</strong></p>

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
<tr><td><strong>Test Case ID — ID тест-кейса</strong></td><td>TC-019</td></tr>
<tr><td><strong>Title — Название</strong></td><td>Remove Product from Cart — Удаление товара из корзины</td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td><strong>Test Type — Тип тестирования</strong></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><strong>Priority — Приоритет</strong></td><td>High — Высокий</td></tr>
<tr><td><strong>Test Status — Статус теста</strong></td><td>PASS — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>Verify that the user can remove a product from the shopping cart and that the cart contents and total are updated correctly.</p>
<p>Проверить, что пользователь может удалить товар из корзины и что содержимое и общая сумма корзины обновляются корректно.</p>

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
<tr><td>Removal Action — Действие удаления</td><td>Remove product — Удалить товар</td></tr>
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
<tr><td>4</td><td>Locate the product removal control — Найти элемент удаления товара</td><td>The removal control is available — Элемент удаления доступен</td></tr>
<tr><td>5</td><td>Click the removal control — Нажать элемент удаления</td><td>The product is removed from the cart — Товар удалён из корзины</td></tr>
<tr><td>6</td><td>Check the shopping cart contents — Проверить содержимое корзины</td><td>The removed product is no longer displayed — Удалённый товар больше не отображается</td></tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The selected product is successfully removed from the shopping cart. The cart contents and total are updated accordingly.</p>
<p>Выбранный товар успешно удаляется из корзины. Содержимое и общая сумма корзины обновляются соответствующим образом.</p>

<h2>📊 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>The test was completed successfully. The selected product was removed from the shopping cart. The removed product was no longer displayed, and the cart contents and total were updated correctly. No discrepancies were found.</p>
<p>Тестирование завершено успешно. Выбранный товар был удалён из корзины. Удалённый товар больше не отображался, а содержимое и общая сумма корзины обновились корректно. Расхождений не обнаружено.</p>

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
<strong>END OF TEST CASE TC-019</strong>
<p><sub>HI-TECH E-COMMERCE TESTING PROJECT</sub></p>
<p><sub>Junior QA Engineer Portfolio</sub></p>
</div>
