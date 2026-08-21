# InsurancePool

Underwritten parametric flight-delay insurance pool on GenLayer.

## Safeguards (steward feedback)

1. Underwriting
   - Claimant must pay a minimum premium to open a claim
   - Owner must call authorize_claim() before resolve
   - Max payout per claim is capped

2. Trusted-source policy
   - status_url must start with flightaware.com or flightradar24.com

3. Retry path
   - If approved but the pool is short, status is approved_unpaid
   - pay_claim() can be called later when funds are available

## Deployed (Testnet Bradbury)
0xcD6eF8FD01D5D1b138746aA2A1f64d5c8487fEEf

## Methods
- deposit()
- open_claim(...)
- authorize_claim()
- resolve_claim()
- pay_claim()
- get_pool_stats()
- get_claim()

## License
MIT
