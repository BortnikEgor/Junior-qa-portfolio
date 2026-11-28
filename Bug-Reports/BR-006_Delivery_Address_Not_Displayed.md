

<div align="center">

<h1>🐞 BUG REPORT BR-006</h1>
<h2>DELIVERY ADDRESS NOT DISPLAYED CORRECTLY</h2>
<p><strong>Адрес доставки отображается некорректно</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Checkout-blue">
<img src="https://img.shields.io/badge/Severity-Major-orange">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Status-UNVERIFIED-lightgrey">

</div>

<hr>

<h2>1. Bug Report Information — Информация об ошибке</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Bug ID — ID ошибки</td><td>BR-006</td></tr>
<tr><td>Title — Название</td><td>Delivery Address Not Displayed Correctly</td></tr>
<tr><td>Module — Модуль</td><td>Checkout — Оформление заказа</td></tr>
<tr><td>Component — Компонент</td><td>Delivery Address — Адрес доставки</td></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка)</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка)</td></tr>
<tr><td>Bug Type — Тип ошибки</td><td>Functional / Data Display — Функциональная / Отображение данных</td></tr>
<tr><td>Reproducibility — Воспроизводимость</td><td>Not verified — Не проверена</td></tr>
<tr><td>Status — Статус</td><td>Unverified — Не подтверждена</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Учётная запись пользователя успешно зарегистрирована.</li>
<li>В учётной записи сохранена корректная информация об адресе.</li>
<li>Пользователь авторизован в системе.</li>
<li>В каталоге доступен как минимум один товар.</li>
<li>Товар добавлен в корзину покупок.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>First Name — Имя</td><td>Egor</td></tr>
<tr><td>Last Name — Фамилия</td><td>Test</td></tr>
<tr><td>Address — Адрес</td><td>123 Test Street</td></tr>
<tr><td>City — Город</td><td>Los Angeles</td></tr>
<tr><td>State — Штат</td><td>California</td></tr>
<tr><td>ZIP Code — Почтовый индекс</td><td>90001</td></tr>
<tr><td>Country — Страна</td><td>United States — Соединённые Штаты</td></tr>
</table>

<h2>4. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr><th>Step — Шаг</th><th>Action — Действие</th></tr>
<tr><td>1</td><td>Авторизоваться в системе, используя зарегистрированную учётную запись.</td></tr>
<tr><td>2</td><td>Добавить товар в корзину покупок.</td></tr>
<tr><td>3</td><td>Открыть корзину покупок.</td></tr>
<tr><td>4</td><td>Перейти к оформлению заказа (Checkout).</td></tr>
<tr><td>5</td><td>Найти раздел Delivery Address (Адрес доставки).</td></tr>
<tr><td>6</td><td>Сравнить отображаемый адрес с адресом, сохранённым в учётной записи пользователя.</td></tr>
</table>

<h2>5. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Приложение отображает правильный адрес доставки.</li>
<li>Отображаются все доступные поля адреса.</li>
<li>Информация, сохранённая в учётной записи пользователя, не изменяется и отображается корректно.</li>
<li>Данные адреса доставки остаются согласованными на всех этапах оформления заказа.</li>
</ol>

<h2>6. Actual Result — Фактический результат</h2>

<p><strong>Hypothetical Result — Предполагаемый результат (не подтверждён тестированием)</strong></p>

<ol>
<li>В разделе Delivery Address отображается неполная или некорректная информация об адресе доставки.</li>
<li>Отображаемые данные не соответствуют информации, сохранённой в учётной записи пользователя.</li>
<li>Отображение адресных данных предположительно работает некорректно.</li>
</ol>

<h2>7. Severity & Priority — Серьёзность и приоритет</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Description — Описание</th></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка).</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка).</td></tr>
<tr><td>Justification — Обоснование</td><td>Некорректная информация об адресе доставки может привести к отправке заказа по неправильному адресу, задержке доставки или невозможности получения заказа пользователем.</td></tr>
</table>

<h2>8. Reproducibility — Воспроизводимость</h2>

<p>Не проверена.</p>

<p>Для определения воспроизводимости необходимо повторить процесс оформления заказа и сравнить отображаемый адрес доставки с данными, сохранёнными в учётной записи пользователя.</p>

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

<p>После воспроизведения проблемы необходимо приложить скриншоты сохранённого адреса в учётной записи и раздела Delivery Address на этапе оформления заказа. Реальные персональные данные необходимо скрыть.</p>

<h2>11. Test Execution — Результат проверки</h2>

<div align="center">

<img src="https://img.shields.io/badge/BUG%20STATUS-UNVERIFIED-lightgrey">

<h3>UNVERIFIED — НЕ ПОДТВЕРЖДЕНО</h3>

<p>Пример Bug Report. Дефект не подтверждён фактическим тестированием приложения.</p>

</div>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | E-commerce | Checkout | Bug Reports</p>

</div>

