# Redis Client (dsh-redis-client)

Manage Redis right inside DSH: connect to multiple Redis servers, browse keys and values, check server health, and run commands. No `redis-cli` installation needed and no command-line flags to remember — everyday tasks are a few clicks away, and you can also ask AI to look things up for you.

## Installation

### Option 1: Search & install in dsh-market (recommended)

If you already have the **dsh-market** plugin installed and configured, this is the easiest way:

1. Open DSH's **Plugins** page and go to **dsh-market** (the **Discover** tab).
2. Type the plugin name **Redis Client** (or `dsh-redis-client`) in the search box.
3. Find the matching card, click **Install**, and confirm the source shown in the dialog.
4. Once installed, open **Redis Client** from the left sidebar.

> If the Discover tab has no plugin index yet, add one first: **Plugins** page → **Experimental plugins** → turn on **Custom plugin index** → **Discover** tab (next to **Installed**) → **Add index source**, then enter:
> ```
> https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
> ```
> An index source belongs to the current profile. Only use URLs you trust; the confirmation dialog shows the version's source (npm package and registry).

### Option 2: Command line (CLI / source environment)

If you run DSH from the command line, install it as a bundle into a profile (pnpm does the work under the hood):

```sh
dsh plugin --profile desktop add @oakzhong/dsh-redis-client
```

- Replace `desktop` with your profile name.
- For a specific version: `dsh plugin --profile desktop add @oakzhong/dsh-redis-client@1.3.5`.
- Then start with `dsh --profile desktop`; uninstall with `dsh plugin --profile desktop remove @oakzhong/dsh-redis-client`.

> Requires Node.js 24.22.3+ and DSH 0.2.x. The package declares `dsh.bundle`, so installation adds it to the profile's bundle list automatically.

## What you can do

- **Connect to Redis**: create connections with a name, host, port and optional password; organize them into groups and test connectivity in one click.
- **Browse your data**: see keys per database, filter by pattern (e.g. `user:*`), and open any key to inspect it.
- **Read values**: strings, hashes, lists, sets and sorted sets are all displayed correctly, along with each key's remaining TTL.
- **Manage keys**: delete keys or set/clear expiration (both with confirmation to prevent accidents).
- **Run commands**: a built-in console lets you type Redis commands and see the results.
- **Check server health**: one click shows version, uptime, memory usage, connected clients and hit rate.
- **Let AI help**: ask in plain language in chat to scan keys, read values or check status — no panel switching needed.

## Getting started

1. Open **Redis Client** from the DSH left sidebar.
2. Click **New connection** and fill in a name, host (e.g. `127.0.0.1`), port (default `6379`), and a password if needed, then save.
3. Click **Test connection** — green means it works, red means something's wrong (check host/port or password).
4. Once connected, you can scan keys, read values and run commands.

> All you need is a reachable Redis server — nothing extra to install locally.

## Connection tips

- **Groups**: give connections a group name to keep related ones together; groups can be collapsed/expanded as a whole. Empty group names go under "Ungrouped".
- **Password safety**: passwords are stored in DSH's credential store — never in the browser or shown in the UI. A connection only remembers whether a password was set.
- **Export / import**: download your connection list as JSON (passwords excluded by default, safe to share); on import you can choose to fill in passwords.
- **Deleting a connection** also removes its stored password, so nothing is left behind.

## Keys and values

- The database list shows usage for all 16 databases.
- The key list supports pattern matching — type `order:*` to see only order-related keys.
- Opening a key shows its type (string / hash / list / set / zset), value, and TTL (seconds remaining, or "persistent" if no expiry).

## Let AI do it

Just describe what you want in chat — or name the tool explicitly. All agent capabilities are **read-only**, so AI can't delete your data:

| Say this | Under the hood |
| --- | --- |
| "Test my local connection" | `redis_ping` |
| "Show me the Redis server status" | `redis_info` |
| "List all user:* keys on the local connection" | `redis_keys` |
| "Read the value and TTL of session:123" | `redis_get` |

Or type a slash command manually:

| Command | Purpose |
| --- | --- |
| `/redis ping` | Test connection |
| `/redis info` | Server status |
| `/redis keys user:*` | Scan keys by pattern |
| `/redis get session:123` | Read a key's value |

You can append a connection name at the end to target a specific connection, e.g. `/redis keys user:* local`; otherwise the active connection is used.

> If AI doesn't see these tools right after installation, just start a new chat.

## Safety

- Agent tools and slash commands are **read-only** (inspect, read, scan) — no key deletion or arbitrary write commands, so AI can't damage your data.
- For risky actions like deleting keys or running commands, use the panel — those operations ask for confirmation.
