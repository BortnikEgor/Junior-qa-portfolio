<div align="center">

<h1>🐞 BUG REPORT BR-003</h1>
<h2>DELIVERY METHOD NOT SAVED</h2>
<p><strong>Выбранный способ доставки не сохраняется</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/MODULE-CHECKOUT-purple?style=for-the-badge">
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
<td>BR-003</td>
</tr>
<tr>
<td>Title — Название</td>
<td>Delivery Method Not Saved — Выбранный способ доставки не сохраняется</td>
</tr>
<tr>
<td>Project — Проект</td>
<td>Sports Direct Mobile App Testing</td>
</tr>
<tr>
<td>Module — Модуль</td>
<td>Checkout — Оформление заказа</td>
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

The application may fail to retain the selected delivery method when the user proceeds to the next checkout step.

Приложение может не сохранять выбранный способ доставки при переходе пользователя к следующему этапу оформления заказа.

As a result, the previously selected delivery method may disappear or become unselected.

В результате ранее выбранный способ доставки может исчезнуть или перестать быть выбранным.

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

1. The Sports Direct application is installed and launched.

   Приложение Sports Direct установлено и запущено.

2. The user has access to the shopping cart.

   Пользователь имеет доступ к корзине покупок.

3. At least one available product has been added to the cart.

   В корзину добавлен как минимум один доступный товар.

4. The user has entered the checkout process.

   Пользователь перешёл к процессу оформления заказа.

5. Available delivery methods are displayed.

   Отображаются доступные способы доставки.

---

<h2>🧪 5. Test Data — Тестовые данные</h2>

<table>
<tr>
<th>Parameter — Параметр</th>
<th>Value — Значение</th>
</tr>
<tr>
<td>Shopping Cart — Корзина</td>
<td>Contains at least one product — Содержит минимум один товар</td>
</tr>
<tr>
<td>Delivery Method — Способ доставки</td>
<td>Any available delivery method — Любой доступный способ доставки</td>
</tr>
<tr>
<td>Checkout Step — Этап оформления</td>
<td>Delivery selection — Выбор доставки</td>
</tr>
</table>

<text color="secondary" size="xs">Примечание: конкретный способ доставки зависит от доступных вариантов для выбранного региона и тестовых условий.</text>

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
<td>Add an available product to the shopping cart.<br>Добавить доступный товар в корзину.</td>
<td>The product is added successfully.<br>Товар успешно добавлен.</td>
</tr>
<tr>
<td>3</td>
<td>Open the shopping cart.<br>Открыть корзину.</td>
<td>The selected product is displayed.<br>Отображается выбранный товар.</td>
</tr>
<tr>
<td>4</td>
<td>Start the checkout process.<br>Начать оформление заказа.</td>
<td>The checkout process starts.<br>Процесс оформления заказа начинается.</td>
</tr>
<tr>
<td>5</td>
<td>Navigate to the delivery method selection step.<br>Перейти к выбору способа доставки.</td>
<td>Available delivery methods are displayed.<br>Отображаются доступные способы доставки.</td>
</tr>
<tr>
<td>6</td>
<td>Select an available delivery method.<br>Выбрать доступный способ доставки.</td>
<td>The selected delivery method is marked as selected.<br>Выбранный способ доставки отмечен как выбранный.</td>
</tr>
<tr>
<td>7</td>
<td>Proceed to the next checkout step.<br>Перейти к следующему этапу оформления заказа.</td>
<td>The selected delivery method is retained.<br>Выбранный способ доставки сохраняется.</td>
</tr>
</table>

---

<h2>❌ 7. Actual Result — Фактический результат</h2>

In this hypothetical scenario, after proceeding to the next checkout step, the previously selected delivery method is no longer selected or displayed.

В данном гипотетическом сценарии после перехода к следующему этапу оформления заказа ранее выбранный способ доставки больше не отмечен или не отображается.

The user may need to select the delivery method again.

Пользователю может потребоваться повторно выбрать способ доставки.

<badge color="warning">Hypothetical — Гипотетический результат</badge>

---

<h2>✅ 8. Expected Result — Ожидаемый результат</h2>

The application should retain the selected delivery method throughout the checkout process.

Приложение должно сохранять выбранный способ доставки на протяжении всего процесса оформления заказа.

The application should:

Приложение должно:

- Save the selected delivery method — Сохранять выбранный способ доставки.
- Display the selected option on the next checkout step — Отображать выбранный вариант на следующем этапе оформления.
- Preserve the selection when navigating between checkout steps — Сохранять выбор при переходах между этапами оформления.
- Prevent accidental loss of the selected delivery option — Предотвращать случайную потерю выбранного способа доставки.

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
<td>Потеря выбранного способа доставки может нарушить процесс оформления заказа.</td>
</tr>
<tr>
<td>Priority — Приоритет</td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
<td>Корректный выбор доставки важен для завершения оформления заказа.</td>
</tr>
</table>

---

<h2>🔁 10. Reproducibility — Воспроизводимость</h2>

To Be Confirmed — Требует проверки на установленной версии приложения.

---

<h2>📸 11. Evidence — Доказательства</h2>

Для подтверждения данного дефекта необходимы скриншоты выбранного способа доставки и следующего этапа оформления заказа.

<table>
<tr>
<th>Evidence ID</th>
<th>Description — Описание</th>
<th>Attachment — Вложение</th>
</tr>
<tr>
<td>EV-001</td>
<td>Available delivery methods — Доступные способы доставки</td>
<td>Not Available — Отсутствует</td>
</tr>
<tr>
<td>EV-002</td>
<td>Selected delivery method — Выбранный способ доставки</td>
<td>Not Available — Отсутствует</td>
</tr>
<tr>
<td>EV-003</td>
<td>Next checkout step after delivery selection — Следующий этап после выбора доставки</td>
<td>Not Available — Отсутствует</td>
</tr>
</table>

---

<h2>📝 12. Additional Notes — Дополнительные примечания</h2>

1. This report describes a hypothetical defect.

   Данный отчёт описывает гипотетический дефект.

2. The issue has not been confirmed during actual application testing.

   Ошибка не подтверждена в ходе фактического тестирования приложения.

3. The availability of delivery methods may depend on the user's region and order conditions.

   Доступность способов доставки может зависеть от региона пользователя и условий заказа.

4. Actual screenshots and environment details must be added after verification.

   Реальные скриншоты и сведения об окружении необходимо добавить после проверки.

5. No real order or payment is required to investigate this scenario.

   Для проверки данного сценария не требуется оформлять реальный заказ или проводить оплату.

---

<div align="center">

<h3>🐞 BR-003 — DELIVERY METHOD NOT SAVED</h3>
<p>Sports Direct Mobile App Testing</p>
<p><strong>QA Portfolio Project</strong></p>

<img src="https://img.shields.io/badge/BUG%20REPORT-003-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/FORMAT-HTML-orange?style=for-the-badge">

</div>
