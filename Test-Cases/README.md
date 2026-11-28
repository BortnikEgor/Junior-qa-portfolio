 <div align="center">

<h1>🧪 TEST CASE LIBRARY</h1>
<h2>БИБЛИОТЕКА ТЕСТ-КЕЙСОВ</h2>

<p>Manual Testing | Functional Testing | QA Documentation</p>
<p>Ручное тестирование | Функциональное тестирование | QA-документация</p>

<img src="https://img.shields.io/badge/PROJECT-QA%20PORTFOLIO-blue">
<img src="https://img.shields.io/badge/TEST%20CASES-8-green">
<img src="https://img.shields.io/badge/MODULES-2-orange">
<img src="https://img.shields.io/badge/STATUS-NOT%20EXECUTED-lightgrey">

<p><strong>Junior QA Engineer Portfolio</strong></p>

</div>

<hr>

<h2>📌 About This Section — О разделе</h2>

This section contains a collection of test cases created as part of practical QA training.

В этом разделе собрана коллекция тест-кейсов, созданных в рамках практического обучения тестированию программного обеспечения.

The test cases cover two main application areas:

Тест-кейсы охватывают две основные области приложения:

Account Management — Управление учётной записью: registration, login, logout and account creation confirmation.

E-commerce — Электронная коммерция: product catalog, brand filtering, shopping cart and checkout.

Each test case includes an overview, test environment, preconditions, test data, test steps, expected results, actual results and execution status.

Каждый тест-кейс содержит общую информацию, тестовое окружение, предусловия, тестовые данные, шаги тестирования, ожидаемые результаты, фактические результаты и статус выполнения.

<h2>📊 Test Case Overview — Обзор тест-кейсов</h2>

<table>
<tr>
<th align="center">Category — Категория</th>
<th align="center">Test Cases — Тест-кейсы</th>
<th align="left">Coverage — Покрытие</th>
</tr>
<tr>
<td><b>Account Management — Управление учётной записью</b></td>
<td align="center">4</td>
<td>Registration, Login, Logout, Account Creation Confirmation — Регистрация, вход, выход, подтверждение создания аккаунта</td>
</tr>
<tr>
<td><b>E-commerce — Электронная коммерция</b></td>
<td align="center">4</td>
<td>Product Catalog, Brand Filter, Cart Quantity, Checkout — Каталог товаров, фильтр по брендам, количество товаров в корзине, оформление заказа</td>
</tr>
<tr>
<td><b>Total — Всего</b></td>
<td align="center"><b>8</b></td>
<td><b>Manual Testing — Ручное тестирование</b></td>
</tr>
</table>

<hr>

<h2>👤 01. Account Management — Управление учётной записью</h2>

<img src="https://img.shields.io/badge/MODULE-ACCOUNT%20MANAGEMENT-blue">
<img src="https://img.shields.io/badge/TEST%20CASES-4-green">

Folder — Папка: Account-Management/

Testing user account functionality, including registration, authentication, logout and account creation confirmation.

Тестирование функциональности учётной записи пользователя, включая регистрацию, авторизацию, выход из системы и подтверждение создания аккаунта.

<table>
<tr>
<th align="center" width="12%">ID</th>
<th align="left">Test Case — Тест-кейс</th>
<th align="center" width="20%">Type — Тип</th>
</tr>
<tr>
<td align="center">TC-001</td>
<td><a href="Account-Management/TC-001_Registration_Valid_Data.md">Registration with Valid Data — Регистрация с корректными данными</a></td>
<td align="center">Positive — Позитивный</td>
</tr>
<tr>
<td align="center">TC-002</td>
<td><a href="Account-Management/TC-002_Login_Invalid_Credentials.md">Login with Invalid Credentials — Вход с некорректными учётными данными</a></td>
<td align="center">Negative — Негативный</td>
</tr>
<tr>
<td align="center">TC-003</td>
<td><a href="Account-Management/TC-003_User_Logout.md">User Logout — Выход пользователя из системы</a></td>
<td align="center">Functional — Функциональный</td>
</tr>
<tr>
<td align="center">TC-004</td>
<td><a href="Account-Management/TC-004_Account_Creation_Confirmation.md">Account Creation Confirmation — Подтверждение создания аккаунта</a></td>
<td align="center">Functional — Функциональный</td>
</tr>
</table>

<hr>

<h2>🛒 02. E-commerce — Электронная коммерция</h2>

<img src="https://img.shields.io/badge/MODULE-E--COMMERCE-blue">
<img src="https://img.shields.io/badge/TEST%20CASES-4-green">

Folder — Папка: E-commerce/

Testing online shopping functionality, including product catalog display, brand filtering, shopping cart quantity and checkout information.

Тестирование функциональности интернет-магазина, включая отображение каталога товаров, фильтрацию по брендам, количество товаров в корзине и информацию при оформлении заказа.

<table>
<tr>
<th align="center" width="12%">ID</th>
<th align="left">Test Case — Тест-кейс</th>
<th align="center" width="20%">Type — Тип</th>
</tr>
<tr>
<td align="center">TC-005</td>
<td><a href="E-commerce/TC-005_Product_Catalog.md">Product Catalog Display — Отображение каталога товаров</a></td>
<td align="center">Functional — Функциональный</td>
</tr>
<tr>
<td align="center">TC-006</td>
<td><a href="E-commerce/TC-006_Product_Brand_Filter.md">Product Brand Filter — Фильтрация товаров по брендам</a></td>
<td align="center">Functional — Функциональный</td>
</tr>
<tr>
<td align="center">TC-007</td>
<td><a href="E-commerce/TC-007_Cart_Product_Quantity.md">Update Product Quantity in Cart — Изменение количества товара в корзине</a></td>
<td align="center">Functional — Функциональный</td>
</tr>
<tr>
<td align="center">TC-008</td>
<td><a href="E-commerce/TC-008_Checkout_Address_And_Order_Review.md">Checkout Address and Order Review — Проверка адресов и информации о заказе</a></td>
<td align="center">Integration — Интеграционный</td>
</tr>
</table>

<hr>

<h2>🛠️ Testing Approach — Подход к тестированию</h2>

Functional Testing — Функциональное тестирование

Positive Testing — Позитивное тестирование

Negative Testing — Негативное тестирование

UI Testing — Тестирование пользовательского интерфейса

Integration Testing — Интеграционное тестирование

<h2>📋 Test Case Structure — Структура тест-кейса</h2>

Each test case contains the following sections:

Каждый тест-кейс содержит следующие разделы:

Test Case Overview — Общая информация о тест-кейсе

Test Environment — Тестовое окружение

Preconditions — Предусловия

Test Data — Тестовые данные

Test Steps — Шаги тестирования

Expected Result — Ожидаемый результат

Actual Result — Фактический результат

Test Execution Status — Статус выполнения тест-кейса

Attachments — Вложения

<h2>📌 Execution Status — Статус выполнения</h2>

<div align="center">

<img src="https://img.shields.io/badge/STATUS-NOT%20EXECUTED-lightgrey">

<h3>NOT EXECUTED — НЕ ВЫПОЛНЕНЫ</h3>

</div>

The test cases are documented and prepared for execution. Actual results, execution status and supporting evidence will be updated after testing.

Тест-кейсы задокументированы и подготовлены к выполнению. Фактические результаты, статусы выполнения и подтверждающие материалы будут добавлены после проведения тестирования.

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | Functional Testing | Test Documentation</p>
<p>Ручное тестирование | Функциональное тестирование | Тестовая документация</p>

</div>
