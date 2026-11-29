<div align="center">

<h1>🐞 BUG REPORT BR-002</h1>
<h2>CART QUANTITY NOT UPDATED</h2>
<p><strong>Количество товара не обновляется в корзине</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/MODULE-SHOPPING%20CART-purple?style=for-the-badge">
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
<td>BR-002</td>
</tr>
<tr>
<td>Title — Название</td>
<td>Cart Quantity Not Updated — Количество товара не обновляется в корзине</td>
</tr>
<tr>
<td>Project — Проект</td>
<td>Sports Direct Mobile App Testing</td>
</tr>
<tr>
<td>Module — Модуль</td>
<td>Shopping Cart — Корзина покупок</td>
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

The shopping cart may fail to update the displayed product quantity after the user changes its value.

Корзина покупок может не обновлять отображаемое количество товара после изменения его значения пользователем.

As a result, the displayed quantity and total price may not correspond to the user's selected quantity.

В результате отображаемое количество товара и итоговая стоимость могут не соответствовать выбранному пользователем количеству.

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

4. The shopping cart displays the added product.

   В корзине отображается добавленный товар.

---

<h2>🧪 5. Test Data — Тестовые данные</h2>

<table>
<tr>
<th>Parameter — Параметр</th>
<th>Value — Значение</th>
</tr>
<tr>
<td>Product — Товар</td>
<td>Any available product — Любой доступный товар</td>
</tr>
<tr>
<td>Initial Quantity — Исходное количество</td>
<td>1</td>
</tr>
<tr>
<td>New Quantity — Новое количество</td>
<td>2</td>
</tr>
<tr>
<td>Expected Action — Ожидаемое действие</td>
<td>Update product quantity — Изменить количество товара</td>
</tr>
</table>

<text color="secondary" size="xs">Примечание: конкретный товар и его стоимость не фиксируются, поскольку они зависят от фактического каталога приложения.</text>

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
<td>Navigate to the product catalog.<br>Перейти в каталог товаров.</td>
<td>The product catalog is displayed.<br>Отображается каталог товаров.</td>
</tr>
<tr>
<td>3</td>
<td>Select an available product.<br>Выбрать доступный товар.</td>
<td>The product details page is displayed.<br>Отображается страница товара.</td>
</tr>
<tr>
<td>4</td>
<td>Add the product to the shopping cart.<br>Добавить товар в корзину.</td>
<td>The product is added to the cart.<br>Товар добавлен в корзину.</td>
</tr>
<tr>
<td>5</td>
<td>Open the shopping cart.<br>Открыть корзину.</td>
<td>The product is displayed with quantity 1.<br>Товар отображается с количеством 1.</td>
</tr>
<tr>
<td>6</td>
<td>Change the product quantity from 1 to 2.<br>Изменить количество товара с 1 на 2.</td>
<td>The displayed quantity changes to 2.<br>Отображаемое количество изменяется на 2.</td>
</tr>
<tr>
<td>7</td>
<td>Check the displayed product quantity and total price.<br>Проверить отображаемое количество товара и итоговую стоимость.</td>
<td>The quantity and total price correspond to the selected value.<br>Количество и итоговая стоимость соответствуют выбранному значению.</td>
</tr>
</table>

---

<h2>❌ 7. Actual Result — Фактический результат</h2>

In this hypothetical scenario, after changing the product quantity from 1 to 2, the shopping cart continues displaying the previous quantity.

В данном гипотетическом сценарии после изменения количества товара с 1 на 2 корзина продолжает отображать предыдущее количество.

The total price may also remain unchanged.

Итоговая стоимость также может оставаться без изменений.

<badge color="warning">Hypothetical — Гипотетический результат</badge>

---

<h2>✅ 8. Expected Result — Ожидаемый результат</h2>

The shopping cart should correctly update the product quantity after the user changes its value.

Корзина должна корректно обновлять количество товара после изменения его значения пользователем.

The application should:

Приложение должно:

- Display the newly selected quantity — Отображать новое выбранное количество.
- Recalculate the total product price — Пересчитывать итоговую стоимость товара.
- Update the cart total — Обновлять общую стоимость корзины.
- Preserve the updated quantity when navigating within the cart — Сохранять обновлённое количество при переходах внутри корзины.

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
<td>Ошибка может привести к неправильному отображению количества товара и стоимости заказа.</td>
</tr>
<tr>
<td>Priority — Приоритет</td>
<td><img src="https://img.shields.io/badge/HIGH-red"></td>
<td>Корзина является важной частью процесса покупки.</td>
</tr>
</table>

---

<h2>🔁 10. Reproducibility — Воспроизводимость</h2>

To Be Confirmed — Требует проверки на установленной версии приложения.

---

<h2>📸 11. Evidence — Доказательства</h2>

Для подтверждения данного дефекта необходимы скриншоты корзины до и после изменения количества товара.

<table>
<tr>
<th>Evidence ID</th>
<th>Description — Описание</th>
<th>Attachment — Вложение</th>
</tr>
<tr>
<td>EV-001</td>
<td>Shopping cart before quantity change — Корзина до изменения количества</td>
<td>Not Available — Отсутствует</td>
</tr>
<tr>
<td>EV-002</td>
<td>Shopping cart after quantity change — Корзина после изменения количества</td>
<td>Not Available — Отсутствует</td>
</tr>
<tr>
<td>EV-003</td>
<td>Displayed total price after quantity change — Итоговая стоимость после изменения количества</td>
<td>Not Available — Отсутствует</td>
</tr>
</table>

---

<h2>📝 12. Additional Notes — Дополнительные примечания</h2>

1. This report describes a hypothetical defect.

   Данный отчёт описывает гипотетический дефект.

2. The issue has not been confirmed during actual application testing.

   Ошибка не подтверждена в ходе фактического тестирования приложения.

3. The actual product, price, and screenshots must be recorded during real testing.

   Фактический товар, стоимость и скриншоты необходимо зафиксировать во время реального тестирования.

4. No real purchase is required to investigate this scenario.

   Для проверки данного сценария не требуется совершать реальную покупку.

---

<div align="center">

<h3>🐞 BR-002 — CART QUANTITY NOT UPDATED</h3>
<p>Sports Direct Mobile App Testing</p>
<p><strong>QA Portfolio Project</strong></p>

<img src="https://img.shields.io/badge/BUG%20REPORT-002-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/FORMAT-HTML-orange?style=for-the-badge">

</div>
