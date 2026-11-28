

<div align="center">

<h1>🐞 BUG REPORT BR-003</h1>
<h2>LOGIN ACCEPTS INVALID CREDENTIALS</h2>
<p><strong>Авторизация принимает неверные учётные данные</strong></p>

<img src="https://img.shields.io/badge/MODULE-AUTHENTICATION-blue?style=for-the-badge"> <img src="https://img.shields.io/badge/SEVERITY-CRITICAL-red?style=for-the-badge"> <img src="https://img.shields.io/badge/PRIORITY-HIGH-red?style=for-the-badge"> <img src="https://img.shields.io/badge/STATUS-UNVERIFIED-lightgrey?style=for-the-badge">

<p>Manual Testing (Ручное тестирование) | Authentication (Аутентификация) | Bug Report (Отчёт об ошибке)</p>

</div>

<hr>

<h2>📌 01. Bug Report Overview — Общая информация об ошибке</h2>

<table>
<tr><td width="32%"><b>Bug ID — Идентификатор ошибки</b></td><td>BR-003</td></tr>
<tr><td><b>Title — Название</b></td><td>Login Accepts Invalid Credentials — Авторизация принимает неверные учётные данные</td></tr>
<tr><td><b>Module — Модуль</b></td><td>User Authentication — Аутентификация пользователя</td></tr>
<tr><td><b>Component — Компонент</b></td><td>Login Form — Форма входа</td></tr>
<tr><td><b>Severity — Серьёзность</b></td><td>Critical — Критическая (предварительная оценка)</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий (предварительная оценка)</td></tr>
<tr><td><b>Bug Type — Тип ошибки</b></td><td>Functional / Security — Функциональная / Ошибка безопасности</td></tr>
<tr><td><b>Reproducibility — Воспроизводимость</b></td><td>Not verified — Не проверена</td></tr>
<tr><td><b>Status — Статус</b></td><td>Unverified — Не подтверждена (пример отчёта)</td></tr>
<tr><td><b>Test Application — Тестируемое приложение</b></td><td>Automation Exercise</td></tr>
</table>

<h2>💻 02. Test Environment — Тестовое окружение</h2>

<table>
<tr><td width="32%"><b>Operating System — Операционная система</b></td><td>macOS</td></tr>
<tr><td><b>Browser — Браузер</b></td><td>Google Chrome</td></tr>
<tr><td><b>Application — Приложение</b></td><td>Automation Exercise</td></tr>
<tr><td><b>Environment — Среда тестирования</b></td><td>Public Demo Application — Публичное демонстрационное приложение</td></tr>
<tr><td><b>URL — Адрес приложения</b></td><td><a href="https://automationexercise.com/">https://automationexercise.com/</a></td></tr>
</table>

<h2>🔐 03. Preconditions — Предусловия</h2>

<ol>
<li>A user account has been registered successfully. — Учётная запись пользователя успешно зарегистрирована.</li>
<li>The correct account email address is known. — Известен правильный Email-адрес зарегистрированной учётной записи.</li>
<li>The user is logged out. — Пользователь вышел из учётной записи.</li>
<li>The Signup / Login page is accessible. — Страница регистрации / входа доступна.</li>
</ol>

<h2>📦 04. Test Data — Тестовые данные</h2>

<table>
<tr><th align="left">Parameter — Параметр</th><th align="left">Test Data — Тестовые данные</th></tr>
<tr><td><b>Registered Email — Зарегистрированный Email</b></td><td>registered.test@example.com (placeholder — пример)</td></tr>
<tr><td><b>Password — Пароль</b></td><td>IncorrectPassword123! — Неверный пароль</td></tr>
</table>

<h2>🔄 05. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr><th align="center" width="8%">Step — Шаг</th><th align="left">Action — Действие</th></tr>
<tr><td align="center">1</td><td>Open the Automation Exercise website. — Открыть сайт Automation Exercise.</td></tr>
<tr><td align="center">2</td><td>Click Signup / Login. — Нажать Signup / Login (Регистрация / Вход).</td></tr>
<tr><td align="center">3</td><td>Locate the Login to your account form. — Найти форму Login to your account (Вход в учётную запись).</td></tr>
<tr><td align="center">4</td><td>Enter the email address of an existing account. — Ввести Email-адрес существующей учётной записи.</td></tr>
<tr><td align="center">5</td><td>Enter an incorrect password. — Ввести неверный пароль.</td></tr>
<tr><td align="center">6</td><td>Click the Login button. — Нажать кнопку Login (Войти).</td></tr>
<tr><td align="center">7</td><td>Observe the authentication result. — Проверить результат аутентификации.</td></tr>
</table>

<h2>❌ 06. Actual Result — Фактический результат</h2>

Hypothetical result — not verified. — Предполагаемый результат — не проверен.

The application authenticates the user despite the incorrect password and grants access to the account.

Приложение выполняет аутентификацию пользователя, несмотря на неверный пароль, и предоставляет доступ к учётной записи.

<h2>✅ 07. Expected Result — Ожидаемый результат</h2>

The application should: — Приложение должно:

<ol>
<li>Reject incorrect login credentials. — Отклонить неверные учётные данные для входа.</li>
<li>Prevent unauthorized access to the account. — Не допустить несанкционированного доступа к учётной записи.</li>
<li>Display an appropriate authentication error message. — Отобразить соответствующее сообщение об ошибке аутентификации.</li>
<li>Keep the user on the login page. — Оставить пользователя на странице входа.</li>
</ol>

<h2>⚠️ 08. Severity & Priority — Серьёзность и приоритет</h2>

<table>
<tr><td width="32%"><b>Severity — Серьёзность</b></td><td>Critical — Критическая. Только если несанкционированный доступ будет подтверждён.</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий (предварительная оценка).</td></tr>
<tr><td><b>Justification — Обоснование</b></td><td>Successful authentication with an incorrect password would represent a serious account security issue and could allow unauthorized access to user accounts. — Успешная аутентификация с неверным паролем будет представлять серьёзную проблему безопасности и может позволить получить несанкционированный доступ к учётным записям пользователей.</td></tr>
</table>

<h2>🔁 09. Reproducibility — Воспроизводимость</h2>

Not verified. — Не проверена.

If the issue is observed, repeat the test using the same registered email address and an incorrect password to confirm whether the behavior is consistent.

Если проблема будет обнаружена, необходимо повторить тест с тем же зарегистрированным Email-адресом и неверным паролем, чтобы проверить стабильность воспроизведения.

<h2>📎 10. Evidence — Доказательства</h2>

Not attached. — Не приложены.

After reproducing the issue, attach a screenshot showing the login response. Do not expose real passwords or personal account information.

После воспроизведения ошибки приложить скриншот с результатом попытки входа. Не допускать отображения реальных паролей и личной информации пользователя.

<hr>

<div align="center">

<h3>Junior QA Engineer Portfolio</h3>

Manual Testing (Ручное тестирование) | Authentication (Аутентификация) | Security (Безопасность) | Bug Reports (Отчёты об ошибках)

</div>

