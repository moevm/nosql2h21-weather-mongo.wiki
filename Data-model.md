# Схема бд
## SQL:
## MongoDB:
{
_id: \< ObjectId \> <br/>    
region: number <br/>
year: number <br/>
month?: number <br/>
day?: number <br/>
season?: number <br/>
tasmax: number <br/>
tasmin: number <br/>
rainfall: number <br/>
tas?: number <br/>
sun?: number <br/>
sfcWind?: number <br/>
psl?: number <br/>
hurs?: number <br/>
pv?: number <br/>
groundfrost?: number <br/>
snowLying?: number <br/>
}
# Список сущностей:
## SQL:
1. Regions – cущность региона включает в себя следующие атрибуты:
* id: Int – уникальный идентификатор региона(1 - 16)
* region: String – название региона
2. Climate_obseravation_days
* id: Int – уникальный идентификатор сущности.
* date: Date – дата погодного наблюдения.
* tasmax: Float – максимальная температура воздуха, измеренная между 09:00 UTC в день D и 09:00 UTC в день D + 1.
* tasmin: Float – минимальная температура воздуха, измеренная между 09:00 UTC в день D-1 и 09:00 UTC в день D.
* rainfall: Float – общее количество осадков, измеренное между 09:00 UTC в день D и 09:00 в день D + 1. 
3. Climate_obseravation_month
* id: int – уникальный идентификатор сущности.
* month: smallint – количество месяцев, начиная с 1800 года.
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
4. Climate_obseravation_season
* id: int – уникальный идентификатор сущности.
* season: smallint –  количество сезонов, начиная с 1800 года.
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
5. Climate_obseravation_year
* id: int – уникальный идентификатор сущности.
* year: smallint – номер года.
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
# Оценка объема информации:
### "Чистый" объем:
1. Данные о регионах:
    ```
    id – 4B
    region – 30B
    ```

2. Данные о погоде за года
    ```
    year – 4B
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
    month – 4B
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
    season – 4B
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
    date – 4B
    tasmax – 4B
    tasmin – 4B
    rainfall – 4B
    ```
**Mongo**

**MongoDB ("чистый" объем):**

Тогда "чистый" объем информации будет равен 
```
((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying +

12 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

4 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

(12 * 365 * (2020 - 1960) + 16) * (tasmax + tasmin) + (12 * 365 * (2020 - 1891) + 32) * rainfall) * N = 4 426 248 * N 

```
Где N – количество регионов

**MongoDB (фактический объем):**

**Фактический объем информации будет равен** 
```
((2020 - 1862) * id + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying +

(2020 - 1862) * id * 12 + 
12 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

(2020 - 1862) * id * 4 + 
4 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

id * ((2020 - 1862) * 12 * 365 + 32) + 
(12 * 365 * (2020 - 1960) + 16) * (tasmax + tasmin) + (12 * 365 * (2020 - 1891) + 32) * rainfall) * N = 
4 426 248 * N + 2 779 032 * N =  7 205 280 * N 

```

Где N – количество регионов


Избыточность модели данных: 7 205 280 * N / 4 426 248 * N = 1.62785275475

Удельный объем информации: 7 205 280 * 16 = 115 284 480 B


**Направление роста модели**
* По годам

    Climate_Observation_by_year = Y * (id + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying)

Где Y – количество годов 

* По месяцам

    Climate_Observation_by_month = M * (id + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying)

Где M – количество месяцев

* По сезонам 

    Climate_Observation_by_season = S * (id + tasmax + tasmin + tas + rainfall + sun + sfcWind + psl + hurs + pv + groundfrost + snowLying)

Где S – количество сезонов

* По дням

    Climate_Observation_by_day = D * (tasmax + tasmin + rainfall)

Где D – количество дней

* По регионам

    N * (Climate_Observation_by_year + Climate_Observation_by_month + Climate_Observation_by_season + Climate_Observation_by_day)

Где 

* N – количество регионов, 

* Climate_Observation_by_year – климатические наблюдения за года,

* Climate_Observation_by_month – климатические наблюдения за месяца,

* Climate_Observation_by_season – климатические наблюдения за сезоны,

* Climate_Observation_by_day – климатические наблюдения за дни

**SQL**

**SQL ("чистый" объем):**

Чистый объем для sql аналогичен mongodb

**SQL (фактический объем):**

**Фактический объем информации будет равен** 

```
((2020 - 1862) * (regions.id + geo_region_id + year) + 
(2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + 
(2020 - 1969) * sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying +

(2020 - 1862) * 12 * (region_month_id + geo_region_id + year + month)  + 
12 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

(2020 - 1862) * 4 * (region_season_id + geo_region_id + season_id + year)  + 
4 * ((2020 - 1884) * (tasmax + tasmin + tas) + (2020 - 1862) * rainfall + (2020 - 1929) * sun + (2020 - 1969) *
sfcWind + (2020 - 1961) * (psl + hurs + pv + groundfrost) + (2020 - 1971) * snowLying) +

((2020 - 1862) * 12 * 365 + 32) * (region_day_id + geo_region_id + data) + (12 * 365 * (2020 - 1960) + 16) * (tasmax + tasmin) + (12 * 365 * (2020 - 1891) + 32) * rainfall) * N = 12 074 336 * N
```

Избыточность модели данных: 12 074 336 * N / 4 426 248 * N = 2,727894144

Удельный объем информации: 13 450 874 * 16 = 193 189 376 B

Где N – количество регионов

# Запросы: 
## SQL
Получение списка регионов
```
select region from Regions;
```
Пример получение данных погодных наблюдений в период с 2017-03-14 до 2017-03-18 
```
select region, date, tasmax, tasmin, rainfall
    from Regions, Climate_observation_day as observ
    where Regions.id = observ.id_region
              && date >= '2017-03-14'
              && date <= '2017-03-18';
```
Пример фильтрации данных погодных наблюдений по максимальной температуре(tasmax < 12.3), по минимальной температуре (tasmin > 0.4) и продолжительности сияния солнца(sun >= 300) в период с 24200 до 24220 месяца, начиная с 1800 года
```
select region, month, tasmax, tasmin, tas, rainfall, sun, sfcWind, psl, hurs, pv, groundfrost, snowLying
    from Regions, Climate_observation_month as observ
    where Regions.id = observ.id_region
              && month >= 24200
              && month <= 24220
              && tasmax < 12.3
              && tasmin > 0.4
              && sun >= 300
```

Из-за того, что в sql можно проиндексировать уникальные поля, запрос на извлечения данных за временной промежуток упирается только в извлечение данных с жесткого диска. Если нужно отфильтровать данные по определенным значениям, то запрос будет работать O(n), где n длинна временного промежутка, потому что каждую запись нужно будет проверить на соответствие предикату.
## MongoDB
## Пример хранения данных в MongoDB
