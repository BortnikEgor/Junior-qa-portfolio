<div align="center">

<h1>📋 TEST PLAN</h1>
<h2>SPORTS DIRECT MOBILE APP TESTING</h2>
<p><strong>План тестирования мобильного приложения Sports Direct</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/PLATFORM-MOBILE%20APP-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/TESTING-MANUAL%20QA-green?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PLANNED-orange?style=for-the-badge">

</div>

---

<h2>📌 01. DOCUMENT INFORMATION — ИНФОРМАЦИЯ О ДОКУМЕНТЕ</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Project Name — Название проекта</td><td>Sports Direct Mobile App Testing</td></tr>
<tr><td>Document Name — Название документа</td><td>Test Plan — План тестирования</td></tr>
<tr><td>Application — Приложение</td><td>Sports Direct</td></tr>
<tr><td>Application Type — Тип приложения</td><td>Mobile Application — Мобильное приложение</td></tr>
<tr><td>Testing Type — Тип тестирования</td><td>Manual Testing — Ручное тестирование</td></tr>
<tr><td>Testing Approach — Подход к тестированию</td><td>Black Box Testing — Тестирование методом чёрного ящика</td></tr>
<tr><td>Project Status — Статус проекта</td><td>Planned — Запланирован</td></tr>
<tr><td>Test Environment — Тестовая среда</td><td>To Be Confirmed — Будет определена</td></tr>
<tr><td>Tester — Тестировщик</td><td>Егор Бортник</td></tr>
</table>

---

<h2>🎯 02. PROJECT OVERVIEW — ОБЗОР ПРОЕКТА</h2>

<p>The purpose of this project is to perform manual testing of the Sports Direct mobile application to evaluate its functionality, usability, interface, and application behavior.</p>

<p>Цель проекта — провести ручное тестирование мобильного приложения Sports Direct для оценки его функциональности, удобства использования, интерфейса и поведения приложения.</p>

<p>Testing will focus on the main user journey, starting with application installation and account registration, followed by product discovery, shopping cart operations, checkout, and other available application features.</p>

<p>Тестирование будет сосредоточено на основных пользовательских сценариях: начиная с установки приложения и регистрации аккаунта, продолжая поиском товаров, работой с корзиной, оформлением заказа и проверкой других доступных функций.</p>

---

<h2>🎯 03. TESTING OBJECTIVES — ЦЕЛИ ТЕСТИРОВАНИЯ</h2>

<p>The main objectives of this project are:</p>
<p>Основные цели проекта:</p>

<ol>
<li>Verify application installation and launch.<br>Проверить установку и запуск приложения.</li>
<li>Verify user registration and authentication.<br>Проверить регистрацию и авторизацию пользователя.</li>
<li>Validate account management functionality.<br>Проверить функциональность управления аккаунтом.</li>
<li>Verify homepage and application navigation.<br>Проверить главную страницу и навигацию приложения.</li>
<li>Validate product catalog and search functionality.<br>Проверить каталог товаров и функциональность поиска.</li>
<li>Verify product information and details.<br>Проверить информацию и характеристики товаров.</li>
<li>Validate favorites and shopping cart functionality.<br>Проверить работу избранного и корзины.</li>
<li>Verify checkout and available payment functionality.<br>Проверить оформление заказа и доступные способы оплаты.</li>
<li>Evaluate mobile interface and application behavior.<br>Оценить мобильный интерфейс и поведение приложения.</li>
<li>Identify, document, and report defects.<br>Выявить, задокументировать и описать обнаруженные дефекты.</li>
</ol>

---

<h2>🔍 04. TESTING SCOPE — ОБЛАСТЬ ТЕСТИРОВАНИЯ</h2>

<p>The following modules are planned for testing:</p>
<p>Для тестирования запланированы следующие модули:</p>

<table>
<tr>
<th>№</th>
<th>Module — Модуль</th>
<th>Testing Scope — Область проверки</th>
</tr>
<tr>
<td>01</td>
<td>Installation & Registration — Установка и регистрация</td>
<td>Installation, launch, account creation, registration validation — Установка, запуск, создание аккаунта, проверка регистрации</td>
</tr>
<tr>
<td>02</td>
<td>Login & Account Management — Вход и управление аккаунтом</td>
<td>Login, logout, password recovery, profile management — Вход, выход, восстановление пароля, управление профилем</td>
</tr>
<tr>
<td>03</td>
<td>Homepage & Navigation — Главная страница и навигация</td>
<td>Homepage elements, menus, navigation between sections — Элементы главной страницы, меню, переходы между разделами</td>
</tr>
<tr>
<td>04</td>
<td>Product Catalog — Каталог товаров</td>
<td>Product categories, product listings, sorting and filtering — Категории, списки товаров, сортировка и фильтрация</td>
</tr>
<tr>
<td>05</td>
<td>Product Search — Поиск товаров</td>
<td>Search by product name, partial search, empty results — Поиск по названию, частичный поиск, отсутствие результатов</td>
</tr>
<tr>
<td>06</td>
<td>Product Details — Информация о товаре</td>
<td>Product name, images, description, price, sizes, availability — Название, изображения, описание, цена, размеры, наличие</td>
</tr>
<tr>
<td>07</td>
<td>Favorites — Избранное</td>
<td>Adding, removing, and saving favorite products — Добавление, удаление и сохранение избранных товаров</td>
</tr>
<tr>
<td>08</td>
<td>Shopping Cart — Корзина</td>
<td>Adding products, quantity changes, removal, total calculation — Добавление товаров, изменение количества, удаление, расчёт суммы</td>
</tr>
<tr>
<td>09</td>
<td>Checkout — Оформление заказа</td>
<td>Contact information, delivery address, delivery methods, order summary — Контактные данные, адрес доставки, способы доставки, состав заказа</td>
</tr>
<tr>
<td>10</td>
<td>Payment — Оплата</td>
<td>Available payment methods, payment navigation, form validation — Доступные способы оплаты, переход к оплате, проверка формы</td>
</tr>
<tr>
<td>11</td>
<td>Order Management — Управление заказами</td>
<td>Order creation, confirmation, order history and details — Создание заказа, подтверждение, история и информация о заказах</td>
</tr>
<tr>
<td>12</td>
<td>Push Notifications — Push-уведомления</td>
<td>Notification permissions, receiving notifications, navigation from notifications — Разрешения, получение уведомлений, переходы из уведомлений</td>
</tr>
<tr>
<td>13</td>
<td>Mobile UI & App Behavior — Мобильный интерфейс и поведение приложения</td>
<td>Interface display, screen rotation, background behavior, network interruptions — Отображение интерфейса, поворот экрана, работа в фоне, перебои сети</td>
</tr>
</table>

<p><strong>Note — Примечание:</strong> Testing will cover only features that are actually available in the installed application version.</p>
<p>Тестирование будет охватывать только функции, которые действительно доступны в установленной версии приложения.</p>

---

<h2>🚫 05. OUT OF SCOPE — ЗА ПРЕДЕЛАМИ ОБЛАСТИ ТЕСТИРОВАНИЯ</h2>

<p>The following activities are not included in this project:</p>
<p>Следующие виды работ не входят в данный проект:</p>

<ul>
<li>Source Code Testing — Тестирование исходного кода.</li>
<li>Backend Code Testing — Тестирование серверного кода.</li>
<li>Penetration Testing — Тестирование на проникновение.</li>
<li>Automated Testing — Автоматизированное тестирование.</li>
<li>Load and Stress Testing — Нагрузочное и стресс-тестирование.</li>
<li>Testing of internal third-party payment systems — Тестирование внутренних систем сторонних платёжных провайдеров.</li>
</ul>

---

<h2>🧪 06. TESTING TYPES — ВИДЫ ТЕСТИРОВАНИЯ</h2>

<table>
<tr>
<th>Testing Type — Вид тестирования</th>
<th>Description — Описание</th>
</tr>
<tr>
<td>Functional Testing — Функциональное тестирование</td>
<td>Verification of application functionality — Проверка функциональности приложения</td>
</tr>
<tr>
<td>UI Testing — Тестирование интерфейса</td>
<td>Verification of interface elements and their display — Проверка элементов интерфейса и их отображения</td>
</tr>
<tr>
<td>Usability Testing — Тестирование удобства использования</td>
<td>Evaluation of application usability — Оценка удобства использования приложения</td>
</tr>
<tr>
<td>Positive Testing — Позитивное тестирование</td>
<td>Verification using valid input data — Проверка с корректными входными данными</td>
</tr>
<tr>
<td>Negative Testing — Негативное тестирование</td>
<td>Verification using invalid input data — Проверка с некорректными входными данными</td>
</tr>
<tr>
<td>Regression Testing — Регрессионное тестирование</td>
<td>Verification that existing functionality remains operational — Проверка сохранения работоспособности существующих функций</td>
</tr>
<tr>
<td>Compatibility Testing — Тестирование совместимости</td>
<td>Verification of application behavior in the selected mobile environment — Проверка работы приложения в выбранной мобильной среде</td>
</tr>
<tr>
<td>Mobile Application Testing — Тестирование мобильного приложения</td>
<td>Verification of mobile-specific behavior — Проверка особенностей работы мобильного приложения</td>
</tr>
</table>

---

<h2>🛠️ 07. TESTING TOOLS — ИНСТРУМЕНТЫ ТЕСТИРОВАНИЯ</h2>

<table>
<tr>
<th>Tool — Инструмент</th>
<th>Purpose — Назначение</th>
</tr>
<tr>
<td>Sports Direct Mobile App</td>
<td>Application Under Test — Тестируемое приложение</td>
</tr>
<tr>
<td>Mobile Device</td>
<td>Application execution and testing — Запуск приложения и проведение тестирования</td>
</tr>
<tr>
<td>GitHub</td>
<td>Test documentation and project storage — Хранение проекта и тестовой документации</td>
</tr>
<tr>
<td>Markdown / HTML</td>
<td>Test documentation formatting — Оформление тестовой документации</td>
</tr>
<tr>
<td>Screen Recording / Screenshots</td>
<td>Evidence collection — Сбор доказательств и фиксация результатов</td>
</tr>
</table>

---

<h2>📱 08. TEST ENVIRONMENT — ТЕСТОВАЯ СРЕДА</h2>

<p>The test environment will be documented after installing and launching the application on the selected mobile device.</p>

<p>Тестовая среда будет задокументирована после установки и запуска приложения на выбранном мобильном устройстве.</p>

<table>
<tr>
<th>Parameter — Параметр</th>
<th>Value — Значение</th>
</tr>
<tr>
<td>Application — Приложение</td>
<td>Sports Direct</td>
</tr>
<tr>
<td>Platform — Платформа</td>
<td>To Be Confirmed — Будет определена</td>
</tr>
<tr>
<td>Device Model — Модель устройства</td>
<td>To Be Confirmed — Будет определена</td>
</tr>
<tr>
<td>Operating System — Операционная система</td>
<td>To Be Confirmed — Будет определена</td>
</tr>
<tr>
<td>OS Version — Версия ОС</td>
<td>To Be Confirmed — Будет определена</td>
</tr>
<tr>
<td>Application Version — Версия приложения</td>
<td>To Be Confirmed — Будет определена</td>
</tr>
<tr>
<td>Internet Connection — Интернет-соединение</td>
<td>To Be Confirmed — Будет определено</td>
</tr>
</table>

---

<h2>📋 09. TESTING APPROACH — ПОДХОД К ТЕСТИРОВАНИЮ</h2>

<p>The project will follow a structured manual testing approach.</p>
<p>Проект будет выполняться по структурированному подходу ручного тестирования.</p>

<ol>
<li><strong>Application Installation — Установка приложения:</strong> Install and launch the Sports Direct application.<br>Установить и запустить приложение Sports Direct.</li>
<li><strong>User Registration — Регистрация пользователя:</strong> Create a new user account and verify the registration process.<br>Создать новый аккаунт и проверить процесс регистрации.</li>
<li><strong>Test Planning — Планирование тестирования:</strong> Define testing scope and prepare test documentation.<br>Определить область тестирования и подготовить документацию.</li>
<li><strong>Test Scenario Design — Разработка тестовых сценариев:</strong> Prepare scenarios for available application modules.<br>Подготовить сценарии для доступных модулей приложения.</li>
<li><strong>Test Case Design — Разработка тест-кейсов:</strong> Create detailed test cases with preconditions, steps, and expected results.<br>Создать подробные тест-кейсы с предусловиями, шагами и ожидаемыми результатами.</li>
<li><strong>Test Execution — Выполнение тестирования:</strong> Execute test cases and record actual results.<br>Выполнить тест-кейсы и зафиксировать фактические результаты.</li>
<li><strong>Defect Reporting — Регистрация дефектов:</strong> Document identified defects.<br>Задокументировать обнаруженные дефекты.</li>
<li><strong>Test Summary — Итоговый отчёт:</strong> Analyze test results and prepare the final report.<br>Проанализировать результаты и подготовить итоговый отчёт.</li>
</ol>

---

<h2>📊 10. TEST EXECUTION STATUS — СТАТУСЫ ВЫПОЛНЕНИЯ ТЕСТИРОВАНИЯ</h2>

<table>
<tr>
<th>Status — Статус</th>
<th>Description — Описание</th>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/PASS-green?style=flat-square"></td>
<td>Actual Result matches Expected Result — Фактический результат соответствует ожидаемому</td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/FAIL-red?style=flat-square"></td>
<td>Actual Result does not match Expected Result — Фактический результат не соответствует ожидаемому</td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/BLOCKED-orange?style=flat-square"></td>
<td>Testing cannot continue due to a blocking issue — Тестирование невозможно продолжить из-за блокирующей проблемы</td>
</tr>
<tr>
<td><img src="https://img.shields.io/badge/NOT%20EXECUTED-lightgrey?style=flat-square"></td>
<td>Test case has not been executed — Тест-кейс ещё не выполнен</td>
</tr>
</table>

---

<h2>🐞 11. DEFECT MANAGEMENT — УПРАВЛЕНИЕ ДЕФЕКТАМИ</h2>

<p>All identified defects will be documented in the Bug Reports section.</p>
<p>Все обнаруженные дефекты будут задокументированы в разделе Bug Reports — Отчёты об ошибках.</p>

<p>Each defect report will contain:</p>
<p>Каждый отчёт об ошибке будет содержать:</p>

<ul>
<li>Bug ID — Идентификатор ошибки.</li>
<li>Bug Title — Название ошибки.</li>
<li>Environment — Окружение.</li>
<li>Preconditions — Предусловия.</li>
<li>Steps to Reproduce — Шаги воспроизведения.</li>
<li>Actual Result — Фактический результат.</li>
<li>Expected Result — Ожидаемый результат.</li>
<li>Severity — Серьёзность ошибки.</li>
<li>Priority — Приоритет исправления.</li>
<li>Reproducibility — Воспроизводимость.</li>
<li>Evidence — Доказательства.</li>
</ul>

<p>Only defects actually identified during testing will be reported as confirmed defects.</p>
<p>В качестве подтверждённых дефектов будут регистрироваться только ошибки, фактически обнаруженные в ходе тестирования.</p>

---

<h2>📦 12. TEST DELIVERABLES — РЕЗУЛЬТАТЫ И МАТЕРИАЛЫ ТЕСТИРОВАНИЯ</h2>

<p>The following documents will be prepared during the project:</p>
<p>В ходе проекта будут подготовлены следующие документы:</p>

<table>
<tr>
<th>Deliverable — Документ</th>
<th>Description — Описание</th>
</tr>
<tr>
<td>Test Plan — План тестирования</td>
<td>Testing objectives, scope, approach, and environment — Цели, область, подход и среда тестирования</td>
</tr>
<tr>
<td>Test Scenarios — Тестовые сценарии</td>
<td>High-level descriptions of planned checks — Высокоуровневые описания проверок</td>
</tr>
<tr>
<td>Test Cases — Тест-кейсы</td>
<td>Detailed test steps and expected results — Подробные шаги и ожидаемые результаты</td>
</tr>
<tr>
<td>Bug Reports — Отчёты об ошибках</td>
<td>Documentation of confirmed defects — Документирование подтверждённых дефектов</td>
</tr>
<tr>
<td>Test Summary Report — Итоговый отчёт</td>
<td>Final testing results and conclusions — Итоговые результаты и выводы</td>
</tr>
<tr>
<td>README.md</td>
<td>Project overview and documentation navigation — Обзор проекта и навигация по документации</td>
</tr>
</table>

---

<h2>🏁 13. EXIT CRITERIA — КРИТЕРИИ ЗАВЕРШЕНИЯ ТЕСТИРОВАНИЯ</h2>

<p>The testing project will be considered completed when:</p>
<p>Проект тестирования будет считаться завершённым, когда:</p>

<ul>
<li>All planned test cases have been executed or their status documented.<br>Все запланированные тест-кейсы выполнены либо их статус задокументирован.</li>
<li>All identified defects have been documented.<br>Все обнаруженные дефекты задокументированы.</li>
<li>Test execution results have been reviewed.<br>Результаты выполнения тестов проверены.</li>
<li>The Test Summary Report has been prepared.<br>Итоговый отчёт о тестировании подготовлен.</li>
<li>Project documentation has been completed.<br>Документация проекта завершена.</li>
</ul>

---

<h2>📝 14. PROJECT NOTES — ПРИМЕЧАНИЯ К ПРОЕКТУ</h2>

<ul>
<li>The project is intended for educational and portfolio purposes.<br>Проект предназначен для обучения и формирования QA-портфолио.</li>
<li>Testing will be performed on one selected mobile platform.<br>Тестирование будет проводиться на одной выбранной мобильной платформе.</li>
<li>Only features available in the installed application version will be included in the actual test scope.<br>В фактическую область тестирования будут включены только функции, доступные в установленной версии приложения.</li>
<li>Test results will be recorded based on actual observations.<br>Результаты тестирования будут фиксироваться на основании фактических наблюдений.</li>
<li>No defects or test execution results will be fabricated.<br>Дефекты и результаты выполнения тестов не будут выдумываться.</li>
</ul>

---

<div align="center">

<h2>✅ TEST PLAN STATUS: APPROVED FOR PROJECT PREPARATION</h2>

<p><strong>Sports Direct Mobile App Testing</strong></p>
<p>Manual QA Portfolio Project</p>

<hr>

<p><strong>Prepared by: Егор Бортник</strong></p>
<p>Junior QA Engineer | Manual QA</p>

</div>
