# Глава 1. Эмиссия, лицензии и каналы продаж

[← К оглавлению](../README.md) 

## Подготовительный этап: эмиссионная документация

Прежде чем облигации появятся в торговых системах и на счетах бухгалтерского учёта, Банк «А» обязан подготовить и зарегистрировать эмиссионную документацию (согласно Федеральному закону № 39-ФЗ «О рынке ценных бумаг» и стандартам эмиссии Банка России № 706-П).

Два главных документа, из которых учётная система (АБС) забирает параметры выпуска:

**1. Решение о выпуске ценных бумаг** (или Программа облигаций + Условия выпуска)
- *Что это:* главный юридический паспорт облигации, который утверждает совет директоров или правление банка и регистрирует Банк России или биржа.
- *Что берёт из него АБС:* номинал одной бумаги, объём выпуска, срок обращения, порядок расчёта купонного дохода (формулу ставки и базис дней), даты выплаты купонов, условия досрочного погашения (оферты) или амортизации номинала.

**2. Проспект ценных бумаг (проспект эмиссии)**
- *Когда обязателен:* если Банк «А» планирует публичное размещение среди неограниченного круга инвесторов (через биржу, мобильное приложение или отделения банка) либо размещение среди более чем 500 квалифицированных инвесторов. Если выпуск размещается по закрытой подписке среди узкого круга крупных фондов — можно обойтись без проспекта, только Решением о выпуске.
- *Что внутри:* подробное раскрытие информации о самом Банке «А» (финансовая отчётность, риски, структура собственности) и общие условия размещения, на основании которых инвесторы принимают решение о покупке.

![Эмиссионная документация: от решения о выпуске до карточки в АБС](https://mermaid.ink/img/eyJjb2RlIjogImZsb3djaGFydCBMUlxuICAgIERvYzFbXCLQoNC10YjQtdC90LjQtSDQviDQstGL0L_Rg9GB0LrQtTxici8-0J_QsNGA0LDQvNC10YLRgNGLLCDRhNC-0YDQvNGD0LvRiyDQutGD0L_QvtC90LAsPGJyLz7QtNCw0YLRiyDQvtGE0LXRgNGCINC4INC_0L7Qs9Cw0YjQtdC90LjRj1wiXSAtLT4gUmVne1wi0KDQtdCz0LjRgdGC0YDQsNGG0LjRjyDQstGL0L_Rg9GB0LrQsDxici8-0LIg0JHQsNC90LrQtSDQoNC-0YHRgdC40Lgg0LjQu9C4INC90LAg0LHQuNGA0LbQtVwifVxuICAgIERvYzJbXCLQn9GA0L7RgdC_0LXQutGCINGN0LzQuNGB0YHQuNC4PGJyLz7QntCx0Y_Qt9Cw0YLQtdC70LXQvSDQv9GA0Lgg0L_Rg9Cx0LvQuNGH0L3QvtC5PGJyLz7Qv9GA0L7QtNCw0LbQtSDQvdCwINGI0LjRgNC-0LrQuNC5INGA0YvQvdC-0LpcIl0gLS0-IFJlZ1xuICAgIFJlZyAtLT4gTlNEW1wi0J_RgNC40YHQstC-0LXQvdC40LUgSVNJTiDQuCDQv9GA0LjRkdC8PGJyLz7QvdCwINGF0YDQsNC90LXQvdC40LUg0LIg0J3QoNCUXCJdXG4gICAgTlNEIC0tPiBBQlNbXCLQl9Cw0LLQtdC00LXQvdC40LUg0LrQsNGA0YLQvtGH0LrQuCDQstGL0L_Rg9GB0LrQsCDQsiDQkNCR0KE8YnIvPtC4INC_0L7RgdGC0LDQvdC-0LLQutCwINC90LAg0LLQvdC10LHQsNC70LDQvdGBIDkwNzAxXCJdIiwgIm1lcm1haWQiOiB7InRoZW1lIjogImRlZmF1bHQifX0?type=png&bgColor=white)

## Точка старта

Банк «А» (российская кредитная организация) решил привлечь фондирование с рынка и выпустил собственные облигации на 1 млрд рублей (1 000 000 штук номиналом 1 000 ₽). Выпуск зарегистрирован в Банке России или на бирже, глобальный сертификат принят на хранение в НРД (Национальный расчётный депозитарий).

На этом этапе облигации ещё лежат на эмиссионном счёте банка — денег от инвесторов нет, долг ещё не возник. Главный вопрос, от которого зависит вся дальнейшая архитектура продажи и учёта: **как именно эти бумаги попадут к покупателям?**

Ответ определяется на первой же развилке — какие лицензии есть у самого Банка «А».

## Шаг 1. Лицензионная развилка Банка «А»

Банковская лицензия даёт право привлекать вклады и выдавать кредиты, но не даёт права торговать на бирже и хранить чужие ценные бумаги. Для этого нужны лицензии профессионального участника рынка ценных бумаг (профучастника): **брокерская** и **депозитарная**.

![Лицензионная развилка: Модель 1 и Модель 2](https://mermaid.ink/img/eyJjb2RlIjogImZsb3djaGFydCBURFxuICAgIFN0YXJ0KFtcItCR0LDQvdC6IMKr0JDCuyDQstGL0L_Rg9GB0YLQuNC7INC-0LHQu9C40LPQsNGG0LjQuDxici8-0Lgg0L_QvtC70L7QttC40Lsg0LjRhSDQvdCwINGN0LzQuNGB0YHQuNC-0L3QvdGL0Lkg0YHRh9GR0YIg0LIg0J3QoNCUXCJdKSAtLT4gTGlje1wi0JrQsNC60LjQtSDQu9C40YbQtdC90LfQuNC4PGJyLz7QtdGB0YLRjCDRgyDQkdCw0L3QutCwIMKr0JDCuz9cIn1cbiAgICBMaWMgLS0-fFwi0KLQvtC70YzQutC-INCx0LDQvdC60L7QstGB0LrQsNGPINC70LjRhtC10L3Qt9C40Y88YnIvPtCb0LjRhtC10L3Qt9C40Lkg0L_RgNC-0YTRg9GH0LDRgdGC0L3QuNC60LAg0J3QldCiXCJ8IE5vTGljW1wi0JzQvtC00LXQu9GMIDE6INCa0LvQsNGB0YHQuNGH0LXRgdC60LjQuSDQsdCw0L3Qujxici8-0J_RgNC-0LTQsNC20LAg0YLQvtC70YzQutC-INGH0LXRgNC10Lcg0LLQvdC10YjQvdC40Lkg0LrQvtC90YLRg9GAXCJdXG4gICAgTGljIC0tPnxcItCR0LDQvdC60L7QstGB0LrQsNGPICsg0JHRgNC-0LrQtdGA0YHQutCw0Y88YnIvPisg0JTQtdC_0L7Qt9C40YLQsNGA0L3QsNGPINC70LjRhtC10L3Qt9C40LhcInwgRnVsbExpY1tcItCc0L7QtNC10LvRjCAyOiDQo9C90LjQstC10YDRgdCw0LvRjNC90YvQuSDQsdCw0L3Qui3Qv9GA0L7RhNGD0YfQsNGB0YLQvdC40Lo8YnIvPtCS0L3QtdGI0L3QuNC5INGA0YvQvdC-0LogKyDQktC90YPRgtGA0LjQsdCw0L3QutC-0LLRgdC60LjQuSDQutC-0L3RgtGD0YBcIl1cbiAgICBOb0xpYyAtLT4gTTFfMVtcItCg0LDQt9C80LXRidC10L3QuNC1INC90LAg0LHQuNGA0LbQtSDRh9C10YDQtdC3PGJyLz7QvdCw0ZHQvNC90L7Qs9C-INCx0YDQvtC60LXRgNCwLdCw0L3QtNC10YDRgNCw0LnRgtC10YDQsFwiXVxuICAgIE5vTGljIC0tPiBNMV8yW1wi0J_RgNGP0LzRi9C1INCy0L3QtdCx0LjRgNC20LXQstGL0LUg0YHQtNC10LvQutC4IE9UQzxici8-0YEg0LrRgNGD0L_QvdGL0LzQuCDQuNC90LLQtdGB0YLQvtGA0LDQvNC4INGH0LXRgNC10Lcg0J3QoNCUXCJdXG4gICAgTm9MaWMgLS0-IE0xXzNbXCLQn9GA0L7QtNCw0LbQsCDQsiDQvtGE0LjRgdC1IC8g0LrQsNGB0YHQtSDRgSDQv9C10YDQtdCy0L7QtNC-0Lw8YnIvPtCx0YPQvNCw0LMg0LLQviDQstC90LXRiNC90LjQuSDQtNC10L_QvtC30LjRgtCw0YDQuNC5INC60LvQuNC10L3RgtCwXCJdXG4gICAgRnVsbExpYyAtLT4gTTJfMVtcItCh0LDQvNC-0YHRgtC-0Y_RgtC10LvRjNC90YvQuSDQstGL0YXQvtC0INC90LAg0LHQuNGA0LbRgzxici8-0LrQsNC6INGD0YfQsNGB0YLQvdC40Log0YLQvtGA0LPQvtCyINCd0JrQplwiXVxuICAgIEZ1bGxMaWMgLS0-IE0yXzJbXCLQn9GA0L7QtNCw0LbQsCDRgdCy0L7QuNC8INC60LvQuNC10L3RgtCw0Lw8YnIvPtCyINC80L7QsdC40LvRjNC90L7QvCDQv9GA0LjQu9C-0LbQtdC90LjQuCDQsdCw0L3QutCwXCJdXG4gICAgRnVsbExpYyAtLT4gTTJfM1tcItCf0YDQvtC00LDQttCwINCyINC-0YTQuNGB0LUgLyDQutCw0YHRgdC1INGBINC30LDRh9C40YHQu9C10L3QuNC10Lw8YnIvPtC90LAg0YHRh9GR0YIg0LTQtdC_0L4g0LLQvdGD0YLRgNC4INGB0LDQvNC-0LPQviDQkdCw0L3QutCwIMKr0JDCu1wiXVxuICAgIEZ1bGxMaWMgLS0-IE0yXzRbXCLQn9GA0Y_QvNGL0LUg0YHQtNC10LvQutC4IE9UQyDQuCDRgNCw0LHQvtGC0LA8YnIvPtGH0LXRgNC10Lcg0LLQvdC10YjQvdC40YUg0LDQs9C10L3RgtC-0LJcIl0iLCAibWVybWFpZCI6IHsidGhlbWUiOiAiZGVmYXVsdCJ9fQ?type=png&bgColor=white)

## Шаг 2. Если у Банка «А» НЕТ лицензий профучастника (Модель 1)

Банк «А» в этом сценарии выступает просто как эмитент — почти как крупная промышленная компания, только с банковским балансом. У него нет доступа в биржевой стакан Мосбиржи и нет собственного депозитария для учёта бумаг клиентов.

У него есть три рабочих способа продать свой выпуск.

### Вариант 1.1. Размещение на бирже через брокера-андеррайтера (организатора)

Банк «А» нанимает внешнего брокера или крупный инвестбанк (андеррайтера), у которого есть доступ на Мосбиржу и база инвесторов.

- **Как идёт бумага:** Банк «А» переводит пакет облигаций со своего эмиссионного счёта в НРД на торговый счёт андеррайтера (или андеррайтер выступает комиссионером при размещении в стакане). Далее инвесторы покупают бумаги на бирже через своих брокеров.
- **Как идут деньги:** андеррайтер собирает выручку со всех покупателей на бирже, удерживает своё вознаграждение (комиссию за размещение) и переводит итоговую сумму одним или несколькими платежами на корреспондентский счёт Банка «А».
- **Где возникает разрыв:** между моментом, когда инвесторы купили облигации в биржевом стакане, и моментом, когда андеррайтер перечислил деньги в Банк «А» и прислал отчёт об итогах размещения.

### Вариант 1.2. Прямая внебиржевая сделка (OTC) с крупным инвестором

Страховая компания, пенсионный фонд или другой банк готовы купить сразу 20% выпуска напрямую у Банка «А» без биржи.

- **Как идёт сделка:** стороны подписывают прямой договор купли-продажи.
- **Как идут деньги и бумага:**
  - *По предоплате:* покупатель переводит деньги на корсчёт Банка «А», банк видит приход и отправляет в НРД поручение списать облигации с эмиссионного счёта на счёт депо покупателя.
  - *Поставка против платежа (DVP через НРД):* НРД блокирует деньги покупателя и бумаги Банка «А» и проводит обмен одновременно.

### Вариант 1.3. Продажа физлицам в отделении (через кассу или текущий счёт)

Даже без депозитарной лицензии банк может продать облигации клиенту в офисе, но хранить их у себя он не может.

- **Условие сделки:** у клиента уже должен быть открыт счёт депо в другом банке или у стороннего брокера.
- **Как идёт процесс:** клиент вносит деньги в кассу (или списывает со своего текущего счёта в Банке «А»). Банк принимает деньги, но сама облигация уходит через НРД во внешний депозитарий клиента. Пока НРД не подтвердит перевод бумаги, деньги клиента лежат в Банке «А» как полученный аванс (обязательство поставить бумагу).

## Шаг 3. Если у Банка «А» ЕСТЬ лицензии брокера и депозитария (Модель 2)

Здесь возможности Банка «А» резко расширяются: он сам участник торгов на бирже, сам брокер для своих клиентов и сам депозитарий. Помимо всех вариантов из Модели 1, у него появляются три собственных канала.

### Вариант 2.1. Прямой выход на Мосбиржу (собственный деск)

Банк «А» сам подключается к торгам Мосбиржи и клирингу НКЦ (Национальный клиринговый центр).

- **Как идёт процесс:** трейдер Банка «А» выставляет заявку на продажу своих облигаций прямо в биржевой стакан. Любой инвестор с рынка покупает их.
- **Как идут деньги:** деньги от покупателей через НКЦ падают на клиринговый счёт Банка «А» на бирже, а в конце торгового дня (или по распоряжению казначейства) выводятся на корреспондентский счёт в ЦБ.

### Вариант 2.2. Продажа через собственное мобильное приложение («Инвестиции»)

Клиент Банка «А» открывает вкладку «Инвестиции» в приложении и нажимает «Купить облигации Банка „А“».

**Что происходит внутри:** у клиента внутри Банка «А» открыты два специальных контура:
1. **Брокерский счёт** — где лежат деньги клиента, обособленные от денег самого банка.
2. **Счёт депо** во внутреннем депозитарии Банка «А» — где учитываются ценные бумаги клиента.

**Два сценария исполнения:**
- *Через биржу:* приложение отправляет заявку клиента на Мосбиржу, где её встречает встречная заявка самого Банка «А» (расчёты идут через НКЦ).
- *Внебиржевая продажа внутри банка (OTC):* банк продаёт облигацию клиенту напрямую со своего эмиссионного счёта без выхода на биржу. Деньги перекладываются с клиентского брокерского счёта на собственный счёт Банка «А» внутри одной АБС, а депозитарий банка переводит облигацию на счёт депо клиента (отражая это в НРД по счёту номинального держателя).

### Вариант 2.3. Продажа в отделении с зачислением в свой депозитарий

Клиент приходит в офис Банка «А» с наличными или деньгами на текущем счёте, но в отличие от Модели 1 ему не нужно идти к стороннему брокеру.

- **Как идёт процесс:** клиент вносит деньги в кассу (или переводит со счёта), одновременно подписывает заявление на открытие счёта депо в депозитарии самого Банка «А». Облигация остаётся внутри периметра банка, а в НРД лишь меняется учёт с «эмиссионного счёта» на «счёт номинального держателя Банка „А“».

## Сводная карта: кто участвует в каждом канале продаж

![Сводная карта каналов продаж](https://mermaid.ink/img/eyJjb2RlIjogImZsb3djaGFydCBMUlxuICAgIHN1YmdyYXBoIENIMSBbXCIxLiDQkdC40YDQttCwINC90LDQv9GA0Y_QvNGD0Y5cIl1cbiAgICAgICAgQzFfQVtcItCi0YDQtdC50LTQtdGAINCR0LDQvdC60LAg0JBcIl0gLS0-IEMxX0JbXCLQndCa0KYgLyDQnNC-0YHQsdC40YDQttCwXCJdIC0tPiBDMV9DW1wi0JrQvtGA0YHRh9GR0YIg0JHQsNC90LrQsCDQkFwiXVxuICAgIGVuZFxuICAgIHN1YmdyYXBoIENIMiBbXCIyLiDQp9C10YDQtdC3INCw0L3QtNC10YDRgNCw0LnRgtC10YDQsFwiXVxuICAgICAgICBDMl9BW1wi0JHQuNGA0LbQsCAvINCY0L3QstC10YHRgtC-0YDRi1wiXSAtLT4gQzJfQltcItCh0YfRkdGCINCx0YDQvtC60LXRgNCwLdCw0LPQtdC90YLQsFwiXSAtLT4gQzJfQ1tcItCa0L7RgNGB0YfRkdGCINCR0LDQvdC60LAg0JA8YnIvPtC30LAg0LLRi9GH0LXRgtC-0Lwg0LrQvtC80LjRgdGB0LjQuFwiXVxuICAgIGVuZFxuICAgIHN1YmdyYXBoIENIMyBbXCIzLiDQn9GA0LjQu9C-0LbQtdC90LjQtSDQsdCw0L3QutCwXCJdXG4gICAgICAgIEMzX0FbXCLQkdGA0L7QutC10YDRgdC60LjQuSDRgdGH0ZHRgiDQutC70LjQtdC90YLQsDxici8-0LLQvdGD0YLRgNC4INCR0LDQvdC60LAg0JBcIl0gLS0-IEMzX0JbXCLQodC-0LHRgdGC0LLQtdC90L3Ri9C5INGB0YfRkdGCINCR0LDQvdC60LAg0JA8YnIvPtCy0L3Rg9GC0YDQuCDQvtC00L3QvtC5INCQ0JHQoVwiXVxuICAgIGVuZFxuICAgIHN1YmdyYXBoIENINCBbXCI0LiDQntGE0LjRgSAvINCa0LDRgdGB0LBcIl1cbiAgICAgICAgQzRfQVtcItCa0LDRgdGB0LAgLyDQotC10LrRg9GJ0LjQuSDRgdGH0ZHRglwiXSAtLT4gQzRfQltcItCR0YPRhNC10YAg0L7QttC40LTQsNC90LjRjzxici8-0L_QvtGB0YLQsNCy0LrQuCDQsdGD0LzQsNCz0LhcIl0gLS0-IEM0X0NbXCLQodC-0LHRgdGC0LLQtdC90L3Ri9C5INGB0YfRkdGCINCR0LDQvdC60LAg0JBcIl1cbiAgICBlbmQiLCAibWVybWFpZCI6IHsidGhlbWUiOiAiZGVmYXVsdCJ9fQ?type=png&bgColor=white)

| Канал продаж | Нужна ли брокерская / депозитарная лицензия | Откуда приходят деньги в Банк «А» | Куда уходит облигация | Главная точка разрыва во времени |
|---|---|---|---|---|
| 1. Биржа (сам банк) | Да | С клирингового счёта в НКЦ | В депозитарий покупателя через НРД | Между сделкой в стакане и выводом денег из НКЦ |
| 2. Биржа (через агента) | Нет | Единым переводом от андеррайтера | Через торговый счёт андеррайтера в НРД | Между размещением на бирже и переводом пула денег агентом |
| 3. Мобильное приложение | Да | С брокерского счёта клиента внутри банка | На счёт депо клиента внутри банка | Списание денег и депозитарная проводка в разных модулях АБС |
| 4. Офис / Касса | Желательна (иначе нужен внешний депозитарий клиента) | Из кассы или с текущего счёта клиента | На счёт депо клиента (свой или внешний) | Клиент заплатил в кассу днём, бумага зачислена в конце дня |
| 5. Прямая сделка OTC | Нет | Напрямую на корсчёт Банка «А» (или DVP в НРД) | На счёт депо инвестора в НРД | При предоплате — ожидание поручения в НРД |

## Что дальше

Теперь, когда видна вся карта маршрутов, становится понятно, почему в бухгалтерском учёте (809-П) для одной и той же облигации используются разные «точки входа» денег:

- В **Канале 1** деньги сначала появляются на клиринговом счёте (`30413`).
- В **Канале 3** — списываются с клиентских брокерских средств (`30601`).
- В **Каналах 2, 4 и 5** — проходят через буферные счета расчётов (`47422` / `47423`), пока банк ждёт подтверждения из депозитария или отчёта от агента.

В [Главе 2](02-bond-types.md) мы разберём, какие конструкции облигаций может выпустить банк и что каждая из них меняет в учёте.

---
[← К оглавлению](../README.md) · [Глава 2. Виды облигаций →](02-bond-types.md)
