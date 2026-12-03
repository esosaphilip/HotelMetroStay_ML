# Problem statement: Hotel booking cancellation

## 1. Who uses the prediction, and what do they do with it?
(Which person at the hotel? What action do they take when a booking is "likely to cancel"?)

## 2. When is the prediction made?
(At which moment: when the booking comes in? A week before arrival?)

## 3. Data leakage: which columns must NOT be used?
(Which columns only exist AFTER a cancellation? Hint: look for "reservation_status".)

## 4. Metric
(Which metric, and why? Hint: we chose F2. Is missing a cancellation worse than a false alarm?)

## 5. Success criteria
(Which numbers make the model "good enough"? We agreed recall ≥ 70% and precision ≥ 70%.)