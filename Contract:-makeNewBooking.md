Contract CO1: makeNewBooking

Operation: makeNewBooking(age: integer)

Cross References: Use Case: Make Booking.

Preconditions:
* User is registered.
* User is a Client.

Postconditions:
* A Booking instance _booking_ was created. (instance creation)
* _booking_ was associated with LessonOffering. (association formed)
* _booking.id_ generated. (attribute modification)
* _booking.booking_date_ generated. (attribute modification)
* _booking_ was associated with Client. (association formed)
* _booking_ was associated with BookingDB. (association formed)
* _booking_ was associated with Guardian if Client is underage. (association formed)