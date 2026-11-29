<div align="center">

<h1>🐞 BUG REPORTS</h1>
<h2>SPORTS DIRECT MOBILE APP TESTING</h2>
<p><strong>Документация ошибок мобильного приложения Sports Direct</strong></p>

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

<h2>🎯 2. Project Overview — Обзор проекта</h2>

This section contains bug reports prepared as part of the Sports Direct Mobile App Testing project.

В данном разделе представлены отчёты об ошибках, подготовленные в рамках проекта по тестированию мобильного приложения Sports Direct.

The reports cover three application modules:

Отчёты охватывают три модуля приложения:

- Registration — Регистрация.
- Shopping Cart — Корзина покупок.
- Checkout — Оформление заказа.

Each report describes a potential software defect, its expected behavior, reproduction conditions, and supporting evidence.

Каждый отчёт описывает потенциальный программный дефект, ожидаемое поведение приложения, условия воспроизведения и подтверждающие материалы.

---

<h2>🎯 3. Purpose — Назначение</h2>

The purpose of this section is to demonstrate the ability to:

Цель данного раздела — продемонстрировать умение:

1. Identify potential software defects — Выявлять потенциальные программные дефекты.
2. Describe actual and expected results — Описывать фактический и ожидаемый результаты.
3. Define reproduction steps — Определять шаги воспроизведения.
4. Classify defects by severity and priority — Классифицировать дефекты по серьёзности и приоритету.
5. Attach supporting evidence — Прикладывать подтверждающие материалы.
6. Prepare structured bug reports — Составлять структурированные отчёты об ошибках.

---

<h2>📊 4. Bug Reports Summary — Сводная информация об ошибках</h2>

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
<td>
Invalid Email Registration<br>
Некорректная валидация email при регистрации
</td>
<td>Registration</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
</tr>
<tr>
<td><strong>BR-002</strong></td>
<td>
Cart Quantity Not Updated<br>
Количество товара не обновляется в корзине
</td>
<td>Shopping Cart</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
</tr>
<tr>
<td><strong>BR-003</strong></td>
<td>
Delivery Method Not Saved<br>
Способ доставки не сохраняется
</td>
<td>Checkout</td>
<td><img src="https://img.shields.io/badge/MAJOR-orange"></td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
</tr>
</table>

---

<h2>🐞 5. Detailed Bug Reports — Подробные отчёты об ошибках</h2>

<h3>5.1 BR-001 — Invalid Email Registration</h3>

<p><strong>Некорректная валидация email при регистрации</strong></p>

<table>
<tr>
<th align="left">Parameter — Параметр</th>
<th align="left">Description — Описание</th>
</tr>
<tr>
<td>Bug ID — Идентификатор</td>
<td>BR-001</td>
</tr>
<tr>
<td>Module — Модуль</td>
<td>Registration — Регистрация</td>
</tr>
<tr>
<td>Description — Описание</td>
<td>Potential acceptance of an incorrectly formatted email address during registration.<br>Возможное принятие адреса электронной почты с некорректным форматом при регистрации.</td>
</tr>
<tr>
<td>Expected Result — Ожидаемый результат</td>
<td>The application validates the email format and displays an appropriate error message.<br>Приложение проверяет формат email и отображает соответствующее сообщение об ошибке.</td>
</tr>
<tr>
<td>Test Data — Тестовые данные</td>
<td><code>testemail.com</code></td>
</tr>
</table>

**Bug Report File — Файл отчёта:**

[BR-001_Invalid_Email_Registration.html](./BR-001_Invalid_Email_Registration.html)

<hr>

<h3>5.2 BR-002 — Cart Quantity Not Updated</h3>

<p><strong>Количество товара не обновляется в корзине</strong></p>

<table>
<tr>
<th align="left">Parameter — Параметр</th>
<th align="left">Description — Описание</th>
</tr>
<tr>
<td>Bug ID — Идентификатор</td>
<td>BR-002</td>
</tr>
<tr>
<td>Module — Модуль</td>
<td>Shopping Cart — Корзина покупок</td>
</tr>
<tr>
<td>Description — Описание</td>
<td>Potential failure to update the displayed product quantity after the user changes its value.<br>Возможная ошибка обновления отображаемого количества товара после изменения его значения пользователем.</td>
</tr>
<tr>
<td>Expected Result — Ожидаемый результат</td>
<td>The cart displays the updated quantity and recalculates the total price.<br>Корзина отображает обновлённое количество товара и пересчитывает итоговую стоимость.</td>
</tr>
<tr>
<td>Test Data — Тестовые данные</td>
<td>Initial Quantity — Исходное количество: 1<br>New Quantity — Новое количество: 2</td>
</tr>
</table>

**Bug Report File — Файл отчёта:**

[BR-002_Cart_Quantity_Not_Updated.html](./BR-002_Cart_Quantity_Not_Updated.html)

<hr>

<h3>5.3 BR-003 — Delivery Method Not Saved</h3>

<p><strong>Выбранный способ доставки не сохраняется</strong></p>

<table>
<tr>
<th align="left">Parameter — Параметр</th>
<th align="left">Description — Описание</th>
</tr>
<tr>
<td>Bug ID — Идентификатор</td>
<td>BR-003</td>
</tr>
<tr>
<td>Module — Модуль</td>
<td>Checkout — Оформление заказа</td>
</tr>
<tr>
<td>Description — Описание</td>
<td>Potential failure to retain the selected delivery method when proceeding to the next checkout step.<br>Возможная ошибка сохранения выбранного способа доставки при переходе к следующему этапу оформления заказа.</td>
</tr>
<tr>
<td>Expected Result — Ожидаемый результат</td>
<td>The application retains the selected delivery method throughout the checkout process.<br>Приложение сохраняет выбранный способ доставки на протяжении всего процесса оформления заказа.</td>
</tr>
<tr>
<td>Test Data — Тестовые данные</td>
<td>Any available delivery method — Любой доступный способ доставки.</td>
</tr>
</table>

**Bug Report File — Файл отчёта:**

[BR-003_Delivery_Method_Not_Saved.html](./BR-003_Delivery_Method_Not_Saved.html)

---

<h2>📸 6. Evidence — Доказательства</h2>

Evidence — Доказательства представляют собой материалы, подтверждающие наличие и проявление дефекта.

В рамках каждого Bug Report предусмотрено место для прикрепления скриншотов, демонстрирующих поведение приложения.

<table>
<tr>
<th>Bug ID</th>
<th>Required Evidence — Необходимые доказательства</th>
<th>Current Status — Текущий статус</th>
</tr>
<tr>
<td>BR-001</td>
<td>Registration form with invalid email — Форма регистрации с некорректным email</td>
<td><img src="https://img.shields.io/badge/NOT%20AVAILABLE-gray"></td>
</tr>
<tr>
<td>BR-002</td>
<td>Cart before and after quantity change — Корзина до и после изменения количества</td>
<td><img src="https://img.shields.io/badge/NOT%20AVAILABLE-gray"></td>
</tr>
<tr>
<td>BR-003</td>
<td>Delivery method selection and next checkout step — Выбор доставки и следующий этап оформления</td>
<td><img src="https://img.shields.io/badge/NOT%20AVAILABLE-gray"></td>
</tr>
</table>

**Evidence Requirements — Требования к доказательствам:**

- Screenshot — Скриншот должен отображать проблемное поведение.
- Description — Описание должно пояснять, что именно демонстрирует изображение.
- Expected vs Actual — При необходимости следует показать различие между ожидаемым и фактическим результатами.
- Privacy — Скриншоты не должны содержать личные данные, платёжную информацию или другие конфиденциальные сведения.

---

<h2>⚖️ 7. Severity Classification — Классификация серьёзности</h2>

Severity — Серьёзность определяет степень влияния дефекта на работу приложения.

В рамках данного проекта используется следующая классификация:

<table>
<tr>
<th>Severity — Серьёзность</th>
<th>Description — Описание</th>
</tr>
<tr>
<td><strong>Blocker</strong></td>
<td>Полностью блокирует дальнейшее тестирование или использование приложения.</td>
</tr>
<tr>
<td><strong>Critical</strong></td>
<td>Критически нарушает основную функциональность приложения.</td>
</tr>
<tr>
<td><strong>Major</strong></td>
<td>Существенно нарушает работу отдельной функции приложения.</td>
</tr>
<tr>
<td><strong>Minor</strong></td>
<td>Незначительно влияет на функциональность, существует обходной путь.</td>
</tr>
<tr>
<td><strong>Trivial</strong></td>
<td>Незначительная визуальная или текстовая ошибка.</td>
</tr>
</table>

---

<h2>🚦 8. Priority Classification — Классификация приоритета</h2>

Priority — Приоритет определяет срочность исправления дефекта.

<table>
<tr>
<th>Priority — Приоритет</th>
<th>Description — Описание</th>
</tr>
<tr>
<td><strong>High</strong></td>
<td>Требует исправления в первую очередь.</td>
</tr>
<tr>
<td><strong>Medium</strong></td>
<td>Требует исправления в рамках планового цикла разработки.</td>
</tr>
<tr>
<td><strong>Low</strong></td>
<td>Может быть исправлен в последующих версиях приложения.</td>
</tr>
</table>

---

<h2>📝 9. Bug Report Structure — Структура отчёта об ошибке</h2>

Каждый Bug Report в проекте содержит следующие основные поля:

<table>
<tr>
<th>Field — Поле</th>
<th>Description — Описание</th>
</tr>
<tr><td>Bug ID</td><td>Уникальный идентификатор ошибки.</td></tr>
<tr><td>Title</td><td>Краткое и понятное название дефекта.</td></tr>
<tr><td>Environment</td><td>Условия тестирования: устройство, ОС и версия приложения.</td></tr>
<tr><td>Preconditions</td><td>Условия, необходимые перед воспроизведением.</td></tr>
<tr><td>Test Data</td><td>Данные, используемые при проверке.</td></tr>
<tr><td>Steps to Reproduce</td><td>Последовательность действий для воспроизведения.</td></tr>
<tr><td>Actual Result</td><td>Фактическое поведение приложения.</td></tr>
<tr><td>Expected Result</td><td>Ожидаемое поведение приложения.</td></tr>
<tr><td>Severity</td><td>Степень влияния дефекта.</td></tr>
<tr><td>Priority</td><td>Срочность исправления дефекта.</td></tr>
<tr><td>Reproducibility</td><td>Частота воспроизведения дефекта.</td></tr>
<tr><td>Evidence</td><td>Скриншоты и другие подтверждающие материалы.</td></tr>
</table>

---

<h2>⚠️ 10. Documentation Notes — Примечания к документации</h2>

1. All three reports are hypothetical examples prepared for educational and portfolio purposes.

   Все три отчёта являются гипотетическими примерами, подготовленными для обучения и QA-портфолио.

2. The described defects have not been confirmed during actual application testing.

   Описанные дефекты не были подтверждены в ходе фактического тестирования приложения.

3. Evidence screenshots are not currently available.

   Скриншоты с доказательствами на данный момент отсутствуют.

4. Actual test environment details must be added after performing real testing.

   Фактические сведения о тестовом окружении необходимо добавить после проведения реального тестирования.

5. Hypothetical scenarios must not be presented as confirmed application defects.

   Гипотетические сценарии нельзя представлять как подтверждённые дефекты приложения.

---

<h2>📦 11. Project Deliverables — Результаты работы</h2>

<table>
<tr>
<th>File Name — Название файла</th>
<th>Description — Описание</th>
</tr>
<tr>
<td><code>README.html</code></td>
<td>Основная документация раздела Bug Reports.</td>
</tr>
<tr>
<td><code>BR-001_Invalid_Email_Registration.html</code></td>
<td>Отчёт о потенциальной ошибке валидации email.</td>
</tr>
<tr>
<td><code>BR-002_Cart_Quantity_Not_Updated.html</code></td>
<td>Отчёт о потенциальной ошибке обновления количества товара.</td>
</tr>
<tr>
<td><code>BR-003_Delivery_Method_Not_Saved.html</code></td>
<td>Отчёт о потенциальной ошибке сохранения способа доставки.</td>
</tr>
</table>

---

<h2>🏁 12. Conclusion — Заключение</h2>

The Bug Reports section demonstrates the structure and documentation approach used to describe software defects during mobile application testing.

Раздел Bug Reports демонстрирует структуру и подход к документированию программных дефектов при тестировании мобильных приложений.

The prepared reports cover Registration, Shopping Cart, and Checkout modules.

Подготовленные отчёты охватывают модули регистрации, корзины покупок и оформления заказа.

The examples will serve as a basis for documenting real defects if they are identified during further testing.

Данные примеры могут служить основой для документирования реальных дефектов, если они будут обнаружены в ходе дальнейшего тестирования.

---

<div align="center">

<h3>🏁 SPORTS DIRECT MOBILE APP TESTING</h3>

<p><strong>BUG REPORTS DOCUMENTATION</strong></p>
<p>QA Portfolio Project — Проект QA-портфолио</p>

<img src="https://img.shields.io/badge/QA-PORTFOLIO-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/DOCUMENTATION-HTML-orange?style=for-the-badge">

</div>
