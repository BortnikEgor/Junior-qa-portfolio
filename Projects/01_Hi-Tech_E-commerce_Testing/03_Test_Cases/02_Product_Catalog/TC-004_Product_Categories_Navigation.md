<div align="center">

<h1>🧪 TEST CASE TC-004</h1>
<h2>PRODUCT CATEGORIES NAVIGATION</h2>
<p><strong>Проверка перехода по категориям товаров сайта Hi-Tech</strong></p>

<img src="https://img.shields.io/badge/PROJECT-HI--TECH-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL_TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

<p>Manual Testing — Ручное тестирование | Functional Testing — Функциональное тестирование</p>

</div>

<hr>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td width="35%"><b>Test Case ID — ID тест-кейса</b></td><td>TC-004</td></tr>
<tr><td><b>Title — Название</b></td><td>Product Categories Navigation — Переход по категориям товаров</td></tr>
<tr><td><b>Project — Проект</b></td><td>Hi-Tech E-commerce Website Testing</td></tr>
<tr><td><b>Module — Модуль</b></td><td>Product Catalog — Каталог товаров</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий</td></tr>
<tr><td><b>Severity — Серьёзность</b></td><td>N/A — Не применяется, поскольку дефекты не обнаружены</td></tr>
<tr><td><b>Test Status — Статус тест-кейса</b></td><td>Pass — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>To verify that users can navigate between available product categories and that the selected category displays the corresponding products.</p>

<p>Проверить, что пользователь может переходить между доступными категориями товаров и что выбранная категория отображает соответствующие товары.</p>

<h2>🔐 03. PRECONDITIONS — ПРЕДВАРИТЕЛЬНЫЕ УСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible. — Сайт Hi-Tech доступен.</li>
<li>The product catalog is opened. — Каталог товаров открыт.</li>
<li>At least one product category is available. — Доступна как минимум одна категория товаров.</li>
<li>The user has an active Internet connection. — У пользователя имеется активное подключение к Интернету.</li>
</ol>

<h2>📦 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr>
<th align="left" width="35%">Parameter — Параметр</th>
<th align="left">Value — Значение</th>
</tr>
<tr><td><b>Website URL — Адрес сайта</b></td><td>https://hi-tech.md/</td></tr>
<tr><td><b>Page — Страница</b></td><td>Product Catalog — Каталог товаров</td></tr>
<tr><td><b>Test Object — Объект проверки</b></td><td>Product Categories — Категории товаров</td></tr>
<tr><td><b>Test Data — Тестовые данные</b></td><td>Available Product Categories — Доступные категории товаров</td></tr>
<tr><td><b>Authentication — Авторизация</b></td><td>Not Required — Не требуется</td></tr>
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
<td>Open the product catalog. — Открыть каталог товаров.</td>
<td>The catalog is displayed successfully. — Каталог успешно отображается.</td>
</tr>
<tr>
<td align="center">2</td>
<td>Locate the available product categories. — Найти доступные категории товаров.</td>
<td>The available categories are displayed. — Доступные категории отображаются.</td>
</tr>
<tr>
<td align="center">3</td>
<td>Select a product category. — Выбрать категорию товаров.</td>
<td>The selected category responds correctly to the user's action. — Выбранная категория корректно реагирует на действие пользователя.</td>
</tr>
<tr>
<td align="center">4</td>
<td>Wait for the category page to load. — Дождаться загрузки страницы категории.</td>
<td>The selected category page or section opens successfully. — Страница или раздел выбранной категории успешно открывается.</td>
</tr>
<tr>
<td align="center">5</td>
<td>Inspect the displayed products. — Проверить отображаемые товары.</td>
<td>The displayed products correspond to the selected category. — Отображаемые товары соответствуют выбранной категории.</td>
</tr>
<tr>
<td align="center">6</td>
<td>Return to the catalog and select another available category. — Вернуться в каталог и выбрать другую доступную категорию.</td>
<td>The second category opens successfully and displays its corresponding products. — Вторая категория успешно открывается и отображает соответствующие товары.</td>
</tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>Available product categories should:</p>

<p>Доступные категории товаров должны:</p>

<ul>
<li>Be displayed correctly in the product catalog. — Корректно отображаться в каталоге товаров.</li>
<li>Respond to user interactions. — Реагировать на действия пользователя.</li>
<li>Open the corresponding category page or section. — Открывать соответствующую страницу или раздел категории.</li>
<li>Display products belonging to the selected category. — Отображать товары, относящиеся к выбранной категории.</li>
<li>Allow users to navigate between different categories. — Позволять пользователям переходить между различными категориями.</li>
</ul>

<h2>📝 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p><strong>Pass — Пройден.</strong></p>

<p>The available product categories were displayed correctly. Each selected category responded to user interaction and opened successfully. The displayed products corresponded to the selected categories. Navigation between different product categories worked as expected. No navigation errors or incorrect product displays were observed during test execution.</p>

<p>Доступные категории товаров отображались корректно. Каждая выбранная категория реагировала на действия пользователя и успешно открывалась. Отображаемые товары соответствовали выбранным категориям. Переходы между различными категориями товаров работали ожидаемым образом. Ошибок навигации и некорректного отображения товаров во время тестирования не обнаружено.</p>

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

<p><strong>Available Statuses — Доступные статусы:</strong></p>

<ul>
<li><b>Pass</b> — Пройден.</li>
<li><b>Fail</b> — Не пройден.</li>
<li><b>Blocked</b> — Заблокирован.</li>
<li><b>Not Executed</b> — Не выполнен.</li>
</ul>

<hr>

<div align="center">

<h3>END OF TEST CASE TC-004</h3>

<strong>HI-TECH E-COMMERCE TESTING PROJECT</strong>

<p>Junior QA Engineer Portfolio</p>

<p>Manual Testing — Ручное тестирование | Functional Testing — Функциональное тестирование</p>

<img src="https://img.shields.io/badge/RESULT-PASSED-brightgreen?style=for-the-badge">

</div>
