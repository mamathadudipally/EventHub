pip install django djangorestframework
run requirements with below command
pip install -r requirements.txt
run docker container
docker-compose up -d
run project
python manage.py runserver
check endpoints in echoapi/webbrowser-
GET:
api/events/2/-get event by id(2)
api/events/- get all events
api/events/?status=upcoming - get events with status upcoming
api/events/?venue=Mumbai - get events with venue=Mumbai
api/reservations - gets all reservations
api/reservations/id - get single reservation
api/reservations?event_id=1 - get reservations with eventid=1

POST
/api/events/ - creates event
api/reservations- creates reservation
api/reservation/id/cancel- cancels reservation
/api/events/id - deletes event
put
/api/events/id - updates event with updated details
Design decision made:

I decided to use Django's transaction.atomic() and select_for_update() while creating and cancelling reservations.
Reason:
transaction.atomic()

In an event reservation system, multiple users might try to reserve the last available seat at the same time. Without proper handling, both users could successfully book the same seat, resulting in overbooking.

To prevent this, I used database transactions to ensure that checking seat availability, deducting seats and creating a reservation happen as one operation.

select_for_update()

I also used select_for_update() to lock the event record while processing a reservation. This ensures that another transaction cannot modify the same event's seat availability simultaneously when the database supports row-level locking.

If an error occurs, the transaction is rolled back, so incorrect seat counts are not saved.
