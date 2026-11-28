 <div align="center">

<h1>🧪 CHECKLIST CL-003</h1>
<h2>PASSWORD RECOVERY CHECKLIST</h2>
<p><strong>Чек-лист проверки восстановления пароля</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Account_Management-blue">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Type-Functional-green">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

</div>

<hr>

<h2>1. Checklist Information — Информация о чек-листе</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Checklist ID — ID чек-листа</td><td>CL-003</td></tr>
<tr><td>Title — Название</td><td>Password Recovery Checklist</td></tr>
<tr><td>Module — Модуль</td><td>Account Management — Управление учётной записью</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing / Negative Testing — Функциональное / Негативное тестирование</td></tr>
<tr><td>Test Level — Уровень тестирования</td><td>UI Testing — Тестирование пользовательского интерфейса</td></tr>
<tr><td>Checklist Status — Статус чек-листа</td><td>Not Executed — Не выполнен</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Веб-приложение доступно.</li>
<li>В системе существует зарегистрированная учётная запись с доступным Email-адресом.</li>
<li>Пользователь не авторизован в системе.</li>
<li>Функциональность восстановления пароля доступна, если она предусмотрена приложением.</li>
<li>Тестовые Email-адреса подготовлены.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Registered Email — Зарегистрированный Email</td><td><code>registered.user@example.com</code> (placeholder)</td></tr>
<tr><td>Unregistered Email — Незарегистрированный Email</td><td><code>unknown.user@example.com</code> (placeholder)</td></tr>
<tr><td>Invalid Email — Некорректный Email</td><td><code>invalid-email</code></td></tr>
<tr><td>Empty Email — Пустой Email</td><td>Blank value — Пустое значение</td></tr>
<tr><td>New Password — Новый пароль</td><td><code>NewValidPassword123</code> (тестовый пароль)</td></tr>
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

<h2>5. Password Recovery Checklist — Чек-лист восстановления пароля</h2>

<table>
<tr>
<th align="center">№</th>
<th>Verification Point — Пункт проверки</th>
<th>Status — Статус</th>
</tr>
<tr><td align="center">1</td><td>Verify whether a password recovery option is available on the login page — Проверить наличие функции восстановления пароля на странице авторизации.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">2</td><td>Verify that the password recovery page or form opens successfully, if available — Проверить успешное открытие страницы или формы восстановления пароля, если она доступна.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">3</td><td>Verify submission of a registered email address — Проверить отправку зарегистрированного Email-адреса.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">4</td><td>Verify validation when the email field is empty — Проверить валидацию при пустом поле Email.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">5</td><td>Verify validation of an incorrectly formatted email address — Проверить валидацию Email-адреса с некорректным форматом.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">6</td><td>Verify handling of an email address that is not registered — Проверить обработку Email-адреса, который не зарегистрирован в системе.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">7</td><td>Verify that the application displays an appropriate recovery confirmation or error message — Проверить отображение соответствующего сообщения о подтверждении восстановления или ошибке.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">8</td><td>Verify whether a recovery email or reset instruction is generated — Проверить формирование письма для восстановления пароля или инструкции по его сбросу.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">9</td><td>Verify that the recovery link opens the expected page, if email recovery is supported — Проверить, что ссылка восстановления открывает ожидаемую страницу, если восстановление по Email поддерживается.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">10</td><td>Verify that an expired recovery link is rejected, if link expiration is implemented — Проверить отклонение просроченной ссылки восстановления, если предусмотрено ограничение срока её действия.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">11</td><td>Verify that a recovery link cannot be reused after successful password reset, if applicable — Проверить невозможность повторного использования ссылки после успешного сброса пароля, если это предусмотрено.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">12</td><td>Verify that the user can authenticate with the new password after a successful reset — Проверить возможность авторизации с новым паролем после успешного сброса.</td><td>Not Executed — Не выполнен</td></tr>
</table>

<h2>6. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Приложение корректно обрабатывает зарегистрированные и незарегистрированные Email-адреса.</li>
<li>При вводе некорректных или пустых данных отображается соответствующая валидация.</li>
<li>При поддержке восстановления пароля пользователь получает необходимые инструкции.</li>
<li>Ссылка восстановления открывает соответствующую страницу и обрабатывается с учётом срока действия.</li>
<li>После успешного сброса пользователь может авторизоваться с новым паролем.</li>
<li>Недействительные или повторно использованные ссылки не позволяют выполнить сброс пароля.</li>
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
<tr><td>Total Checks — Всего проверок</td><td>12</td></tr>
<tr><td>Passed — Успешно</td><td>0</td></tr>
<tr><td>Failed — Не пройдено</td><td>0</td></tr>
<tr><td>Blocked — Заблокировано</td><td>0</td></tr>
<tr><td>Not Executed — Не выполнено</td><td>12</td></tr>
</table>

<h2>9. Attachments — Вложения</h2>

<p><strong>Attachment Status — Статус вложений:</strong> Not available — Отсутствуют.</p>

<p>Скриншоты и другие доказательства не приложены, поскольку чек-лист ещё не выполнялся.</p>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Account Management | Checklists</p>

</div>
