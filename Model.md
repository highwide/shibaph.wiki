## User

|column|type  |key|description|
|:-----|:-----|:-:|:----------|
|name  |string|   ||
||||

## Practice

|column |type   |key|description  |
|:------|:------|:-:|:------------|
|user_id|integer|   |             |
|title  |string |   |目標/習慣の名前|
|unit   |string |   |単位         |

## DailyProgress

|column      |type   |key|description|
|:-----------|:------|:-:|:----------|
|practice_id |integer| * |           |
|done_at     |date   | * |いつの進捗か |
|goal        |integer|   |達成目標    |
|progress    |integer|   |実際の進捗  | 