# Отчёт по активности платформ и источников перехода

## Описание проекта
Нужно понять, как пользователи на разных платформах взаимодействуют со
страницами сайта и приложения и как это влияет на активность. Для этого
по каждой паре (platform, referrer) считаем события, уникальных пользователей,
среднее событий на пользователя и долю событий без referrer, а также
определяем самую и наименее активную платформу.

## Схема данных
Таблица `tools_shop.events`:

| Поле | Тип | Описание |
|---|---|---|
| `event_id` | bigint | ID события |
| `user_id` | bigint | ID пользователя |
| `platform` | text | Платформа (web / mobile / ...) |
| `referrer` | text | Источник перехода, `NULL` — прямой заход |

## Метрики
| Метрика | Формула |
|---|---|
| `total_events` | `COUNT(*)` по группе `(platform, referrer)` |
| `unique_users` | `COUNT(DISTINCT user_id)` |
| `avg_events_per_user` | `total_events / unique_users` (float) |
| `empty_referrer_share` | пустые `referrer` по платформе / события группы |
| `most_active_platform` | платформа с max `SUM(total_events)` |
| `least_active_platform` | платформа с min `SUM(total_events)` |

### Почему `empty_referrer_share` может быть больше 1
Пустые referrer считаются по всей платформе, а события — по паре
(platform, referrer). Поэтому значение может быть больше 1.

## SQL

```sql
WITH event_data AS (
    SELECT
        platform,
        referrer,
        COUNT(*) AS total_events,
        COUNT(DISTINCT user_id) AS unique_users,
        ((COUNT(*))::float / COUNT(DISTINCT user_id)) AS avg_events_per_user       
    FROM tools_shop.events
    GROUP BY platform, referrer
),
most_active_platform AS (
    SELECT platform
    FROM event_data
    GROUP BY platform
    ORDER BY SUM(total_events) DESC
    LIMIT 1
),
least_active_platform AS (
    SELECT platform
    FROM event_data
    GROUP BY platform
    ORDER BY SUM(total_events) ASC
    LIMIT 1
),
empty_referrer_stats AS (
    SELECT 
        platform,
        COUNT(*) AS total_empty_events
    FROM tools_shop.events
    WHERE referrer IS NULL
    GROUP BY platform
)
SELECT 
    ed.platform,
    ed.referrer,
    total_events,
    unique_users,
    avg_events_per_user,
    COALESCE(ers.total_empty_events, 0)::float / total_events AS empty_referrer_share,
    (SELECT platform FROM most_active_platform) AS most_active_platform,
    (SELECT platform FROM least_active_platform) AS least_active_platform
FROM event_data AS ed 
LEFT JOIN empty_referrer_stats AS ers ON ed.platform = ers.platform
ORDER BY platform, referrer;
```

## Пример результата
| platform | referrer | total_events | unique_users | avg_events_per_user | empty_referrer_share | most_active_platform | least_active_platform |
|---|---|---|---|---|---|---|---|
| android | home | 14515 | 3789 | 3.83083 | 0.0346538 | web | iOS |
| android | item_page | 14449 | 3756 | 3.84691 | 0.0348121 | web | iOS |
| android | user_wishlist | 14535 | 3801 | 3.82399 | 0.0346061 | web | iOS |
| android | NULL | 503 | 496 | 1.01411 | 1 | web | iOS |
| iOS | google_search | 14526 | 3823 | 3.79963 | 0.0378631 | web | iOS |
| iOS | home | 14374 | 3693 | 3.89223 | 0.0382635 | web | iOS |
| iOS | shopping_cart | 14082 | 3703 | 3.80286 | 0.039057 | web | iOS |
| iOS | NULL | 550 | 538 | 1.0223 | 1 | web | iOS |
| mobile web | home | 14737 | 3811 | 3.86696 | 0.0336568 | web | iOS |
| mobile web | promo_email_click | 13895 | 3687 | 3.76865 | 0.0356963 | web | iOS |
| mobile web | shopping_cart | 14732 | 3809 | 3.86768 | 0.0336682 | web | iOS |
| mobile web | NULL | 496 | 484 | 1.02479 | 1 | web | iOS |
| web | google_search | 14725 | 3868 | 3.80688 | 0.104516 | web | iOS |
| web | home | 43365 | 11225 | 3.86325 | 0.0354895 | web | iOS |
| web | item_page | 15011 | 3854 | 3.89491 | 0.102525 | web | iOS |
| web | promo_email_click | 14642 | 3785 | 3.86843 | 0.105109 | web | iOS |
| web | shopping_cart | 30210 | 7782 | 3.88204 | 0.0509434 | web | iOS |
| web | user_wishlist | 14988 | 3889 | 3.85395 | 0.102682 | web | iOS |
| web | NULL | 1539 | 1517 | 1.0145 | 1 | web | iOS |

## Выводы

- **web — самая активная платформа**, **iOS — наименее активная**.
- На web основной трафик идёт с **home** и **shopping_cart**; на остальных
  платформах источники распределены равномерно.
- **Прямой заход (referrer IS NULL)** — малая доля событий (~1%), но
  `avg_events_per_user` для него ~1.0 против ~3.8 для источников с referrer:
  пользователи с referrer совершают почти в 4 раза больше событий.
