<h2><span>07-Troubleshooting</span></h2>

Issue           | Cause               | Solution
----------------| --------------------| ----------------------------------------------------------------
Kuma not found  | Wrong target        | Check prometheus.yml target
No alerts sent  | SMTP/config issue   | Verify alertmanager.yml
No metrics      | Scrape config issue | Check Prometheus logs
No Gotify notif | Webhook config      | Validate Gotify URL/token
