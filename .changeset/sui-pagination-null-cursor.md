---
'@vultisig/core-chain': patch
'@vultisig/sdk': patch
---

Fail closed when a Sui page claims more data but returns no cursor.

Both Sui pagination loops collapsed `hasNextPage: true` with a falsy cursor into
the same state as "no more pages", returning a partial result as if it were
complete. `getSuiAllBalances` was the fund-visibility case: it answered `ok: true`
with a portfolio missing every page after the first. On the keysign side
`listAllSuiCoins` returned a truncated coin set, which surfaces downstream as a
spurious "Insufficient Sui coin balance".

The combination needs no misbehaving endpoint. A Relay connection legally reports
a null `endCursor` for an empty page, and the gRPC transport derives `hasNextPage`
from `nextPageToken !== undefined` while deriving the cursor from its truthiness —
an empty page token yields `hasNextPage: true` with an empty-string cursor. The
existing page bound could not catch either, since it only fires on a truthy cursor.

`listAllSuiCoins` now throws and `getSuiAllBalances` returns `tokens_unavailable`
instead of reporting a partial result as complete.
