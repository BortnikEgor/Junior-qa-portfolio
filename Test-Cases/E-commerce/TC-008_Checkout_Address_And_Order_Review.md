<div align="center">

<h1>🧪 TEST CASE TC-008</h1>
<h2>CHECKOUT ADDRESS AND ORDER REVIEW</h2>
<p><strong>Проверка адресов и информации о заказе при оформлении покупки</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-E--Commerce-blue">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Type-Integration-green">
<img src="https://img.shields.io/badge/Status-NOT_EXECUTED-lightgrey">

<p>Integration Testing | Checkout Address and Order Information Verification</p>
<p>Интеграционное тестирование | Проверка адресов и информации о заказе при оформлении покупки</p>

</div>

<hr>

<h2>📌 01. Test Case Overview — Общая информация о тест-кейсе</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Test Case ID — ID тест-кейса</b></td><td>TC-008</td></tr>
<tr><td><b>Title — Название</b></td><td>Checkout Address and Order Review — Проверка адресов и информации о заказе при оформлении покупки</td></tr>
<tr><td><b>Module — Модуль</b></td><td>E-commerce / Checkout — Интернет-магазин / Оформление заказа</td></tr>
<tr><td><b>Priority — Приоритет</b></td><td>High — Высокий</td></tr>
<tr><td><b>Test Type — Тип тестирования</b></td><td>Integration Testing — Интеграционное тестирование</td></tr>
<tr><td><b>Test Level — Уровень тестирования</b></td><td>UI Testing — Тестирование пользовательского интерфейса</td></tr>
<tr><td><b>Test Status — Статус тест-кейса</b></td><td>Not Executed — Не выполнен</td></tr>
<tr><td><b>Test Application — Тестируемое приложение</b></td><td>Automation Exercise</td></tr>
</table>

<h2>💻 02. Test Environment — Тестовое окружение</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Value — Значение</th></tr>
<tr><td><b>Operating System — Операционная система</b></td><td>macOS</td></tr>
<tr><td><b>Browser — Браузер</b></td><td>Google Chrome</td></tr>
<tr><td><b>Application — Приложение</b></td><td>Automation Exercise</td></tr>
<tr><td><b>Environment — Окружение</b></td><td>Public Demo Application — Публичное демонстрационное приложение</td></tr>
<tr><td><b>URL — Адрес приложения</b></td><td>https://automationexercise.com/</td></tr>
</table>

<h2>🔐 03. Preconditions — Предусловия</h2>

Существует зарегистрированная тестовая учётная запись.

Пользователь авторизован в приложении.

В учётной записи указана корректная адресная информация.

В корзину добавлен как минимум один товар.

Страница оформления заказа доступна.

<h2>📦 04. Test Data — Тестовые данные</h2>

<table>
<tr><th align="left" width="35%">Parameter — Параметр</th><th align="left">Test Data — Тестовые данные</th></tr>
<tr><td><b>Account — Учётная запись</b></td><td>Registered test account — Зарегистрированная тестовая учётная запись</td></tr>
<tr><td><b>First Name — Имя</b></td><td>Egor</td></tr>
<tr><td><b>Last Name — Фамилия</b></td><td>Test</td></tr>
<tr><td><b>Address — Адрес</b></td><td>Test Street</td></tr>
<tr><td><b>Country — Страна</b></td><td>Available country — Доступная страна</td></tr>
<tr><td><b>State — Штат</b></td><td>California</td></tr>
<tr><td><b>City — Город</b></td><td>Los Angeles</td></tr>
<tr><td><b>ZIP Code — Почтовый индекс</b></td><td>90001</td></tr>
<tr><td><b>Product — Товар</b></td><td>Selected catalog product — Выбранный товар из каталога</td></tr>
<tr><td><b>Quantity — Количество</b></td><td>1</td></tr>
</table>

<h2>⚙️ 05. Test Steps — Шаги тестирования</h2>

<table>
<tr><th align="center" width="8%">Step — Шаг</th><th align="left">Action — Действие</th><th align="left">Expected Result — Ожидаемый результат</th></tr>
<tr><td align="center">1</td><td>Open the application homepage.<br>Открыть главную страницу приложения.</td><td>The homepage loads successfully.<br>Главная страница успешно загружается.</td></tr>
<tr><td align="center">2</td><td>Log in using valid registered credentials.<br>Войти в систему, используя корректные учётные данные зарегистрированного пользователя.</td><td>The user is authenticated.<br>Пользователь успешно авторизован.</td></tr>
<tr><td align="center">3</td><td>Add a product to the shopping cart.<br>Добавить товар в корзину.</td><td>The selected product is added to the cart.<br>Выбранный товар добавлен в корзину.</td></tr>
<tr><td align="center">4</td><td>Open the shopping cart.<br>Открыть корзину покупок.</td><td>The cart page is displayed with the selected product.<br>Отображается страница корзины с выбранным товаром.</td></tr>
<tr><td align="center">5</td><td>Click Proceed To Checkout.<br>Нажать Proceed To Checkout (Перейти к оформлению заказа).</td><td>The checkout page is opened.<br>Открывается страница оформления заказа.</td></tr>
<tr><td align="center">6</td><td>Review the delivery address.<br>Проверить адрес доставки.</td><td>The delivery address matches the registered account information.<br>Адрес доставки соответствует информации, указанной в учётной записи.</td></tr>
<tr><td align="center">7</td><td>Review the billing address.<br>Проверить платёжный адрес.</td><td>The billing address information is displayed.<br>Отображается информация о платёжном адресе.</td></tr>
<tr><td align="center">8</td><td>Review the order details.<br>Проверить информацию о заказе.</td><td>The selected product and quantity are displayed correctly.<br>Выбранный товар и его количество отображаются корректно.</td></tr>
<tr><td align="center">9</td><td>Check the order total.<br>Проверить общую стоимость заказа.</td><td>The displayed total corresponds to the order items.<br>Отображаемая итоговая стоимость соответствует товарам в заказе.</td></tr>
</table>

<h2>📊 06. Expected Result — Ожидаемый результат</h2>

Страница оформления заказа отображает корректную информацию об адресе доставки и платёжном адресе.

Выбранные товары и их количество отображаются правильно.

Итоговая стоимость заказа соответствует добавленным товарам.

Вся информация о заказе доступна для проверки до перехода к оплате.

<h2>🔍 07. Actual Result — Фактический результат</h2>

Not Executed — Проверка не выполнялась.

Фактический результат отсутствует, поскольку выполнение тест-кейса ещё не проводилось.

<h2>📋 08. Test Execution Status — Статус выполнения тест-кейса</h2>

<div align="center">

<img src="https://img.shields.io/badge/TEST_STATUS-NOT_EXECUTED-lightgrey">

<h3>NOT EXECUTED — НЕ ВЫПОЛНЕН</h3>

</div>

<table>
<tr><th align="left" width="55%">Metric — Показатель</th><th align="left">Count — Количество</th></tr>
<tr><td><b>Total Steps — Всего шагов</b></td><td>9</td></tr>
<tr><td><b>Passed — Пройдено</b></td><td>0</td></tr>
<tr><td><b>Failed — Не пройдено</b></td><td>0</td></tr>
<tr><td><b>Blocked — Заблокировано</b></td><td>0</td></tr>
<tr><td><b>Not Executed — Не выполнено</b></td><td>9</td></tr>
</table>

<h2>📎 09. Attachments — Вложения</h2>

Not available — Вложения отсутствуют.

Тест-кейс ещё не выполнялся, поэтому скриншоты и другие подтверждающие материалы отсутствуют.

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | E-commerce | Test Cases</p>

</div>
