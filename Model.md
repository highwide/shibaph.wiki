## User

|column  |type  |null |unique|description|
|:-------|:-----|:----|:-----|:----------|
|name    |string|false|||
|provider|string|false|||
|uid     |string|false|||
|image   |string|false|||

## Practice

|column |type   |null |unique|description  |
|:------|:------|:----|:-----|:------------|
|user_id|integer|false|      |             |
|title  |string |false|      |目標/習慣の名前|
|unit   |string |false|      |単位         |

## DailyProgress

|column      |type   |null |unique|description|
|:-----------|:------|:----|:-----|:----------|
|practice_id |integer|false|      |           |
|done_at     |date   |false|      |いつの進捗か |
|goal        |integer|     |      |達成目標    |
|progress    |integer|     |      |実際の進捗  | 