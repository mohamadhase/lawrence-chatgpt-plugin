---
name: orders
description: See the shop's orders and move them along — today's orders, what needs attention, one order's details, change an order's status or mark it paid. Use for «شو في طلبات اليوم؟», «وين وصل طلب LW-1234؟», «حوّل الطلب لجاهز», "show my orders", "mark as paid".
---

# Orders

1. Overview: `get_dashboard` (counts, revenue, orders needing attention), then `list_orders` with filters (status, date, search by number or phone). Pages of 25: pass `nextCursor` as `cursor` for more.
2. One order: `get_order` (number like LW-1234 or id). Summarise in a few lines: client, items, total, delivery or pickup, status, paid or not, print files ready or not. Show the order's admin link from the answer.
3. Change status: use the status keys and `writes.expectedStatusId` from `get_order`, and `admin_request` POST `/api/admin/orders/{id}/transitions` with `toStatusKey`, `expectedStatusId` and a `note` (the note is required for a cancel). **Confirm with the user before cancelling.**
4. Paid / unpaid and other order actions: find the endpoint with `list_admin_endpoints` (filter "order") and follow its body schema.
5. A 409 means someone else changed the order: read it again and retry with the new values.

Keep answers short: a list of orders as one line each (number · client · total · status). Times are Palestine time.
