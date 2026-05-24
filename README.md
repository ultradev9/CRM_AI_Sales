

Russian - Detected

Korean

English

Spanish

Korean

Spanish

English
# Умный склад

Это базовая структура склада, где клиент сам создает товары без хардкода.

## Supabase

В проект уже добавлены:

- конфиг Supabase: [supabase/config.toml](/Users/almaz/Documents/New%20project/supabase/config.toml:1)
- миграция склада: [supabase/migrations/20260413002000_init_products.sql](/Users/almaz/Documents/New%20project/supabase/migrations/20260413002000_init_products.sql:1)
- шаблон переменных: [.env.example](/Users/almaz/Documents/New%20project/.env.example:1)

Что нужно сделать дальше:

1. Установить и авторизовать `Supabase CLI`
2. Создать проект в Supabase
3. Вставить ключи в `.env`
4. Применить миграцию

## Web админка

В проекте уже есть `Next.js + Supabase` админка для склада.

Запуск:

1. `npm install`
2. `npm run dev`
3. открыть `http://localhost:3000`

Что умеет:

- добавлять материалы
- добавлять профиль, заглушку и фиксатор
- менять цену
- менять единицу измерения
- менять остаток
- скрывать или активировать позицию

## Как работает логика

Склад делится на 4 категории:

1. Материалы
2. Профиль
3. Заглушка
4. Фиксатор

### 1. Материалы

Клиент создает товар по полям:

- категория: `material`
- коллекция: `Лиссабон`, `София`, `Кармен`, `Памела`, `Black out`
- модель: `01`, `02`, `03` и т.д.
- цена
- единица: `м2` или `метр`
- остаток

Пример:

- Лиссабон 01 - 800 c
- София 01 - 1100 c
- Кармен 01 - 1100 c
- Памела 01 - 1000 c
- Black out 01 - 1300 c

### 2. Профиль

Клиент создает товар по полям:

- категория: `profile`
- название: `Профиль`
- цвет: `антрацит`, `белый`, `коричневый`, `серый`
- цена
- единица: `метр`
- остаток

### 3. Заглушка

Клиент создает товар по полям:

- категория: `cap`
- название: `Заглушка`
- цвет: `антрацит`, `белый`, `коричневый`, `серый`
- цена
- единица: `шт` или `пачка`
- остаток

### 4. Фиксатор

Клиент создает товар по полям:

- категория: `fixer`
- название: `Фиксатор`
- цвет: `антрацит`, `белый`, `коричневый`, `серый`
- цена
- единица: `шт` или `пачка`
- остаток

## Главное

Клиент может сам:

- добавлять новые коллекции
- добавлять новые модели
- выбирать цвет
- менять цену
- выбирать единицу измерения
- вести остаток

Система не зависит от жестко заданного списка товаров.

# Umnyy sklad Eto bazovaya struktura sklada, gde kliyent sam sozdayet tovary bez khardkoda. ## Supabase V proyekt uzhe dobavleny: - konfig Supabase: [supabase/config.toml](/Users/almaz/Documents/New%20project/supabase/config.toml:1) - migratsiya sklada: [supabase/migrations/20260413002000_init_products.sql](/Users/almaz/Documents/New%20project/supabase/migrations/20260413002000_init_products.sql:1) - shablon peremennykh: [.env.example](/Users/almaz/Documents/New%20project/.env.example:1) Chto nuzhno sdelat' dal'she: 1. Ustanovit' i avtorizovat' `Supabase CLI` 2. Sozdat' proyekt v Supabase 3. Vstavit' klyuchi v `.env` 4. Primenit' migratsiyu ## Web adminka V proyekte uzhe yest' `Next.js + Supabase` adminka dlya sklada. Zapusk: 1. `npm install` 2. `npm run dev` 3. otkryt' `http://localhost:3000` Chto umeyet: - dobavlyat' materialy - dobavlyat' profil', zaglushku i fiksator - menyat' tsenu - menyat' yedinitsu izmereniya - menyat' ostatok - skryvat' ili aktivirovat' pozitsiyu ## Kak rabotayet logika Sklad delitsya na 4 kategorii: 1. Materialy 2. Profil' 3. Zaglushka 4. Fiksator ### 1. Materialy Kliyent sozdayet tovar po polyam: - kategoriya: `material` - kollektsiya: `Lissabon`, `Sofiya`, `Karmen`, `Pamela`, `Black out` - model': `01`, `02`, `03` i t.d. - tsena - yedinitsa: `m2` ili `metr` - ostatok Primer: - Lissabon 01 - 800 c - Sofiya 01 - 1100 c - Karmen 01 - 1100 c - Pamela 01 - 1000 c - Black out 01 - 1300 c ### 2. Profil' Kliyent sozdayet tovar po polyam: - kategoriya: `profile` - nazvaniye: `Profil'` - tsvet: `antratsit`, `belyy`, `korichnevyy`, `seryy` - tsena - yedinitsa: `metr` - ostatok ### 3. Zaglushka Kliyent sozdayet tovar po polyam: - kategoriya: `cap` - nazvaniye: `Zaglushka` - tsvet: `antratsit`, `belyy`, `korichnevyy`, `seryy` - tsena - yedinitsa: `sht` ili `pachka` - ostatok ### 4. Fiksator Kliyent sozdayet tovar po polyam: - kategoriya: `fixer` - nazvaniye: `Fiksator` - tsvet: `antratsit`, `belyy`, `korichnevyy`, `seryy` - tsena - yedinitsa: `sht` ili `pachka` - ostatok ## Glavnoye Kliyent mozhet sam: - dobavlyat' novyye kollektsii - dobavlyat' novyye modeli - vybirat' tsvet - menyat' tsenu - vybirat' yedinitsu izmereniya - vesti ostatok Sistema ne zavisit ot zhestko zadannogo spiska tovarov.
2,178
#SmartWarehouse

This is a basic warehouse structure where the customer creates their own products without hardcoding.

## Supabase

The following have already been added to the project:

- Supabase config: [supabase/config.toml](/Users/almaz/Documents/New%20project/supabase/config.toml:1)
- Warehouse migration: [supabase/migrations/20260413002000_init_products.sql](/Users/almaz/Documents/New%20project/supabase/migrations/20260413002000_init_products.sql:1)
- Variable template: [.env.example](/Users/almaz/Documents/New%20project/.env.example:1)

What needs to be done next:

1. Install and authorize the Supabase CLI
2. Create a project in Supabase
3. Insert the keys into `.env`
4. Apply migration

## Web admin panel

The project already includes the `Next.js + Supabase` admin panel for the warehouse.

Launch:

1. `npm install`
2. `npm run dev`
3. Open `http://localhost:3000`

What it can do:

- add materials
- add a profile, placeholder, and retainer
- change the price
- change the unit of measurement
- change the balance
- hide or enable a product item

## How the logic works

The warehouse is divided into 4 categories:

1. Materials
2. Profile
3. Placeholder
4. Retainer

### 1. Materials

The client creates a product by the following fields:

- category: `material`
- collection: `Lisbon`, `Sofia`, `Carmen`, `Pamela`, `Blackout`
- model: `01`, `02`, `03`, etc.
- price
- unit: `m2` or `meter`
- remaining quantity

Example:

- Lisbon 01 - 800 c
- Sofia 01 - 1100 c
- Carmen 01 - 1100 c
- Pamela 01 - 1000 c
- Blackout 01 - 1300 c

### 2. Profile

The client creates a product by the following fields:

- category: `profile`
- name: `Profile`
- color: `anthracite`, `white`, `brown`, `gray`
- price
- unit: `meter`
- remaining quantity

### 3. Cap

The client creates a product by the following fields:

- category: `cap`
- name: `Cap`
- color: `anthracite`, `white`, `brown`, `gray`
- price
- unit: `pcs` or `pack`
- remaining stock

### 4. Fixer

The client creates a product using the following fields:

- Category: `fixer`
- Name: `Fixer`
- Color: `anthracite`, `white`, `brown`, `gray`
- Price
- Unit: `piece` or `pack`
- remaining stock

## Main Features

The client can:

- Add new collections
- Add new models
- Choose a color
- Change the price
- Choose a unit of measurement
- Maintain stock

The system does not rely on a rigidly defined product list.
Send feedback
Translation results available 