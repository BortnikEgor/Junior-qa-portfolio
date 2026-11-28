

<div align="center">

<h1>🧪 TEST CASE TC-002</h1>
<h2>LOGIN WITH INVALID CREDENTIALS</h2>
<p><strong>Вход с некорректными учётными данными</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Account_Management-blue">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Type-Negative-orange">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

<p>Functional Testing | Invalid Authentication Verification</p>
<p>Функциональное тестирование | Проверка авторизации с некорректными данными</p>

</div>

<hr>

<h2>📌 01. Test Case Overview — Общая информация о тест-кейсе</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Test Case ID — ID тест-кейса</b></td><td>TC-002</td></tr>
<tr><td><b>Title — Название</b></td><td>Login with Invalid Credentials — Вход с некорректными учётными данными</td></tr>
<tr><td><b>Module — Модуль</b></td><td>Account Management / Login — Управление учётной записью / Вход</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Functional Testing / Negative Testing — Функциональное тестирование / Негативное тестирование</td></tr>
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

Страница Signup / Login (Регистрация / Вход) доступна для открытия.

Подготовлены некорректные тестовые учётные данные.

<h2>📦 04. Test Data — Тестовые данные</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Test Data — Тестовые данные</th></tr>
<tr><td><b>Email — Электронная почта</b></td><td>invalid.user@example.com</td></tr>
<tr><td><b>Password — Пароль</b></td><td>IncorrectTestPassword123</td></tr>
<tr><td><b>Expected Validation — Ожидаемое сообщение об ошибке</b></td><td>Your email or password is incorrect! — Ваш адрес электронной почты или пароль неверен!</td></tr>
</table>

<h2>⚙️ 05. Test Steps — Шаги тестирования</h2>

<table>
<tr><th align="center" width="8%">Step — Шаг</th><th align="left">Action — Действие</th><th align="left">Expected Result — Ожидаемый результат</th></tr>
<tr><td align="center">1</td><td>Open the application.<br>Открыть приложение.</td><td>The homepage loads successfully.<br>Главная страница успешно загружается.</td></tr>
<tr><td align="center">2</td><td>Click Signup / Login.<br>Нажать Signup / Login (Регистрация / Вход).</td><td>The authentication page is displayed.<br>Отображается страница авторизации и регистрации.</td></tr>
<tr><td align="center">3</td><td>Locate the Login to your account section.<br>Найти раздел Login to your account (Вход в учётную запись).</td><td>The email and password fields are displayed.<br>Отображаются поля для ввода электронной почты и пароля.</td></tr>
<tr><td align="center">4</td><td>Enter an invalid email address.<br>Ввести некорректный адрес электронной почты.</td><td>The entered email is displayed in the email field.<br>Введённый адрес отображается в поле электронной почты.</td></tr>
<tr><td align="center">5</td><td>Enter an incorrect password.<br>Ввести неправильный пароль.</td><td>The password is entered into the password field.<br>Пароль введён в соответствующее поле.</td></tr>
<tr><td align="center">6</td><td>Click Login.<br>Нажать Login (Войти).</td><td>The application rejects the authentication request.<br>Приложение отклоняет запрос на авторизацию.</td></tr>
<tr><td align="center">7</td><td>Check the displayed validation message.<br>Проверить отображаемое сообщение об ошибке.</td><td>The message Your email or password is incorrect! is displayed.<br>Отображается сообщение: Your email or password is incorrect! (Ваш адрес электронной почты или пароль неверен!).</td></tr>
<tr><td align="center">8</td><td>Check the navigation area.<br>Проверить область навигации.</td><td>The user remains logged out and no authenticated account name is displayed.<br>Пользователь остаётся неавторизованным, имя авторизованного пользователя не отображается.</td></tr>
</table>

<h2>📊 06. Expected Result — Ожидаемый результат</h2>

Приложение отклоняет попытку входа при использовании некорректных учётных данных.

Отображается соответствующее сообщение об ошибке.

Пользователь не проходит авторизацию и остаётся неавторизованным в приложении.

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
<tr><td><b>Total Steps — Всего шагов</b></td><td>8</td></tr>
<tr><td><b>Passed — Пройдено</b></td><td>0</td></tr>
<tr><td><b>Failed — Не пройдено</b></td><td>0</td></tr>
<tr><td><b>Blocked — Заблокировано</b></td><td>0</td></tr>
<tr><td><b>Not Executed — Не выполнено</b></td><td>8</td></tr>
</table>

<h2>📎 09. Attachments — Вложения</h2>

Not available — Вложения отсутствуют.

Тест-кейс ещё не выполнялся, поэтому скриншоты и другие подтверждающие материалы отсутствуют.

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Account Management | Test Cases</p>

</div>

