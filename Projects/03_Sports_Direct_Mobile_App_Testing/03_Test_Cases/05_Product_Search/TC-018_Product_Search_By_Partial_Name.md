<div align="center">

<h1>🧪 TEST CASE TC-018</h1>
<h2>PRODUCT SEARCH BY PARTIAL NAME — ПОИСК ТОВАРА ПО ЧАСТИ НАЗВАНИЯ</h2>
<p><strong>Verification of product search using a partial product name — Проверка поиска товара по части его названия</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-MEDIUM-yellow?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-018</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Product Search by Partial Name — Поиск товара по части названия</td></tr>
<tr><td>Module — Модуль</td><td>Product Search — Поиск товаров</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Functional Testing — Функциональное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>Medium — Средний</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the search function can find relevant products when the user enters only part of a product name.
<br>
Проверить, что функция поиска находит соответствующие товары, когда пользователь вводит только часть названия товара.
</p>

---

<h2>⚙️ 3. PRECONDITIONS — ПРЕДУСЛОВИЯ</h2>

<ol>
<li>The Sports Direct application is installed and launched.<br>Приложение Sports Direct установлено и запущено.</li>
<li>A user account has been successfully registered.<br>Учётная запись пользователя успешно зарегистрирована.</li>
<li>The user is successfully logged in.<br>Пользователь успешно авторизован.</li>
<li>The product search function is accessible.<br>Функция поиска товаров доступна.</li>
<li>An internet connection is available.<br>Доступно подключение к интернету.</li>
</ol>

---

<h2>📝 4. TEST DATA — ТЕСТОВЫЕ ДАННЫЕ</h2>

<table>
<tr><th>Data — Данные</th><th>Value — Значение</th></tr>
<tr><td>User state</td><td>Authenticated — Авторизован</td></tr>
<tr><td>Search query</td><td>Partial name of an available product — Часть названия доступного товара</td></tr>
<tr><td>Search condition</td><td>Partial text match — Частичное совпадение текста</td></tr>
</table>

---

<h2>📱 5. TEST ENVIRONMENT — ТЕСТОВАЯ СРЕДА</h2>

<table>
<tr><td>Device — Устройство</td><td>iPhone 14 Pro Max</td></tr>
<tr><td>Operating System — Операционная система</td><td>iOS 27.2.1</td></tr>
<tr><td>Application — Приложение</td><td>Sports Direct Mobile App</td></tr>
<tr><td>Testing Date — Дата тестирования</td><td>13.12.2026</td></tr>
<tr><td>Execution Date — Дата выполнения</td><td>13.12.2026</td></tr>
</table>

---

<h2>🚀 6. TEST STEPS — ШАГИ ТЕСТИРОВАНИЯ</h2>

<table>
<tr><th>Step</th><th>Action — Действие</th><th>Expected Result — Ожидаемый результат</th></tr>
<tr><td>1</td><td>Open the product search function.<br>Открыть функцию поиска товаров.</td><td>The search field is displayed.<br>Отображается поле поиска.</td></tr>
<tr><td>2</td><td>Enter part of the name of an available product.<br>Ввести часть названия доступного товара.</td><td>The entered text appears in the search field.<br>Введённый текст отображается в поле поиска.</td></tr>
<tr><td>3</td><td>Submit the search query.<br>Выполнить поиск по запросу.</td><td>The application processes the partial search query.<br>Приложение обрабатывает частичный поисковый запрос.</td></tr>
<tr><td>4</td><td>Review the displayed search results.<br>Проверить отображаемые результаты поиска.</td><td>Relevant products matching the entered text are displayed.<br>Отображаются товары, соответствующие введённому тексту.</td></tr>
<tr><td>5</td><td>Open one of the relevant search results.<br>Открыть один из соответствующих результатов поиска.</td><td>The selected product details page opens correctly.<br>Страница выбранного товара открывается корректно.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The search function returns relevant products matching the entered part of the product name. The user can open a product from the results.
<br>
Функция поиска возвращает товары, соответствующие введённой части названия. Пользователь может открыть товар из результатов поиска.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The application successfully returned relevant products for the partial search query. A product from the results opened correctly.
<br>
Приложение успешно отобразило товары, соответствующие частичному поисковому запросу. Товар из результатов открылся корректно.
</p>

---

<h2>🏁 9. EXECUTION STATUS — СТАТУС ВЫПОЛНЕНИЯ</h2>

<div align="center">
<img src="https://img.shields.io/badge/TEST%20RESULT-PASS-brightgreen?style=for-the-badge">
<p><strong>PASS — ТЕСТ ПРОЙДЕН</strong></p>
</div>

---

<h2>📎 10. EVIDENCE — ДОКАЗАТЕЛЬСТВА</h2>

<p>Not Attached — Скриншоты не приложены.</p>

<div align="center">
<strong>SPORTS DIRECT MOBILE APP TESTING</strong><br>
<sub>Manual Testing Project — Проект ручного тестирования</sub>
</div>
