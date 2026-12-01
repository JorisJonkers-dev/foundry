# Claims are leases with fencing tokens, and foundry is the only lock

A Claim is a time-limited lease that the Contributor renews. It does not hold until released, and it is not optimistic first-merge-wins. Agents die, machines sleep, and model runs hang, so a hold that never expires would strand Work Items, while letting several agents work the same item wastes paid model time.

Every Claim carries a fencing token that only ever increases. Renew, Attempt and release must present it, so a holder whose lease has already expired cannot write. Expiry is judged on the database clock only, never on a client's clock.

The GitHub assignee and label on a Related Issue only reflect foundry's state; they are never the lock. This replaces the nv-rs factory's earlier advisory lock made of GitHub issue comments.

## Considered Options

- **Optimistic writes with first merge winning.** Cursor's scaling study found locking slowed agents down. Our items are expensive model runs judged by gates, so duplicate work costs more than a cheap claim. Claims stay cheap: one transaction with `FOR UPDATE SKIP LOCKED`.
- **GitHub comments as the lock.** Advisory, rate-limited, and a poor fit for thousands of items with no issue each.
