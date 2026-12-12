# Модель данных рекомендаций RTL-05

Вариант Б из ОМ2 отделяет подготовленные данные от журнала решений. В ОМ3 демонстрируем корзину сайта (`WEB`, `CART`) на тестовых профилях. Гостевой сценарий, карточка товара (`PDP`) и приложение (`APP`) остаются в правилах пилота.

```mermaid
erDiagram
    pilot_assignment ||--o{ interest_signal : assignment_id
    pilot_assignment |o--o{ recommendation_decision : assignment_id
    recommendation_decision ||--o{ decision_item : decision_id
    campaign_rule |o--o{ decision_item : "rule_id, rule_version"
    product_ref ||--o{ decision_item : product_id
    product_ref ||--o{ co_purchase_pair : anchor_id
    product_ref ||--o{ co_purchase_pair : candidate_id
    placement_config
```

| Сущность | Поля и логические типы | Ключи и ограничения |
| --- | --- | --- |
| `pilot_assignment` | `assignment_id UUID`, `pilot_key VARCHAR(32)`, `customer_ref UUID`, `cohort VARCHAR(8)`, `assigned_at TIMESTAMPTZ` | PK `assignment_id`. UNIQUE `(pilot_key, customer_ref)`. Группа `TEST` или `CONTROL` закреплена за профилем на весь пилот. |
| `interest_signal` | `assignment_id UUID`, `category_id BIGINT`, `score NUMERIC(6,3)`, `valid_until TIMESTAMPTZ` | PK `(assignment_id, category_id)`. Внешний ключ `assignment_id` ведёт к `pilot_assignment`. |
| `product_ref` | `product_id BIGINT`, `popular_rank INTEGER`, `snapshot_at TIMESTAMPTZ` | PK `product_id`. Актуальную доступность, категорию и ограничения возвращает каталог. |
| `co_purchase_pair` | `anchor_id BIGINT`, `candidate_id BIGINT`, `pair_count BIGINT`, `computed_at TIMESTAMPTZ` | PK `(anchor_id, candidate_id)`. Оба ID ссылаются на `product_ref.product_id`. Обязательны `anchor_id <> candidate_id` и `pair_count > 0`. |
| `campaign_rule` | `rule_id UUID`, `version INTEGER`, `offer_id UUID`, `surface VARCHAR(12)`, `category_id BIGINT`, `active_from TIMESTAMPTZ`, `active_to TIMESTAMPTZ` | PK `(rule_id, version)`. Для корзины применяется действующая версия правила `CART`. |
| `placement_config` | `scope VARCHAR(12)`, `show_enabled BOOLEAN`, `version INTEGER`, `effective_at TIMESTAMPTZ`, `snapshot_at TIMESTAMPTZ` | PK `scope`. Настройки `GLOBAL`, `CART`, `PDP` независимы от акций. Для корзины показ должны разрешить и `GLOBAL`, и `CART`. |
| `recommendation_decision` | `decision_id UUID`, `request_id UUID`, `assignment_id UUID`, `customer_ref UUID`, `channel VARCHAR(8)`, `surface VARCHAR(12)`, `reason_code VARCHAR(32)`, `consent_granted BOOLEAN`, `opt_out BOOLEAN`, `age_band VARCHAR(8)`, `checked_at TIMESTAMPTZ`, `decided_at TIMESTAMPTZ`, `expires_at TIMESTAMPTZ` | PK `decision_id`. UNIQUE `request_id`. Ссылка на `pilot_assignment` необязательна. Для гостя допустим `customer_ref = NULL`. Если проверки CRM не было, её четыре поля могут быть `NULL`. При пустой выдаче `expires_at = NULL`. |
| `decision_item` | `decision_id UUID`, `rank SMALLINT`, `product_id BIGINT`, `rule_id UUID`, `rule_version INTEGER`, `sensitive BOOLEAN`, `age_18_plus BOOLEAN` | PK `(decision_id, rank)`. UNIQUE `(decision_id, product_id)`. Ранг от 1. Обязательны ссылки на решение и товар. Пара `(rule_id, rule_version)` ссылается на `campaign_rule(rule_id, version)` либо оба поля равны `NULL`. |

Для прототипа первые шесть сущностей можно заполнить тестовыми данными вместо загрузок из DWH и системы кампаний. Ответы CRM и каталога можно имитировать. При `opt_out = true` витрина полностью скрывает полку, включая популярные товары.

В SQLite сохраняем `recommendation_decision` и все связанные `decision_item` одной транзакцией до ответа API. При штатном пропуске сохраняем решение с причиной без позиций. Если в SQLite включены внешние ключи на справочники, соответствующие тестовые записи загружаем до записи решений.

Фактический показ фиксирует витрина после отрисовки. Событие `impression` связывается с решением по `decision_id`. При повторной доставке сохраняется исходный `event_id`.

[Контракт API](contract.md)
