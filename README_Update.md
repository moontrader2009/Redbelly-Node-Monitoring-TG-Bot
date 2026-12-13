# Redbelly Mainnet Node Configuration Update

This update documents the two modifications made to the existing Redbelly Mainnet node configuration and Telegram monitoring script.

## 1. Enable Local HTTPS JSON-RPC

Edit the systemd service:

```bash
sudo nano /etc/systemd/system/redbelly.service
```

Locate the existing `ExecStart` command and add the following parameters **immediately after `--mainnet`**:

```bash
--http --http.addr=127.0.0.1 --http.port=8545 --http.api=eth,net,web3
```

Example:

**Before:**
```bash
ExecStart=/opt/redbelly/rbbc run [existing parameters] --mainnet
```

**After:**
```bash
ExecStart=/opt/redbelly/rbbc run [existing parameters] --mainnet --http --http.addr=127.0.0.1 --http.port=8545 --http.api=eth,net,web3
```

Apply the changes:

```bash
sudo systemctl daemon-reload
sudo systemctl restart redbelly
```

Verify that the RPC port is listening locally:

```bash
sudo ss -lntp | grep 8545
```

Test the RPC connection:

```bash
curl -sk https://127.0.0.1:8545 \
-H 'Content-Type: application/json' \
-d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

**Note:** RPC is bound to localhost (`127.0.0.1`) and is not exposed publicly.

## 2. Update Governor Status Bash Function

Edit the Telegram monitoring script:

```bash
nano /root/redbelly_monitor.sh
```

Locate the existing `gov_check()` function and replace it entirely with:

```bash
gov_check() {
    LOG_FILE="/var/log/redbelly/rbn_logs/rbbc_logs.log"

    GOVERNOR_LINE=$(grep 'Node governor status at latest round' "$LOG_FILE" | tail -n 1)

    IS_GOVERNOR_VALUE=$(echo "$GOVERNOR_LINE" | grep -oE 'isGovernor=(true|false)' | tail -n 1 | cut -d= -f2)

    if [ "$IS_GOVERNOR_VALUE" = "true" ]; then
        echo "🟢 Governor"
    elif [ "$IS_GOVERNOR_VALUE" = "false" ]; then
        echo "🟡 Candidate"
    else
        echo "❌ Not Available"
    fi
}
```

The updated function reads the latest Governor status entry directly from the Redbelly node log instead of using the previous unavailable metrics endpoint (`localhost:8080/metrics`).

### Governor Status Mapping

| Log Value | Telegram Status |
|---|---|
| `isGovernor=true` | 🟢 Governor |
| `isGovernor=false` | 🟡 Candidate |
| No matching log entry | ❌ Not Available |

Make sure the monitoring script still contains:

```bash
GOVERNOR_STATUS=$(gov_check)
```

Validate the script:

```bash
bash -n /root/redbelly_monitor.sh
```

Run the monitoring script:

```bash
bash /root/redbelly_monitor.sh
```

---

**Update:** December 2026  
**Scope:** Local HTTPS JSON-RPC activation and Governor Status monitoring update.
