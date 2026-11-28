

<div align="center">

<h1>🧪 CHECKLIST CL-006</h1>
<h2>PRODUCT SEARCH CHECKLIST</h2>
<p><strong>Чек-лист проверки поиска товаров</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-E--Commerce-blue">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Type-Functional-green">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

<p>Manual Testing | Product Search | Checklists</p>

</div>

<hr>

<h2>📌 01. Checklist Information — Информация о чек-листе</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Checklist ID — ID чек-листа</b></td><td>CL-006</td></tr>
<tr><td><b>Title — Название</b></td><td>Product Search Checklist — Чек-лист проверки поиска товаров</td></tr>
<tr><td><b>Module — Модуль</b></td><td>E-commerce — Интернет-магазин</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Functional Testing / Negative Testing — Функциональное тестирование / Негативное тестирование</td></tr>
<tr><td><b>Test Level — Уровень тестирования</b></td><td>UI Testing — Тестирование пользовательского интерфейса</td></tr>
<tr><td><b>Checklist Status — Статус чек-листа</b></td><td>Not Executed — Не выполнен</td></tr>
<tr><td><b>Test Application — Тестируемое приложение</b></td><td>Automation Exercise</td></tr>
</table>

<h2>🔐 02. Preconditions — Предусловия</h2>

Приложение Automation Exercise доступно.

Страница Products (Товары) доступна для открытия.

Поле поиска товаров отображается и доступно для использования.

В каталоге присутствуют товары с известными названиями.

Подготовлены корректные и некорректные поисковые запросы.

<h2>📦 03. Test Data — Тестовые данные</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Test Data — Тестовые данные</th></tr>
<tr><td><b>Exact Query — Точный запрос</b></td><td><code>Blue Top</code></td></tr>
<tr><td><b>Partial Query — Частичный запрос</b></td><td><code>Blue</code></td></tr>
<tr><td><b>Lowercase Query — Запрос в нижнем регистре</b></td><td><code>blue top</code></td></tr>
<tr><td><b>Uppercase Query — Запрос в верхнем регистре</b></td><td><code>BLUE TOP</code></td></tr>
<tr><td><b>Unknown Query — Несуществующий товар</b></td><td><code>NonExistingProduct123</code></td></tr>
<tr><td><b>Special Characters — Специальные символы</b></td><td><code>@#$%^&amp;*</code></td></tr>
<tr><td><b>Empty Query — Пустой запрос</b></td><td>Blank value — Пустое значение</td></tr>
</table>

<h2>💻 04. Test Environment — Тестовое окружение</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Operating System — Операционная система</b></td><td>macOS</td></tr>
<tr><td><b>Browser — Браузер</b></td><td>Google Chrome</td></tr>
<tr><td><b>Application — Приложение</b></td><td>Automation Exercise</td></tr>
<tr><td><b>Environment — Окружение</b></td><td>Public Demo Application — Публичное демонстрационное приложение</td></tr>
<tr><td><b>URL — Адрес приложения</b></td><td>https://automationexercise.com/</td></tr>
</table>

<h2>🔍 05. Product Search Checklist — Чек-лист проверки поиска товаров</h2>

<table>
<tr><th align="center" width="8%">№</th><th align="left">Verification Point — Пункт проверки</th><th align="center" width="20%">Status — Статус</th></tr>
<tr><td align="center">1</td><td>Verify that the search field is displayed on the Products page.<br>Проверить, что поле поиска отображается на странице Products (Товары).</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">2</td><td>Verify that products can be found using an exact product name.<br>Проверить, что поиск находит товар по его полному названию.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">3</td><td>Verify that products can be found using part of a product name.<br>Проверить, что поиск находит товары по части названия.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">4</td><td>Verify search behavior with lowercase characters.<br>Проверить работу поиска при вводе символов в нижнем регистре.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">5</td><td>Verify search behavior with uppercase characters.<br>Проверить работу поиска при вводе символов в верхнем регистре.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">6</td><td>Verify search behavior when the query contains leading or trailing spaces.<br>Проверить работу поиска, если запрос содержит пробелы в начале или конце.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">7</td><td>Verify that special characters in the search query are handled safely.<br>Проверить, что специальные символы в поисковом запросе обрабатываются корректно и безопасно.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">8</td><td>Verify that searching for a non-existing product displays an appropriate result or message.<br>Проверить, что при поиске несуществующего товара отображается соответствующий результат или сообщение.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">9</td><td>Verify the behavior when the search field is submitted empty.<br>Проверить поведение системы при отправке пустого поискового запроса.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">10</td><td>Verify that the search can be performed repeatedly with different queries.<br>Проверить, что поиск можно повторно выполнять с различными запросами.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">11</td><td>Verify that displayed search results correspond to the entered query.<br>Проверить, что отображаемые результаты поиска соответствуют введённому запросу.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">12</td><td>Verify that selecting a search result opens the correct product details.<br>Проверить, что при выборе результата поиска открывается страница соответствующего товара.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">13</td><td>Verify that the search results update after changing the search query.<br>Проверить, что результаты поиска обновляются после изменения поискового запроса.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">14</td><td>Verify that search functionality remains available after refreshing the page.<br>Проверить, что функция поиска остаётся доступной после обновления страницы.</td><td>Not Executed — Не выполнен</td></tr>
</table>

<h2>📊 06. Expected Result — Ожидаемый результат</h2>

Поиск возвращает товары, соответствующие введённому запросу.

Поиск корректно обрабатывает запросы с разным регистром символов и пробелами.

Специальные символы обрабатываются безопасно и не приводят к ошибкам приложения.

При поиске несуществующего товара отображается соответствующее сообщение или пустой результат.

Пустой запрос обрабатывается корректно.

Результаты поиска соответствуют введённому запросу и обновляются при его изменении.

Выбор результата поиска открывает страницу соответствующего товара.

Функция поиска остаётся доступной после обновления страницы.

<h2>🔍 07. Actual Result — Фактический результат</h2>

Not Executed — Проверка не выполнялась.

Фактические результаты отсутствуют, поскольку выполнение чек-листа ещё не проводилось.

<h2>📋 08. Checklist Execution Status — Статус выполнения чек-листа</h2>

<div align="center">

<img src="https://img.shields.io/badge/CHECKLIST_STATUS-NOT_EXECUTED-lightgrey">

<h3>NOT EXECUTED — НЕ ВЫПОЛНЕН</h3>

</div>

<table>
<tr><th align="left" width="55%">Metric — Показатель</th><th align="left">Count — Количество</th></tr>
<tr><td><b>Total Checks — Всего проверок</b></td><td>14</td></tr>
<tr><td><b>Passed — Пройдено</b></td><td>0</td></tr>
<tr><td><b>Failed — Не пройдено</b></td><td>0</td></tr>
<tr><td><b>Blocked — Заблокировано</b></td><td>0</td></tr>
<tr><td><b>Not Executed — Не выполнено</b></td><td>14</td></tr>
</table>

<h2>📎 09. Attachments — Вложения</h2>

Not available — Вложения отсутствуют.

Чек-лист ещё не выполнялся, поэтому скриншоты и другие подтверждающие материалы отсутствуют.

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | E-commerce | Checklists</p>

</div>

