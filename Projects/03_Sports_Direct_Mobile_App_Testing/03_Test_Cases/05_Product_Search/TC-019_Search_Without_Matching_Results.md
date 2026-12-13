<div align="center">

<h1>🧪 TEST CASE TC-019</h1>
<h2>SEARCH WITHOUT MATCHING RESULTS — ПОИСК БЕЗ СОВПАДАЮЩИХ РЕЗУЛЬТАТОВ</h2>
<p><strong>Verification of search behavior when no matching products are found — Проверка работы поиска, когда совпадающие товары не найдены</strong></p>

<img src="https://img.shields.io/badge/PROJECT-SPORTS%20DIRECT-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/TYPE-FUNCTIONAL%20TESTING-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/PRIORITY-MEDIUM-yellow?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-PASS-brightgreen?style=for-the-badge">

</div>

---

<h2>📋 1. TEST CASE INFORMATION — ИНФОРМАЦИЯ О ТЕСТ-КЕЙСЕ</h2>

<table>
<tr><td>Test Case ID — Идентификатор тест-кейса</td><td>TC-019</td></tr>
<tr><td>Test Case Title — Название тест-кейса</td><td>Search Without Matching Results — Поиск без совпадающих результатов</td></tr>
<tr><td>Module — Модуль</td><td>Product Search — Поиск товаров</td></tr>
<tr><td>Test Type — Тип тестирования</td><td>Negative Testing — Негативное тестирование</td></tr>
<tr><td>Priority — Приоритет</td><td>Medium — Средний</td></tr>
</table>

---

<h2>🎯 2. TEST OBJECTIVE — ЦЕЛЬ ТЕСТИРОВАНИЯ</h2>

<p>
Verify that the application handles a search query without matching products correctly and informs the user that no results were found.
<br>
Проверить, что приложение корректно обрабатывает поисковый запрос без совпадающих товаров и сообщает пользователю об отсутствии результатов.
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
<tr><td>Search query</td><td>Non-existing product name — Название несуществующего товара</td></tr>
<tr><td>Expected matching products</td><td>None — Отсутствуют</td></tr>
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
<tr><td>2</td><td>Enter a name that does not match any available product.<br>Ввести название, не соответствующее ни одному доступному товару.</td><td>The entered query is displayed correctly.<br>Введённый запрос отображается корректно.</td></tr>
<tr><td>3</td><td>Submit the search query.<br>Выполнить поиск по запросу.</td><td>The application processes the search request.<br>Приложение обрабатывает поисковый запрос.</td></tr>
<tr><td>4</td><td>Review the search results page.<br>Проверить страницу результатов поиска.</td><td>The application displays an appropriate no-results message or empty state.<br>Приложение отображает соответствующее сообщение об отсутствии результатов или пустое состояние.</td></tr>
<tr><td>5</td><td>Return to the search field and enter another query.<br>Вернуться к полю поиска и ввести другой запрос.</td><td>The user can perform a new search.<br>Пользователь может выполнить новый поиск.</td></tr>
</table>

---

<h2>✅ 7. EXPECTED RESULT — ОЖИДАЕМЫЙ РЕЗУЛЬТАТ</h2>

<p>
The application handles the query without matching products correctly. An appropriate message or empty state is displayed, and the search function remains available.
<br>
Приложение корректно обрабатывает запрос без совпадающих товаров. Отображается соответствующее сообщение или пустое состояние, функция поиска остаётся доступной.
</p>

---

<h2>📊 8. ACTUAL RESULT — ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ</h2>

<p>
The application handled the search query without matching products correctly. The no-results state was displayed, and a new search could be performed.
<br>
Приложение корректно обработало поисковый запрос без совпадающих товаров. Отобразилось состояние отсутствия результатов, новый поиск можно было выполнить.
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
