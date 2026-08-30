# Владение данными и межсервисные ссылки

## Принцип

Сервис может владеть:
- своими таблицами;
- своими переходами состояний;
- своими правилами валидации;
- своими outbox/входящие события и локальными проекциями.

Сервис не должен создавать внешний ключ БД на таблицу, принадлежащую другому сервису или другой базе данных.

## Основные логические ссылки

| Где хранится | Поле | Кто владеет данными |
|---|---|---|
| Profile | `user_id` | Auth |
| Profile | `department_id` | Department |
| Profile | `skill_id` | каталог навыков Brigade Service |
| Profile | `certificate_file_id/avatar_file_id` | файл |
| Brigade | `department_id` | Department |
| Brigade | `user_id/profile_id/work_profile_id` | Auth/Profile |
| Brigade | проекция `ticket_id/route_id` | Ticket/Routing |
| Ticket | `user_id` | Auth |
| Ticket | `brigade_id` | Brigade |
| Ticket | `asset_id` | Asset |
| Location | `brigade_id` | Brigade |
| Dispatch | ticket/brigade/маршрут IDs | Ticket/Brigade/Routing |
| Routing | `ticket_id/brigade_id` | Ticket/Brigade |
| файл | `resource_type/resource_id` | полиморфная ссылка на ресурс другого домена |
| SLA | ID ticket/department/категория | Ticket/Department/категория Ticket |
| Asset | ticket/brigade/department/пользователь IDs | соответствующие сервисы |

## Зачем это нужно

Это позволяет избежать:
- связи доступности разных сервисов через распределённые внешние ключи;
- жёсткой очередности межсервисных миграций;
- невозможности независимо восстановить отдельный сервис;
- скрытых записей в другой доменный контекст;
- протекания деталей топологии Citus/Patroni в несвязанные сервисы.

Корректные механизмы обеспечения целостности:
- синхронная доменная проверка критичных ссылок при записи;
- асинхронная локальная проекция для интенсивных сценариев чтения;
- периодические задачи сверки там, где допустима согласованность в конечном счёте.
