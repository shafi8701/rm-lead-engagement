# Event schemas

Schemas for every event on the message bus (SQS/SNS), for example lead received, consent passed/failed, scored, recommended, allocated, message sent/delivered/read/replied, opted out, LLM call.

- Every event carries the correlation ID.
- Schemas are versioned; changes must stay backward compatible.
