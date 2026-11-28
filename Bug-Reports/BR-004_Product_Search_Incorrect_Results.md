

<div align="center">

<h1>🐞 BUG REPORT BR-004</h1>
<h2>PRODUCT SEARCH RETURNS INCORRECT RESULTS</h2>
<p><strong>Поиск товаров возвращает некорректные результаты</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Product_Search-blue">
<img src="https://img.shields.io/badge/Severity-Major-orange">
<img src="https://img.shields.io/badge/Priority-Medium-yellow">
<img src="https://img.shields.io/badge/Status-UNVERIFIED-lightgrey">

</div>

<hr>

<h2>1. Bug Report Information — Информация об ошибке</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Bug ID — ID ошибки</td><td>BR-004</td></tr>
<tr><td>Title — Название</td><td>Product Search Returns Incorrect Results</td></tr>
<tr><td>Module — Модуль</td><td>Product Catalog — Каталог товаров</td></tr>
<tr><td>Component — Компонент</td><td>Product Search — Поиск товаров</td></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка)</td></tr>
<tr><td>Priority — Приоритет</td><td>Medium — Средний (предварительная оценка)</td></tr>
<tr><td>Bug Type — Тип ошибки</td><td>Functional — Функциональная</td></tr>
<tr><td>Reproducibility — Воспроизводимость</td><td>Not verified — Не проверена</td></tr>
<tr><td>Status — Статус</td><td>Unverified — Не подтверждена</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Веб-приложение доступно.</li>
<li>Страница Products доступна.</li>
<li>Каталог содержит товары, доступные для поиска.</li>
<li>Пользователь находится на странице Products.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Search Query — Поисковый запрос</td><td><code>Blue Top</code></td></tr>
<tr><td>Expected Product — Ожидаемый товар</td><td>Blue Top</td></tr>
<tr><td>Search Field — Поле поиска</td><td>Search Product — Поиск товара</td></tr>
</table>

<h2>4. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr><th>Step — Шаг</th><th>Action — Действие</th></tr>
<tr><td>1</td><td>Открыть сайт Automation Exercise.</td></tr>
<tr><td>2</td><td>Перейти на страницу Products (Товары).</td></tr>
<tr><td>3</td><td>Найти поле поиска товаров.</td></tr>
<tr><td>4</td><td>Ввести поисковый запрос <code>Blue Top</code>.</td></tr>
<tr><td>5</td><td>Нажать кнопку поиска.</td></tr>
<tr><td>6</td><td>Проверить отображаемые результаты поиска.</td></tr>
</table>

<h2>5. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Приложение возвращает товары, соответствующие введённому поисковому запросу.</li>
<li>В результатах отображается товар Blue Top.</li>
<li>В результатах отсутствуют товары, не соответствующие поисковому запросу.</li>
<li>Если совпадения не найдены, отображается соответствующее информационное сообщение.</li>
</ol>

<h2>6. Actual Result — Фактический результат</h2>

<p><strong>Hypothetical Result — Предполагаемый результат (не подтверждён тестированием)</strong></p>

<ol>
<li>В результатах поиска отображаются товары, не соответствующие введённому запросу.</li>
<li>Ожидаемый товар Blue Top отсутствует среди результатов поиска либо отображается вместе с нерелевантными товарами.</li>
<li>Фильтрация результатов по поисковому запросу предположительно работает некорректно.</li>
</ol>

<h2>7. Severity & Priority — Серьёзность и приоритет</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Description — Описание</th></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка).</td></tr>
<tr><td>Priority — Приоритет</td><td>Medium — Средний (предварительная оценка).</td></tr>
<tr><td>Justification — Обоснование</td><td>Некорректные результаты поиска затрудняют поиск нужных товаров, ухудшают пользовательский опыт и могут повлиять на решение пользователя о покупке.</td></tr>
</table>

<h2>8. Reproducibility — Воспроизводимость</h2>

<p>Не проверена.</p>

<p>Для определения воспроизводимости необходимо повторить поиск с использованием того же поискового запроса и сравнить отображаемые результаты.</p>

<h2>9. Environment — Окружение</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Operating System — ОС</td><td>macOS</td></tr>
<tr><td>Browser — Браузер</td><td>Google Chrome</td></tr>
<tr><td>Application — Приложение</td><td>Automation Exercise</td></tr>
<tr><td>Environment — Среда</td><td>Public Demo Application</td></tr>
<tr><td>URL — Адрес приложения</td><td><a href="https://automationexercise.com/">https://automationexercise.com/</a></td></tr>
</table>

<h2>10. Evidence — Доказательства</h2>

<p><strong>Evidence Status — Статус доказательств:</strong> Not attached — Не приложены.</p>

<p>После воспроизведения проблемы необходимо приложить скриншот, на котором видны введённый поисковый запрос и отображаемые результаты поиска.</p>

<h2>11. Test Execution — Результат проверки</h2>

<div align="center">

<img src="https://img.shields.io/badge/BUG%20STATUS-UNVERIFIED-lightgrey">

<h3>UNVERIFIED — НЕ ПОДТВЕРЖДЕНО</h3>

<p>Пример Bug Report. Дефект не подтверждён фактическим тестированием приложения.</p>

</div>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | E-commerce | Search | Bug Reports</p>

</div>

