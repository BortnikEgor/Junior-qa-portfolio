

<div align="center">

<h1>🐞 BUG REPORT BR-005</h1>
<h2>INCORRECT CART TOTAL CALCULATION</h2>
<p><strong>Некорректный расчёт общей стоимости корзины</strong></p>

<img src="https://img.shields.io/badge/Project-Automation_Exercise-blue">
<img src="https://img.shields.io/badge/Module-Shopping_Cart-blue">
<img src="https://img.shields.io/badge/Severity-Major-orange">
<img src="https://img.shields.io/badge/Priority-High-red">
<img src="https://img.shields.io/badge/Status-UNVERIFIED-lightgrey">

</div>

<hr>

<h2>1. Bug Report Information — Информация об ошибке</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Bug ID — ID ошибки</td><td>BR-005</td></tr>
<tr><td>Title — Название</td><td>Incorrect Cart Total Calculation</td></tr>
<tr><td>Module — Модуль</td><td>Shopping Cart — Корзина покупок</td></tr>
<tr><td>Component — Компонент</td><td>Cart Summary — Итоговая информация о корзине</td></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка)</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка)</td></tr>
<tr><td>Bug Type — Тип ошибки</td><td>Functional / Calculation — Функциональная / Ошибка расчёта</td></tr>
<tr><td>Reproducibility — Воспроизводимость</td><td>Not verified — Не проверена</td></tr>
<tr><td>Status — Статус</td><td>Unverified — Не подтверждена</td></tr>
<tr><td>Test Application — Тестовое приложение</td><td>Automation Exercise</td></tr>
</table>

<h2>2. Preconditions — Предусловия</h2>

<ol>
<li>Веб-приложение доступно.</li>
<li>В каталоге доступен как минимум один товар.</li>
<li>Пользователь может добавлять товары в корзину.</li>
<li>Корзина изначально пустая.</li>
</ol>

<h2>3. Test Data — Тестовые данные</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Test Data — Тестовые данные</th></tr>
<tr><td>Product — Товар</td><td>Blue Top (пример товара)</td></tr>
<tr><td>Unit Price — Цена за единицу</td><td>Зафиксировать цену, отображаемую на сайте.</td></tr>
<tr><td>Quantity — Количество</td><td>2</td></tr>
<tr><td>Expected Subtotal — Ожидаемая промежуточная сумма</td><td>Unit Price × 2 — Цена за единицу × 2</td></tr>
</table>

<h2>4. Steps to Reproduce — Шаги воспроизведения</h2>

<table>
<tr><th>Step — Шаг</th><th>Action — Действие</th></tr>
<tr><td>1</td><td>Открыть сайт Automation Exercise.</td></tr>
<tr><td>2</td><td>Перейти на страницу Products (Товары).</td></tr>
<tr><td>3</td><td>Выбрать доступный товар.</td></tr>
<tr><td>4</td><td>Добавить выбранный товар в корзину.</td></tr>
<tr><td>5</td><td>Открыть корзину покупок.</td></tr>
<tr><td>6</td><td>Изменить количество товара на 2, если изменение количества доступно.</td></tr>
<tr><td>7</td><td>Сравнить отображаемую промежуточную сумму с ожидаемым результатом расчёта.</td></tr>
</table>

<h2>5. Expected Result — Ожидаемый результат</h2>

<ol>
<li>Приложение правильно рассчитывает промежуточную стоимость товара.</li>
<li>Цена за единицу умножается на выбранное количество товара.</li>
<li>Отображаемая сумма автоматически обновляется после изменения количества.</li>
<li>Стоимость товара и итоговая сумма корзины отображаются корректно и согласованно.</li>
</ol>

<h2>6. Actual Result — Фактический результат</h2>

<p><strong>Hypothetical Result — Предполагаемый результат (не подтверждён тестированием)</strong></p>

<ol>
<li>После изменения количества товара в корзине отображается некорректная промежуточная сумма.</li>
<li>Отображаемая сумма не соответствует результату умножения цены за единицу на выбранное количество товара.</li>
<li>Расчёт стоимости товаров в корзине предположительно работает некорректно.</li>
</ol>

<h2>7. Severity & Priority — Серьёзность и приоритет</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Description — Описание</th></tr>
<tr><td>Severity — Серьёзность</td><td>Major — Высокая (предварительная оценка).</td></tr>
<tr><td>Priority — Приоритет</td><td>High — Высокий (предварительная оценка).</td></tr>
<tr><td>Justification — Обоснование</td><td>Некорректный расчёт стоимости может привести к отображению пользователю неправильной суммы заказа. Это способно повлиять на решение о покупке и привести к финансовым расхождениям при оформлении заказа.</td></tr>
</table>

<h2>8. Reproducibility — Воспроизводимость</h2>

<p>Не проверена.</p>

<p>Для определения воспроизводимости необходимо повторить проверку с использованием различных товаров и значений количества, сравнивая отображаемые суммы с результатами ручного расчёта.</p>

<h2>9. Environment — Окружение</h2>

<table>
<tr><th>Parameter — Параметр</th><th>Value — Значение</th></tr>
<tr><td>Operating System — ОС</td><td>macOS</td></tr>
<tr><td>Browser — Браузер</td><td>Google Chrome</td></tr>
<tr><td>Application — Приложение</td><td>Automation Exercise</td></tr>
<tr><td>Environment — Среда</td><td>Public Demo Application</td></tr>
<tr><td>URL — Адрес приложения</td><td><a href="https://automationexercise.com/">https://automationexercise.com/</a></td></tr>
</table>

<h2>10. Evidence — Доказательства</h2>

<p><strong>Evidence Status — Статус доказательств:</strong> Not attached — Не приложены.</p>

<p>После воспроизведения проблемы необходимо приложить скриншоты, на которых видны цена товара, выбранное количество и некорректная промежуточная сумма в корзине.</p>

<h2>11. Test Execution — Результат проверки</h2>

<div align="center">

<img src="https://img.shields.io/badge/BUG%20STATUS-UNVERIFIED-lightgrey">

<h3>UNVERIFIED — НЕ ПОДТВЕРЖДЕНО</h3>

<p>Пример Bug Report. Дефект не подтверждён фактическим тестированием приложения.</p>

</div>

<hr>

<div align="center">

<p><strong>QA ENGINEER PORTFOLIO</strong></p>
<p>Manual Testing | E-commerce | Shopping Cart | Bug Reports</p>

</div>

