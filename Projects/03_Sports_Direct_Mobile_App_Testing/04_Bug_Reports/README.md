<div align="center">

<h1>🐞 BUG REPORTS</h1>
<h2>SPORTS DIRECT MOBILE APP TESTING</h2>
<p><strong>Документация обнаруженных и гипотетических ошибок мобильного приложения Sports Direct</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/PLATFORM-MOBILE%20APPLICATION-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/DOCUMENT-BUG%20REPORTS-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/TOTAL%20REPORTS-03-green?style=for-the-badge">

</div>

---

<h2>📋 1. Document Information — Информация о документе</h2>

<table>
<tr>
<th align="left">Parameter — Параметр</th>
<th align="left">Value — Значение</th>
</tr>
<tr>
<td>Project Name — Название проекта</td>
<td>Sports Direct Mobile App Testing</td>
</tr>
<tr>
<td>Document Name — Название документа</td>
<td>Bug Reports — Отчёты об ошибках</td>
</tr>
<tr>
<td>Document Type — Тип документа</td>
<td>Defect Documentation — Документирование дефектов</td>
</tr>
<tr>
<td>Application — Приложение</td>
<td>Sports Direct Mobile Application</td>
</tr>
<tr>
<td>Total Bug Reports — Всего отчётов</td>
<td>3</td>
</tr>
<tr>
<td>Document Status — Статус документа</td>
<td>Prepared — Подготовлен</td>
</tr>
</table>

---

<h2>🎯 2. Document Purpose — Назначение документа</h2>

This document contains hypothetical bug reports prepared as part of the Sports Direct Mobile App Testing project.

Данный документ содержит гипотетические отчёты об ошибках, подготовленные в рамках проекта по тестированию мобильного приложения Sports Direct.

The purpose of these reports is to demonstrate the ability to identify, describe, classify, and document software defects using standard QA practices.

Цель отчётов — продемонстрировать умение выявлять, описывать, классифицировать и документировать программные дефекты с использованием стандартных практик QA.

---

<h2>📊 3. Bug Reports Summary — Сводная информация об ошибках</h2>

<table>
<tr>
<th>ID</th>
<th>Bug Title — Название ошибки</th>
<th>Module — Модуль</th>
<th>Severity — Серьёзность</th>
<th>Priority — Приоритет</th>
</tr>
<tr>
<td><strong>BR-001</strong></td>
<td>Invalid Email Registration<br>Некорректная валидация email при регистрации</td>
<td>Registration</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
</tr>
<tr>
<td><strong>BR-002</strong></td>
<td>Cart Quantity Not Updated<br>Количество товара не обновляется в корзине</td>
<td>Shopping Cart</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
</tr>
<tr>
<td><strong>BR-003</strong></td>
<td>Delivery Method Not Saved<br>Способ доставки не сохраняется</td>
<td>Checkout</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
</tr>
</table>

---

<h2>🐞 4. Detailed Bug Reports — Подробные отчёты об ошибках</h2>

<h3>4.1 BR-001 — Invalid Email Registration</h3>

<p><strong>Некорректная валидация email при регистрации</strong></p>

<img src="https://img.shields.io/badge/BUG%20ID-BR--001-blue?style=flat-square">
<img src="https://img.shields.io/badge/MODULE-REGISTRATION-purple?style=flat-square">
<img src="https://img.shields.io/badge/SEVERITY-MAJOR-orange?style=flat-square">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-red?style=flat-square">

<table>
<tr><th align="left">Parameter — Параметр</th><th align="left">Description — Описание</th></tr>
<tr><td>Bug Title — Название ошибки</td><td>Invalid Email Registration — Некорректная валидация email при регистрации</td></tr>
<tr><td>Description — Описание</td><td>The registration form accepts an email address with an invalid format.<br>Форма регистрации принимает адрес электронной почты с некорректным форматом.</td></tr>
<tr><td>Expected Result — Ожидаемый результат</td><td>The application validates the email format and displays an appropriate error message.<br>Приложение проверяет формат email и отображает сообщение об ошибке.</td></tr>
<tr><td>Test Data — Тестовые данные</td><td><code>testemail.com</code></td></tr>
</table>

**Bug Report File — Файл отчёта:**

`BR-001_Invalid_Email_Registration.html`

<hr>

<h3>4.2 BR-002 — Cart Quantity Not Updated</h3>

<p><strong>Количество товара не обновляется в корзине</strong></p>

<img src="https://img.shields.io/badge/BUG%20ID-BR--002-blue?style=flat-square">
<img src="https://img.shields.io/badge/MODULE-SHOPPING%20CART-purple?style=flat-square">
<img src="https://img.shields.io/badge/SEVERITY-MAJOR-orange?style=flat-square">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-red?style=flat-square">

<table>
<tr><th align="left">Parameter — Параметр</th><th align="left">Description — Описание</th></tr>
<tr><td>Bug Title — Название ошибки</td><td>Cart Quantity Not Updated — Количество товара не обновляется в корзине</td></tr>
<tr><td>Description — Описание</td><td>The shopping cart does not update the displayed product quantity after the user changes its value.<br>Корзина не обновляет отображаемое количество товара после изменения его значения пользователем.</td></tr>
<tr><td>Expected Result — Ожидаемый результат</td><td>The shopping cart displays the updated quantity and recalculates the total price.<br>Корзина отображает обновлённое количество товара и пересчитывает итоговую стоимость.</td></tr>
<tr><td>Test Data — Тестовые данные</td><td>Initial Quantity — Исходное количество: 1<br>New Quantity — Новое количество: 2</td></tr>
</table>

**Bug Report File — Файл отчёта:**

`BR-002_Cart_Quantity_Not_Updated.html`

<hr>

<h3>4.3 BR-003 — Delivery Method Not Saved</h3>

<p><strong>Выбранный способ доставки не сохраняется</strong></p>

<img src="https://img.shields.io/badge/BUG%20ID-BR--003-blue?style=flat-square">
<img src="https://img.shields.io/badge/MODULE-CHECKOUT-purple?style=flat-square">
<img src="https://img.shields.io/badge/SEVERITY-MAJOR-orange?style=flat-square">
<img src="https://img.shields.io/badge/PRIORITY-HIGH-red?style=flat-square">

<table>
<tr><th align="left">Parameter — Параметр</th><th align="left">Description — Описание</th></tr>
<tr><td>Bug Title — Название ошибки</td><td>Delivery Method Not Saved — Способ доставки не сохраняется</td></tr>
<tr><td>Description — Описание</td><td>The selected delivery method is not retained when the user proceeds to the next checkout step.<br>Выбранный способ доставки не сохраняется при переходе к следующему этапу оформления заказа.</td></tr>
<tr><td>Expected Result — Ожидаемый результат</td><td>The application retains the selected delivery method throughout the checkout process.<br>Приложение сохраняет выбранный способ доставки на протяжении всего процесса оформления заказа.</td></tr>
<tr><td>Test Data — Тестовые данные</td><td>Any available delivery method — Любой доступный способ доставки.</td></tr>
</table>

**Bug Report File — Файл отчёта:**

`BR-003_Delivery_Method_Not_Saved.html`

---

<h2>📈 5. Bug Reports Distribution — Распределение ошибок</h2>

<table>
<tr>
<th>Module — Модуль</th>
<th>Number of Reports — Количество отчётов</th>
</tr>
<tr><td>Registration — Регистрация</td><td align="center">1</td></tr>
<tr><td>Shopping Cart — Корзина</td><td align="center">1</td></tr>
<tr><td>Checkout — Оформление заказа</td><td align="center">1</td></tr>
<tr><th>Total — Всего</th><th align="center">3</th></tr>
</table>

---

<h2>📝 6. Documentation Standards — Стандарты документирования</h2>

Each bug report includes the following information:

Каждый отчёт об ошибке содержит следующую информацию:

1. Bug ID — Идентификатор ошибки.
2. Bug Title — Название ошибки.
3. Description — Описание ошибки.
4. Environment — Окружение.
5. Preconditions — Предусловия.
6. Test Data — Тестовые данные.
7. Steps to Reproduce — Шаги воспроизведения.
8. Actual Result — Фактический результат.
9. Expected Result — Ожидаемый результат.
10. Severity — Серьёзность.
11. Priority — Приоритет.
12. Reproducibility — Воспроизводимость.

---

<h2>⚠️ 7. Project Notes — Примечания к проекту</h2>

All three reports are hypothetical examples created for educational and portfolio purposes.

Все три отчёта являются гипотетическими примерами, созданными в учебных целях и для QA-портфолио.

They must not be interpreted as actual defects confirmed in the Sports Direct application.

Их не следует воспринимать как реальные дефекты, подтверждённые в приложении Sports Direct.

No real purchases or financial transactions are required for these demonstration scenarios.

Для демонстрации данных сценариев не требуются реальные покупки или финансовые операции.

---

<div align="center">

<h3>🏁 SPORTS DIRECT MOBILE APP TESTING</h3>

<p><strong>BUG REPORTS DOCUMENTATION</strong></p>
<p>QA Portfolio Project — Проект QA-портфолио</p>

<img src="https://img.shields.io/badge/QA-PORTFOLIO-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/DOCUMENTATION-HTML-orange?style=for-the-badge">

</div>
