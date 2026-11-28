 <div align="center">

<h1>🧪 CHECKLIST CL-002</h1>
<h2>LOGIN CHECKLIST</h2>
<p><strong>Чек-лист проверки авторизации пользователя</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Account_Management-blue">
<img src="https://img.shields.io/badge/Priority-Critical-red">
<img src="https://img.shields.io/badge/Type-Functional-green">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

</div>

<hr>

<h2>1. Checklist Information — Информация о чек-листе</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Checklist ID — ID чек-листа</td><td>CL-002</td></tr>
<tr><td>Title — Название</td><td>Login Checklist</td></tr>
<tr><td>Module — Модуль</td><td>Account Management — Управление учётной записью</td></tr>
<tr><td>Priority — Приоритет</td><td>Critical — Критический</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing / Negative Testing — Функциональное / Негативное тестирование</td></tr>
<tr><td>Test Level — Уровень тестирования</td><td>UI Testing — Тестирование пользовательского интерфейса</td></tr>
<tr><td>Checklist Status — Статус чек-листа</td><td>Not Executed — Не выполнен</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Веб-приложение доступно.</li>
<li>В системе существует зарегистрированная учётная запись.</li>
<li>Подготовлены корректные и некорректные учётные данные для авторизации.</li>
<li>Пользователь не авторизован в системе.</li>
<li>Страница авторизации доступна для открытия.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Registered Email — Зарегистрированный Email</td><td><code>registered.user@example.com</code> (placeholder)</td></tr>
<tr><td>Valid Password — Корректный пароль</td><td>Valid test password — Корректный тестовый пароль</td></tr>
<tr><td>Invalid Password — Некорректный пароль</td><td><code>WrongPassword123</code></td></tr>
<tr><td>Unregistered Email — Незарегистрированный Email</td><td><code>unknown.user@example.com</code> (placeholder)</td></tr>
<tr><td>Invalid Email — Некорректный Email</td><td><code>invalid-email</code></td></tr>
<tr><td>Empty Credentials — Пустые учётные данные</td><td>Blank email and password — Пустые поля Email и Password</td></tr>
</table>

<h2>4. Test Environment — Тестовое окружение</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Operating System — ОС</td><td>macOS</td></tr>
<tr><td>Browser — Браузер</td><td>Google Chrome</td></tr>
<tr><td>Application — Приложение</td><td>Automation Exercise</td></tr>
<tr><td>Environment — Среда</td><td>Public Demo Application — Публичное демонстрационное приложение</td></tr>
<tr><td>URL — Адрес приложения</td><td><a href="https://automationexercise.com/">https://automationexercise.com/</a></td></tr>
</table>

<h2>5. Login Checklist — Чек-лист авторизации</h2>

<table>
<tr>
<th align="center">№</th>
<th>Verification Point — Пункт проверки</th>
<th>Status — Статус</th>
</tr>
<tr><td align="center">1</td><td>Verify that the login page opens successfully — Проверить, что страница авторизации успешно открывается.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">2</td><td>Verify that the login form contains the required fields — Проверить наличие необходимых полей в форме авторизации.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">3</td><td>Verify successful login with valid credentials — Проверить успешную авторизацию с корректными учётными данными.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">4</td><td>Verify that login is rejected when the password is incorrect — Проверить отклонение авторизации при неправильном пароле.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">5</td><td>Verify that login is rejected for an unregistered email address — Проверить отклонение авторизации с незарегистрированным Email-адресом.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">6</td><td>Verify validation when the email field is empty — Проверить валидацию при пустом поле Email.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">7</td><td>Verify validation when the password field is empty — Проверить валидацию при пустом поле Password.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">8</td><td>Verify validation when both fields are empty — Проверить валидацию при пустых полях Email и Password.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">9</td><td>Verify handling of an incorrectly formatted email address — Проверить обработку Email-адреса с некорректным форматом.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">10</td><td>Verify that the password is masked during input — Проверить, что пароль скрывается при вводе.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">11</td><td>Verify that appropriate error messages are displayed for failed login attempts — Проверить отображение соответствующих сообщений об ошибке при неудачной авторизации.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">12</td><td>Verify that the authenticated user identity is displayed after login — Проверить отображение идентификатора авторизованного пользователя после входа.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">13</td><td>Verify that authenticated users can access account-related pages — Проверить доступ авторизованного пользователя к страницам учётной записи.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">14</td><td>Verify that a failed login attempt does not create an authenticated session — Проверить, что неудачная попытка авторизации не создаёт авторизованную сессию.</td><td>Not Executed — Не выполнен</td></tr>
</table>

<h2>6. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Пользователь с корректными учётными данными успешно авторизуется в системе.</li>
<li>Приложение отклоняет попытки входа с некорректными учётными данными.</li>
<li>При неудачной авторизации отображаются соответствующие сообщения об ошибке.</li>
<li>Пользователь без действительной авторизации не получает доступ к защищённым функциям учётной записи.</li>
<li>После успешной авторизации отображается информация об авторизованном пользователе.</li>
</ol>

<h2>7. Actual Result — Фактический результат</h2>

<p><strong>Not Executed — Проверка не выполнялась.</strong></p>

<p>Фактические результаты отсутствуют, поскольку выполнение пунктов чек-листа ещё не проводилось.</p>

<h2>8. Checklist Execution Status — Статус выполнения чек-листа</h2>

<div align="center">

<img src="https://img.shields.io/badge/CHECKLIST%20STATUS-NOT%20EXECUTED-lightgrey">

<h3>NOT EXECUTED — НЕ ВЫПОЛНЕН</h3>

</div>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Total Checks — Всего проверок</td><td>14</td></tr>
<tr><td>Passed — Успешно</td><td>0</td></tr>
<tr><td>Failed — Не пройдено</td><td>0</td></tr>
<tr><td>Blocked — Заблокировано</td><td>0</td></tr>
<tr><td>Not Executed — Не выполнено</td><td>14</td></tr>
</table>

<h2>9. Attachments — Вложения</h2>

<p><strong>Attachment Status — Статус вложений:</strong> Not available — Отсутствуют.</p>

<p>Скриншоты и другие доказательства не приложены, поскольку чек-лист ещё не выполнялся.</p>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Account Management | Checklists</p>

</div>
