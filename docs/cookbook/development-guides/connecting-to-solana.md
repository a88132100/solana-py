# Connecting to Solana

This example shows how to connect to a Solana environment and check the connection status.

## Code

```python
#!/usr/bin/env python3
"""
Solana Cookbook - Connecting to a Solana Environment
"""

import asyncio
from solana.rpc.async_api import AsyncClient


async def main():
    async with AsyncClient("https://api.devnet.solana.com") as client:
        res = await client.is_connected()
    print(res)  # True


asyncio.run(main())
```

## Explanation

1. **Import required modules**: We import `asyncio` for async operations and `AsyncClient` from solana.rpc.async_api
2. **Create async client**: Initialize an async client with the Solana devnet RPC endpoint
3. **Check connection**: Use `is_connected()` to verify the connection status
4. **Print result**: The result should be `True` if connected successfully

## Usage

Run this script to test your connection to the Solana devnet:

```bash
python connecting_to_solana.py
```

## Network Endpoints

- **Devnet**: https://api.devnet.solana.com
- **Testnet**: https://api.testnet.solana.com  
- **Mainnet**: https://api.mainnet.solana.com

## Checking Block History

`is_connected()` checks node health. A healthy node can still lack older blocks. Before backfilling data, pick a slot where you know a finalized block was produced on the same cluster.

```python
from solana.rpc.async_api import AsyncClient


async def check_history(client: AsyncClient, slot: int) -> None:
    first = (await client.get_first_available_block()).value
    print(f"Earliest available block slot: {first}")
    blocks = (await client.get_blocks(slot, slot)).value
    print(f"Block listed at slot {slot}: {slot in blocks}")
```

Call `await check_history(client, slot)` inside the `async with` block above. Both bounds of `get_blocks()` are inclusive, so this checks one slot. A skipped slot has no block. For transaction data, also test the specific method your application needs.

Solana's [public endpoints](https://solana.com/docs/references/clusters) are rate-limited. When comparing Solana RPC plans, use the **Historical Data** field in [Chain.Love](https://solana.chain.love/toolbox/apis) to shortlist providers. Verify retention with the provider and repeat the check using the same slot.
