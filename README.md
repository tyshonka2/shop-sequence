# Онлайн-магазин з бронюванням (click & reserve) — sequence-діаграми (Lab 3)

Модель даних (Lab 1): https://github.com/tyshonka2/shop-er-model/pull/1
Вимоги та сценарії (Lab 2): https://github.com/tyshonka2/shop-requirements/pull/1

## Про що
Ця робота описує внутрішню взаємодію системи бронювання товарів під час
виконання прецеденту UC-02 «Забронювати товар»: 4 sequence-діаграми —
по одній на кожен сценарій (SC-01…SC-04). Учасники: клієнт, веб-інтерфейс,
сервіс бронювання та репозиторії даних. Діаграми спираються на модель
даних з першої лабораторної та сценарії й вимоги з другої.

## Структура репозиторію
- `spec.md` — UC-02, сценарії, учасники, кроки, загальні правила
- `sequence/SC-01-successful-reservation.mmd` + `.png` — успішне бронювання
- `sequence/SC-02-out-of-stock.mmd` + `.png` — товару немає на точці
- `sequence/SC-03-insufficient-quantity.mmd` + `.png` — недостатня кількість
- `sequence/SC-04-available-quantity.mmd` + `.png` — бронювання доступної кількості
- `audit/sequence-audit.md` — аудит: топ-3, звірка з Lab 1 і Lab 2
- `adr/0001-repositories-as-participants.md` — ключове рішення
- `ai/ai-work-log.md` — слід роботи з AI
- `DEFENSE.md` — точка входу для рев'ю

## Діаграми
![SC-01](sequence/SC-01-successful-reservation.png)
![SC-02](sequence/SC-02-out-of-stock.png)
![SC-03](sequence/SC-03-insufficient-quantity.png)
![SC-04](sequence/SC-04-available-quantity.png)