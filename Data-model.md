# Список сущностей:
1. Geo_region – cущность региона включает в себя следующие атрибуты:
* id: Int – уникальный идентификатор региона
* long_name: String – название региона
2. Season – cущность сезона включает в себя следующие атрибуты:
* id: Int
* season: String
3. Region_days
* regions_days_id: Int
* geo_region_id: Int
* year: Int
* month: Int
* day: Int
4. Region_month
* region_month_id
* geo_region_id: Int
* year: Int
* month: Int
5. Region_season
* region_season_id: Int
* geo_region_id: Int
* year: Int
* season_id: Int
6. Region_year
* region_year_id: Int
* geo_region_id: Int
* year: Int
7. Climate Observation by day
* regions_days_id: Int
* tasmax: Float
* tasmin: Float
rainfall: Integer
8. Climate Observation by month
* region_month_id
* tasmax: Float
* tasmin: Float
* tas: Float
* groundfrost: Float
* snowLying: Float
* psl: Float
* hurs: Float
* sun: Integer
* rainfall: Integer
* sfcWind: Float
* pv: Float
9. Climate Observation by season
* region_season_id: Int
* region_month_id
* tasmax: Float
* tasmin: Float
* tas: Float
* groundfrost: Float
* snowLying: Float
* psl: Float
* hurs: Float
* sun: Integer
* rainfall: Integer
* sfcWind: Float
* pv: Float
10. Climate Observation by year
* region_year_id: Int
* tasmax: Float
* tasmin: Float
* tas: Float
* groundfrost: Float
* snowLying: Float
* psl: Float
* hurs: Float
* sun: Integer
* rainfall: Integer
* sfcWind: Float
* pv: Float
# Оценка объема информации:
### "Чистый" объем:
{

  "regions": [
    {

      "region": 1,
      "years": [
        {

          "year": 2019,
          "climate_variables": {
            "tasmax": 12.0,
            "tasmin": 2.0,
            "tas": 7.0,
            "rainfall": 664.798353434527,
            "sun": 1498.7101420924307,
            "sfcWind": 14.6789,
            "psl": 1014.357119097454,
            "hurs": 83.495420466501146,
            "pv": 7.0879887765,
            "groundfrost": 2345.0987653456,
            "snowLying": 64.72326509446353
          },
          "months": [
            {

              "month": 1,
              "climate_variables": {
                "tasmax": 12.0,
                "tasmin": 2.0,
                "tas": 7.0,
                "rainfall": 664.798353434527,
                "sun": 1498.7101420924307,
                "sfcWind": 14.6789,
                "psl": 1014.357119097454,
                "hurs": 83.495420466501146,
                "pv": 7.0879887765,
                "groundfrost": 2345.0987653456,
                "snowLying": 64.72326509446353,
                "days": [
                      {

                        "day": 1,
                        "climate_variables": {
                          "tasmax": 10.0,
                          "tasmin": 0.0,
                          "rainfall": 664.798353434527
                        }
                      },
                      {
                        "_id": 235465710,
                        "day": 2,
                        "climate_variables": {
                          "tasmax": 12.0,
                          "tasmin": 2.0,
                          "rainfall": 664.798353434527
                        }
                      }
                ]
              }
            }
          ],
          "seasons": [
            {

              "season": 1,
              "climate_variables": {
                "tasmax": 12.0,
                "tasmin": 2.0,
                "tas": 7.0,
                "rainfall": 664.798353434527,
                "sun": 1498.7101420924307,
                "sfcWind": 14.6789,
                "psl": 1014.357119097454,
                "hurs": 83.495420466501146,
                "pv": 7.0879887765,
                "groundfrost": 2345.0987653456,
                "snowLying": 64.72326509446353
              }
            }
          ]
        }
      ]
    }
  ]
}












