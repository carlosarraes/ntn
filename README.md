# ntn

Read-only Notion CLI for agents, written in Rust. It uses your browser session, so it sees everything you can see in Notion, and the HTTP client refuses any endpoint that isn't on a read-only allowlist.

## Install

```sh
curl -sSf https://raw.githubusercontent.com/carlosarraes/ntn/main/install.sh | sh
```

## Login

1. In Notion in your browser, open DevTools → Network and filter by `api/v3`.
2. Right-click a request such as `loadUserContent`, then **Copy as cURL**.
3. Save it to a file and run `ntn auth parse-curl --login < request.curl`, then check with `ntn auth whoami`.

The session is stored in `~/.config/ntn/accounts.json` (mode 0600). `token_v2` gives full access to your Notion account, so keep that file private.

Without a saved login, set `NTN_TOKEN_V2` (the `token_v2` cookie) in the environment; nothing is written to disk.

## Use

```sh
ntn search "onboarding" --limit 20            # JSON has "next"; page on with --offset <next>
ntn page read https://www.notion.so/acme/Onboarding-1a2b3c4d5e6f40718293a4b5c6d7e8f9
ntn db query 'https://www.notion.so/acme/9f8e...?v=0123...' --limit 20 --fields Name,Status,url
ntn spaces
```

Output is JSON when stdout isn't a terminal. `ntn llm` prints the agent guide.

ntn uses Notion's private web API (`/api/v3`), which isn't documented and can change without notice.
