# SOAR Playbook Script

> Automates repetitive Tier-1 alert triage by enriching flagged IPs via VirusTotal (with mock fallback), invoking a local containment script, and posting severity-routed Discord webhook alerts.

## Flow

```mermaid
flowchart LR
    A["Alert Payload (IP + Risk Type)"] --> B["soar_playbook_engine.py"]
    B --> C["VirusTotal Lookup (or Mock Fallback)"]
    B --> D["config/webhook_routing_spec.json"]
    C --> E["playbooks/automated_ip_containment.bat"]
    D --> F["Discord Webhook Alert"]
```

## Sample Input (`config/webhook_routing_spec.json`)

```json
{
  "routing_rules": {
    "CRITICAL_EXFILTRATION": {
      "channel_destination": "incident-alerts",
      "embed_color_hex": 15158332,
      "require_immediate_escalation": true
    },
    "HIGH_RISK_BRUTE_FORCE": {
      "channel_destination": "incident-alerts",
      "embed_color_hex": 15105570,
      "require_immediate_escalation": true
    }
  }
}
```

## Sample Output

```text
[!] No valid VirusTotal API key detected. Initiating simulation mode for IP: 198.51.100.72
[*] Initiating Playbook Workflow for Incident: sess_4412
[+] Establishing connection to boundary defense infrastructure...
[+] Injecting dynamic network drops for threat vector: 198.51.100.72
[SUCCESS] Dynamic containment rules successfully applied. Traffic from 198.51.100.72 isolated.
```

## Run Locally

```bash
pip install -r requirements
cp .env.example .env   # optional: add DISCORD_WEBHOOK_URL and VIRUSTOTAL_API_KEY
python soar_playbook_engine.py
```

## Scope Note

This is a **learning / lab prototype**. Credentials are read from `.env` (gitignored), `playbooks/automated_ip_containment.bat` simulates firewall containment via console output rather than modifying live network rules, and VirusTotal falls back to mock enrichment when no key is set.
