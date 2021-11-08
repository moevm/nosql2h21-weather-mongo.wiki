# Схема бд
## SQL:
![Схема](https://github.com/moevm/nosql2h21-weather-mongo/blob/main/images/schema_sql.jpg)
## MongoDB:
{<br/> 
_id: \<ObjectId\>    
region: Integer <br/>
year?: Integer <br/>
month?: Integer <br/>
day?: Integer <br/>
season?: Integer <br/>
tasmax?: Double <br/>
tasmin?: Double <br/>
rainfall?: Double <br/>
tas?: Double <br/>
sun?: Double <br/>
sfcWind?: Double <br/>
psl?: Double <br/>
hurs?: Double <br/>
pv?: Double <br/>
groundfrost?: Double <br/>
snowLying?: Double <br/>
}
# Список сущностей:
## SQL:
1. Regions – cущность региона включает в себя следующие атрибуты:
   * id: Tinyint – уникальный идентификатор региона(1 - 16)
   * region: Char(30) – название региона
1. Climate_obseravation_days
   * date: Date – дата погодного наблюдения. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – максимальная температура воздуха, измеренная между 09:00 UTC в день D и 09:00 UTC в день D + 1.
   * tasmin: Float – минимальная температура воздуха, измеренная между 09:00 UTC в день D-1 и 09:00 UTC в день D.
   * rainfall: Float – общее количество осадков, измеренное между 09:00 UTC в день D и 09:00 в день D + 1. 
2. Climate_obseravation_month
   * month: Smallint – количество месяцев, начиная с 1800 года. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – средняя суточная максимальная температура воздуха за календарный месяц.
   * tasmin: Float – средняя дневная минимальная температура воздуха за календарный месяц.
   * tas: Float – среднесуточная средняя температура воздуха за календарный месяц.
   * groundfrost: Float – подсчет дней, когда минимальная температура травы ниже 0 за календарный месяц.
   * snowLying: Float – подсчет дней, когда более 50% территории покрыто снегом в 09:00 UTC за календарный месяц.
   * psl: Float – среднее часовое (или трехчасовое) среднее давление на уровне моря за календарный месяц.
   * hurs: Float – средняя почасовая (или трехчасовая) относительная влажность за календарный месяц.
   * pv: Float – cреднее почасовое (или трехчасовое) давление пара за календарный месяц.
   * sun: Float – продолжительность яркого солнечного сияния в течение месяца.
   * rainfall: Float – общее количество осадков за календарный месяц.
   * sfcWind: Float – средняя часовая скорость ветра на высоте 10 м над уровнем земли за месяц.
3. Climate_obseravation_season
   * season: Smallint –  количество сезонов, начиная с 1800 года. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – средняя суточная максимальная температура воздуха за сезон.
   * tasmin: Float – средняя дневная минимальная температура воздуха за сезон.
   * tas: Float  – среднесуточная средняя температура воздуха за сезон.
   * groundfrost: Float – подсчет дней, когда минимальная температура травы ниже 0 за сезон.
   * snowLying: Float – подсчет дней, когда более 50% территории покрыто снегом в 09:00 UTC за сезон.
   * psl: Float – среднее часовое (или трехчасовое) среднее давление на уровне моря за сезон.
   * hurs: Float – средняя почасовая (или трехчасовая) относительная влажность за сезон.
   * pv: Float – cреднее почасовое (или трехчасовое) давление пара за сезон.
   * sun: Float – продолжительность яркого солнечного сияния в течение сезона.
   * rainfall: Float – общее количество осадков за сезон.
   * sfcWind: Float – средняя часовая скорость ветра на высоте 10 м над уровнем земли за сезон.
4. Climate_obseravation_year
   * year: Smallint – номер года. Используется как уникальный идентификатор.
   * id_region: Tinyint - поле идентификатора региона
   * tasmax: Float – средняя суточная максимальная температура воздуха за год.
   * tasmin: Float – средняя дневная минимальная температура воздуха за год.
   * tas: Float  – среднесуточная средняя температура воздуха за год.
   * groundfrost: Float – подсчет дней, когда минимальная температура травы ниже 0 за год.
   * snowLying: Float – подсчет дней, когда более 50% территории покрыто снегом в 09:00 UTC за год.
   * psl: Float – среднее часовое (или трехчасовое) среднее давление на уровне моря за год.
   * hurs: Float – средняя почасовая (или трехчасовая) относительная влажность за год.
   * pv: Float – cреднее почасовое (или трехчасовое) давление пара за год.
   * sun: Float – продолжительность яркого солнечного сияния в течение года.
   * rainfall: Float – общее количество осадков за календарный год.
   * sfcWind: Float – средняя часовая скорость ветра на высоте 10 м над уровнем земли за год.
## MongoDB:
Каждое погодное наблюдение представляет собой отдельный документ, в котором одно из полей {year | season | month | day} отвечает за период погодных наблюдений. При этом сезон, месяц и день хранятся в виде количества сезонов, месяцев или дней, прошедших с 1800 года. У документа может быть любое подмножество полей из множества {tasmax, tasmin, tas, rainfall, sun, sfcWind,psl, hurs, pv, groundfrost, snowLying}, которое отвечает за конкретные погодные наблюдения.
# Оценка объема информации:
### "Чистый" объем:
1. Данные о регионах:
    ```
    region – 30B
    ```
2. Данные о погоде за года
    ```
    tasmax – 4B
    tasmin – 4B
    tas – 4B
    rainfall – 4B
    sun – 4B
    sfcWind – 4B
    psl – 4B
    hurs – 4B
    pv – 4B
    groundfrost – 4B
    snowLying – 4B
    ```
3. Данные о погоде за месяца
    ```
    tasmax – 4B
    tasmin – 4B
    tas – 4B
    rainfall – 4B
    sun – 4B
    sfcWind – 4B
    psl – 4B
    hurs – 4B
    pv – 4B
    groundfrost – 4B
    snowLying – 4B
    ```
4. Данные о погоде за сезоны
    ```
    tasmax – 4B
    tasmin – 4B
    tas – 4B
    rainfall – 4B
    sun – 4B
    sfcWind – 4B
    psl – 4B
    hurs – 4B
    pv – 4B
    groundfrost – 4B
    snowLying – 4B
    ```
5. Данные о погоде за дни
    ```
    tasmax – 4B
    tasmin – 4B
    rainfall – 4B
    ```
**"Чистый" объем:**

Тогда "чистый" объем информации, посчитанный на реальных данных, будет равен 
```
(
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying +

12 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

4 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

(12 * 365 * (2020 - 1960) + 16) * (tasmax + tasmin) + (12 * 365 * (2020 - 1891) + 32) * rainfall
) *  16 = 4 426 248 * 16 = 70 819 968 B
```

Тогда "чистый" объем информации, посчитанный в общем виде
```
X * (tasmax + tasmin + tas + psl + hurs + pv + groundfrost + snowLying + sun + sfcWind + rainfall) + Y * (tasmax + tasmin + rainfall) =
X * 44 + Y * 12
```
Где 
* X – количество записей о tasmaх, tasmin, tas, psl, hurs, pv, groundfrost, snowLying, sun, sfcWind, rainfall
* Y – количество записей о tasmaх, tasmin, rainfall

**Mongo**

**MongoDB (фактический объем):**

**Фактический объем информации, посчитанный на реальный данных, будет равен** 
```
(
(2020 - 1862) * (__id + region + year) + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying +

12 * 
(
(2020 - 1862) * (__id + region + month) + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying
) +

4 * 
(
(2020 - 1862) * (__id + region + season) + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying
) +

(__id + region + day) * ((2020 - 1862) * 12 * 365 + 32) + 
(12 * 365 * (2020 - 1960) + 16) * (tasmax + tasmin) + (12 * 365 * (2020 - 1891) + 32) * rainfall
) 
* N(=16) = (11104 + 133248 + 44416 + 18204176) * 16 = 18 392 944 * 16 = 294 287 104 B

```
Где N – количество регионов

Фактический объем в mongoDB 294 287 104 B 

Фактический объем в mongoDB в общем виде 
```
X * (__id + region + {year | season | month | day} + tasmax + tasmin + tas + psl + hurs + pv + groundfrost + snowLying + sun + sfcWind + rainfall) + Y * (tasmax + tasmin + rainfall + __id + region + {year | season | month | day}) = X * 64 + Y * 32
```
Где 

* X – количество записей о tasmaх, tasmin, tas, psl, hurs, pv, groundfrost, snowLying, sun, sfcWind, rainfall

* Y – количество записей о tasmaх, tasmin, rainfall

Избыточность модели данных:  294 287 104 B / 70 819 968 B = 4.1554255432592119

Избыточность модели данных в общем виде:  (X * 64 + Y * 32) / (X * 44 + Y * 12) = (X * 16 + Y * 8) / (X * 11 + Y * 3)

Где 

* X – количество записей о tasmaх, tasmin, tas, psl, hurs, pv, groundfrost, snowLying, sun, sfcWind, rainfall

* Y – количество записей о tasmaх, tasmin, rainfall

**Направление роста модели**
* По годам

    Climate_Observation_year = Y * (_id + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где Y – количество годов 

* По месяцам

    Climate_Observation_month = M * (_id + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где M – количество месяцев

* По сезонам 

    Climate_Observation_season = S * (_id + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где S – количество сезонов

* По дням

    Climate_Observation_day = D * (tasmax + tasmin + rainfall), где D – количество дней

* По регионам

    N * (Climate_Observation_year + Climate_Observation_month + Climate_Observation_season + Climate_Observation_day)

Где 

* N – количество регионов, 

* Climate_Observation_year – климатические наблюдения за года,

* Climate_Observation_month – климатические наблюдения за месяца,

* Climate_Observation_season – климатические наблюдения за сезоны,

* Climate_Observation_day – климатические наблюдения за дни

**SQL**

**SQL (фактический объем):**

**Фактический объем информации будет равен** 
```
(
((2020 - 1862) * (year + id_region) + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

12 * (
(2020 - 1862) * (month + id_region)  + 
((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying)
) +

4 * (
(2020 - 1862) * (season + id_region)  + 
((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying)
) +

(((2020 - 1862) * 12 * 365 + 32) * (date + id_region) + ((2020 - 1960) * 12 * 365 + 16) * (tasmax + tasmin) + 
((2020 - 1891) * 12 * 365 + 32) * rainfall)

) * N = (4446 + 53352 + 17784 + 6438952) * 16 =  104 232 544 B
```


Фактический объем информации: 104 232 544 B

Фактический объем информации в общем виде: 
``` 
X * (id_region + {year | season | month | day} + tasmax + tasmin + tas + psl + hurs + pv + groundfrost + snowLying + sun + sfcWind + rainfall) + Y * (tasmax + tasmin + rainfall + id_region + {year | season | month | day}) = X * 49 + Y * 16
```

Где 
* X – количество записей о tasmaх, tasmin, tas, psl, hurs, pv, groundfrost, snowLying, sun, sfcWind, rainfall
* Y – количество записей о tasmaх, tasmin, rainfall

Избыточность модели данных: 104 232 544 B  / 70 819 968 B = 1.4717959770893994

Избыточность модели данных в общем виде:  (X * 49 + Y * 16) / (X * 44 + Y * 12) 
Где 
* X – количество записей о tasmaх, tasmin, tas, psl, hurs, pv, groundfrost, snowLying, sun, sfcWind, rainfall
* Y – количество записей о tasmaх, tasmin, rainfall

**Направление роста модели**
* По годам

    Climate_observation_year = Y * (year + id_region + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где Y – количество годов 

* По месяцам

    Climate_observation_month = M * (month + id_region + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где M – количество месяцев 

* По сезонам 

    Climate_observation_season = S * (season + id_region + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying), где S – количество сезонов

* По дням

    Climate_observation_day = D * (date + id_region + tasmax + tasmin + rainfall), где D – количество дней 

* По регионам

    N * (Climate_observation_year + Climate_observation_month + Climate_observation_season + Climate_observation_day)

Где 

* N – количество регионов, 

* Climate_observation_year – климатические наблюдения за года,

* Climate_observation_month – климатические наблюдения за месяца,

* Climate_observation_season – климатические наблюдения за сезоны,

* Climate_observation_day – климатические наблюдения за дни

# Запросы: 
## SQL
Получение списка регионов
```
select region 
    from Regions;
```
Пример получения данных погодных наблюдений в период с 2017-03-14 по 2017-03-18 для Лондона.
```
select date, tasmax, tasmin, rainfall
    from Climate_observation_day as observ
    where date >= '2017-03-14'
              && date <= '2017-03-18'
              && id_region = (select DISTINCT Regions.id
                                from Regions
                                where Regions.region = 'London');
```
Пример фильтрации данных погодных наблюдений по максимальной температуре(tasmax < 12.3), по минимальной температуре (tasmin > 0.4) и продолжительности сияния солнца(sun >= 300) в период с 24200 до 24220 месяца, начиная с 0 года(с августа 2016 года по апрель 2018). Для Восточной Шотландии.
```
select region, month, tasmax, tasmin, tas, rainfall, sun, sfcWind, psl, hurs, pv, groundfrost, snowLying
    from Regions, Climate_observation_month as observ
    where Regions.id = 3 && id_region = 3
              && month >= 24200
              && month <= 24220
              && tasmax < 12.3
              && tasmin > 0.4
              && sun >= 300;
```

Из-за того, что в sql можно проиндексировать уникальные поля, запрос на извлечения данных за временной промежуток упирается только в извлечение данных с жесткого диска. Если нужно отфильтровать данные по определенным значениям, то запрос будет работать O(n), где n длинна временного промежутка, потому что каждую запись нужно будет проверить на соответствие предикату.
## MongoDB
Пример получения обобщеных данных для каждого региона за 2017 год.
```
db.weathers.find({year: 2017})
```
Пример получения обобщеных данных для каждого региона за все доступные года.
```
db.weathers.find({month: null, season: null})
```
Пример получения данных погодных наблюдений в период с 2017-03-14 по 2017-03-18 для Лондона.
```
db.weathers.find({day: {$gte: 79330, $lt: 79334}, region: 4})
```
Пример фильтрации данных погодных наблюдений по максимальной температуре(tasmax < 12.3), по минимальной температуре (tasmin > 0.4) и продолжительности сияния солнца(sun >= 30) в период с 2600 до 2620 месяца, начиная с 1800 года(с августа 2016 года по апрель 2018). Для Восточной Шотландии.
```
db.weathers.find({region: 3, tasmax: {$lt: 12.3}, tasmin: {$gt: 0.4}, sun: {$gte: 30}, month: {$gte: 2600, $lt: 2620}}).count()
```

Благодаря тому, что mongodb позволяет индексировать только те записи, в которых поле действительно есть, мы можем сделать 4 индекса(year, season, month или day) и значительно ускорить выполнение запросов. Таким образом, скорость выполнения запросов будет примерно такая же, как и в SQL.
# Пример хранения данных
## MongoDB
![ПримерSQL](https://github.com/moevm/nosql2h21-weather-mongo/blob/main/images/examples_mongo.jpg)
## SQL
![ПримерMongoDB](https://github.com/moevm/nosql2h21-weather-mongo/blob/main/images/examples_sql.jpg)

# Вывод

Если сравнивать mongoDB и SQL, то скорость поиска и извлечения данных будет примерно одинаковая (O(n)), такая в обеих базах данных данные проиндексированы.
Для нашего датасета было бы удобнее пользоваться mongoDB, потому что многие параметры погодных наблюдений 
в датасете присутствуют не для всех периодов, соответственно SQL заполняет такие поля null, тратит на это память и 
такие поля впоследствии придется дополнительно обрабатывать на бэкенде.
Но в mongoDB невозможно точно настроить типы данных для полей коллекции, таким образом mongoDB занимает больше памяти(294 287 104 B против 104 232 544 B в SQL).