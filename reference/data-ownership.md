# Data Ownership & Cross-Service References

## Principle

A service can own:
- its tables;
- its state transitions;
- its validation rules;
- its outbox/inbox/projections.

A service must not enforce a database FK to a table owned by another service/database.

## Important logical references

| Stored by | Field | Owned by |
|---|---|---|
| Profile | `user_id` | Auth |
| Profile | `department_id` | Department |
| Profile | `skill_id` | Brigade skill catalogue |
| Profile | `certificate_file_id/avatar_file_id` | File |
| Brigade | `department_id` | Department |
| Brigade | `user_id/profile_id/work_profile_id` | Auth/Profile |
| Brigade | projected `ticket_id/route_id` | Ticket/Routing |
| Ticket | `user_id` | Auth |
| Ticket | `brigade_id` | Brigade |
| Ticket | `asset_id` | Asset |
| Location | `brigade_id` | Brigade |
| Dispatch | ticket/brigade/route IDs | Ticket/Brigade/Routing |
| Routing | `ticket_id/brigade_id` | Ticket/Brigade |
| File | `resource_type/resource_id` | polymorphic external domain resource |
| SLA | ticket/department/category IDs | Ticket/Department/Ticket category |
| Asset | ticket/brigade/department/user IDs | respective services |

## Why

This avoids:
- distributed FK availability coupling;
- cross-service migration ordering;
- impossible independent restore;
- hidden writes to another bounded context;
- Citus/Patroni topology leaking into unrelated services.

Correct integrity mechanisms are:
- synchronous domain validation for write-critical references;
- asynchronous local projection for read-heavy paths;
- reconciliation jobs where eventual consistency is acceptable.
