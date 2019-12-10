Users:
    * GET /api/users -returns user information for displayed group and/or event
    * POST /api/users- sign up

Session: 
    * POST /api/Session
    * DELETE /api/Session

Groups:
    * GET /api/groups - returns groups after filtering of params (location or activity search)
    * GET /api/groups/:id - returns detailed info about a single group
    * POST /api/groups -creates a new group
    * PATCH /api/groups/:id - edits a group's info, only accessible by group creator
    * DELETE /api/groups/:id -deletes a specific group, only accessible by group creator

Events:
GET /api/events - returns all events for relevant params
GET /api/users/:id/events - returns all events for a given user
GET /api/groups/id/events - returns all events for a given group
POST /api/groups/:id/events - creates a new event for a given group
PATCH /api/groups/:id/events/:id - edits an event
DELETE /api/groups.:id/events/:id - deletes an event