

<div align="center">

<h1>🧪 TEST CASE TC-004</h1>
<h2>ACCOUNT CREATION CONFIRMATION</h2>
<p><strong>Подтверждение создания учётной записи</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Account_Management-blue">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Type-Functional-green">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

<p>Functional Testing | Successful Account Registration Verification</p>
<p>Функциональное тестирование | Проверка успешной регистрации учётной записи</p>

</div>

<hr>

<h2>📌 01. Test Case Overview — Общая информация о тест-кейсе</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Test Case ID — ID тест-кейса</b></td><td>TC-004</td></tr>
<tr><td><b>Title — Название</b></td><td>Account Creation Confirmation — Подтверждение создания учётной записи</td></tr>
<tr><td><b>Module — Модуль</b></td><td>Account Management / Registration — Управление учётной записью / Регистрация</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td><b>Test Level — Уровень тестирования</b></td><td>UI Testing — Тестирование пользовательского интерфейса</td></tr>
<tr><td><b>Test Status — Статус тест-кейса</b></td><td>Not Executed — Не выполнен</td></tr>
<tr><td><b>Test Application — Тестируемое приложение</b></td><td>Automation Exercise</td></tr>
</table>

<h2>💻 02. Test Environment — Тестовое окружение</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Operating System — Операционная система</b></td><td>macOS</td></tr>
<tr><td><b>Browser — Браузер</b></td><td>Google Chrome</td></tr>
<tr><td><b>Application — Приложение</b></td><td>Automation Exercise</td></tr>
<tr><td><b>Environment — Окружение</b></td><td>Public Demo Application — Публичное демонстрационное приложение</td></tr>
<tr><td><b>URL — Адрес приложения</b></td><td>https://automationexercise.com/</td></tr>
</table>

<h2>🔐 03. Preconditions — Предусловия</h2>

Приложение Automation Exercise доступно.

Пользователь не авторизован в приложении.

Доступен уникальный адрес электронной почты, который ранее не использовался для регистрации.

Страница регистрации доступна для открытия.

<h2>📦 04. Test Data — Тестовые данные</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Test Data — Тестовые данные</th></tr>
<tr><td><b>Name — Имя пользователя</b></td><td>Egor Test</td></tr>
<tr><td><b>Email — Электронная почта</b></td><td>Unique test email — Уникальный тестовый адрес электронной почты</td></tr>
<tr><td><b>Password — Пароль</b></td><td>Valid test password — Корректный тестовый пароль</td></tr>
<tr><td><b>First Name — Имя</b></td><td>Egor</td></tr>
<tr><td><b>Last Name — Фамилия</b></td><td>Test</td></tr>
<tr><td><b>Address — Адрес</b></td><td>Test Street</td></tr>
<tr><td><b>Country — Страна</b></td><td>Available country — Доступная страна из списка</td></tr>
<tr><td><b>State — Штат</b></td><td>California</td></tr>
<tr><td><b>City — Город</b></td><td>Los Angeles</td></tr>
<tr><td><b>ZIP Code — Почтовый индекс</b></td><td>90001</td></tr>
<tr><td><b>Mobile Number — Номер мобильного телефона</b></td><td>Valid test number — Корректный тестовый номер</td></tr>
<tr><td><b>Expected Message — Ожидаемое сообщение</b></td><td>ACCOUNT CREATED! — УЧЁТНАЯ ЗАПИСЬ СОЗДАНА!</td></tr>
</table>

<h2>⚙️ 05. Test Steps — Шаги тестирования</h2>

<table>
<tr><th align="center" width="8%">Step — Шаг</th><th align="left">Action — Действие</th><th align="left">Expected Result — Ожидаемый результат</th></tr>
<tr><td align="center">1</td><td>Open the application homepage.<br>Открыть главную страницу приложения.</td><td>The homepage loads successfully.<br>Главная страница успешно загружается.</td></tr>
<tr><td align="center">2</td><td>Click Signup / Login.<br>Нажать Signup / Login (Регистрация / Вход).</td><td>The authentication page is displayed.<br>Отображается страница авторизации и регистрации.</td></tr>
<tr><td align="center">3</td><td>Enter a new name and unique email address in the New User Signup section.<br>Ввести новое имя и уникальный адрес электронной почты в разделе New User Signup (Регистрация нового пользователя).</td><td>The entered values are displayed in the input fields.<br>Введённые значения отображаются в полях ввода.</td></tr>
<tr><td align="center">4</td><td>Click Signup.<br>Нажать Signup (Зарегистрироваться).</td><td>The account information form is displayed.<br>Отображается форма с информацией об учётной записи.</td></tr>
<tr><td align="center">5</td><td>Complete the required registration fields with valid data.<br>Заполнить обязательные поля регистрационной формы корректными данными.</td><td>The registration form contains the entered information.<br>Регистрационная форма содержит введённую информацию.</td></tr>
<tr><td align="center">6</td><td>Click Create Account.<br>Нажать Create Account (Создать учётную запись).</td><td>The application processes the registration request.<br>Приложение обрабатывает запрос на регистрацию.</td></tr>
<tr><td align="center">7</td><td>Check the displayed confirmation message.<br>Проверить отображаемое сообщение подтверждения.</td><td>The ACCOUNT CREATED! message is displayed.<br>Отображается сообщение ACCOUNT CREATED! (Учётная запись создана!).</td></tr>
</table>

<h2>📊 06. Expected Result — Ожидаемый результат</h2>

Приложение успешно создаёт новую учётную запись пользователя на основании введённых корректных данных.

После завершения регистрации отображается сообщение ACCOUNT CREATED! (Учётная запись создана!).

<h2>🔍 07. Actual Result — Фактический результат</h2>

Not Executed — Проверка не выполнялась.

Фактический результат отсутствует, поскольку выполнение тест-кейса ещё не проводилось.

<h2>📋 08. Test Execution Status — Статус выполнения тест-кейса</h2>

<div align="center">

<img src="https://img.shields.io/badge/TEST_STATUS-NOT_EXECUTED-lightgrey">

<h3>NOT EXECUTED — НЕ ВЫПОЛНЕН</h3>

</div>

<table>
<tr><th align="left" width="55%">Metric — Показатель</th><th align="left">Count — Количество</th></tr>
<tr><td><b>Total Steps — Всего шагов</b></td><td>7</td></tr>
<tr><td><b>Passed — Пройдено</b></td><td>0</td></tr>
<tr><td><b>Failed — Не пройдено</b></td><td>0</td></tr>
<tr><td><b>Blocked — Заблокировано</b></td><td>0</td></tr>
<tr><td><b>Not Executed — Не выполнено</b></td><td>7</td></tr>
</table>

<h2>📎 09. Attachments — Вложения</h2>

Not available — Вложения отсутствуют.

Тест-кейс ещё не выполнялся, поэтому скриншоты и другие подтверждающие материалы отсутствуют.

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Account Management | Test Cases</p>

</div>

