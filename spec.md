# Специфікація — Lab 3: sequence-діаграми UC-02

Модель даних (Lab 1): https://github.com/tyshonka2/shop-er-model/pull/1
Вимоги та сценарії (Lab 2): https://github.com/tyshonka2/shop-requirements/pull/1

## Намір
Специфікація описує внутрішню взаємодію системи бронювання товарів під час виконання прецеденту UC-02 «Забронювати товар», його учасників і кроки кожного можливого сценарію. Модель даних с першої лабораторної, вимоги та сценарії з другої лабораторної.

## Прецедент і сценарії
UC-02 «Забронювати товар»:
- SC-01 Успішне бронювання
- SC-02 Відсутній товар на обраній точці видачі
- SC-03 Відсутня бажана кількість товару на обраній точці видачі
- SC-04 Бронювання лише доступної кількості товару, замість бажаної

## Учасники
- **CLIENT** - актор, ініціює бронювання 
- **ReservationUI** — веб-інтерфейс, приймає клієнта, показує результат.
- **ReservationService** — логіка бронювання, перевіряє товар,
  створює бронь.
- **ReservationRepository** - доступ до даних броні та кількості заброньованого товару (сутність `RESERVATION` і `RESERVATION_ITEM`)
- **PricePerository** - доступ до даних про ціну в момент бронювання (сутність `PRODUCT`)
- **StockRepository** - доступ до даних про залишок товару на точці (сутність `STOCK`)

## Кроки сценаріїв
### SC-01 Успішне бронювання
1. **CLIENT** натискає кнопку "Забронювати" на товарі
2. **ReservationUI** надсилає запит до **ReservationService**
3. **ReservationService** запитує статус товару у **StockRepository**
4. **StockRepository** повертає кількість товару на точці `STOCK_quantity` >= бажана кількість 
5. **ReservationService** створює бронь через **ReservationRepository**
6. **ReservationRepository** змінює статус броні на "`accepted`"
7. **PricePerository** надсилає ціну на момент броні `PRODUCT_price`  до **ReservationService**
8. **StockRepository** надсилає залишок товару після бронювання до **ReservationService**

### SC-02 Відсутній товар на обраній точці видачі
1. **CLIENT** натискає кнопку "Забронювати" на товарі
2. **ReservationUI** надсилає запит до **ReservationService**
3. **ReservationService** запитує статус товару у **StockRepository**
4. **StockRepository** повертає кількість товару на точці `STOCK_quantity` = 0
5. **ReservationService** відхиляє створення броні через **ReservationRepository**
5. **ReservationUI** показує повідомлення "Товар відсутній на точці видачі"
6. **ReservationRepository** не створює бронь


### SC-03 Відсутня бажана кількість товару на обраній точці видачі
1. **CLIENT** натискає кнопку "Забронювати" на товарі
2. **ReservationUI** надсилає запит до **ReservationService**
3. **ReservationService** запитує статус товару у **StockRepository**
4. **StockRepository** повертає кількість товару на точці `STOCK_quantity` < бажана кількість 
5. **ReservationService** відхиляє створення броні через **ReservationRepository**
5. **ReservationUI** показує повідомлення "Товар в даній кількості не доступний на обраній точці видачі"
6. **ReservationRepository** не створює бронь



### SC-03 Відсутня бажана кількість товару на обраній точці видачі
1. **CLIENT** натискає кнопку "Забронювати" на товарі
2. **ReservationUI** надсилає запит до **ReservationService**
3. **ReservationService** запитує статус товару у **StockRepository**
4. **StockRepository** повертає кількість товару на точці `STOCK_quantity` < бажана кількість 
5. **ReservationService** відхиляє створення броні через **ReservationRepository**
5. **ReservationUI** показує повідомлення "Товар в даній кількості не доступний на обраній точці видачі"
6. **CLIENT** натискає кнопку "Забронювати" і обирає доступну кількість товару 
7. **ReservationService** створює бронь через **ReservationRepository**
8. **ReservationRepository** змінює статус броні на "`accepted`"
9. **PricePerository** надсилає ціну на момент броні `PRODUCT_price`  до **ReservationService**
10. **StockRepository** надсилає залишок товару після бронювання до **ReservationService**
