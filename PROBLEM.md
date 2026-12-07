# Problem statement: Hotel booking cancellation

## 1. Who uses the prediction, and what do they do with it?

The revenue manager and the reservations/reception team use the prediction. When a booking is "likely to cancel", they can:

1. contact the guest to confirm the booking,
2. ask for a deposit or offer a non-refundable rate,
3. send reminder emails.

This helps reduce cancellations, so fewer rooms stay empty and less revenue is lost.

## 2. When is the prediction made?

The prediction is made immediately after the booking comes in. The booking system sends the booking data to the model, and the model returns the cancellation risk straight away.
Only information that exists at booking time may be used as input.

## 3. Data leakage: which columns must NOT be used?

These columns are only filled in after the booking (or at arrival), so the model must not use them:

- `reservation_status`: says whether the guest cancelled or checked out, which is the answer itself.
- `reservation_status_date`: the date of that final status.
- `booking_changes`: counts changes made after the booking, until check-in or cancellation.
- `assigned_room_type`: the room the hotel actually gives the guest, often decided near arrival.

Safe to use (known at booking time): arrival date, `lead_time`, `adults`, `reserved_room_type`, etc.

## 4. Metric

F2, because it counts recall twice as much as precision. Missing a real cancellation is worse: the room stays empty and the money is lost.
A false alarm costs less: we only send an extra email or ask for a deposit.

## 5. Success criteria

The model is good enough if recall ≥ 70% AND precision ≥ 70%.
Precision ≥ 70% stops the model from flagging too many good guests (a model that flags every booking would get 100% recall but annoy all guests).
The model must also clearly beat the dummy baseline.