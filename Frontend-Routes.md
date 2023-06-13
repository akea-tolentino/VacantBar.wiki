## Frontend Routes
+ `/`
  + `ReservationForm`
  + `BarIndex`
    + `BarIndexItem`
      + `ReservationIndex`

+ `/login`
  + `SessionForm`

+ `/signup`
  + `SessionForm`

+ `/bars`
  + `BarIndex`
+ `/bars/:Id`
  + `BarIndexItem`
    + `ReservationIndex`
      + `ReservationIndexItem`
    + `ReviewIndex`
      + `ReviewIndexItem`

+ `/users/:userId`
  + `ProfileComponent`
  + `ReservationIndex`
    + `ReservationIndexItem`
  + `ReviewIndex`
    + `ReviewIndexItem`

+ `/reservations`
  + `ReservationIndex
    + `ReservationIndexItem`
+ `/reservations/:reservationId`
  + `ReservationIndexItem
+ `reservations/:reservationId/edit`
  + `ReservationForm`

+ `/reviews/new`
  + `ReviewForm`
+ `/review/:reviewId/edit`
  + `ReviewForm`

+ `/tags`
  + `TagsIndex`
    + `TagsIndexItem`
+ `/tags/:id`
  + `TagsIndexItem`
    + `BarIndex`