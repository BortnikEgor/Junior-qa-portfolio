

<div align="center">

<h1>🐞 BUG REPORT BR-003</h1>
<h2>LOGIN ACCEPTS INVALID CREDENTIALS</h2>
<p><strong>Авторизация принимает неверные учётные данные</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Authentication-blue">
<img src="https://img.shields.io/badge/Severity-Critical-red">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Status-UNVERIFIED-lightgrey">

</div>

<hr>

<h2>1. Bug Report Information — Информация об ошибке</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Bug ID — ID ошибки</td><td>BR-003</td></tr>
<tr><td>Title — Название</td><td>Login Accepts Invalid Credentials</td></tr>
<tr><td>Module — Модуль</td><td>User Authentication — Аутентификация пользователя</td></tr>
<tr><td>Component — Компонент</td><td>Login Form — Форма входа</td></tr>
<tr><td>Severity — Серьёзность</td><td>Critical — Критическая (предварительная оценка)</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка)</td></tr>
<tr><td>Bug Type — Тип ошибки</td><td>Functional / Security — Функциональная / Безопасность</td></tr>
<tr><td>Reproducibility — Воспроизводимость</td><td>Not verified — Не проверена</td></tr>
<tr><td>Status — Статус</td><td>Unverified — Не подтверждена</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Веб-приложение доступно.</li>
<li>В системе успешно зарегистрирована учётная запись пользователя.</li>
<li>Известен Email-адрес зарегистрированной учётной записи.</li>
<li>Пользователь не авторизован в системе.</li>
<li>Открыта страница Signup / Login.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Registered Email — Зарегистрированный Email</td><td><code>registered.test@example.com</code> (пример)</td></tr>
<tr><td>Password — Пароль</td><td><code>IncorrectPassword123!</code> (неверный пароль)</td></tr>
</table>

<h2>4. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr><th>Step — Шаг</th><th>Action — Действие</th></tr>
<tr><td>1</td><td>Открыть сайт Automation Exercise.</td></tr>
<tr><td>2</td><td>Нажать кнопку Signup / Login.</td></tr>
<tr><td>3</td><td>Найти форму Login to your account.</td></tr>
<tr><td>4</td><td>Ввести Email-адрес существующей учётной записи.</td></tr>
<tr><td>5</td><td>Ввести неверный пароль: <code>IncorrectPassword123!</code>.</td></tr>
<tr><td>6</td><td>Нажать кнопку Login.</td></tr>
<tr><td>7</td><td>Проверить результат попытки авторизации.</td></tr>
</table>

<h2>5. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Приложение отклоняет неверные учётные данные.</li>
<li>Авторизация пользователя не выполняется.</li>
<li>Доступ к учётной записи не предоставляется.</li>
<li>Отображается понятное сообщение об ошибке аутентификации.</li>
<li>Пользователь остаётся на странице входа.</li>
</ol>

<h2>6. Actual Result — Фактический результат</h2>

<p><strong>Hypothetical Result — Предполагаемый результат (не подтверждён тестированием)</strong></p>

<ol>
<li>Приложение принимает неверный пароль.</li>
<li>Авторизация пользователя успешно выполняется, несмотря на некорректные учётные данные.</li>
<li>Пользователю предоставляется доступ к существующей учётной записи.</li>
<li>Проверка корректности пароля предположительно работает неправильно.</li>
</ol>

<h2>7. Severity & Priority — Серьёзность и приоритет</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Description — Описание</th></tr>
<tr><td>Severity — Серьёзность</td><td>Critical — Критическая (только если несанкционированный доступ подтверждён).</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка).</td></tr>
<tr><td>Justification — Обоснование</td><td>Успешная авторизация с неверным паролем представляет серьёзную угрозу безопасности. Такое поведение может привести к несанкционированному доступу к учётным записям пользователей и компрометации их данных.</td></tr>
</table>

<h2>8. Reproducibility — Воспроизводимость</h2>

<p>Не проверена.</p>

<p>Для определения воспроизводимости необходимо повторить проверку с использованием того же зарегистрированного Email-адреса и нескольких вариантов неверного пароля.</p>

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

<p>После воспроизведения проблемы необходимо приложить скриншот, на котором видны введённый Email-адрес, попытка входа с неверным паролем и фактическая реакция приложения. Необходимо исключить отображение реальных паролей и личной информации пользователя.</p>

<h2>11. Test Execution — Результат проверки</h2>

<div align="center">

<img src="https://img.shields.io/badge/BUG%20STATUS-UNVERIFIED-lightgrey">

<h3>UNVERIFIED — НЕ ПОДТВЕРЖДЕНО</h3>

<p>Пример Bug Report. Дефект не подтверждён фактическим тестированием приложения.</p>

</div>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Authentication | Security | Bug Reports</p>

</div>

