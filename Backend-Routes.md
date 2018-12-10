## HTML
```js
GET / StaticPagesController#root

```
## API Endpoints

### users
```js
GET /api/users - returns the user dashboard
POST /api/users - sign up
```
## session
```js
POST /api/session - log in
DELETE /api/session - log out
```
### locations
```js
GET /api/locations - returns all locations
GET /api/locations/:id - returns location
POST /api/location/:location_id/events/- create an event
```
### events
```js
GET /api/events - returns all events
POST /api/location/:location_id/events/- create an event
PATCH /api/events/:event_id - edit a event
DELETE /api/events/:event_id - delete an event
```

### rsvp
POST /api/events/event_id/rsvp -rsvp for event