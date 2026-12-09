# twopiz-blocklist

A **free**, public list of IP addresses caught attacking our servers. Use it to block them on yours.

Updated regularly; old entries expire automatically.

## Files
| File | Format |
|---|---|
| [`blocklist.txt`](blocklist.txt) | one IP per line (`#` lines are comments) |
| [`blocklist.csv`](blocklist.csv) | `ip,first_seen,last_seen,hits` |
| [`blocklist.nginx.map`](blocklist.nginx.map) | nginx `geo` entries |
| [`blocklist.ipset`](blocklist.ipset) | `ipset restore` script (sets `twopiz-blocklist` / `twopiz-blocklist6`) |

Raw URL: `https://raw.githubusercontent.com/claylua/twopiz-blocklist/main/blocklist.txt`
Please fetch **at most once an hour**.

## Examples
**nginx** (save `blocklist.nginx.map` to `/etc/nginx/twopiz-blocklist.map`)
```nginx
# http {}
geo $twopiz_blocklist { default 0; include /etc/nginx/twopiz-blocklist.map; }
# server {}
if ($twopiz_blocklist) { return 403; }
```
Behind Cloudflare or another proxy, configure `real_ip` first.

**ipset + iptables**
```bash
curl -fsS https://raw.githubusercontent.com/claylua/twopiz-blocklist/main/blocklist.ipset | grep -v '^#' | ipset restore
iptables -I INPUT -m set --match-set twopiz-blocklist src -j DROP
ip6tables -I INPUT -m set --match-set twopiz-blocklist6 src -j DROP
```

## Listed by mistake?
Open an issue with the address and we will remove it.

## Disclaimer
Provided free and as-is, with no warranty. Review it for your own environment before blocking.
