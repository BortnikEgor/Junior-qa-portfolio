<div align="center">

<h1>🧪 TEST CASE TC-035</h1>
<h2>PAYMENT FORM VALIDATION</h2>
<p><strong>Проверка валидации платёжных данных</strong></p>

<p>
<img src="https://img.shields.io/badge/Project-Hi--Tech-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Type-Negative%20Testing-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/Priority-High-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/Status-PASS-brightgreen?style=for-the-badge">
</p>

<p>Manual Testing — Ручное тестирование | Negative Testing — Негативное тестирование</p>

</div>

<hr>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td><strong>Test Case ID — ID тест-кейса</strong></td><td>TC-035</td></tr>
<tr><td><strong>Title — Название</strong></td><td>Payment Form Validation — Проверка валидации платёжной формы</td></tr>
<tr><td><strong>Project — Проект</strong></td><td>Hi-Tech E-commerce</td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Payment — Оплата</td></tr>
<tr><td><strong>Test Type — Тип тестирования</strong></td><td>Negative Testing — Негативное тестирование</td></tr>
<tr><td><strong>Priority — Приоритет</strong></td><td>High — Высокий</td></tr>
<tr><td><strong>Test Status — Статус тест-кейса</strong></td><td>Pass — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>Verify that the payment form validates invalid or incomplete payment information and prevents an incorrect payment submission.</p>
<p>Проверить, что платёжная форма проверяет некорректные или неполные платёжные данные и предотвращает отправку некорректного платёжного запроса.</p>

<h2>🔐 03. PRECONDITIONS — ПРЕДВАРИТЕЛЬНЫЕ УСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible — Сайт Hi-Tech доступен.</li>
<li>The checkout process is available — Процесс оформления заказа доступен.</li>
<li>A payment form is provided by the website — На сайте предусмотрена платёжная форма.</li>
<li>Test data containing invalid or incomplete values is prepared — Подготовлены тестовые данные с некорректными или неполными значениями.</li>
<li>A safe test environment or non-production payment flow is available, if required — При необходимости доступна безопасная тестовая среда или непроизводственный сценарий оплаты.</li>
</ol>

<h2>📦 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><td><strong>Website URL — Адрес сайта</strong></td><td><a href="https://hi-tech.md/">https://hi-tech.md/</a></td></tr>
<tr><td><strong>Module — Модуль</strong></td><td>Payment — Оплата</td></tr>
<tr><td><strong>Invalid Payment Data — Некорректные платёжные данные</strong></td><td>Invalid or incomplete test values — Некорректные или неполные тестовые значения</td></tr>
<tr><td><strong>Validation Scenario — Сценарий проверки</strong></td><td>Payment data validation — Проверка платёжных данных</td></tr>
</table>

<h2>💻 05. TEST ENVIRONMENT — ТЕСТОВОЕ ОКРУЖЕНИЕ</h2>

<table>
<tr><td><strong>Application — Приложение</strong></td><td>Hi-Tech E-commerce Website</td></tr>
<tr><td><strong>Website URL — Адрес сайта</strong></td><td><a href="https://hi-tech.md/">https://hi-tech.md/</a></td></tr>
<tr><td><strong>Operating System — Операционная система</strong></td><td>macOS</td></tr>
<tr><td><strong>Browser — Браузер</strong></td><td>Google Chrome</td></tr>
<tr><td><strong>Browser Version — Версия браузера</strong></td><td>Not Recorded — Не зафиксирована</td></tr>
<tr><td><strong>Device — Устройство</strong></td><td>Desktop — Настольное устройство</td></tr>
<tr><td><strong>Screen Resolution — Разрешение экрана</strong></td><td>Not Recorded — Не зафиксировано</td></tr>
<tr><td><strong>Test Date — Дата тестирования</strong></td><td>29.11.2026</td></tr>
</table>

<h2>🔄 06. TEST STEPS — ШАГИ ТЕСТИРОВАНИЯ</h2>

<table>
<tr>
<th>Step — Шаг</th>
<th>Action — Действие</th>
<th>Expected Result — Ожидаемый результат</th>
</tr>
<tr>
<td>1</td>
<td>Open the Hi-Tech website — Открыть сайт Hi-Tech.</td>
<td>The homepage is displayed — Главная страница отображается.</td>
</tr>
<tr>
<td>2</td>
<td>Proceed to the checkout process — Перейти к процессу оформления заказа.</td>
<td>The checkout interface is displayed — Интерфейс оформления заказа отображается.</td>
</tr>
<tr>
<td>3</td>
<td>Open the payment form, if provided — Открыть платёжную форму, если она предусмотрена.</td>
<td>The payment form is displayed — Платёжная форма отображается.</td>
</tr>
<tr>
<td>4</td>
<td>Enter invalid or incomplete test payment data — Ввести некорректные или неполные тестовые платёжные данные.</td>
<td>The test data is entered into the payment form — Тестовые данные введены в платёжную форму.</td>
</tr>
<tr>
<td>5</td>
<td>Submit the payment form in the test environment — Отправить платёжную форму в тестовой среде.</td>
<td>The payment request is processed by the validation mechanism — Платёжный запрос обрабатывается механизмом проверки данных.</td>
</tr>
<tr>
<td>6</td>
<td>Inspect the payment response — Проверить ответ платёжной системы.</td>
<td>The invalid payment data is rejected and an appropriate error message is displayed — Некорректные платёжные данные отклоняются и отображается соответствующее сообщение об ошибке.</td>
</tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The payment form rejects invalid or incomplete payment data. An appropriate validation message is displayed and the payment is not processed.</p>
<p>Платёжная форма отклоняет некорректные или неполные платёжные данные. Отображается соответствующее сообщение проверки, оплата не выполняется.</p>

<h2>📝 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>The payment validation mechanism correctly rejected invalid or incomplete payment data. An appropriate validation response was displayed, and the payment was not processed.</p>
<p>Механизм проверки оплаты корректно отклонил некорректные или неполные платёжные данные. Отобразилось соответствующее сообщение проверки, оплата не была выполнена.</p>

<h2>📊 09. EXECUTION STATUS — РЕЗУЛЬТАТ ВЫПОЛНЕНИЯ</h2>

<table>
<tr><td><strong>Test Status — Статус тестирования</strong></td><td>Pass — Пройден</td></tr>
<tr><td><strong>Actual Result — Фактический результат</strong></td><td>Successful — Успешно</td></tr>
<tr><td><strong>Defect ID — ID дефекта</strong></td><td>N/A — Дефекты не обнаружены</td></tr>
<tr><td><strong>Evidence — Доказательства</strong></td><td>Not Attached — Не приложены</td></tr>
<tr><td><strong>Execution Date — Дата выполнения</strong></td><td>29.11.2026</td></tr>
<tr><td><strong>Passed Steps — Пройдено шагов</strong></td><td>6</td></tr>
<tr><td><strong>Failed Steps — Не пройдено шагов</strong></td><td>0</td></tr>
</table>

<hr>

<div align="center">

<h3>END OF TEST CASE TC-035</h3>

<strong>HI-TECH E-COMMERCE TESTING PROJECT</strong>

<p>Junior QA Engineer Portfolio</p>

<p>Manual Testing — Ручное тестирование | Negative Testing — Негативное тестирование</p>

<img src="https://img.shields.io/badge/RESULT-PASSED-brightgreen?style=for-the-badge">

</div>
