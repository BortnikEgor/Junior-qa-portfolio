<div align="center">

<h1>🧪 TEST CASE TC-021</h1>
<h2>SHOPPING CART PERSISTENCE</h2>
<p><strong>Сохранение содержимого корзины при переходе между страницами</strong></p>

<p>
<img src="https://img.shields.io/badge/Project-Hi--Tech-blue">
<img src="https://img.shields.io/badge/Type-Functional%20Testing-purple">
<img src="https://img.shields.io/badge/Priority-Medium-yellow">
<img src="https://img.shields.io/badge/Status-PASS-brightgreen">
</p>

</div>

<hr>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td><strong>Test Case ID — ID тест-кейса</strong></td><td>TC-021</td></tr>
<tr><td><strong>Title — Название</strong></td><td>Shopping Cart Persistence — Сохранение содержимого корзины</td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td><strong>Test Type — Тип тестирования</strong></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><strong>Priority — Приоритет</strong></td><td>Medium — Средний</td></tr>
<tr><td><strong>Test Status — Статус теста</strong></td><td>PASS — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>Verify that products added to the shopping cart remain in the cart when the user navigates between website pages.</p>
<p>Проверить, что товары, добавленные в корзину, остаются в ней при переходе пользователя между страницами сайта.</p>

<h2>⚙️ 03. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible — Сайт Hi-Tech доступен.</li>
<li>At least one product is available for purchase — Как минимум один товар доступен для покупки.</li>
<li>The user is on the website homepage — Пользователь находится на главной странице сайта.</li>
</ol>

<h2>🧾 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Product — Товар</td><td>Any available product — Любой доступный товар</td></tr>
<tr><td>Navigation — Навигация</td><td>Navigation between website pages — Переход между страницами сайта</td></tr>
<tr><td>Cart — Корзина</td><td>Shopping cart containing the selected product — Корзина с выбранным товаром</td></tr>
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
<tr><td>3</td><td>Navigate to another website page — Перейти на другую страницу сайта</td><td>The selected page is displayed — Отображается выбранная страница</td></tr>
<tr><td>4</td><td>Open the shopping cart again — Повторно открыть корзину покупок</td><td>The shopping cart is displayed — Отображается корзина покупок</td></tr>
<tr><td>5</td><td>Check the shopping cart contents — Проверить содержимое корзины</td><td>The previously added product remains in the cart — Ранее добавленный товар остаётся в корзине</td></tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The previously added product remains in the shopping cart after navigating between website pages. The product information is displayed correctly.</p>
<p>Ранее добавленный товар остаётся в корзине после перехода между страницами сайта. Информация о товаре отображается корректно.</p>

<h2>📊 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>The test was completed successfully. After navigating to another website page and reopening the shopping cart, the previously added product remained in the cart. The product information was displayed correctly. No discrepancies were found.</p>
<p>Тестирование завершено успешно. После перехода на другую страницу сайта и повторного открытия корзины ранее добавленный товар остался в корзине. Информация о товаре отображалась корректно. Расхождений не обнаружено.</p>

<h2>📋 09. EXECUTION STATUS — РЕЗУЛЬТАТ ВЫПОЛНЕНИЯ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Result — Результат</th></tr>
<tr><td>Test Status — Статус теста</td><td>PASS — Пройден</td></tr>
<tr><td>Passed Steps — Успешные шаги</td><td>5</td></tr>
<tr><td>Failed Steps — Неуспешные шаги</td><td>0</td></tr>
<tr><td>Blocked Steps — Заблокированные шаги</td><td>0</td></tr>
<tr><td>Defect ID — ID дефекта</td><td>N/A — Дефекты не обнаружены</td></tr>
<tr><td>Evidence — Доказательства</td><td>Not Attached — Не приложены</td></tr>
</table>

<hr>

<div align="center">
<h3>🟢 TEST RESULT: PASS</h3>
<strong>END OF TEST CASE TC-021</strong>
<p><sub>HI-TECH E-COMMERCE TESTING PROJECT</sub></p>
<p><sub>Junior QA Engineer Portfolio</sub></p>
</div>
