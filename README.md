# VGTimes: Second chances on Steam — open data

One row per game: 7,794 Steam games whose first two calendar months of user reviews held at least 100 reviews, first reviews between December 2013 and December 2024, delisted games included. Source: monthly Steam review history (all reviews, including key activations), collected on 21 December 2026 (reviews through November 2026). Methodology: `METHODOLOGY-EN.md`.

Article (Russian): https://vgtimes.ru/articles/178437-provalnye-igry-v-steam-issledovanie.html

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, including commercially, with attribution: **Anastasiia Sokolova, VGTimes, "Second chances on Steam" (2026)**, with a link to the article.

## Columns

| Column | Meaning |
|---|---|
| steam_appid | Steam app ID |
| name | Game title |
| in_store_dataset_2026 | 1 = present in the Steam store dataset as of February 2026; 0 = found only through Wikidata, older dataset snapshots or SteamSpy (mostly delisted games; for the 133 bad launches in cohort A, a store-page check on December 21, 2026 confirmed 123 as delisted) |
| first_review_month | First month with reviews (YYYY-MM); month 1 of the game's timeline |
| cohort | A_2019-12_to_2024-12 = headline sample, launched after Steam began prompting for reviews (the prompts came with the new Steam library, released on October 30, 2019); B_2013-12_to_2017-11 = the whole 24-month window closed before the prompt; C_2017-12_to_2019-09 = transition: launched before the prompt, check window (months 13–24) partly or entirely after it; X_2019-10_to_2019-11_excluded = first reviews in October–November 2019, so the two launch months overlap the prompt rollout; left out of all cohorts |
| launch_reviews_m1_2 | Reviews in months 1–2 |
| launch_positive_reviews_m1_2 | Positive reviews in months 1–2 |
| bad_launch_under_70 | 1 if fewer than 70% of month 1–2 reviews were positive (exact share, not the rounded column below) |
| launch_positive_pct | Positive share in months 1–2, rounded to 0.1 |
| m3_6_reviews, m3_6_positive_pct | Reviews and positive share in months 3–6 |
| m13_24_reviews, m13_24_positive_pct | Reviews and positive share in months 13–24 |
| outcome_m13_24 | For bad launches: recovered_80plus (80%+ on 30+ reviews), improved_70_80, below_70, too_few_reviews (under 30 reviews in months 13–24). launch_70plus = not a bad launch |
| all_reviews_to_2026_11, all_positive_pct_to_2026_11 | All reviews through November 2026 and their positive share |

## Other files

- `vgtimes-steam-monthly-reviews.csv.gz` (gzip) — the monthly review history behind the table: one row per game per month from the first review month (`month_index` = 1) through November 2026; `positive` and `negative` are reviews posted that month (all reviews, including key activations; months without reviews are zeros). Enough to rebuild every window in the table, the six-month test and the Kaplan–Meier curve.
- `vgtimes-steam-update-events.csv` — developer-labeled updates from each game's Steam events feed: date (UTC) and type (12 patch, 13 regular update, 14 major update). Collected for the 1,518 bad launches only; post titles are not included.
- `METHODOLOGY-EN.md`, `METODIKA.md` — methodology in English and Russian.

## Reproducing the headline figure

Filter `cohort = A_2019-12_to_2024-12` and `bad_launch_under_70 = 1`: 814 games; `outcome_m13_24 = recovered_80plus`: 62 (7.6%). Same filter for the other cohorts: B — 401 bad launches, 28 recovered (7.0%); C — 287 and 45 (15.7%). Thresholds are applied to exact shares; rounded percentages near 70% and 80% can look like the boundary value.

---

# VGTimes: второй шанс в Steam — открытые данные

Одна строка на игру: 7 794 игры Steam, у которых за первые два календарных месяца набралось 100+ отзывов, первые отзывы — с декабря 2013 по декабрь 2024 года, снятые с продажи игры включены. Источник — помесячная история отзывов Steam (все отзывы, включая активации ключей), собрана 21 декабря 2026 года (отзывы по ноябрь 2026 года включительно). Методика — `METODIKA.md`.

Статья: https://vgtimes.ru/articles/178437-provalnye-igry-v-steam-issledovanie.html. Методика: `METODIKA.md`.

Автор — Анастасия Соколова (VGTimes). Лицензия CC BY 4.0: можно свободно использовать, в том числе в коммерческих целях, со ссылкой на автора, VGTimes и статью.

Помесячная история отзывов — в `vgtimes-steam-monthly-reviews.csv.gz` (gzip) (строка на игру и месяц, с первого месяца отзывов по ноябрь 2026 года), отмеченные обновления из ленты событий Steam (дата и тип: 12 — патч, 13 — обновление, 14 — крупное обновление; собраны только для 1 518 провальных игр) — в `vgtimes-steam-update-events.csv`.

Колонки — в таблице выше. Главная цифра воспроизводится так: `cohort = A_2019-12_to_2024-12` и `bad_launch_under_70 = 1` — 814 игр, из них `recovered_80plus` — 62 (7,6%). Так же для других когорт: B — 401 провальная игра, 28 спасённых (7,0%); C — 287 и 45 (15,7%). Когорта X (первые отзывы в октябре–ноябре 2019 года: два стартовых месяца захватывают запуск просьбы Steam) не входит ни в одну когорту (A, B, C), но учтена в общих числах по всем годам (7 794 игры). Пороги применяются к точным долям, поэтому округлённые проценты около 70 и 80% могут выглядеть как пограничное значение.
