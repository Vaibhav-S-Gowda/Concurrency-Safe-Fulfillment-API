# Built a Concurrency Safe Fulfillment API


![System Design](assets/system-design.svg)

## End Product

> A fulfillment API that returns a selected warehouse for valid orders. It returns clear JSON errors for invalid or impossible orders.

> A concurrency test that exposes overselling before passing under Go's race detector with a mutex in place.

> A deployment path where GitHub Actions verifies the service before Cloud Run serves its public health response.
