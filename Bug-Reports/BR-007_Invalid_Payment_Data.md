

<div align="center">

<h1>🐞 BUG REPORT BR-007</h1>
<h2>ORDER SUBMISSION WITH INVALID PAYMENT DATA</h2>
<p><strong>Оформление заказа с некорректными платёжными данными</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Payment-blue">
<img src="https://img.shields.io/badge/Severity-Critical-red">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Status-UNVERIFIED-lightgrey">

</div>

<hr>

<h2>1. Bug Report Information — Информация об ошибке</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Bug ID — ID ошибки</td><td>BR-007</td></tr>
<tr><td>Title — Название</td><td>Order Submission with Invalid Payment Data</td></tr>
<tr><td>Module — Модуль</td><td>Payment — Оплата</td></tr>
<tr><td>Component — Компонент</td><td>Payment Form — Форма оплаты</td></tr>
<tr><td>Severity — Серьёзность</td><td>Critical — Критическая (предварительная оценка)</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка)</td></tr>
<tr><td>Bug Type — Тип ошибки</td><td>Functional / Validation — Функциональная / Валидация</td></tr>
<tr><td>Reproducibility — Воспроизводимость</td><td>Not verified — Не проверена</td></tr>
<tr><td>Status — Статус</td><td>Unverified — Не подтверждена</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Учётная запись пользователя успешно зарегистрирована.</li>
<li>Пользователь авторизован в системе.</li>
<li>Как минимум один товар добавлен в корзину покупок.</li>
<li>Пользователь перешёл к оформлению заказа (Checkout).</li>
<li>Пользователь перешёл на страницу оплаты (Payment).</li>
<li>Форма оплаты доступна для ввода платёжных данных.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Name on Card — Имя на карте</td><td>Egor Test</td></tr>
<tr><td>Card Number — Номер карты</td><td>1234 — Некорректное тестовое значение</td></tr>
<tr><td>CVC — Код безопасности карты</td><td>12 — Неполное тестовое значение</td></tr>
<tr><td>Expiration Month — Месяц окончания срока действия</td><td>13 — Недопустимое значение месяца</td></tr>
<tr><td>Expiration Year — Год окончания срока действия</td><td>2020 — Истёкший срок действия</td></tr>
</table>

<h2>4. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr><th>Step — Шаг</th><th>Action — Действие</th></tr>
<tr><td>1</td><td>Открыть сайт Automation Exercise.</td></tr>
<tr><td>2</td><td>Авторизоваться в системе, используя тестовую учётную запись.</td></tr>
<tr><td>3</td><td>Добавить товар в корзину покупок.</td></tr>
<tr><td>4</td><td>Перейти к оформлению заказа (Checkout).</td></tr>
<tr><td>5</td><td>Перейти на страницу оплаты (Payment).</td></tr>
<tr><td>6</td><td>Ввести некорректные платёжные данные в соответствующие поля формы.</td></tr>
<tr><td>7</td><td>Отправить форму оплаты.</td></tr>
<tr><td>8</td><td>Проверить результат обработки платёжных данных и отображение подтверждения заказа.</td></tr>
</table>

<h2>5. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Приложение проверяет корректность введённых платёжных данных.</li>
<li>Некорректные или неполные платёжные данные отклоняются системой.</li>
<li>При неуспешной валидации приложение не должно подтверждать успешную оплату.</li>
<li>Пользователь получает понятное сообщение об ошибке.</li>
<li>Заказ не должен создаваться со статусом успешной оплаты, если платёж не прошёл проверку.</li>
</ol>

<h2>6. Actual Result — Фактический результат</h2>

<p><strong>Hypothetical Result — Предполагаемый результат (не подтверждён тестированием)</strong></p>

<ol>
<li>Приложение принимает некорректные платёжные данные.</li>
<li>После отправки формы оплаты отображается сообщение об успешном оформлении заказа.</li>
<li>Проверка корректности платёжных данных предположительно выполняется некорректно или отсутствует.</li>
</ol>

<h2>7. Severity & Priority — Серьёзность и приоритет</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Description — Описание</th></tr>
<tr><td>Severity — Серьёзность</td><td>Critical — Критическая (предварительная оценка, если некорректные платёжные данные принимаются как успешная оплата).</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка).</td></tr>
<tr><td>Justification — Обоснование</td><td>Некорректная проверка платёжных данных может привести к несогласованности информации о заказах и платежах, а также к ошибочному подтверждению оформления заказа.</td></tr>
</table>

<h2>8. Reproducibility — Воспроизводимость</h2>

<p>Не проверена.</p>

<p>Для определения воспроизводимости необходимо повторить отправку формы оплаты с некорректными тестовыми значениями и проверить результат обработки платежа. Использовать реальные платёжные данные запрещено.</p>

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

<p>После воспроизведения проблемы необходимо приложить скриншоты заполненной формы оплаты с тестовыми значениями и результата после отправки формы. Реальные номера банковских карт, CVC и другие конфиденциальные платёжные данные не должны присутствовать на скриншотах.</p>

<h2>11. Test Execution — Результат проверки</h2>

<div align="center">

<img src="https://img.shields.io/badge/BUG%20STATUS-UNVERIFIED-lightgrey">

<h3>UNVERIFIED — НЕ ПОДТВЕРЖДЕНО</h3>

<p>Пример Bug Report. Дефект не подтверждён фактическим тестированием приложения.</p>

</div>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | E-commerce | Payment Processing | Bug Reports</p>

</div>

