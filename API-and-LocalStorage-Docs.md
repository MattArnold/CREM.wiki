How to organize our data in local storage. There are four objects.

1. `configs` is for things that are normally set at the start of the process before we have any events in the system. `name`, calendar/timeslot settings, `rooms`, `room_groups`, and `tracks` (which are also users).
2. `events`
3. `presenters`
4. `ui` is for `columns` and also persists the view preferences which user put on their view of the data. (edited)

2 and 3 would be edited a lot throughout the year, and unlike 1, they are not just edited by the Conchair/Head Of Programming. 2 and 3 will each be a very large list, and are structured differently from each other.

The database on the back end will never need to care about the `ui` object in local storage, because `columns` is just a CREM thing that nobody ever changes; and preferences are for a specific user.