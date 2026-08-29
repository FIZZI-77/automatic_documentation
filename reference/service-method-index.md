# Service Method Index

> High-level method catalogue. Detailed preconditions, side effects and diagrams are on each service page.

| Service | Main application/service methods |
|---|---|
| [Auth](../services/auth.md) | Register, Login, Refresh, Logout, LogoutAll, GetUserAuthInfo, GetJWKS, ChangePassword, SendVerification, VerifyEmail, RequestPasswordReset, ResetPassword |
| [Profile](../services/profile.md) | UserProfile CRUD; WorkProfile lifecycle; ResolveWorkingDepartment; CheckProfileCanJoinBrigade; certification lifecycle; effective skill grants/checks |
| [Department](../services/department.md) | Create, Get, List, Update, Delete/Archive Department |
| [Brigade](../services/brigade.md) | Brigade lifecycle, members, member availability, skills, schedule, zones, GetAvailableBrigades, CheckBrigadeCanHandleTicket |
| [Ticket](../services/ticket.md) | Ticket CRUD/lifecycle, AssignBrigade, category CRUD, work reports |
| [Location](../services/location.md) | RecordPosition, GetCurrentLocation(s), ListPositionHistory, FindNearbyBrigades, DetectLostSignals, GeoZone CRUD/check |
| [Routing](../services/routing.md) | BuildRoute, BuildMatrix, RankCandidates, Create/Get/Recalculate/SetStatus/List Routes |
| [Dispatch](../services/dispatch.md) | Preview, Reserve, Confirm, AutoDispatch, Get, List, Cancel |
| [File](../services/file.md) | CreateUpload, Confirm, Link, Download, Delete, List |
| [SLA](../services/sla.md) | Rule CRUD/list, Get/List TicketSLA, history, Consume, CheckDeadlines |
| [Notification](../services/notification.md) | Consume, inbox read APIs, preferences, devices, templates, deliveries |
| [Audit](../services/audit.md) | Consume, Get, List |
| [Analytics](../services/analytics.md) | Consume, Overview, SLA, Breakdown, Daily, AssetSummary |
| [Report](../services/report.md) | Create, Get, List, Cancel, Retry, Download, ProcessNext |
| [Asset](../services/asset.md) | Create/Get/Update/List, ChangeStatus, Nearby, Incident, Repair, Inspection, CreatePlan, Due, Prediction, Recalculate |
