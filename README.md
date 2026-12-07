# Интернет-магазин «Зоология»

## Содержание

1. [О проекте](#о-проекте)
2. [Заказчик](#заказчик)
3. [Цели и задачи](#цели-и-задачи)
4. [Функциональные требования](#функциональные-требования)
5. [Нефункциональные требования](#нефункциональные-требования)
6. [Интеграции](#интеграции)
7. [Дорожная карта](#дорожная-карта)
8. [Бюджет](#бюджет)
9. [UML-диаграмма](#uml-диаграмма)
10. [BPMN-диаграмма](#bpmn-диаграмма)
11. [Схема базы данных](#схема-базы-данных)
12. [OpenAPI-спецификация](#openapi-спецификация)
13. [C4-диаграмма (Level 1)](#c4-диаграмма-level-1)
14. [Сроки работы](#сроки-работы)

---

## О проекте

Сеть зоомагазинов «Зоология» за полгода упёрлась в потолок соцсетей и мессенджеров:
заказы теряются в переписках, каталога нет, объявления заводчиков разбирают вручную.
Решение — своя площадка, которая закрывает сразу пять направлений:

- торговля кормами, амуницией и прочими зоотоварами;
- сбор пожертвований в приюты для животных;
- продажа породистых кошек и собак от проверенных заводчиков;
- запись на приём в ветеринарные клиники;
- запись на бытовые услуги: стрижку, передержку, выгул и подобное.

Первым выходит **веб-сайт**, **мобильное приложение** подтягивается на последнем
этапе — когда станет понятно, какие сценарии люди действительно делают с телефона.

---

## Заказчик

| Параметр                   | Значение                                       |
| -------------------------- | ---------------------------------------------- |
| Название сети              | «Зоология»                                     |
| Текущий регион             | Дальний Восток (5 крупных городов)             |
| Количество офлайн-точек    | ~20 магазинов (по 4 в каждом городе)            |
| Стратегия развития         | выход на Центральную Россию за два года        |
| Опыт онлайн-продаж         | полгода: соцсети и мессенджеры                 |
| Клиентская база            | ~1 500 человек, учёт в Excel                   |

---

## Цели и задачи

- Собственная платформа вместо переписок: заказы, оплата и статусы в одном месте.
- Рост за пределы Дальнего Востока без переделки архитектуры.
- Одна экосистема: товары, животные, ветклиники, услуги и благотворительность.
- Лояльность и персональные подборки как способ вернуть покупателя за вторым заказом.

---

## Функциональные требования

### Модуль «Товары»

- Каталог с разделами: корма, аксессуары, амуниция — поводки, игрушки и прочее.
- Поиск по каталогу с фильтрацией.
- Избранное.
- Корзина и онлайн-оплата; наличные не принимаются.
- Получение заказа: **самовывоз** из магазина или **доставка** курьерской службой.

### Модуль «Донаты»

- Клиент может отправить часть суммы заказа в приют для животных.

### Модуль «Продажа животных»

- Каталог породистых кошек и собак.
- Карточка животного с описанием, условиями передачи и фотографиями.
- Объявления проходят автопроверки и модерацию — см. [BPMN-диаграмму](#bpmn-диаграмма).

### Модуль «Ветеринарные клиники»

- Запись на приём в клинику-партнёр: выбор клиники, даты и свободного слота.

### Модуль «Услуги для животных»

- Запись на стрижку, передержку, выгул и другие бытовые услуги.

### Модуль «Клиент»

- Идентификация по номеру телефона.
- Лояльность: скидки и бонусы за покупки.
- Персональные подборки товаров по лайкам и истории заказов (рекомендательная система).
- Уведомления: **push** и **email**.

---

## Нефункциональные требования

| Требование         | Описание                                                        |
| ------------------ | --------------------------------------------------------------- |
| Платформа          | сначала веб-версия, мобильное приложение — следующим шагом        |
| Оплата             | только онлайн, наличных и оплаты курьеру нет                     |
| Инфраструктура     | облако; собственных стоек и железа не держим                     |
| Масштабируемость   | обязательна: в планах Центральная Россия                         |
| Надёжность         | высокая, архитектура с ориентацией на SLA                        |
| Безопасность       | персональные данные клиентов защищены, доступ по ролям           |

---

## Интеграции

- **1С** — накладные и платёжные документы.
- **Курьерская служба** — доставка заказов.
- **МИС ветеринарных клиник** — расписание приёмов и запись.
- **Сервисы уведомлений** — push и email.
- **Платёжный шлюз** — приём онлайн-оплаты.

---

## Дорожная карта

Весь объём работ разложен на **два года**: от первой продажи корма до второго региона.

| Этап    | Срок        | Функционал                                            |
| ------- | ----------- | ----------------------------------------------------- |
| **1**   | 0–3 мес.    | старт продаж товаров                                   |
| **2**   | 3–6 мес.    | донаты в приюты, продажа породистых животных           |
| **3**   | 6–12 мес.   | запись в ветеринарную клинику                          |
| **4**   | 12–18 мес.  | услуги для животных: стрижка, передержка, выгул        |
| **5**   | 18–24 мес.  | мобильное приложение, выход в ЦФО                      |
| ~~6~~   | ~~> 50 лет~~| ~~роботизированные собаки вместо сотрудников~~         |

---

## Бюджет

**15–20 млн ₽** на весь проект — это два года работ. В сумму входят разработка,
интеграции, дизайн и контент, инфраструктура и запас на риски.

---

## UML-диаграмма

На схеме видно, как **Покупатель** и **Заводчик** работают с площадкой и с кем она
разговаривает за своими границами: **Банк** проводит платежи, **Курьерская служба**
возит заказы, **Фонд** принимает донаты, **Специалист** ведёт услуги, **МИС
Ветклиники** отдаёт расписание приёмов.

[Интерактивная диаграмма в draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=zoo_market.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22%D0%A1%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-1%22%20id%3D%22N_Sl9jU5Or0gPNDPdr_l%22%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%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

![UML-диаграмма](UML-диаграмма.png)

---

## BPMN-диаграмма

Процесс на диаграмме отвечает на один вопрос: что происходит с объявлением о
продаже животного после того, как заводчик нажал «Опубликовать». Платформа
регистрирует заявку и параллельно прогоняет шесть автопроверок — **цену**,
**описание**, **фотографии**, **вид животного**, **признаки мошенничества** и
**ветпаспорт** через МИС ветклиники. Итоги сводятся в отчёт с замечаниями и один
вердикт: замечаний нет — публикация, критичное нарушение — отказ, только спорные
— ручной разбор. Если МИС не ответила за 10 секунд, проверка не блокирует
процесс: замечание помечается как спорное. Модератор может одобрить объявление,
отклонить его или вернуть заводчику на доработку — с ограничением **7 дней**.

[Интерактивная BPMN-диаграмма в StormBPMN](https://stormbpmn.com/app/diagram/ad8c7e50-9c09-4e00-a04b-8412a29cdf92?o=7ffd)

**Спецификация BPMN:** [CJM.bpmn](CJM.bpmn). Откройте [StormBPMN](https://stormbpmn.com/)
или [bpmn.io](https://demo.bpmn.io/) и загрузите файл через **File -> Import**.

![BPMN-диаграмма](bpmn_диаграмма.png)

---

## Схема базы данных

В базе лежит всё, что площадка хранит сама: **пользователи, товары с
комментариями, избранное, заказы, доставка, банковские карты, пожертвования и
записи на услуги**. **Банки**, **фонды** и **ветеринарные клиники** — **внешние
системы**, поэтому в нашей базе их нет: остаются только идентификаторы и агрегаты.

[Интерактивная схема данных в dbdiagram.io](https://dbdiagram.io/e/6b0d30f04af980b2fbc4a0e1/6b0d37d06514799802458561)

**Схема базы данных:** [db_schema.dbml](db_schema.dbml). Откройте
[dbdiagram.io](https://dbdiagram.io/d) и загрузите файл через
**File -> Import from...** или **просто вставьте код из файла в редактор.**

![Схема базы данных](db_schema.png)

---

## OpenAPI-спецификация

Спецификация закрывает контракты площадки: пользователи, товары, избранное,
комментарии, заказы, пожертвования и записи — и к ветеринару, и на бытовые
услуги. Данные о банках, фондах и ветклиниках приходят от внешних систем, поэтому
в нашем API их нет. **Всего 16 путей.**

**Спецификация OpenAPI:** [openapi.yaml](openapi.yaml) или [openapi.json](openapi.json).
Откройте [Swagger Editor](https://forge.etsi.org/swagger/editor/) и загрузите файл
через **File -> Import file** или **просто вставьте код из файла в редактор.**

---

## С4-диаграмма (Level 1)

Контекст уровня 1 показывает границы площадки и всё, что находится снаружи. В
центре — сам маркетплейс, вокруг него две группы участников: люди (**Покупатель**
и **Заводчик**) и сервисы, на которых держится бизнес-логика, — **Банк** для
платежей, **Курьерская служба** для логистики, **Фонд** для благотворительности,
**Специалист** для услуг, **МИС Ветклиники** для медицинских записей, **Сервис
уведомлений** и **1С:Предприятие** для учёта.

[Интерактивная диаграмма в LikeC4](https://playground.likec4.dev/share/BreQqSte8X/view/index/)

![С4-диаграмма (Level 1)](C4_Level1.png)

---

## Сроки работы

> Дата начала проекта: **октябрь 2026**
> Плановое завершение: **октябрь 2028**


