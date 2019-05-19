# NoSQL

## Коллекции
Данные хранятся с использованием MongoDB в двух коллекция:
* Mushrooms - коллекция, в которой хранится основной массив записей о грибах
* Suggestions - коллекция, в которую пользователи могут отправить запись на добавление записи в основную коллекцию

## Структура
Документы обладают идентичной структурой:
* _id: ObjectId
* bruises: String ,
* cap_color: String ,
* cap_shape: String ,
* cap_surface: String ,
* gill_attachment: String ,
* gill_color: String ,
* gill_size: String ,
* gill_spacing: String ,
* habitat: String ,
* name: String,
* odor: String ,
* population: String ,
* ring_number: String ,
* ring_type: String ,
* spore_print_color: String ,
* stalk_color_above_ring: String ,
* stalk_color_below_ring: String ,
* stalk_root: String ,
* stalk_shape: String ,
* stalk_surface_above_ring: String ,
* stalk_surface_below_ring: String ,
* veil_color: String ,
* veil_type: String ,
* description: String,
* region: String,
* img: String,

## Объём док-та

V(doc) = summ(V(field))

Fields:
_id - 12b;
22 поля - 1 символ - 44b;
name ~ 15 символов - 30b;
description ~ 30 символов - 60b;
region ~ 3 значения в среднем - 6 символов - 12b;
img ~ 8000+ символов - 16000b;
V(doc) = summ(V(field)) ~ 16158b ~ 15.8Kb;

## Размер коллекций

V(collection) = V(doc) * N, where 
N - size of a single doc

Исходя из [разных](https://en.wikipedia.org/wiki/Mushroom) [источников](http://www.ikonet.com/en/visualdictionary/static/us/edible_mushrooms) фунгусов насчитывается ~ 50'000

V(collection) ~ V(doc) * 50000 ~ 790'000Kb ~ 771.48Mb

## Запросы
N - количество документов в коллекции

### Добавление гриба в основную коллекцию/предложения
Один запрос
Mushrooms.save({name: "Fungus", ...});
Suggestions.save({name: "Лисичка", ...});

### Удаление гриба по _id из основной коллекции/предложений
На _id стоит уникальный индекс, значит количество запросов log2(N)
Mushrooms.deleteOne({"_id": data._id}, ...)
Suggestions.deleteOne({"_id": data._id}, ...)

### Перенос между коллекциями
* Сохранение в основную - один запрос
* Удаление по _id из предложений - log2(N) запросов

### Поиск по имени/региону
На name/region стоит индекс, количество запросов - log2(N)

### Поиск по параметрам
На данный момент - не оптимизировано, поэтому O(N)

# SQL аналог

![Schema](https://i.imgur.com/alaydM3.png)

## Схема
Для хранения потребовалось бы 4 таблицы в четвёртой нормальной форме:
Для каждой из коллекций потребовалось бы:
* Таблица для хранения всех параметров за исключением региона
* Таблица _id, region

При этом пары между собой связаны бы не были.

## Объём данных
N - количество грибов таблице
Аналогичен NoSQL + (24b * N) * 2 - дополнительные две таблицы

## Количество запросов
Для каждого из юз-кейсов увеличивается на log2(n), где n - количество _id в таблице регионов
Для запроса на перенос значения log2(n) + 1

# Вывод:
Использование NoSQL БД выгоднее по ряду причин:
* Поскольку NoSQL позволяет хранить в качестве поля массив, не требуются дополнительные таблицы для хранения регионов
* Ниже количество запросов, ввиду того, что в SQL версии требуется дополнительных log2(n) запросов на получение региона для нужной записи из связанной таблицы
* Горизонтальная скалируемость