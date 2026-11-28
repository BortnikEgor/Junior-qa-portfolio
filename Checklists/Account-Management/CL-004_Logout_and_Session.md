 <div align="center">

<h1>🧪 CHECKLIST CL-004</h1>
<h2>LOGOUT AND SESSION CHECKLIST</h2>
<p><strong>Чек-лист проверки выхода из системы и управления сессией</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Account_Management-blue">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Type-Security_&_Functional-purple">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

</div>

<hr>

<h2>1. Checklist Information — Информация о чек-листе</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Checklist ID — ID чек-листа</td><td>CL-004</td></tr>
<tr><td>Title — Название</td><td>Logout and Session Checklist</td></tr>
<tr><td>Module — Модуль</td><td>Account Management — Управление учётной записью</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing / Security Testing — Функциональное / Тестирование безопасности</td></tr>
<tr><td>Test Level — Уровень тестирования</td><td>UI Testing — Тестирование пользовательского интерфейса</td></tr>
<tr><td>Checklist Status — Статус чек-листа</td><td>Not Executed — Не выполнен</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Веб-приложение доступно.</li>
<li>В системе существует зарегистрированная учётная запись.</li>
<li>Пользователь может успешно авторизоваться в системе.</li>
<li>Перед выполнением проверок выхода пользователь авторизован.</li>
<li>Доступны функции навигации браузера и проверки приложения в нескольких вкладках.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Account — Учётная запись</td><td><code>registered.user@example.com</code> (placeholder)</td></tr>
<tr><td>Password — Пароль</td><td>Valid test password — Корректный тестовый пароль</td></tr>
<tr><td>Protected Page — Защищённая страница</td><td>Account-related page — Страница учётной записи, если доступна</td></tr>
<tr><td>Browser Tabs — Вкладки браузера</td><td>Two application tabs — Две вкладки приложения</td></tr>
<tr><td>Session — Сессия</td><td>Authenticated user session — Сессия авторизованного пользователя</td></tr>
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

<h2>5. Logout and Session Checklist — Чек-лист выхода из системы и управления сессией</h2>

<table>
<tr>
<th align="center">№</th>
<th>Verification Point — Пункт проверки</th>
<th>Status — Статус</th>
</tr>
<tr><td align="center">1</td><td>Verify that the Logout option is displayed for an authenticated user — Проверить отображение опции Logout для авторизованного пользователя.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">2</td><td>Verify that clicking Logout ends the authenticated session — Проверить завершение авторизованной сессии после нажатия Logout.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">3</td><td>Verify that the user is redirected to an appropriate page after logout — Проверить перенаправление пользователя на соответствующую страницу после выхода из системы.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">4</td><td>Verify that the logged-out user cannot access protected pages directly by URL — Проверить, что пользователь после выхода не может получить доступ к защищённым страницам напрямую по URL.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">5</td><td>Verify that browser Back navigation does not restore authenticated access — Проверить, что кнопка Back в браузере не восстанавливает авторизованный доступ.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">6</td><td>Verify that refreshing a protected page after logout does not restore the session — Проверить, что обновление защищённой страницы после выхода не восстанавливает сессию.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">7</td><td>Verify that the user can log in again after logout — Проверить возможность повторной авторизации после выхода из системы.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">8</td><td>Verify whether session state is consistent across multiple application tabs — Проверить согласованность состояния сессии в нескольких вкладках приложения.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">9</td><td>Verify whether the application provides a Remember Me option, if supported — Проверить наличие опции Remember Me (Запомнить меня), если она поддерживается приложением.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">10</td><td>Verify whether the session expires after the configured inactivity period, if implemented — Проверить завершение сессии после установленного периода бездействия, если такая функциональность реализована.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">11</td><td>Verify that logout remains effective after the page is refreshed — Проверить, что выход из системы сохраняется после обновления страницы.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">12</td><td>Verify that account-related controls are no longer available after logout — Проверить, что элементы управления учётной записью больше недоступны после выхода из системы.</td><td>Not Executed — Не выполнен</td></tr>
</table>

<h2>6. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Опция Logout доступна авторизованному пользователю.</li>
<li>После нажатия Logout авторизованная сессия завершается.</li>
<li>Пользователь перенаправляется на соответствующую страницу после выхода.</li>
<li>После выхода защищённые страницы и функции учётной записи становятся недоступны.</li>
<li>Навигация браузера и обновление страницы не восстанавливают завершённую сессию.</li>
<li>Для повторного доступа к учётной записи пользователь должен пройти авторизацию заново.</li>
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
