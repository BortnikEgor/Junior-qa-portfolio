 <div align="center">

<h1>🐞 BUG REPORT BR-002</h1>
<h2>REGISTRATION ACCEPTS INVALID EMAIL ADDRESS</h2>
<p><strong>Регистрация принимает Email-адрес с некорректным форматом</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Registration-blue">
<img src="https://img.shields.io/badge/Severity-Major-orange">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Status-UNVERIFIED-lightgrey">

</div>

<hr>

<h2>1. Bug Report Information — Информация об ошибке</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Bug ID — ID ошибки</td><td>BR-002</td></tr>
<tr><td>Title — Название</td><td>Registration Accepts Invalid Email Address</td></tr>
<tr><td>Module — Модуль</td><td>User Registration — Регистрация пользователя</td></tr>
<tr><td>Component — Компонент</td><td>Signup Form — Форма регистрации</td></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка)</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка)</td></tr>
<tr><td>Bug Type — Тип ошибки</td><td>Functional / Validation — Функциональная / Валидация</td></tr>
<tr><td>Reproducibility — Воспроизводимость</td><td>Not verified — Не проверена</td></tr>
<tr><td>Status — Статус</td><td>Unverified — Не подтверждена</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Веб-приложение доступно.</li>
<li>Пользователь не авторизован в системе.</li>
<li>Открыта страница Signup / Login.</li>
<li>Подготовлен тестовый Email-адрес, который ещё не зарегистрирован в системе.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Name — Имя</td><td>Egor Validation</td></tr>
<tr><td>Email — Электронная почта</td><td><code>egor.invalid-email</code> (некорректный формат)</td></tr>
<tr><td>Password — Пароль</td><td>Valid test password — Корректный тестовый пароль</td></tr>
</table>

<h2>4. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr><th>Step — Шаг</th><th>Action — Действие</th></tr>
<tr><td>1</td><td>Открыть сайт Automation Exercise.</td></tr>
<tr><td>2</td><td>Нажать кнопку Signup / Login.</td></tr>
<tr><td>3</td><td>Ввести имя в форму New User Signup.</td></tr>
<tr><td>4</td><td>Ввести Email-адрес с некорректным форматом: <code>egor.invalid-email</code>.</td></tr>
<tr><td>5</td><td>Нажать кнопку Signup.</td></tr>
<tr><td>6</td><td>Проверить реакцию валидации приложения.</td></tr>
</table>

<h2>5. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Приложение отклоняет Email-адрес, не соответствующий допустимому формату.</li>
<li>Переход к следующему этапу регистрации не выполняется.</li>
<li>Отображается понятное сообщение о некорректном формате Email-адреса.</li>
<li>Пользователь остаётся на форме регистрации до исправления введённых данных.</li>
</ol>

<h2>6. Actual Result — Фактический результат</h2>

<p><strong>Hypothetical Result — Предполагаемый результат (не подтверждён тестированием)</strong></p>

<ol>
<li>Приложение принимает Email-адрес с некорректным форматом.</li>
<li>Регистрация переходит к следующему этапу без отображения соответствующего сообщения об ошибке.</li>
<li>Проверка формата Email-адреса предположительно работает некорректно.</li>
</ol>

<h2>7. Severity & Priority — Серьёзность и приоритет</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Description — Описание</th></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка).</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка).</td></tr>
<tr><td>Justification — Обоснование</td><td>Некорректные Email-адреса могут привести к проблемам идентификации пользователей и невозможности получения уведомлений или восстановления доступа к учётной записи.</td></tr>
</table>

<h2>8. Reproducibility — Воспроизводимость</h2>

<p>Не проверена.</p>

<p>Для определения воспроизводимости необходимо повторить проверку с использованием различных вариантов некорректных Email-адресов.</p>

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

<p>После воспроизведения проблемы необходимо приложить скриншот, на котором видны введённый некорректный Email-адрес и фактическая реакция приложения.</p>

<h2>11. Test Execution — Результат проверки</h2>

<div align="center">

<img src="https://img.shields.io/badge/BUG%20STATUS-UNVERIFIED-lightgrey">

<h3>UNVERIFIED — НЕ ПОДТВЕРЖДЕНО</h3>

<p>Пример Bug Report. Дефект не подтверждён фактическим тестированием приложения.</p>

</div>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Registration | Input Validation | Bug Reports</p>

</div>
