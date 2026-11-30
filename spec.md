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
- **CUSTOMER** - актор, ініціює бронювання 
- **ReservationUI** — веб-інтерфейс, приймає клієнта, показує результат.
- **ReservationService** — логіка бронювання, перевіряє товар,
  створює бронь.
- **ReservationRepository** - доступ до даних броні та кількості заброньованого товару (сутність `RESERVATION` і `RESERVATION_ITEM`)
- **ProductRerository** - доступ до даних про ціну в момент бронювання (сутність `PRODUCT`)
- **StockRepository** - доступ до даних про залишок товару на точці (сутність `STOCK`)

## Кроки сценаріїв
### SC-01 Успішне бронювання
1. **CUSTOMER** обирає товар, точку видачі й кількість і натискає «Забронювати».
2. **ReservationUI** надсилає запит на бронювання до **ReservationService**.
3. **ReservationService** запитує залишок у **StockRepository** й отримує `STOCK.quantity` >= запитаної кількості.
4. ReservationService запитує ціну товару в ProductRepository й отримує `PRODUCT.price`.
5. **ReservationService** створює бронь зі статусом `accepted`,`expires_at` = `created_at` + 5 діб, прив'язану до клієнту (`CUSTOMER`) і точки видачі (`PICKUP_POINT`), зберігає її через **ReservationRepository** й отримує id броні.
6. **ReservationService** створює позицію броні (`RESERVATION_ITEM`) з `quantity` = запитаній кількості та `unit_price` = `PRODUCT.price`,прив'язану до id броні, і зберігає її через **ReservationRepository**.
7. **ReservationService** дає команду **StockRepository** зменшити `STOCK.quantity` на `RESERVATION_ITEM.quantity`.
8. **ReservationService** повертає до **ReservationUI** підтвердження створення броні.
9. **ReservationUI** показує клієнту, що бронь створено.


### SC-02 Відсутній товар на обраній точці видачі
1. **CUSTOMER** обирає товар, точку видачі й кількість і натискає «Забронювати».
2. **ReservationUI** надсилає запит на бронювання до **ReservationService**.
3. **ReservationService** запитує залишок у **StockRepository** й отримує `STOCK.quantity` = 0.
4. **ReservationService** відхиляє створення броні та повертає відхилення до **ReservationUI**
5. **ReservationUI** показує повідомлення "Товар відсутній на точці видачі"


### SC-03 Відсутня бажана кількість товару на обраній точці видачі
1. **CUSTOMER** обирає товар, точку видачі й кількість і натискає «Забронювати».
2. **ReservationUI** надсилає запит на бронювання до **ReservationService**.
3. **ReservationService** запитує залишок у **StockRepository** й отримує 0 <`STOCK.quantity`< бажана кількість .
4. **ReservationService** відхиляє створення броні та повертає відхилення до **ReservationUI**
5. **ReservationUI** показує повідомлення "Товар в даній кількості не доступний на обраній точці видачі"



### SC-04 Бронювання лише доступної кількості товару, замість бажаної

0. Передумова: клієнт обирає кількість товару, яка не доступна на точці видачі, після відхилення броні(SC-03) обирає доступну кількість товару
1. **CUSTOMER** обирає товар, точку видачі й доступну кількість і натискає «Забронювати».
2. **ReservationUI** надсилає запит на бронювання до **ReservationService**.
3. **ReservationService** запитує залишок у **StockRepository** й отримує `STOCK.quantity` >= запитаної кількості.
4. ReservationService запитує ціну товару в ProductRepository й отримує `PRODUCT.price`.
5. **ReservationService** створює бронь зі статусом `accepted`,`expires_at` = `created_at` + 5 діб, прив'язану до клієнту (`CUSTOMER`) і точки видачі (`PICKUP_POINT`), зберігає її через **ReservationRepository** й отримує id броні.
6. **ReservationService** створює позицію броні (`RESERVATION_ITEM`) з `quantity` = запитаній кількості та `unit_price` = `PRODUCT.price`,прив'язану до id броні, і зберігає її через **ReservationRepository**.
7. **ReservationService** дає команду **StockRepository** зменшити `STOCK.quantity` на `RESERVATION_ITEM.quantity`.
8. **ReservationService** повертає до **ReservationUI** підтвердження створення броні.
9. **ReservationUI** показує клієнту, що бронь створено.