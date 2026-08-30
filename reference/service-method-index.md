# Индекс методов сервисов

> Сводный каталог методов. Подробные предварительные условия, побочные эффекты и диаграммы приведены на странице каждого сервиса.

| сервис | основной приложение/Методы сервиса |
|---|---|
| [Auth](../services/auth.md) | Register, Login, Refresh, Logout, LogoutAll, GetUserAuthInfo, GetJWKS, ChangePassword, SendVerification, VerifyEmail, RequestPasswordReset, ResetPassword |
| [Profile](../services/profile.md) | UserProfile CRUD; WorkProfile жизненный цикл; ResolveWorkingDepartment; CheckProfileCanJoinBrigade; сертификат жизненный цикл; effective назначения навыков/проверки |
| [Department](../services/department.md) | создание, Get, List, обновление, удаление/архив Department |
| [Brigade](../services/brigade.md) | Brigade жизненный цикл, участники, участник доступность, навыки, schedule, zones, GetAvailableBrigades, CheckBrigadeCanHandleTicket |
| [Ticket](../services/ticket.md) | Ticket CRUD/жизненный цикл, AssignBrigade, категория CRUD, рабочий reports |
| [Location](../services/location.md) | RecordPosition, GetCurrentLocation(s), ListPositionHistory, FindNearbyBrigades, DetectLostSignals, GeoZone CRUD/проверка |
| [Routing](../services/routing.md) | BuildRoute, BuildMatrix, RankCandidates, создание/Get/Recalculate/SetStatus/List Маршруты |
| [Dispatch](../services/dispatch.md) | Preview, Reserve, Confirm, AutoDispatch, Get, List, Cancel |
| [файл](../services/file.md) | CreateUpload, Confirm, ссылка, скачивание, удаление, List |
| [SLA](../services/sla.md) | правило CRUD/list, Get/List TicketSLA, история, Consume, CheckDeadlines |
| [Notification](../services/notification.md) | Consume, входящие события чтение APIs, настройки, устройства, шаблоны, доставки |
| [аудит](../services/audit.md) | Consume, Get, List |
| [аналитика](../services/analytics.md) | Consume, сводка, SLA, разбивка, дневной, AssetSummary |
| [Report](../services/report.md) | создание, Get, List, Cancel, повторная попытка, скачивание, ProcessNext |
| [Asset](../services/asset.md) | создание/Get/обновление/List, ChangeStatus, Nearby, инцидент, ремонт, осмотр, CreatePlan, Due, Prediction, Recalculate |
