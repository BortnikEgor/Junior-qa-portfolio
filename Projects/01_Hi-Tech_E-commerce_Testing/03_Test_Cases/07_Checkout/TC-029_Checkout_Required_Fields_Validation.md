<div align="center">

<h1>🧪 TEST CASE TC-029</h1>
<h2>CHECKOUT REQUIRED FIELDS VALIDATION</h2>
<p><strong>Проверка обязательных полей при оформлении заказа</strong></p>

<img src="https://img.shields.io/badge/PROJECT-HI--TECH-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-NEGATIVE_TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

<p>Manual Testing — Ручное тестирование | Negative Testing — Негативное тестирование</p>

</div>

<hr>

<h2>📌 01. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td width="35%"><b>Test Case ID — ID тест-кейса</b></td><td>TC-029</td></tr>
<tr><td><b>Title — Название</b></td><td>Checkout Required Fields Validation — Проверка обязательных полей оформления заказа</td></tr>
<tr><td><b>Project — Проект</b></td><td>Hi-Tech E-commerce Website Testing</td></tr>
<tr><td><b>Module — Модуль</b></td><td>Checkout — Оформление заказа</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Negative Testing — Негативное тестирование</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий</td></tr>
<tr><td><b>Test Status — Статус тест-кейса</b></td><td>Pass — Пройден</td></tr>
</table>

<h2>🎯 02. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>To verify that the checkout form validates required fields and prevents submission when mandatory information is missing.</p>

<p>Проверить, что форма оформления заказа проверяет обязательные поля и не позволяет отправить заказ при отсутствии необходимых данных.</p>

<h2>🔐 03. PRECONDITIONS — ПРЕДВАРИТЕЛЬНЫЕ УСЛОВИЯ</h2>

<ol>
<li>The Hi-Tech website is accessible. — Сайт Hi-Tech доступен.</li>
<li>The shopping cart contains at least one product. — В корзине находится хотя бы один товар.</li>
<li>The checkout form is available. — Форма оформления заказа доступна.</li>
<li>The required fields are identified according to the form interface. — Обязательные поля определены в соответствии с интерфейсом формы.</li>
</ol>

<h2>📦 04. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Website URL — Адрес сайта</b></td><td>https://hi-tech.md/</td></tr>
<tr><td><b>Page — Страница</b></td><td>Checkout — Оформление заказа</td></tr>
<tr><td><b>Required Fields — Обязательные поля</b></td><td>Empty — Не заполнены</td></tr>
<tr><td><b>Form Submission — Отправка формы</b></td><td>Attempted with missing data — Попытка отправки с отсутствующими данными</td></tr>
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
<td>Add a product to the shopping cart. — Добавить товар в корзину.</td>
<td>The product is added to the cart. — Товар добавлен в корзину.</td>
</tr>
<tr>
<td align="center">3</td>
<td>Proceed to the checkout page. — Перейти к оформлению заказа.</td>
<td>The checkout form is displayed. — Форма оформления заказа отображается.</td>
</tr>
<tr>
<td align="center">4</td>
<td>Leave one or more required fields empty. — Оставить одно или несколько обязательных полей пустыми.</td>
<td>The required fields remain empty. — Обязательные поля остаются незаполненными.</td>
</tr>
<tr>
<td align="center">5</td>
<td>Submit the checkout form. — Отправить форму оформления заказа.</td>
<td>The form submission is rejected. — Отправка формы отклоняется.</td>
</tr>
<tr>
<td align="center">6</td>
<td>Inspect the validation response. — Проверить результат проверки данных.</td>
<td>Validation messages identify the missing required information. — Сообщения проверки указывают на отсутствующие обязательные данные.</td>
</tr>
</table>

<h2>✅ 07. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>The checkout form does not allow submission when required fields are empty. Appropriate validation messages are displayed and the order is not submitted.</p>

<p>Форма оформления заказа не позволяет выполнить отправку при незаполненных обязательных полях. Отображаются соответствующие сообщения проверки, заказ не отправляется.</p>

<h2>📝 08. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p><strong>Pass — Пройден.</strong></p>

<p>The checkout form correctly validated the required fields. An attempt to submit the form with missing mandatory information was rejected, and validation messages indicated the fields that required completion. The order was not submitted.</p>

<p>Форма оформления заказа корректно проверила обязательные поля. Попытка отправить форму с отсутствующими обязательными данными была отклонена, а сообщения проверки указали на поля, требующие заполнения. Заказ не был отправлен.</p>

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

<h3>END OF TEST CASE TC-029</h3>

<strong>HI-TECH E-COMMERCE TESTING PROJECT</strong>

<p>Junior QA Engineer Portfolio</p>

<p>Manual Testing — Ручное тестирование | Negative Testing — Негативное тестирование</p>

<img src="https://img.shields.io/badge/RESULT-PASSED-brightgreen?style=for-the-badge">

</div>
