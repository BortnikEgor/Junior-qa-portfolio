<div align="center">

<h1>🧪 TEST SCENARIOS</h1>
<h2>SPORTS DIRECT MOBILE APP TESTING</h2>
<p><strong>Тестовые сценарии мобильного приложения Sports Direct</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/SCENARIOS-42-orange?style=for-the-badge">
<img src="https://img.shields.io/badge/PLATFORM-iOS-black?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-APPROVED-success?style=for-the-badge">

</div>

---

<h2>📌 Overview / Обзор</h2>

<p>
В данном разделе представлены тестовые сценарии проекта Sports Direct Mobile App Testing.
Сценарии определяют основные пользовательские потоки и функциональные области мобильного приложения, которые проверяются с помощью отдельных тест-кейсов.
</p>

<table>
<tr><td><strong>Project</strong></td><td>Sports Direct Mobile App Testing</td></tr>
<tr><td><strong>Application</strong></td><td>Sports Direct</td></tr>
<tr><td><strong>Platform</strong></td><td>iOS Mobile Application</td></tr>
<tr><td><strong>Testing Type</strong></td><td>Manual Testing</td></tr>
<tr><td><strong>Total Test Cases</strong></td><td>42</td></tr>
<tr><td><strong>Test Environment</strong></td><td>iPhone 14 Pro Max / iOS 27.2.1</td></tr>
<tr><td><strong>Test Date</strong></td><td>13.12.2026</td></tr>
<tr><td><strong>Tester</strong></td><td>Егор Бортник</td></tr>
</table>

<h2>🎯 Scenario Coverage / Покрытие тестовыми сценариями</h2>

<table>
<tr>
<th>ID</th>
<th>Scenario / Сценарий</th>
<th>Test Cases / Тест-кейсы</th>
<th>Count</th>
</tr>
<tr>
<td>TS-001</td>
<td>Installation and Registration / Установка и регистрация</td>
<td>TC-001 – TC-005</td>
<td>5</td>
</tr>
<tr>
<td>TS-002</td>
<td>Login and Account Management / Авторизация и управление аккаунтом</td>
<td>TC-006 – TC-009</td>
<td>4</td>
</tr>
<tr>
<td>TS-003</td>
<td>Homepage and Navigation / Главная страница и навигация</td>
<td>TC-010 – TC-012</td>
<td>3</td>
</tr>
<tr>
<td>TS-004</td>
<td>Product Catalog / Каталог товаров</td>
<td>TC-013 – TC-016</td>
<td>4</td>
</tr>
<tr>
<td>TS-005</td>
<td>Product Search / Поиск товаров</td>
<td>TC-017 – TC-019</td>
<td>3</td>
</tr>
<tr>
<td>TS-006</td>
<td>Product Details / Информация о товаре</td>
<td>TC-020 – TC-022</td>
<td>3</td>
</tr>
<tr>
<td>TS-007</td>
<td>Shopping Preferences and Personalisation / Предпочтения и персонализация</td>
<td>TC-023 – TC-024</td>
<td>2</td>
</tr>
<tr>
<td>TS-008</td>
<td>Shopping Cart / Корзина покупок</td>
<td>TC-025 – TC-027</td>
<td>3</td>
</tr>
<tr>
<td>TS-009</td>
<td>Checkout / Оформление заказа</td>
<td>TC-028 – TC-031</td>
<td>4</td>
</tr>
<tr>
<td>TS-010</td>
<td>Payment / Оплата</td>
<td>TC-032 – TC-033</td>
<td>2</td>
</tr>
<tr>
<td>TS-011</td>
<td>Order Management / Управление заказами</td>
<td>TC-034 – TC-035</td>
<td>2</td>
</tr>
<tr>
<td>TS-012</td>
<td>Push Notifications / Push-уведомления</td>
<td>TC-036 – TC-037</td>
<td>2</td>
</tr>
<tr>
<td>TS-013</td>
<td>Mobile UI and App Behavior / Интерфейс и поведение приложения</td>
<td>TC-038 – TC-042</td>
<td>5</td>
</tr>
<tr>
<td colspan="3"><strong>Total / Всего</strong></td>
<td><strong>42</strong></td>
</tr>
</table>

<h2>📋 Test Scenarios / Тестовые сценарии</h2>

<h3>TS-001 — Installation and Registration / Установка и регистрация</h3>
<p><strong>Objective / Цель:</strong> Проверить установку приложения, его запуск и процесс создания новой учётной записи.</p>
<ul>
<li>TC-001 — Application Installation / Установка приложения.</li>
<li>TC-002 — Application Launch / Запуск приложения.</li>
<li>TC-003 — Registration Form Display / Отображение формы регистрации.</li>
<li>TC-004 — Registration With Valid Data / Регистрация с корректными данными.</li>
<li>TC-005 — Registration Form Validation / Проверка валидации формы регистрации.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Приложение не установлено или пользователь ещё не зарегистрирован.</p>

<h3>TS-002 — Login and Account Management / Авторизация и управление аккаунтом</h3>
<p><strong>Objective / Цель:</strong> Проверить вход в существующую учётную запись, обработку некорректных данных, восстановление пароля и выход из аккаунта.</p>
<ul>
<li>TC-006 — Login With Valid Credentials / Вход с корректными учётными данными.</li>
<li>TC-007 — Login With Invalid Credentials / Вход с некорректными учётными данными.</li>
<li>TC-008 — Password Recovery / Восстановление пароля.</li>
<li>TC-009 — User Logout / Выход пользователя из аккаунта.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Для TC-006–TC-008 существует зарегистрированная учётная запись. TC-009 начинается с авторизованной сессии.</p>

<h3>TS-003 — Homepage and Navigation / Главная страница и навигация</h3>
<p><strong>Objective / Цель:</strong> Проверить содержимое главной страницы и переходы между основными разделами приложения.</p>
<ul>
<li>TC-010 — Homepage Content Display / Отображение содержимого главной страницы.</li>
<li>TC-011 — Main Navigation Menu / Основное навигационное меню.</li>
<li>TC-012 — Navigation Between Application Sections / Навигация между разделами приложения.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован.</p>

<h3>TS-004 — Product Catalog / Каталог товаров</h3>
<p><strong>Objective / Цель:</strong> Проверить отображение каталога, переходы по категориям, фильтрацию и сортировку товаров.</p>
<ul>
<li>TC-013 — Product Catalog Display / Отображение каталога товаров.</li>
<li>TC-014 — Product Category Navigation / Переход между категориями товаров.</li>
<li>TC-015 — Product Filtering / Фильтрация товаров.</li>
<li>TC-016 — Product Sorting / Сортировка товаров.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован.</p>

<h3>TS-005 — Product Search / Поиск товаров</h3>
<p><strong>Objective / Цель:</strong> Проверить поиск товаров по полному и частичному названию, а также обработку отсутствующих результатов.</p>
<ul>
<li>TC-017 — Product Search By Full Name / Поиск по полному названию.</li>
<li>TC-018 — Product Search By Partial Name / Поиск по части названия.</li>
<li>TC-019 — Search Without Matching Results / Поиск без совпадений.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован.</p>

<h3>TS-006 — Product Details / Информация о товаре</h3>
<p><strong>Objective / Цель:</strong> Проверить карточку товара, отображение изображений, описания и доступных параметров товара.</p>
<ul>
<li>TC-020 — Product Details Page / Страница с информацией о товаре.</li>
<li>TC-021 — Product Images Display / Отображение изображений товара.</li>
<li>TC-022 — Product Information And Available Options / Информация о товаре и доступные варианты.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован. Доступен каталог товаров.</p>

<h3>TS-007 — Shopping Preferences and Personalisation / Предпочтения и персонализация</h3>
<p><strong>Objective / Цель:</strong> Проверить настройки покупательских предпочтений и функции персонализации приложения.</p>
<ul>
<li>TC-023 — Shopping Preferences Configuration / Настройка покупательских предпочтений.</li>
<li>TC-024 — Product Personalisation / Персонализация товаров.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован.</p>

<h3>TS-008 — Shopping Cart / Корзина покупок</h3>
<p><strong>Objective / Цель:</strong> Проверить добавление товара в корзину, изменение количества и удаление товара.</p>
<ul>
<li>TC-025 — Add Product To Cart / Добавление товара в корзину.</li>
<li>TC-026 — Change Product Quantity / Изменение количества товара.</li>
<li>TC-027 — Remove Product From Cart / Удаление товара из корзины.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован. Для проверки подготовлен доступный товар.</p>

<h3>TS-009 — Checkout / Оформление заказа</h3>
<p><strong>Objective / Цель:</strong> Проверить начало оформления заказа, валидацию данных, выбор адреса и способа доставки.</p>
<ul>
<li>TC-028 — Checkout Process Initiation / Начало оформления заказа.</li>
<li>TC-029 — Checkout Form Validation / Проверка валидации формы оформления заказа.</li>
<li>TC-030 — Delivery Address Selection / Выбор адреса доставки.</li>
<li>TC-031 — Delivery Method Selection / Выбор способа доставки.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован. В корзине имеется товар.</p>

<h3>TS-010 — Payment / Оплата</h3>
<p><strong>Objective / Цель:</strong> Проверить отображение доступных способов оплаты и поведение приложения на этапе обработки платежа в пределах тестового сценария.</p>
<ul>
<li>TC-032 — Available Payment Methods / Доступные способы оплаты.</li>
<li>TC-033 — Payment Processing / Обработка оплаты.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован. Доступен этап оплаты. Не выполнять реальный платёж без специально подготовленной тестовой среды.</p>

<h3>TS-011 — Order Management / Управление заказами</h3>
<p><strong>Objective / Цель:</strong> Проверить отображение подтверждения заказа и доступность информации об отслеживании заказа.</p>
<ul>
<li>TC-034 — Order Confirmation / Подтверждение заказа.</li>
<li>TC-035 — Order Tracking / Отслеживание заказа.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован. Для проверок, требующих существующий заказ, используется доступный тестовый или ранее созданный заказ.</p>

<h3>TS-012 — Push Notifications / Push-уведомления</h3>
<p><strong>Objective / Цель:</strong> Проверить разрешения на push-уведомления и получение уведомлений приложением.</p>
<ul>
<li>TC-036 — Push Notification Permissions / Разрешения на push-уведомления.</li>
<li>TC-037 — Push Notification Delivery / Получение push-уведомлений.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Приложение установлено. Пользователь успешно авторизован для сценариев, требующих авторизованную сессию.</p>

<h3>TS-013 — Mobile UI and App Behavior / Интерфейс и поведение приложения</h3>
<p><strong>Objective / Цель:</strong> Проверить адаптацию интерфейса, работу приложения в фоновом режиме, реакцию на потерю сети, восстановление соединения и сохранение состояния после перезапуска.</p>
<ul>
<li>TC-038 — Mobile Interface Layout / Отображение мобильного интерфейса.</li>
<li>TC-039 — App Background Operation / Работа приложения в фоновом режиме.</li>
<li>TC-040 — Network Interruption / Прерывание сетевого соединения.</li>
<li>TC-041 — App Recovery After Network Restoration / Восстановление приложения после восстановления сети.</li>
<li>TC-042 — Session And Data Persistence After App Restart / Сохранение сессии и данных после перезапуска приложения.</li>
</ul>
<p><strong>Precondition / Предусловие:</strong> Пользователь успешно авторизован. Приложение установлено и запущено.</p>

<h2>🛠 Test Environment / Тестовая среда</h2>

<table>
<tr><td><strong>Device</strong></td><td>iPhone 14 Pro Max</td></tr>
<tr><td><strong>Operating System</strong></td><td>iOS 27.2.1</td></tr>
<tr><td><strong>Application</strong></td><td>Sports Direct Mobile App</td></tr>
<tr><td><strong>Platform</strong></td><td>iOS</td></tr>
<tr><td><strong>Testing Type</strong></td><td>Manual Testing</td></tr>
<tr><td><strong>Test Date</strong></td><td>13.12.2026</td></tr>
</table>

<h2>📌 Execution Rules / Правила выполнения</h2>

<ul>
<li>Каждый тест-кейс выполняется отдельно в соответствии с его предусловиями и шагами.</li>
<li>Для тестов TC-010–TC-042 используется авторизованная учётная запись, если тест-кейс не проверяет авторизацию или выход.</li>
<li>После выполнения TC-009 для дальнейших проверок необходимо повторно авторизоваться.</li>
<li>Результат каждого тест-кейса фиксируется отдельно.</li>
<li>Фактические дефекты документируются в Bug Reports.</li>
<li>Гипотетические примеры дефектов не считаются обнаруженными ошибками без фактического воспроизведения.</li>
</ul>

<h2>📌 Scenario Status / Статус тестовых сценариев</h2>

<div align="center">
<img src="https://img.shields.io/badge/STATUS-APPROVED-success?style=for-the-badge">
<img src="https://img.shields.io/badge/TOTAL-42%20TEST%20CASES-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/MODULES-13-orange?style=for-the-badge">
</div>

<p align="center">
<strong>Approved Test Scenarios — Sports Direct Mobile App Testing</strong>
</p>
