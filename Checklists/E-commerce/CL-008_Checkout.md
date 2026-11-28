

<div align="center">

<h1>🧪 CHECKLIST CL-008</h1>
<h2>CHECKOUT CHECKLIST</h2>
<p><strong>Чек-лист проверки процесса оформления заказа</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-E--Commerce-blue">
<img src="https://img.shields.io/badge/Priority-Critical-red">
<img src="https://img.shields.io/badge/Type-Functional-green">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

<p>Manual Testing | Checkout Process | Checklists</p>

</div>

<hr>

<h2>📌 01. Checklist Information — Информация о чек-листе</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Checklist ID — ID чек-листа</b></td><td>CL-008</td></tr>
<tr><td><b>Title — Название</b></td><td>Checkout Checklist — Чек-лист проверки оформления заказа</td></tr>
<tr><td><b>Module — Модуль</b></td><td>E-commerce — Интернет-магазин</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>Critical — Критический</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Functional Testing / Integration Testing — Функциональное тестирование / Интеграционное тестирование</td></tr>
<tr><td><b>Test Level — Уровень тестирования</b></td><td>UI Testing — Тестирование пользовательского интерфейса</td></tr>
<tr><td><b>Checklist Status — Статус чек-листа</b></td><td>Not Executed — Не выполнен</td></tr>
<tr><td><b>Test Application — Тестируемое приложение</b></td><td>Automation Exercise</td></tr>
</table>

<h2>🔐 02. Preconditions — Предусловия</h2>

Приложение Automation Exercise доступно.

В каталоге имеется как минимум один товар, доступный для покупки.

В корзине находится выбранный товар.

Процесс оформления заказа доступен для открытия.

Подготовлены корректные и некорректные тестовые данные для адреса.

Учётная запись пользователя доступна, если процесс оформления заказа требует авторизации.

<h2>📦 03. Test Data — Тестовые данные</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Test Data — Тестовые данные</th></tr>
<tr><td><b>Product — Товар</b></td><td>Blue Top</td></tr>
<tr><td><b>Quantity — Количество</b></td><td>1</td></tr>
<tr><td><b>First Name — Имя</b></td><td>Egor</td></tr>
<tr><td><b>Last Name — Фамилия</b></td><td>Test</td></tr>
<tr><td><b>Address — Адрес</b></td><td>Test Street 10</td></tr>
<tr><td><b>City — Город</b></td><td>Los Angeles</td></tr>
<tr><td><b>Country — Страна</b></td><td>United States</td></tr>
<tr><td><b>ZIP Code — Почтовый индекс</b></td><td>90001</td></tr>
<tr><td><b>Mobile Number — Номер телефона</b></td><td>Valid test number — Корректный тестовый номер</td></tr>
</table>

<h2>💻 04. Test Environment — Тестовое окружение</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Operating System — Операционная система</b></td><td>macOS</td></tr>
<tr><td><b>Browser — Браузер</b></td><td>Google Chrome</td></tr>
<tr><td><b>Application — Приложение</b></td><td>Automation Exercise</td></tr>
<tr><td><b>Environment — Окружение</b></td><td>Public Demo Application — Публичное демонстрационное приложение</td></tr>
<tr><td><b>URL — Адрес приложения</b></td><td>https://automationexercise.com/</td></tr>
</table>

<h2>🔍 05. Checkout Checklist — Чек-лист проверки оформления заказа</h2>

<table>
<tr><th align="center" width="8%">№</th><th align="left">Verification Point — Пункт проверки</th><th align="center" width="20%">Status — Статус</th></tr>
<tr><td align="center">1</td><td>Verify that the checkout process can be opened from the shopping cart.<br>Проверить, что процесс оформления заказа можно открыть из корзины.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">2</td><td>Verify that the checkout page displays the selected products.<br>Проверить, что на странице оформления заказа отображаются выбранные товары.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">3</td><td>Verify that product names, quantities and prices match the cart.<br>Проверить, что названия товаров, их количество и цены соответствуют данным в корзине.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">4</td><td>Verify that the order subtotal and total are calculated correctly.<br>Проверить, что промежуточная сумма и итоговая стоимость заказа рассчитаны правильно.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">5</td><td>Verify the checkout behavior for an authenticated user.<br>Проверить работу оформления заказа для авторизованного пользователя.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">6</td><td>Verify the checkout behavior for a guest user, if guest checkout is supported.<br>Проверить работу оформления заказа для гостевого пользователя, если гостевое оформление поддерживается.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">7</td><td>Verify that delivery or billing address information is displayed correctly.<br>Проверить, что информация об адресе доставки или платёжном адресе отображается корректно.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">8</td><td>Verify that required address fields cannot be submitted empty, where applicable.<br>Проверить, что обязательные поля адреса нельзя отправить пустыми, если это предусмотрено.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">9</td><td>Verify validation of incorrectly formatted address data.<br>Проверить валидацию адресных данных с некорректным форматом.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">10</td><td>Verify that shipping and billing address information is handled correctly.<br>Проверить, что информация об адресе доставки и платёжном адресе обрабатывается корректно.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">11</td><td>Verify that the selected delivery method is displayed correctly, if available.<br>Проверить, что выбранный способ доставки отображается корректно, если такая возможность предусмотрена.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">12</td><td>Verify that users can return to the cart and update products before placing an order.<br>Проверить, что пользователь может вернуться в корзину и изменить товары до оформления заказа.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">13</td><td>Verify that checkout cannot proceed with invalid or incomplete required information.<br>Проверить, что оформление заказа невозможно продолжить при некорректной или неполной обязательной информации.</td><td>Not Executed — Не выполнен</td></tr>
<tr><td align="center">14</td><td>Verify that the checkout summary remains consistent before payment submission.<br>Проверить, что сводная информация о заказе остаётся согласованной перед отправкой платёжных данных.</td><td>Not Executed — Не выполнен</td></tr>
</table>

<h2>📊 06. Expected Result — Ожидаемый результат</h2>

Страница оформления заказа отображает корректную информацию о товарах и адресе.

Названия товаров, количество и цены соответствуют данным в корзине.

Промежуточная сумма и итоговая стоимость заказа рассчитываются правильно.

Обязательные поля проверяются перед продолжением оформления заказа.

Некорректные или неполные адресные данные обрабатываются соответствующим образом.

Информация об адресе доставки и платёжном адресе отображается и обрабатывается корректно.

Пользователь может продолжить оформление заказа только при выполнении обязательных требований.

Сводная информация о заказе остаётся корректной до перехода к оплате.

<h2>🔍 07. Actual Result — Фактический результат</h2>

Not Executed — Проверка не выполнялась.

Фактические результаты отсутствуют, поскольку выполнение чек-листа ещё не проводилось.

<h2>📋 08. Checklist Execution Status — Статус выполнения чек-листа</h2>

<div align="center">

<img src="https://img.shields.io/badge/CHECKLIST_STATUS-NOT_EXECUTED-lightgrey">

<h3>NOT EXECUTED — НЕ ВЫПОЛНЕН</h3>

</div>

<table>
<tr><th align="left" width="55%">Metric — Показатель</th><th align="left">Count — Количество</th></tr>
<tr><td><b>Total Checks — Всего проверок</b></td><td>14</td></tr>
<tr><td><b>Passed — Пройдено</b></td><td>0</td></tr>
<tr><td><b>Failed — Не пройдено</b></td><td>0</td></tr>
<tr><td><b>Blocked — Заблокировано</b></td><td>0</td></tr>
<tr><td><b>Not Executed — Не выполнено</b></td><td>14</td></tr>
</table>

<h2>📎 09. Attachments — Вложения</h2>

Not available — Вложения отсутствуют.

Чек-лист ещё не выполнялся, поэтому скриншоты и другие подтверждающие материалы отсутствуют.

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | E-commerce | Checklists</p>

</div>

