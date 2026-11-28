

<div align="center">

<h1>🧪 TEST CASE TC-003</h1>
<h2>USER LOGOUT</h2>
<p><strong>Выход пользователя из учётной записи</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Account_Management-blue">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Type-Functional-green">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

<p>Functional Testing | User Session Termination</p>
<p>Функциональное тестирование | Завершение пользовательской сессии</p>

</div>

<hr>

<h2>📌 01. Test Case Overview — Общая информация о тест-кейсе</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Test Case ID — ID тест-кейса</b></td><td>TC-003</td></tr>
<tr><td><b>Title — Название</b></td><td>User Logout — Выход пользователя из учётной записи</td></tr>
<tr><td><b>Module — Модуль</b></td><td>Account Management / Authentication — Управление учётной записью / Аутентификация</td></tr>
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

Существует зарегистрированная тестовая учётная запись.

Пользователь успешно авторизован в приложении.

Отображается главная страница приложения.

Учётная запись используется исключительно для тестирования.

<h2>📦 04. Test Data — Тестовые данные</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Test Data — Тестовые данные</th></tr>
<tr><td><b>Email — Электронная почта</b></td><td>Registered test email — Зарегистрированный тестовый адрес электронной почты</td></tr>
<tr><td><b>Password — Пароль</b></td><td>Valid test password — Корректный тестовый пароль</td></tr>
<tr><td><b>Expected Navigation — Ожидаемая навигация</b></td><td>Login / Signup — Вход / Регистрация</td></tr>
</table>

<h2>⚙️ 05. Test Steps — Шаги тестирования</h2>

<table>
<tr><th align="center" width="8%">Step — Шаг</th><th align="left">Action — Действие</th><th align="left">Expected Result — Ожидаемый результат</th></tr>
<tr><td align="center">1</td><td>Open the application homepage.<br>Открыть главную страницу приложения.</td><td>The homepage loads successfully.<br>Главная страница успешно загружается.</td></tr>
<tr><td align="center">2</td><td>Click Signup / Login.<br>Нажать Signup / Login (Регистрация / Вход).</td><td>The authentication page is displayed.<br>Отображается страница авторизации и регистрации.</td></tr>
<tr><td align="center">3</td><td>Enter valid registered email and password.<br>Ввести зарегистрированный адрес электронной почты и корректный пароль.</td><td>The credentials are entered successfully.<br>Учётные данные успешно введены.</td></tr>
<tr><td align="center">4</td><td>Click Login.<br>Нажать Login (Войти).</td><td>The user is authenticated and redirected to the homepage.<br>Пользователь успешно авторизуется и перенаправляется на главную страницу.</td></tr>
<tr><td align="center">5</td><td>Verify the logged-in user indicator.<br>Проверить индикатор авторизованного пользователя.</td><td>The Logged in as username indicator is displayed.<br>Отображается индикатор Logged in as username (Вы вошли как имя пользователя).</td></tr>
<tr><td align="center">6</td><td>Click Logout.<br>Нажать Logout (Выйти).</td><td>The user session is terminated and the authentication page is displayed.<br>Пользовательская сессия завершается, отображается страница авторизации.</td></tr>
<tr><td align="center">7</td><td>Verify the navigation menu after logout.<br>Проверить меню навигации после выхода из учётной записи.</td><td>Login / Signup is displayed instead of the logged-in user indicator.<br>Вместо индикатора авторизованного пользователя отображается Login / Signup (Вход / Регистрация).</td></tr>
</table>

<h2>📊 06. Expected Result — Ожидаемый результат</h2>

Пользователь успешно выходит из своей учётной записи.

Приложение завершает авторизованную пользовательскую сессию.

В меню навигации отображается Login / Signup (Вход / Регистрация) вместо индикатора авторизованного пользователя.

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

