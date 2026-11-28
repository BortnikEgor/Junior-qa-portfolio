

<div align="center">

<h1>🐞 BUG REPORT LIBRARY</h1>
<h2>MANUAL TESTING | FUNCTIONAL TESTING | DEFECT DOCUMENTATION</h2>
<p><strong>Библиотека отчётов об ошибках</strong></p>

<img src="https://img.shields.io/badge/Project-QA_Portfolio-blue">
<img src="https://img.shields.io/badge/Total-7_Reports-green">
<img src="https://img.shields.io/badge/Status-UNVERIFIED-lightgrey">

<p>Junior QA Engineer Portfolio</p>

</div>

<hr>

<h2>1. About This Section — О разделе</h2>

<p>В данном разделе представлена коллекция структурированных отчётов об ошибках (Bug Reports), подготовленных в рамках практического обучения ручному тестированию (Manual QA).</p>

<p>Каждый отчёт описывает потенциальный дефект программного обеспечения и содержит информацию, необходимую для его идентификации, анализа, воспроизведения и документирования.</p>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Testing Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
<tr><td>Testing Type — Тип тестирования</td><td>Manual Testing — Ручное тестирование</td></tr>
<tr><td>Documentation Format — Формат документации</td><td>Individual Markdown Files with HTML Formatting — Отдельные Markdown-файлы с HTML-оформлением</td></tr>
<tr><td>Total Reports — Всего отчётов</td><td>7</td></tr>
</table>

<h2>2. Bug Report Directory — Каталог отчётов об ошибках</h2>

<table>
<tr>
<th align="center">ID</th>
<th align="left">Bug Report — Отчёт об ошибке</th>
<th align="center">Module — Модуль</th>
<th align="center">Severity — Серьёзность</th>
</tr>
<tr>
<td align="center"><strong>BR-001</strong></td>
<td><a href="./BR-001_Registration_Existing_Email.md">Registration Allows Duplicate Email Address</a></td>
<td align="center">Registration</td>
<td align="center">Major</td>
</tr>
<tr>
<td align="center"><strong>BR-002</strong></td>
<td><a href="./BR-002_Registration_Invalid_Data.md">Registration Accepts Invalid Email Address</a></td>
<td align="center">Registration</td>
<td align="center">Major</td>
</tr>
<tr>
<td align="center"><strong>BR-003</strong></td>
<td><a href="./BR-003_Login_Invalid_Credentials.md">Login Accepts Invalid Credentials</a></td>
<td align="center">Authentication</td>
<td align="center">Critical*</td>
</tr>
<tr>
<td align="center"><strong>BR-004</strong></td>
<td><a href="./BR-004_Product_Search_Incorrect_Results.md">Product Search Returns Incorrect Results</a></td>
<td align="center">Product Search</td>
<td align="center">Major*</td>
</tr>
<tr>
<td align="center"><strong>BR-005</strong></td>
<td><a href="./BR-005_Incorrect_Cart_Total.md">Incorrect Cart Total Calculation</a></td>
<td align="center">Shopping Cart</td>
<td align="center">Major*</td>
</tr>
<tr>
<td align="center"><strong>BR-006</strong></td>
<td><a href="./BR-006_Delivery_Address_Not_Displayed.md">Delivery Address Not Displayed Correctly</a></td>
<td align="center">Checkout</td>
<td align="center">Major*</td>
</tr>
<tr>
<td align="center"><strong>BR-007</strong></td>
<td><a href="./BR-007_Invalid_Payment_Data.md">Order Submission with Invalid Payment Data</a></td>
<td align="center">Payment</td>
<td align="center">Critical*</td>
</tr>
</table>

<p><em>*Severity — Серьёзность указана предварительно и должна быть пересмотрена после фактического воспроизведения дефекта.</em></p>

<h2>3. Testing Scope — Область тестирования</h2>

<table>
<tr>
<th>Testing Area — Область тестирования</th>
<th>Covered Scenarios — Проверяемые сценарии</th>
</tr>
<tr>
<td><strong>User Registration — Регистрация пользователя</strong></td>
<td>Повторная регистрация с существующим Email-адресом, проверка некорректного формата Email.</td>
</tr>
<tr>
<td><strong>Authentication — Аутентификация</strong></td>
<td>Вход в систему с неверными учётными данными.</td>
</tr>
<tr>
<td><strong>Product Search — Поиск товаров</strong></td>
<td>Проверка корректности результатов поиска товаров.</td>
</tr>
<tr>
<td><strong>Shopping Cart — Корзина покупок</strong></td>
<td>Проверка правильности расчёта общей стоимости товаров.</td>
</tr>
<tr>
<td><strong>Checkout — Оформление заказа</strong></td>
<td>Проверка корректности отображения адреса доставки.</td>
</tr>
<tr>
<td><strong>Payment — Оплата</strong></td>
<td>Проверка валидации некорректных платёжных данных.</td>
</tr>
</table>

<h2>4. Bug Report Structure — Структура отчёта об ошибке</h2>

<p>Каждый отчёт оформлен по единой структуре и включает следующие разделы:</p>

<ol>
<li>Bug Report Information — Информация об ошибке.</li>
<li>Preconditions — Предусловия.</li>
<li>Test Data — Тестовые данные.</li>
<li>Steps to Reproduce — Шаги воспроизведения.</li>
<li>Expected Result — Ожидаемый результат.</li>
<li>Actual Result — Фактический результат.</li>
<li>Severity &amp; Priority — Серьёзность и приоритет.</li>
<li>Reproducibility — Воспроизводимость.</li>
<li>Environment — Окружение.</li>
<li>Evidence — Доказательства.</li>
<li>Test Execution — Результат проверки.</li>
</ol>

<h2>5. Verification Status — Статус подтверждения</h2>

<div align="center">

<img src="https://img.shields.io/badge/BUG%20REPORTS-7%20UNVERIFIED-lightgrey">

<h3>UNVERIFIED — НЕ ПОДТВЕРЖДЕНЫ</h3>

</div>

<p>Все семь отчётов имеют статус UNVERIFIED — Не подтверждены.</p>

<p>Они представляют собой практические сценарии и потенциальные дефекты. Описанные фактические результаты (Actual Results) являются предполагаемыми и ещё не подтверждены выполнением тестов.</p>

<p>Перед тем как считать описанную проблему реальным дефектом, необходимо:</p>

<ol>
<li>Выполнить описанный тестовый сценарий.</li>
<li>Зафиксировать фактическое поведение приложения.</li>
<li>Сравнить фактический результат с ожидаемым.</li>
<li>Приложить соответствующие скриншоты или другие доказательства.</li>
<li>Обновить статус отчёта и оценку серьёзности на основании полученных результатов.</li>
</ol>

<p>Только воспроизводимые и документально подтверждённые проблемы могут быть представлены как обнаруженные дефекты.</p>

<h2>6. Portfolio Objectives — Цели портфолио</h2>

<p>Данный раздел демонстрирует практические навыки:</p>

<ul>
<li>Выявление и документирование потенциальных дефектов программного обеспечения.</li>
<li>Составление понятных и воспроизводимых шагов тестирования.</li>
<li>Разграничение фактического и ожидаемого результатов.</li>
<li>Понимание различий между Severity и Priority.</li>
<li>Подготовка структурированной QA-документации.</li>
<li>Тестирование регистрации, аутентификации и функциональности интернет-магазина.</li>
</ul>

<hr>

<div align="center">

<p><strong>JUNIOR QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Functional Testing | E-commerce | Bug Reporting</p>

</div>

