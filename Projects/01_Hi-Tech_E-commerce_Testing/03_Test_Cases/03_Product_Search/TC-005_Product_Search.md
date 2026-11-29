<div align="center">

<h1>🧪 TEST CASE TC-008</h1>
<h2>PRODUCT SEARCH</h2>
<p><strong>Проверка поиска товара по названию</strong></p>

<p>
<img src="https://img.shields.io/badge/Project-Hi--Tech-blue">
<img src="https://img.shields.io/badge/Type-Functional%20Testing-purple">
<img src="https://img.shields.io/badge/Priority-High-orange">
<img src="https://img.shields.io/badge/Status-PASS-brightgreen">
</p>

</div>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td><strong>Test Case ID — Идентификатор тест-кейса</strong></td><td>TC-008</td></tr>
<tr><td><strong>Title — Название</strong></td><td>Product Search — Поиск товара</td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Search — Поиск</td></tr>
<tr><td><strong>Test Type — Тип тестирования</strong></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><strong>Priority — Приоритет</strong></td><td>High — Высокий</td></tr>
<tr><td><strong>Severity — Серьёзность дефекта</strong></td><td>N/A — Не применяется, поскольку дефекты не обнаружены</td></tr>
<tr><td><strong>Test Status — Статус теста</strong></td><td>Pass — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>Verify that the product search function returns relevant results when a user enters the name of an existing product.</p>
<p>Проверить, что функция поиска товаров возвращает релевантные результаты, когда пользователь вводит название существующего товара.</p>

<h2>⚙️ 03. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible — Сайт Hi-Tech доступен.</li>
<li>The homepage or product catalog is opened — Открыта главная страница или каталог товаров.</li>
<li>The search field is available — Доступно поле поиска.</li>
<li>A product with a known name exists in the catalog — В каталоге имеется товар с известным названием.</li>
</ol>

<h2>🧾 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><td><strong>Search Query — Поисковый запрос</strong></td><td>Name of an existing product — Название существующего товара</td></tr>
<tr><td><strong>Expected Product — Ожидаемый товар</strong></td><td>Product matching the entered name — Товар, соответствующий введённому названию</td></tr>
<tr><td><strong>Search Field — Поле поиска</strong></td><td>Available website search field — Доступное поле поиска сайта</td></tr>
</table>

<h2>🖥️ 05. TEST ENVIRONMENT — ТЕСТОВОЕ ОКРУЖЕНИЕ</h2>

<table>
<tr><td><strong>Application — Приложение</strong></td><td>Hi-Tech E-commerce Website</td></tr>
<tr><td><strong>Website — Веб-сайт</strong></td><td>https://hi-tech.md/</td></tr>
<tr><td><strong>Operating System — Операционная система</strong></td><td>macOS</td></tr>
<tr><td><strong>Browser — Браузер</strong></td><td>Google Chrome</td></tr>
<tr><td><strong>Browser Version — Версия браузера</strong></td><td>Not Recorded — Не зафиксирована</td></tr>
<tr><td><strong>Device — Устройство</strong></td><td>Desktop — Настольное устройство</td></tr>
<tr><td><strong>Screen Resolution — Разрешение экрана</strong></td><td>Not Recorded — Не зафиксировано</td></tr>
<tr><td><strong>Test Date — Дата тестирования</strong></td><td>29.11.2026</td></tr>
</table>

<h2>🔢 06. TEST STEPS — ШАГИ ТЕСТИРОВАНИЯ</h2>

<table>
<thead>
<tr><th>Step — Шаг</th><th>Action — Действие</th><th>Expected Result — Ожидаемый результат</th></tr>
</thead>
<tbody>
<tr><td>1</td><td>Open the Hi-Tech website — Открыть сайт Hi-Tech.</td><td>The website homepage is displayed — Отображается главная страница сайта.</td></tr>
<tr><td>2</td><td>Locate the search field — Найти поле поиска.</td><td>The search field is visible and available — Поле поиска отображается и доступно.</td></tr>
<tr><td>3</td><td>Enter the name of an existing product — Ввести название существующего товара.</td><td>The product name is entered into the search field — Название товара введено в поле поиска.</td></tr>
<tr><td>4</td><td>Submit the search request — Выполнить поиск.</td><td>The search request is processed — Поисковый запрос обрабатывается.</td></tr>
<tr><td>5</td><td>Inspect the search results — Проверить результаты поиска.</td><td>The results contain the product matching the entered name — В результатах присутствует товар, соответствующий введённому названию.</td></tr>
</tbody>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The search function processes the entered product name and displays relevant matching results. The expected product can be found in the search results.</p>
<p>Функция поиска обрабатывает введённое название товара и отображает соответствующие результаты. Искомый товар присутствует в результатах поиска.</p>

<h2>📊 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>The search function successfully processes the entered product name and displays relevant search results. The expected product is found in the results. All 5 test steps were completed successfully. No discrepancies between the expected and actual results were identified.</p>

<p>Функция поиска успешно обрабатывает введённое название товара и отображает релевантные результаты поиска. Искомый товар найден в результатах. Все 5 шагов тестирования выполнены успешно. Несоответствий между ожидаемым и фактическим результатами не обнаружено.</p>

<h2>📋 09. EXECUTION STATUS — РЕЗУЛЬТАТ ВЫПОЛНЕНИЯ</h2>

<table>
<tr><td><strong>Test Status — Статус теста</strong></td><td>PASS — Пройден</td></tr>
<tr><td><strong>Passed Steps — Успешные шаги</strong></td><td>5</td></tr>
<tr><td><strong>Failed Steps — Неуспешные шаги</strong></td><td>0</td></tr>
<tr><td><strong>Blocked Steps — Заблокированные шаги</strong></td><td>0</td></tr>
<tr><td><strong>Defect ID — Идентификатор дефекта</strong></td><td>N/A — Дефекты не обнаружены</td></tr>
<tr><td><strong>Evidence — Доказательства</strong></td><td>Not Attached — Не приложены</td></tr>
</table>

<div align="center">

<h3>🟢 TEST RESULT: PASS</h3>
<strong>END OF TEST CASE TC-008</strong>
<p><sub>HI-TECH E-COMMERCE TESTING PROJECT</sub></p>
<p><sub>Junior QA Engineer Portfolio</sub></p>

</div>
