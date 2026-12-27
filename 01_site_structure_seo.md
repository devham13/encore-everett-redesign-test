# Encore Construction: SEO- и GEO-структура сайта encorerestore.com

Тестовое задание «Мультисайт», UX/UI-дизайнер сайтов (AI, веб-аналитика, CRO).
Подготовлено 27.12.2026. Основа: текущий сайт encorerestore.com (главная, страницы услуг, хаб Everett, страница Everett / Water Damage Restoration, проекты в Everett, контакты, блог, sitemap-0.xml, robots.txt), просмотрен 27.12.2026.

Все факты о компании взяты только с её сайта. Ничего о лицензиях, сертификатах, рейтингах и сроках сверх опубликованного не добавлено.

## 1. Что есть на сайте сейчас

| Что | Наблюдение |
|---|---|
| Объём | 211 URL в sitemap-0.xml |
| Услуги | Water Damage Restoration, Fire Damage Restoration (+ Smoke Damage), Mold Remediation (+ HVAC mold, black mold, attic mold, mold inspection), Flood Damage, Full Reconstruction (+ Contents Restoration), Packout & Textiles, Commercial Restoration |
| География | 56 населённых пунктов в 5 округах: Snohomish, Island, Skagit, King, Whatcom. Офисы: Arlington (главный офис и склад), Mountlake Terrace, Seattle, Bellevue, Bellingham |
| Локальные страницы | 26 хабов городов/округов и набор страниц «город + услуга». Покрытие неравномерное: у Everett есть water damage, mold remediation, mold inspection; у Kent есть 6 услуг; у Lake Stevens только mold remediation |
| Доказательства | 35+ страниц проектов с датами, адресом (город и ZIP), командой и статусом. Три из них в Everett: sewage под баром, удаление содержимого, реконструкция многоквартирного дома после протечки |
| Авторы | 6 страниц авторов, проекты подписаны менеджерами (Matt Burger, Mark Datskiy) |
| Доверие | Licensed, Bonded & Insured; UBI 603507820; Washington Contractor Registration ENCORCL857K6 со ссылкой на проверку L&I; 24/7, 365 дней; гарантия прибытия за 30 минут; 5 офисов; семейная компания, не франшиза, с 2015 года; бесплатная первичная оценка |
| Разметка | GeneralContractor, WebSite, BreadcrumbList, FAQPage, ImageObject |
| AI-доступ | robots.txt разрешает GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot, Google-Extended. llms.txt нет (404) |

### Проблемы, которые видно без доступа к аналитике

1. **Разные обещания по страховке.** В подвале: «bills your carrier directly so you pay $0 out of pocket in most cases». На странице контактов: «Direct Insurance Billing ($0 Out-of-Pocket)». На страницах услуг осторожнее: «Ask about direct billing when you call», «The insurer determines coverage». Для пользователя и для AI-ответа это противоречие. Нужна одна формулировка, согласованная с компанией.
2. **Главная продвигается под Seattle, а бизнес базируется в Arlington / Snohomish County.** Это нормально для охвата, но локальные страницы должны нести свою географию.
3. **Локальные страницы местами общие.** На странице Everett / Water Damage есть хороший локальный штрих (доступ в downtown Everett), но большая часть текста подходит любому городу.
4. **Нет llms.txt и страницы «факты о компании»**, на которую удобно ссылаться AI-системам.
5. **Нет хаба «Service Areas»** (URL /service-areas/ отдаёт 404), города перечислены только списком на главной и в контактах.

## 2. Принципы архитектуры

1. **Три оси: услуга, место, доказательство.** Услуга отвечает «что делаем», место отвечает «где и с какими местными условиями», проект отвечает «мы это уже делали здесь».
2. **Страница «город + услуга» создаётся только там, где есть чем её наполнить**: местные проекты, особенности жилья и климата, условия доступа, ближайший офис. Иначе город остаётся разделом на хабе округа.
3. **Один URL на один интент.** Хаб города отвечает на «restoration Everett». Страница «Everett + water damage» отвечает на «water damage restoration Everett WA». Они ссылаются друг на друга и не конкурируют.
4. **Факты компании хранятся в одном месте** (блок данных и страница /about/facts/) и подставляются на все страницы: телефон, часы, гарантия прибытия, лицензия, офисы, формулировка про страховку.
5. **Каждая страница должна быть понятна без контекста сайта**: кто, что, где, как быстро, как связаться, чем подтверждено. Это главное условие попадания в AI-ответы.

## 3. Карта сайта

```
/                                   Главная: restoration в Western Washington, 24/7
/about/                             О компании: семейная, не франшиза, с 2015, команда
/about/team/                        Команда (из существующих страниц авторов)
/about/facts/                       Факты о компании для людей и AI: контакты, лицензии, зоны, услуги
/authors/<name>/                    Авторы проектов и статей (уже есть)
/contacts/                          Контакты и 5 офисов
/reviews/                           Отзывы (сейчас /leave-a-review/)
/insurance-claims/                  Как мы работаем со страховой: документы, adjuster, direct billing
/emergency/                         Что делать прямо сейчас и как вызвать бригаду 24/7

/services/                          Хаб услуг
/services/water-damage-restoration/
    /water-extraction/
    /structural-drying/
    /burst-pipe-water-damage/
    /basement-flooding/
    /sewage-backup-cleanup/
    /storm-and-roof-leak-water-damage/
/services/flood-damage-restoration/
/services/fire-damage-restoration/
    /smoke-damage-restoration/
/services/mold-remediation/
    /mold-inspection/
    /black-mold-removal/
    /attic-mold-removal/
    /hvac-mold-remediation/
/services/storm-damage-restoration/
/services/packout-and-storage/
/services/reconstruction/
    /contents-restoration/
/services/commercial-restoration/

/service-areas/                     Хаб зон обслуживания (сейчас 404)
/service-areas/snohomish-county/    Хаб округа + услуги округа
/service-areas/island-county/
/service-areas/skagit-county/
/service-areas/king-county/
/service-areas/whatcom-county/
/service-areas/<city>/              Хаб города: все услуги в городе
/service-areas/<city>/<service>/    Город + услуга, только при достаточном содержании

/projects/                          Все проекты, фильтр по городу и типу ущерба
/projects/<city>-<loss>/            Кейс: даты, ZIP, команда, этапы, фото

/blog/                              База знаний
/blog/<topic>/
```

Переход со старых URL: услуги сейчас лежат в корне (/water-damage-restoration/). Переносить их в /services/ стоит только с 301 и только если компания готова к миграции. Без необходимости лучше оставить текущие адреса услуг и менять только содержание. Локальные URL /service-areas/... уже соответствуют схеме, их сохраняем.

## 4. Типы страниц и их задача

| Тип | Интент и примеры запросов | Обязательные блоки | Разметка |
|---|---|---|---|
| Главная | restoration company Western Washington, emergency restoration Seattle | 24/7, телефон, услуги, зоны, проекты, отзывы | GeneralContractor, WebSite |
| Услуга | water damage restoration, mold remediation | когда вызывать, процесс, что влияет на цену и сроки, страховка, связанные проекты, FAQ | Service, BreadcrumbList, FAQPage |
| Хаб округа | water damage restoration Snohomish County | города округа со ссылками, ближайший офис, проекты округа | AdministrativeArea в areaServed, BreadcrumbList |
| Хаб города | restoration Everett WA | услуги в городе, местные проекты, ближайший офис, FAQ | BreadcrumbList, FAQPage |
| Город + услуга | water damage restoration Everett WA | ответ в первом экране, экстренный CTA, местные причины и условия, процесс, страховка, местные проекты, FAQ | Service + areaServed City, BreadcrumbList, FAQPage |
| Проект | бренд + город + тип ущерба | дата, место, что нашли, что сделали, команда, статус | Article или Report, автор Person |
| Страховка | does insurance cover water damage, restoration direct billing | что документируем, как общаемся с adjuster, что решает страховщик | FAQPage |
| Факты о компании | бренд | все проверяемые факты одним списком | Organization |

## 5. Кластеры запросов

**Экстренные (самая высокая коммерческая ценность):**
emergency water damage restoration, 24 hour water damage restoration near me, water extraction near me, burst pipe cleanup.

**Услуга + город:**
water damage restoration Everett WA, mold remediation Everett, fire damage restoration Seattle, sewage cleanup Everett.

**Проблема (информационные, ведут к звонку):**
water under kitchen cabinets, wet crawl space, sewage backup basement, ceiling leak from upstairs bathroom, how long does drying take.

**Страховка:**
does homeowners insurance cover water damage, should I call restoration company or insurance first, how to document water damage for insurance.

**Цена и сроки:**
water damage restoration cost, how long does water damage restoration take.

Текущий блог уже закрывает часть информационных запросов (three categories of water damage, how structural drying works, insurance claims in Snohomish County). Их нужно связать ссылками с соответствующими страницами «город + услуга».

## 6. Перелинковка

- Главная → услуги, хаб зон, округа.
- Услуга → страницы «город + эта услуга» для приоритетных городов, проекты по этой услуге, статьи блога по теме.
- Хаб округа → хабы городов округа.
- Хаб города → страницы «город + услуга», проекты в городе, соседние города того же округа.
- Город + услуга → хаб города, страница услуги, местные проекты, 2–3 статьи, соседние города.
- Проект → страница «город + услуга», где он выполнен, и страница услуги.
- Хлебные крошки на всех уровнях: Home / Service Areas / Everett / Water Damage Restoration.

## 7. Доверие (E-E-A-T)

1. **Опыт.** Проекты с датами, ZIP, именами менеджеров и статусом уже есть. На локальных страницах показывать проекты именно этого города или округа.
2. **Экспертиза.** Подписывать проекты и статьи реальными сотрудниками со страниц авторов. Указывать роль (Project Manager, Head of Reconstruction).
3. **Авторитет.** Licensed, Bonded & Insured, номер регистрации ENCORCL857K6 со ссылкой на проверку L&I, UBI. Сертификаты (например, IICRC) упоминать только если компания их подтвердит.
4. **Надёжность.** Один телефон, 24/7, понятная формулировка про страховку, бесплатная первичная оценка, честные оговорки: страховщик решает, что покрывает полис.
5. **Отзывы.** Сейчас на сайте три сводки отзывов Google. Выводить отзывы с указанием города, если он известен, и ссылкой на оригинал.

## 8. Экстренный сценарий и CRO

- Телефон 425-548-4877 виден в шапке на всех экранах, на мобильном закреплена нижняя панель «Call 24/7».
- Первый экран локальной страницы отвечает на три вопроса: приедете ли вы ко мне, как быстро, что делать сейчас.
- Форма короткая: имя, телефон, ZIP, тип ущерба, срочно ли. Поля «Website» и email не обязательны.
- Рядом с формой: что будет после заявки (перезвоним, уточним адрес и что случилось, согласуем выезд).
- Блок «пока ждёте бригаду»: безопасные шаги, без советов, которые могут навредить.

## 9. GEO: попадание в ответы AI-ассистентов

1. **Прямой ответ в начале страницы.** Первые 2–3 предложения: кто, какая услуга, где, 24/7, гарантия прибытия, телефон.
2. **Единые факты.** Одинаковые название, телефон, часы, офисы и формулировка про страховку на всех страницах, в разметке и в профилях Google Business.
3. **Страница фактов** /about/facts/ и llms.txt со ссылками на услуги, зоны, проекты и факты.
4. **Вопросы в FAQ сформулированы так, как их задают люди**: «How fast can a water damage company get to Everett?», «Will my insurance pay for water damage restoration?».
5. **Проверяемые детали вместо общих слов**: даты проектов, ZIP, конкретные этапы.
6. **Сущности в разметке**: организация, город, округ, услуга, автор, связанные через @id.
7. **Доступ роботов** уже открыт в robots.txt, это сохранить.

## 10. Приоритет внедрения

1. Согласовать единую формулировку про страховку и вынести факты компании в общий блок.
2. Переделать шаблон «город + услуга» на примере Everett / Water Damage Restoration (прототип index.html).
3. Создать хаб /service-areas/ и привести хабы округов к одной структуре.
4. Добавить /about/facts/ и llms.txt.
5. Масштабировать шаблон по плану из 03_scaling_50_cities.md.
