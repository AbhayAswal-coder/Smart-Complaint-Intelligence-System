# Planning Notes

## Users

- User: submits complaints, tracks status, views complaints and adds comments.
- Admin: views all complaints, assigns departments, changes priority and updates complaint status.

New accounts are registered as regular users. The first admin is created manually in the database.

## Pages

- Login / Sign up
- Complaint Board
- Report Complaint
- Complaint Details
- User Dashboard
- Admin Dashboard

## Tables

- users: id, name, email, password_hash, role, created_at
- complaints: id, title, description, category, location, priority, status, department_id, created_by, created_at
- departments: id, name, description
- comments: id, complaint_id, user_id, body, created_at

created_by and user_id point to users.
complaint_id points to complaints.
department_id points to departments.

## API

| Method | Path | Use |
|---|---|---|
| GET | /api/complaints | list complaints |
| GET | /api/complaints/:id | view one complaint |
| POST | /api/complaints | submit a complaint |
| PATCH | /api/complaints/:id | update complaint status |
| DELETE | /api/complaints/:id | delete a complaint |
| GET | /api/complaints/:id/comments | list comments |
| POST | /api/complaints/:id/comments | add a comment |
| POST | /api/auth/register | sign up |
| POST | /api/auth/login | log in |
| POST | /api/ai/suggest | AI suggestions |
| POST | /api/ml/classify | predict complaint category |
| POST | /api/ml/priority | predict complaint priority |

## Not in the First Version

Image-based complaint analysis, map integration, email notifications, live chat and advanced historical complaint predictions.
