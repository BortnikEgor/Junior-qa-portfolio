<div align="center">

<h1>🐞 BUG REPORT BR-001</h1>
<h2>INVALID EMAIL REGISTRATION</h2>
<p><strong>Некорректная валидация email при регистрации</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/MODULE-REGISTRATION-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/SEVERITY-MAJOR-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-red?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20BUG-yellow?style=for-the-badge">

</div>

---

<h2>📋 1. Bug Information — Информация об ошибке</h2>

<table>
<tr>
<th align="left">Parameter — Параметр</th>
<th align="left">Value — Значение</th>
</tr>
<tr>
<td>Bug ID — Идентификатор ошибки</td>
<td>BR-001</td>
</tr>
<tr>
<td>Title — Название</td>
<td>Invalid Email Registration — Некорректная валидация email при регистрации</td>
</tr>
<tr>
<td>Project — Проект</td>
<td>Sports Direct Mobile App Testing</td>
</tr>
<tr>
<td>Module — Модуль</td>
<td>Registration — Регистрация</td>
</tr>
<tr>
<td>Platform — Платформа</td>
<td>Mobile Application — Мобильное приложение</td>
</tr>
<tr>
<td>Severity — Серьёзность</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
</tr>
<tr>
<td>Priority — Приоритет</td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
</tr>
<tr>
<td>Status — Статус</td>
<td>Hypothetical — Гипотетический сценарий</td>
</tr>
<tr>
<td>Reproducibility — Воспроизводимость</td>
<td>To Be Confirmed — Требует проверки</td>
</tr>
</table>

---

<h2>📝 2. Description — Описание</h2>

The registration form may accept an email address with an invalid format without displaying an appropriate validation message.

Форма регистрации может принимать адрес электронной почты с некорректным форматом без отображения соответствующего сообщения валидации.

This may allow users to proceed with registration using an invalid email address.

Это может позволить пользователям продолжить регистрацию с некорректным адресом электронной почты.

---

<h2>⚙️ 3. Environment — Тестовое окружение</h2>

<table>
<tr>
<th align="left">Parameter — Параметр</th>
<th align="left">Value — Значение</th>
</tr>
<tr>
<td>Application — Приложение</td>
<td>Sports Direct</td>
</tr>
<tr>
<td>Platform — Платформа</td>
<td>Mobile Application — Мобильное приложение</td>
</tr>
<tr>
<td>Device Model — Модель устройства</td>
<td>To Be Confirmed — Требует уточнения</td>
</tr>
<tr>
<td>Operating System — Операционная система</td>
<td>To Be Confirmed — Требует уточнения</td>
</tr>
<tr>
<td>OS Version — Версия ОС</td>
<td>To Be Confirmed — Требует уточнения</td>
</tr>
<tr>
<td>Application Version — Версия приложения</td>
<td>To Be Confirmed — Требует уточнения</td>
</tr>
<tr>
<td>Network — Сеть</td>
<td>To Be Confirmed — Требует уточнения</td>
</tr>
</table>

---

<h2>🔐 4. Preconditions — Предусловия</h2>

1. The Sports Direct application is installed on the mobile device.

   Приложение Sports Direct установлено на мобильном устройстве.

2. The application is launched.

   Приложение запущено.

3. The user navigates to the registration form.

   Пользователь перешёл к форме регистрации.

4. The user is not authenticated.

   Пользователь не авторизован.

---

<h2>🧪 5. Test Data — Тестовые данные</h2>

<table>
<tr>
<th>Field — Поле</th>
<th>Test Data — Тестовые данные</th>
<th>Purpose — Назначение</th>
</tr>
<tr>
<td>Email</td>
<td><code>testemail.com</code></td>
<td>Invalid email format — Некорректный формат email</td>
</tr>
<tr>
<td>Password</td>
<td>Valid test password — Корректный тестовый пароль</td>
<td>Registration validation — Проверка регистрации</td>
</tr>
</table>

<text color="secondary" size="xs">Примечание: остальные обязательные поля формы заполняются тестовыми данными, соответствующими требованиям приложения.</text>

---

<h2>🔄 6. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr>
<th>#</th>
<th>Action — Действие</th>
<th>Expected Behavior — Ожидаемое поведение</th>
</tr>
<tr>
<td>1</td>
<td>Open the Sports Direct application.<br>Открыть приложение Sports Direct.</td>
<td>The application opens successfully.<br>Приложение успешно открывается.</td>
</tr>
<tr>
<td>2</td>
<td>Navigate to the registration form.<br>Перейти к форме регистрации.</td>
<td>The registration form is displayed.<br>Отображается форма регистрации.</td>
</tr>
<tr>
<td>3</td>
<td>Enter <code>testemail.com</code> in the email field.<br>Ввести <code>testemail.com</code> в поле email.</td>
<td>The invalid email format is detected.<br>Некорректный формат email определяется.</td>
</tr>
<tr>
<td>4</td>
<td>Complete the remaining required fields.<br>Заполнить остальные обязательные поля.</td>
<td>All other fields contain valid test data.<br>Остальные поля содержат корректные тестовые данные.</td>
</tr>
<tr>
<td>5</td>
<td>Tap the registration button.<br>Нажать кнопку регистрации.</td>
<td>The application prevents submission and displays a validation message.<br>Приложение блокирует отправку формы и отображает сообщение валидации.</td>
</tr>
</table>

---

<h2>❌ 7. Actual Result — Фактический результат</h2>

In this hypothetical scenario, the registration form accepts the incorrectly formatted email address and does not display the expected validation message.

В данном гипотетическом сценарии форма регистрации принимает адрес электронной почты с некорректным форматом и не отображает ожидаемое сообщение валидации.

<badge color="warning">Hypothetical — Гипотетический результат</badge>

---

<h2>✅ 8. Expected Result — Ожидаемый результат</h2>

The application validates the email address format before submitting the registration form.

Приложение проверяет формат адреса электронной почты перед отправкой формы регистрации.

If the email format is invalid:

Если формат email некорректный:

- Registration must not proceed — Регистрация не должна продолжаться.
- An appropriate validation message must be displayed — Должно отображаться соответствующее сообщение об ошибке.
- The user must be able to correct the email address — Пользователь должен иметь возможность исправить адрес электронной почты.

---

<h2>⚖️ 9. Severity and Priority — Серьёзность и приоритет</h2>

<table>
<tr>
<th>Parameter — Параметр</th>
<th>Classification — Классификация</th>
<th>Reason — Обоснование</th>
</tr>
<tr>
<td>Severity — Серьёзность</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
<td>Некорректная обработка email может нарушить процесс регистрации и последующее использование аккаунта.</td>
</tr>
<tr>
<td>Priority — Приоритет</td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
<td>Проверка регистрации является важной частью пользовательского сценария.</td>
</tr>
</table>

---

<h2>🔁 10. Reproducibility — Воспроизводимость</h2>

To Be Confirmed — Требует проверки на установленной версии приложения.

---

<h2>📸 11. Evidence — Доказательства</h2>

Evidence — Доказательства должны подтверждать фактическое поведение приложения.

В данном гипотетическом сценарии реальные скриншоты отсутствуют.

<table>
<tr>
<th>Evidence ID</th>
<th>Description — Описание</th>
<th>Attachment — Вложение</th>
</tr>
<tr>
<td>EV-001</td>
<td>Registration form with invalid email — Форма регистрации с некорректным email</td>
<td>Not Available — Отсутствует</td>
</tr>
<tr>
<td>EV-002</td>
<td>Validation result after submitting the form — Результат валидации после отправки формы</td>
<td>Not Available — Отсутствует</td>
</tr>
</table>

---

<h2>📝 12. Additional Notes — Дополнительные примечания</h2>

1. This report describes a hypothetical defect.

   Данный отчёт описывает гипотетический дефект.

2. The issue has not been confirmed during actual application testing.

   Ошибка не подтверждена в ходе фактического тестирования приложения.

3. Actual screenshots and environment details must be added after verification.

   Реальные скриншоты и сведения об окружении необходимо добавить после проверки.

---

<div align="center">

<h3>🐞 BR-001 — INVALID EMAIL REGISTRATION</h3>
<p>Sports Direct Mobile App Testing</p>
<p><strong>QA Portfolio Project</strong></p>

<img src="https://img.shields.io/badge/BUG%20REPORT-001-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/FORMAT-HTML-orange?style=for-the-badge">

</div>
