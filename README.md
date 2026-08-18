# InsurancePool

Parametric Flight Delay Insurance Pool on GenLayer.

## What it does

- Anyone can deposit GEN into the pool (`deposit`)
- Users open parametric flight claims (`open_claim`)
- `resolve_claim` runs AI consensus on live flight data
- On approval the pool automatically pays the claimant

## Consensus design

Leader + validators independently:
1. Render the live status URL
2. Extract structured facts with the same LLM prompt

Custom validator (`gl.vm.run_nondet_unsafe`) accepts only when:
- Binary decision matches
- flight_status matches
- delay_minutes is within ±30 minutes

## Deployed on Testnet Bradbury

Address: 0x1913bE0df2Ffa71e42623ae74833b06B5a990DeE

## Main methods

- get_pool_stats()
- get_claim()
- deposit()          (requires msg.value)
- open_claim(...)
- resolve_claim()

## Note on deposits

The Studio UI currently does not expose a Value field for deposit(). 
Real deposits work when called with msg.value from genlayer-js or a proper wallet transaction.

## License

MIT
