<div align="center">

<h1>🧪 TEST CASE TC-009</h1>
<h2>SEARCH WITH NO RESULTS</h2>
<p><strong>Проверка поиска несуществующего товара</strong></p>

<p>
<img src="https://img.shields.io/badge/Project-Hi--Tech-blue">
<img src="https://img.shields.io/badge/Type-Negative%20Testing-purple">
<img src="https://img.shields.io/badge/Priority-Medium-yellow">
<img src="https://img.shields.io/badge/Status-PASS-brightgreen">
</p>

</div>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td><strong>Test Case ID — Идентификатор тест-кейса</strong></td><td>TC-009</td></tr>
<tr><td><strong>Title — Название</strong></td><td>Search with No Results — Поиск без результатов</td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Search — Поиск</td></tr>
<tr><td><strong>Test Type — Тип тестирования</strong></td><td>Negative Testing — Негативное тестирование</td></tr>
<tr><td><strong>Priority — Приоритет</strong></td><td>Medium — Средний</td></tr>
<tr><td><strong>Test Status — Статус теста</strong></td><td>Pass — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>Verify that the search function handles a query that does not match any available product and displays an appropriate no-results message.</p>
<p>Проверить, что функция поиска корректно обрабатывает запрос, которому не соответствует ни один доступный товар, и отображает подходящее сообщение об отсутствии результатов.</p>

<h2>⚙️ 03. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible — Сайт Hi-Tech доступен.</li>
<li>The search field is available — Поле поиска доступно.</li>
<li>A search query that does not match any product in the catalog has been prepared — Подготовлен поисковый запрос, которому не соответствует ни один товар в каталоге.</li>
</ol>

<h2>🧾 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><td><strong>Search Query — Поисковый запрос</strong></td><td>Non-existing product name — Название несуществующего товара</td></tr>
<tr><td><strong>Expected Results — Ожидаемые результаты</strong></td><td>No matching products — Отсутствие подходящих товаров</td></tr>
<tr><td><strong>Expected Message — Ожидаемое сообщение</strong></td><td>No-results notification — Уведомление об отсутствии результатов</td></tr>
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
<tr><td>1</td><td>Open the Hi-Tech website — Открыть сайт Hi-Tech.</td><td>The homepage is displayed — Главная страница отображается.</td></tr>
<tr><td>2</td><td>Locate the search field — Найти поле поиска.</td><td>The search field is available — Поле поиска доступно.</td></tr>
<tr><td>3</td><td>Enter a query that does not match any catalog product — Ввести запрос, которому не соответствует ни один товар каталога.</td><td>The query is entered successfully — Запрос успешно введён.</td></tr>
<tr><td>4</td><td>Submit the search request — Выполнить поиск.</td><td>The search request is processed — Поисковый запрос обрабатывается.</td></tr>
<tr><td>5</td><td>Inspect the search results page — Проверить страницу результатов поиска.</td><td>No unrelated products are presented as matching results, and an appropriate no-results message is displayed — Посторонние товары не выдаются как соответствующие запросу, отображается подходящее сообщение об отсутствии результатов.</td></tr>
</tbody>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The search function processes the query correctly. No unrelated products are displayed as matching results, and the user receives clear feedback that no matching products were found.</p>
<p>Функция поиска корректно обрабатывает запрос. Несоответствующие товары не отображаются как результаты поиска, а пользователь получает понятное сообщение о том, что подходящие товары не найдены.</p>

<h2>📊 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>The search function successfully processes the query for a non-existing product. No unrelated products are displayed as matching results. An appropriate message informing the user that no matching products were found is displayed. All 5 test steps were completed successfully. No discrepancies between the expected and actual results were identified.</p>

<p>Функция поиска успешно обрабатывает запрос для несуществующего товара. Посторонние товары не отображаются как результаты поиска. Пользователю показывается соответствующее сообщение об отсутствии подходящих товаров. Все 5 шагов тестирования выполнены успешно. Несоответствий между ожидаемым и фактическим результатами не обнаружено.</p>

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
<strong>END OF TEST CASE TC-009</strong>
<p><sub>HI-TECH E-COMMERCE TESTING PROJECT</sub></p>
<p><sub>Junior QA Engineer Portfolio</sub></p>

</div>
