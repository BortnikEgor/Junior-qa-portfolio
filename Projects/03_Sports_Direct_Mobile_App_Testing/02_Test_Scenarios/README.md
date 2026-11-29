<div align="center">

<h1>🧪 TEST SCENARIOS</h1>
<h2>SPORTS DIRECT MOBILE APP TESTING</h2>
<p><strong>Утверждённые тестовые сценарии мобильного приложения Sports Direct</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-TEST%20SCENARIOS-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PLATFORM-MOBILE%20APP-green?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-APPROVED-success?style=for-the-badge">

</div>

---

<h2>📌 01. DOCUMENT INFORMATION — ИНФОРМАЦИЯ О ДОКУМЕНТЕ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Project Name — Название проекта</td><td>Sports Direct Mobile App Testing</td></tr>
<tr><td>Document Name — Название документа</td><td>Test Scenarios — Тестовые сценарии</td></tr>
<tr><td>Application — Приложение</td><td>Sports Direct</td></tr>
<tr><td>Platform — Платформа</td><td>Mobile Application — Мобильное приложение</td></tr>
<tr><td>Testing Type — Тип тестирования</td><td>Manual Testing — Ручное тестирование</td></tr>
<tr><td>Total Scenarios — Всего сценариев</td><td>35</td></tr>
<tr><td>Document Status — Статус документа</td><td>Approved — Утверждён</td></tr>
<tr><td>Tester — Тестировщик</td><td>Егор Бортник</td></tr>
</table>

---

<h2>🎯 02. DOCUMENT PURPOSE — НАЗНАЧЕНИЕ ДОКУМЕНТА</h2>

<p>This document defines the approved test scenarios for the Sports Direct mobile application.</p>

<p>Данный документ определяет утверждённые тестовые сценарии для мобильного приложения Sports Direct.</p>

<p>The scenarios describe the main application functionality and user interactions that will be covered during the testing process.</p>

<p>Сценарии описывают основные функции приложения и действия пользователя, которые будут охвачены в процессе тестирования.</p>

<p>Each scenario serves as a basis for creating detailed test cases.</p>

<p>Каждый сценарий является основой для создания подробных тест-кейсов.</p>

---

<h2>📊 03. TEST SCENARIO SUMMARY — СВОДКА ТЕСТОВЫХ СЦЕНАРИЕВ</h2>

<table>
<tr>
<th>№</th>
<th>Module — Модуль</th>
<th>Scenario IDs — Идентификаторы</th>
<th>Count — Количество</th>
</tr>
<tr><td>01</td><td>Installation & Registration — Установка и регистрация</td><td>TS-001 – TS-005</td><td>5</td></tr>
<tr><td>02</td><td>Login & Account Management — Вход и управление аккаунтом</td><td>TS-006 – TS-009</td><td>4</td></tr>
<tr><td>03</td><td>Homepage & Navigation — Главная страница и навигация</td><td>TS-010 – TS-012</td><td>3</td></tr>
<tr><td>04</td><td>Product Catalog — Каталог товаров</td><td>TS-013 – TS-015</td><td>3</td></tr>
<tr><td>05</td><td>Product Search — Поиск товаров</td><td>TS-016 – TS-018</td><td>3</td></tr>
<tr><td>06</td><td>Product Details — Информация о товаре</td><td>TS-019 – TS-021</td><td>3</td></tr>
<tr><td>07</td><td>Favorites — Избранное</td><td>TS-022 – TS-023</td><td>2</td></tr>
<tr><td>08</td><td>Shopping Cart — Корзина</td><td>TS-024 – TS-026</td><td>3</td></tr>
<tr><td>09</td><td>Checkout — Оформление заказа</td><td>TS-027 – TS-029</td><td>3</td></tr>
<tr><td>10</td><td>Payment — Оплата</td><td>TS-030 – TS-031</td><td>2</td></tr>
<tr><td>11</td><td>Order Management — Управление заказами</td><td>TS-032</td><td>1</td></tr>
<tr><td>12</td><td>Push Notifications — Push-уведомления</td><td>TS-033</td><td>1</td></tr>
<tr><td>13</td><td>Mobile UI & App Behavior — Интерфейс и поведение приложения</td><td>TS-034 – TS-035</td><td>2</td></tr>
<tr><th colspan="3">TOTAL — ВСЕГО</th><th>35</th></tr>
</table>

---

<h2>📱 04. INSTALLATION & REGISTRATION — УСТАНОВКА И РЕГИСТРАЦИЯ</h2>

<p><strong>Module ID: MOD-01</strong></p>
<p><strong>Objective — Цель:</strong> Verify application installation, launch, and user registration functionality.</p>
<p>Проверить установку, запуск приложения и функциональность регистрации пользователя.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-001</td><td>Verify application installation — Проверка установки приложения</td><td>The application is installed successfully — Приложение успешно устанавливается</td></tr>
<tr><td>TS-002</td><td>Verify application launch — Проверка запуска приложения</td><td>The application launches without errors — Приложение запускается без ошибок</td></tr>
<tr><td>TS-003</td><td>Verify registration page accessibility — Проверка доступности регистрации</td><td>The registration interface opens successfully — Интерфейс регистрации успешно открывается</td></tr>
<tr><td>TS-004</td><td>Verify user registration with valid data — Проверка регистрации с корректными данными</td><td>A new user account is created successfully — Новый аккаунт успешно создаётся</td></tr>
<tr><td>TS-005</td><td>Verify registration form validation — Проверка валидации формы регистрации</td><td>Invalid or missing data is handled correctly — Некорректные или отсутствующие данные обрабатываются правильно</td></tr>
</table>

---

<h2>🔐 05. LOGIN & ACCOUNT MANAGEMENT — ВХОД И УПРАВЛЕНИЕ АККАУНТОМ</h2>

<p><strong>Module ID: MOD-02</strong></p>
<p><strong>Objective — Цель:</strong> Verify authentication and account management functionality.</p>
<p>Проверить авторизацию и функциональность управления аккаунтом.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-006</td><td>Verify login with valid credentials — Проверка входа с корректными данными</td><td>The user successfully logs into the account — Пользователь успешно входит в аккаунт</td></tr>
<tr><td>TS-007</td><td>Verify login with invalid credentials — Проверка входа с некорректными данными</td><td>Authentication is rejected and an appropriate message is displayed — Авторизация отклоняется и отображается соответствующее сообщение</td></tr>
<tr><td>TS-008</td><td>Verify user logout — Проверка выхода из аккаунта</td><td>The user is successfully logged out — Пользователь успешно выходит из аккаунта</td></tr>
<tr><td>TS-009</td><td>Verify password recovery functionality — Проверка восстановления пароля</td><td>The password recovery process works as expected — Процесс восстановления пароля работает корректно</td></tr>
</table>

---

<h2>🏠 06. HOMEPAGE & NAVIGATION — ГЛАВНАЯ СТРАНИЦА И НАВИГАЦИЯ</h2>

<p><strong>Module ID: MOD-03</strong></p>
<p><strong>Objective — Цель:</strong> Verify homepage content and navigation between application sections.</p>
<p>Проверить содержимое главной страницы и навигацию между разделами приложения.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-010</td><td>Verify homepage content display — Проверка отображения главной страницы</td><td>Homepage elements are displayed correctly — Элементы главной страницы отображаются корректно</td></tr>
<tr><td>TS-011</td><td>Verify main navigation menu — Проверка основного меню навигации</td><td>The navigation menu opens and displays available sections — Меню навигации открывается и отображает доступные разделы</td></tr>
<tr><td>TS-012</td><td>Verify navigation between application sections — Проверка переходов между разделами приложения</td><td>Users can navigate between application sections — Пользователь может переходить между разделами приложения</td></tr>
</table>

---

<h2>🛍️ 07. PRODUCT CATALOG — КАТАЛОГ ТОВАРОВ</h2>

<p><strong>Module ID: MOD-04</strong></p>
<p><strong>Objective — Цель:</strong> Verify product catalog display and catalog operations.</p>
<p>Проверить отображение каталога товаров и основные операции с каталогом.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-013</td><td>Verify product catalog display — Проверка отображения каталога товаров</td><td>Available products are displayed correctly — Доступные товары отображаются корректно</td></tr>
<tr><td>TS-014</td><td>Verify product category navigation — Проверка перехода по категориям товаров</td><td>The selected product category opens correctly — Выбранная категория товаров открывается корректно</td></tr>
<tr><td>TS-015</td><td>Verify product filtering and sorting — Проверка фильтрации и сортировки товаров</td><td>Products are displayed according to the selected criteria — Товары отображаются в соответствии с выбранными критериями</td></tr>
</table>

---

<h2>🔎 08. PRODUCT SEARCH — ПОИСК ТОВАРОВ</h2>

<p><strong>Module ID: MOD-05</strong></p>
<p><strong>Objective — Цель:</strong> Verify product search functionality and search result behavior.</p>
<p>Проверить поиск товаров и поведение результатов поиска.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-016</td><td>Verify product search by full or partial name — Проверка поиска по полному или частичному названию</td><td>Relevant products are displayed — Отображаются соответствующие товары</td></tr>
<tr><td>TS-017</td><td>Verify search with no matching results — Проверка поиска без совпадений</td><td>An appropriate message or empty state is displayed — Отображается соответствующее сообщение или состояние отсутствия результатов</td></tr>
<tr><td>TS-018</td><td>Verify search with empty input — Проверка поиска с пустым полем</td><td>The application handles empty search input correctly — Приложение корректно обрабатывает пустой поисковый запрос</td></tr>
</table>

---

<h2>📦 09. PRODUCT DETAILS — ИНФОРМАЦИЯ О ТОВАРЕ</h2>

<p><strong>Module ID: MOD-06</strong></p>
<p><strong>Objective — Цель:</strong> Verify product information displayed to the user.</p>
<p>Проверить информацию о товаре, отображаемую пользователю.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-019</td><td>Verify product details page — Проверка страницы товара</td><td>The product details page opens correctly — Страница товара открывается корректно</td></tr>
<tr><td>TS-020</td><td>Verify product images display — Проверка отображения изображений товара</td><td>Product images are displayed correctly — Изображения товара отображаются корректно</td></tr>
<tr><td>TS-021</td><td>Verify product description, price, size and availability — Проверка описания, цены, размера и наличия товара</td><td>Available product information is displayed correctly — Доступная информация о товаре отображается корректно</td></tr>
</table>

---

<h2>❤️ 10. FAVORITES — ИЗБРАННОЕ</h2>

<p><strong>Module ID: MOD-07</strong></p>
<p><strong>Objective — Цель:</strong> Verify favorite products management functionality.</p>
<p>Проверить функциональность управления избранными товарами.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-022</td><td>Verify adding a product to favorites — Проверка добавления товара в избранное</td><td>The selected product is added to favorites — Выбранный товар добавляется в избранное</td></tr>
<tr><td>TS-023</td><td>Verify removing a product from favorites — Проверка удаления товара из избранного</td><td>The selected product is removed from favorites — Выбранный товар удаляется из избранного</td></tr>
</table>

---

<h2>🛒 11. SHOPPING CART — КОРЗИНА</h2>

<p><strong>Module ID: MOD-08</strong></p>
<p><strong>Objective — Цель:</strong> Verify shopping cart operations and total calculations.</p>
<p>Проверить основные операции с корзиной и расчёт общей стоимости товаров.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-024</td><td>Verify adding products to the cart — Проверка добавления товаров в корзину</td><td>Selected products are added to the cart — Выбранные товары добавляются в корзину</td></tr>
<tr><td>TS-025</td><td>Verify changing product quantity — Проверка изменения количества товара</td><td>The product quantity and total amount are updated correctly — Количество товара и общая сумма корректно обновляются</td></tr>
<tr><td>TS-026</td><td>Verify removing a product from the cart — Проверка удаления товара из корзины</td><td>The selected product is removed from the cart — Выбранный товар удаляется из корзины</td></tr>
</table>

---

<h2>🧾 12. CHECKOUT — ОФОРМЛЕНИЕ ЗАКАЗА</h2>

<p><strong>Module ID: MOD-09</strong></p>
<p><strong>Objective — Цель:</strong> Verify the checkout process and required order information.</p>
<p>Проверить процесс оформления заказа и обязательную информацию для заказа.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-027</td><td>Verify checkout page accessibility — Проверка доступности страницы оформления заказа</td><td>The checkout page opens correctly — Страница оформления заказа открывается корректно</td></tr>
<tr><td>TS-028</td><td>Verify required checkout fields validation — Проверка обязательных полей оформления заказа</td><td>Required fields are validated correctly — Обязательные поля проверяются корректно</td></tr>
<tr><td>TS-029</td><td>Verify contact and delivery information input — Проверка ввода контактной информации и адреса доставки</td><td>Contact and delivery information is accepted and validated correctly — Контактная информация и адрес доставки принимаются и проверяются корректно</td></tr>
</table>

---

<h2>💳 13. PAYMENT — ОПЛАТА</h2>

<p><strong>Module ID: MOD-10</strong></p>
<p><strong>Objective — Цель:</strong> Verify payment options and payment-related functionality.</p>
<p>Проверить варианты оплаты и функциональность, связанную с оплатой.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-030</td><td>Verify available payment methods — Проверка доступных способов оплаты</td><td>Available payment methods are displayed correctly — Доступные способы оплаты отображаются корректно</td></tr>
<tr><td>TS-031</td><td>Verify payment method selection and validation — Проверка выбора способа оплаты и валидации платёжных данных</td><td>The selected payment method is processed correctly and invalid data is handled — Выбранный способ оплаты обрабатывается корректно, некорректные данные обрабатываются соответствующим образом</td></tr>
</table>

---

<h2>📦 14. ORDER MANAGEMENT — УПРАВЛЕНИЕ ЗАКАЗАМИ</h2>

<p><strong>Module ID: MOD-11</strong></p>
<p><strong>Objective — Цель:</strong> Verify order confirmation after successful order placement.</p>
<p>Проверить подтверждение заказа после его успешного оформления.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-032</td><td>Verify order confirmation — Проверка подтверждения заказа</td><td>Order confirmation is displayed after successful order placement — После успешного оформления заказа отображается подтверждение</td></tr>
</table>

---

<h2>🔔 15. PUSH NOTIFICATIONS — PUSH-УВЕДОМЛЕНИЯ</h2>

<p><strong>Module ID: MOD-12</strong></p>
<p><strong>Objective — Цель:</strong> Verify push notification permission and notification behavior.</p>
<p>Проверить разрешение на push-уведомления и их поведение.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-033</td><td>Verify push notification permission and delivery — Проверка разрешения на push-уведомления и их получения</td><td>Notification permission is handled correctly and notifications are displayed when enabled — Разрешение на уведомления обрабатывается корректно, а уведомления отображаются при включённой настройке</td></tr>
</table>

---

<h2>📱 16. MOBILE UI & APP BEHAVIOR — МОБИЛЬНЫЙ ИНТЕРФЕЙС И ПОВЕДЕНИЕ ПРИЛОЖЕНИЯ</h2>

<p><strong>Module ID: MOD-13</strong></p>
<p><strong>Objective — Цель:</strong> Verify mobile interface display and application behavior under different usage conditions.</p>
<p>Проверить отображение мобильного интерфейса и поведение приложения при различных условиях использования.</p>

<table>
<tr><th>ID</th><th>Test Scenario — Тестовый сценарий</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>TS-034</td><td>Verify mobile interface layout — Проверка расположения элементов мобильного интерфейса</td><td>Interface elements are displayed correctly on the selected device — Элементы интерфейса корректно отображаются на выбранном устройстве</td></tr>
<tr><td>TS-035</td><td>Verify application behavior during background operation and network interruption — Проверка поведения приложения в фоновом режиме и при потере интернет-соединения</td><td>The application resumes correctly and handles network interruption without unexpected errors — Приложение корректно возобновляет работу и обрабатывает потерю соединения без неожиданных ошибок</td></tr>
</table>

---

<h2>📋 17. APPROVAL — УТВЕРЖДЕНИЕ ДОКУМЕНТА</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Document Status — Статус документа</td><td><img src="https://img.shields.io/badge/APPROVED-success?style=flat-square"></td></tr>
<tr><td>Prepared By — Подготовил</td><td>Егор Бортник</td></tr>
<tr><td>Document Type — Тип документа</td><td>Approved Test Scenarios — Утверждённые тестовые сценарии</td></tr>
<tr><td>Scenario Count — Количество сценариев</td><td>35</td></tr>
<tr><td>Execution Status — Статус выполнения</td><td>Not Executed — Не выполнялись</td></tr>
</table>

---

<div align="center">

<h2>✅ APPROVED TEST SCENARIOS</h2>
<h3>SPORTS DIRECT MOBILE APP TESTING</h3>

<hr>

<p><strong>Prepared by: Егор Бортник</strong></p>
<p>Junior QA Engineer | Manual QA</p>

</div>
