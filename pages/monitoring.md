<div dir="rtl">

[بازگشت به فهرست](../README.md#directory)

# پایش سرویس‌ها

<!-- TOC depthFrom:2 -->

- [12happy](#12happy)
- [DMARCmetric](#dmarcmetric)
- [Google Stackdriver](#google-stackdriver)
- [Healthchecks.io](#healthchecksio)
- [Honeybadger.io](#honeybadgerio)
- [Keptick](#keptick)
- [Librato](#librato)
- [MonitorMonk](#monitormonk)
- [New Relic](#new-relic)
- [NoCert](#nocert)
- [OnlineOrNot](#onlineornot)
- [Sematext SPM](#sematext-spm)
- [SolidPing](#solidping)
- [Uptime Robot](#uptime-robot)
- [PingPong](#pingpong)
- [Waitcher](#waitcher)
- [ZoneBI](#zonebi)

<!-- /TOC -->

## 12happy

[Product page](https://www.12hpy.com/?utm_source=stack-on-a-budget) - [قیمت‌گذاری](https://www.12hpy.com/pricing?utm_source=stack-on-a-budget)

* **پلن رایگان**: 50 monitors (HTTP, keyword, ping, TCP) checked every 5 minutes, alerts by email, Slack, Telegram and the iPhone/Android apps, 1 public status page, 3 months of history, 1 API key.
* **مزایا**: A failed check is re-checked from a second location before anyone is alerted. Public REST API and an open-source MCP server (works on the free plan). Free tools (website down checker, DNS propagation checker) without an account.
* **محدودیت‌ها**: 5-minute check interval, 1 user, up to 10 alert channels, the status page uses a 12happy address and branding. SMS, webhooks, heartbeat (cron) monitors and maintenance windows are on paid plans.
* **پس از عبور از سهمیه رایگان**: Adding monitors beyond 50 is refused until you upgrade.
* **نیاز به کارت بانکی**: No.

## DMARCmetric

[Product page](https://dmarcmetric.com/?utm_source=stack-on-a-budget) - [قیمت‌گذاری](https://dmarcmetric.com/pricing.html?utm_source=stack-on-a-budget)

* **پلن رایگان**: 1 domain, 10,000 messages/month of DMARC aggregate reports, 30-day history, email alerts and digests (weekly by default).
* **مزایا**: Shows which services send mail as your domain and whether each one passes SPF/DKIM alignment, plus a policy advisor that re-checks your live DMARC record. The DMARC/SPF/DKIM checkers and the DMARC XML report viewer work without an account.
* **محدودیت‌ها**: Forensic (RUF) reports, MTA-STS/TLS-RPT checks and team members require a paid plan.
* **پس از عبور از سهمیه رایگان**: Reports keep being collected (nothing is dropped); upgrading lifts the 10,000-message monthly limit. A second domain requires a paid plan.
* **نیاز به کارت بانکی**: No.

## Google Stackdriver

[قیمت‌گذاری](https://cloud.google.com/stackdriver/pricing)

* **پلن رایگان**: 5 GB of logs with 7 day retention, read access API, basic email alerting
* **مزایا**: Integrated monitoring, logging and diagnostics suite for applications running on Google Cloud Platform and Amazon Web Services.

## Healthchecks.io

[Product page](https://healthchecks.io)

* **پلن رایگان**: monitor up to 20 jobs, invite two team members.
* **مزایا**: Monitor cron jobs, background services, scheduled tasks. API access, many integrations, open-source (can be self-hosted).
* **محدودیت‌ها**: no SMS notifications for the free tier, no SSO login options

## Honeybadger.io

[قیمت‌گذاری](https://www.honeybadger.io/plans/)

* **پلن رایگان** tier: 1000 errors per month, unlimited projects.
* **مزایا**: Full stack Exception monitoring, Uptime monitoring, and Check-in/Cron Monitoring
* **محدودیت‌ها**: 3 users, 15 day data retention, 5 uptime checks and 5 check-ins per month. Integrates with: GitHub, GitLab, SMS, Email, Slack, and more
* **پس از عبور از سهمیه رایگان**: Honeybadger continues to process up to 125% of the limit before stop processing data until the end of the month. Also sends email alerts.

## Keptick

[Product and pricing](https://keptick.aifirm.app/?utm_source=github&utm_medium=directory&utm_campaign=e08_stack_budget#pricing) - [Usage guide](https://keptick.aifirm.app/guide?utm_source=github&utm_medium=directory&utm_campaign=e08_stack_budget)

* **پلن رایگان**: One workflow monitor, 500 outcome receipts per day, seven-day detailed history and opt-in email alerts. The first monitor stays available after the 14-day workspace trial.
* **مزایا**: Accepts JSON receipts over HTTP and checks reported failures, output counts below a chosen minimum, and missing runs. Includes n8n outcome and error-workflow templates.
* **محدودیت‌ها**: 30 receipts per monitor per minute; the dashboard shows up to 100 recent outcomes per monitor. Missing-run checks start about every five minutes and may take additional cycles; email adds delivery delay. Depends on the workflow reporting completed work accurately.
* **پس از عبور از سهمیه رایگان**: Ingestion returns HTTP 429 when a receipt limit is reached. Additional monitors require a paid subscription after the trial. There are no automatic overage charges or automatic paid conversion.
* **نیاز به کارت بانکی**: No.

## Librato

[قیمت‌گذاری](https://www.librato.com/pricing)

* **پلن رایگان**: (Developer plan) 100 metric streams at 60s resolution 1 day retention, 10 alerts, 1 dashboard.
* **مزایا**: allows for submission of metrics from multiple sources, metrics can be submitted via an agent or directly to the API.

## MonitorMonk

[Product page](https://monitormonk.com/) - [قیمت‌گذاری](https://monitormonk.com/#pricing)
- **پلن رایگان**: Up to 10 websites or APIs (urls), 2 public status pages ("dashboards"), 1-minute check intervals.
- **مزایا**: HTTPS, keyword, page speed and SSL certificate monitoring. Minimalist approach. Nice status pages. Quick setup.
- **محدودیت‌ها**: Single user (no team members), no history.
- **پس از عبور از سهمیه رایگان**: Not possible to exceed limits. You can upgarde for higher quotas though.
- **نیاز به کارت بانکی**: No. The free plan is forever free.

## New Relic

[قیمت‌گذاری](https://newrelic.com/pricing)

* **پلن رایگان**: 100 GB/month, 1 free full access user, unlimited free basic users.
* **مزایا**: Collect all your telemetry data (including logs) in one place to deliver full-stack observability and power AI-driven insights so you can confidently improve service reliability and accelerate time to market. Supports most popular back-end, front-end, infrastructure, and cloud frameworks and services.
* **پس از عبور از سهمیه رایگان**: After exceeding the 100 GB/month you will see a paywall asking you to add a credit card. Data collection will continue and access to key pages to lower data ingest will still be available.

## NoCert

[Product page](https://nocert.io) - [قیمت‌گذاری](https://nocert.io/pricing)

* **پلن رایگان**: 50 active TLS certificates, 2 Sentinel agents, 1 user, 3 notification rules, email alerts and one Discord channel.
* **مزایا**: Discovers public and internal certificates and tracks their expiry dates in one inventory.
* **محدودیت‌ها**: Slack, Microsoft Teams and SSO require a paid plan.
* **پس از عبور از سهمیه رایگان**: Adding resources pauses after seven days above 50 active certificates; existing monitoring and alerts continue. Excess agents pause after a 30-day grace period. No automatic paid upgrade.
* **نیاز به کارت بانکی**: No.

## Sematext SPM

[Product page](https://sematext.com/spm) - [قیمت‌گذاری](http://sematext.com/spm/#plans-and-pricing)

* **پلن رایگان**: 30 minutes retention, 5 hosts, unlimited dashboards, unlimited users, 1 alert
* **مزایا**: includes APM, infrastructure monitoring, and custom metrics, out of the box charts and filtering, REST API, correlation with logs, integration with Slack, HipChat, PagerDuty, OpsGenie, VictorOps, BigPanda, WebHooks, Nagios...

## SolidPing

[Product page](https://www.solidping.io) - [قیمت‌گذاری](https://www.solidping.io/pricing)

* **پلن رایگان**: 100 monitors, 10 check executions per minute, 5 team members, 1 private-location agent, status pages, on-call schedules and escalation
* **مزایا**: Many check types (HTTP, TCP, ICMP, DNS, TLS expiry, databases, MQTT, SMTP, cron heartbeats, headless browser, custom JavaScript). Alerts via Slack, Discord, Teams, Telegram, ntfy, webhooks and more. Open source (AGPL-3.0) and self-hostable with the same features. Hosted in France (OVH).
* **محدودیت‌ها**: Status pages keep the SolidPing badge, no custom status-page domain. SMS and voice alerts are not included in hosted plans.
* **پس از عبور از سهمیه رایگان**: New monitors are refused once the limit is reached, existing ones keep running. Upgrade from the dashboard.
* **نیاز به کارت بانکی**: No

## Uptime Robot

[Product page](http://uptimerobot.com/)

* **پلن رایگان**: 50 websites/servers, 5 minutes intervals
* **مزایا**: multiple check supported (HTTP, ping, port...), dashboard with statistics, supports alerts via multiple canals (e-mail, Twitter, Slack, HipChat, push, SMS, web-hook notifications...)
* **محدودیت‌ها**: Monitoring location cannot be customized


## OnlineOrNot

[Product page](http://onlineornot.com/) - [قیمت‌گذاری](https://onlineornot.com/pricing)

- **پلن رایگان**: Uptime Monitoring: 10 websites, 5 minute intervals, Page Speed Monitoring: 10 websites, 12 hour intervals
- **مزایا**: Dashboard with uptime and page speed statistics, paid users are able to invite their whole team at no extra cost, supports alerts via multiple channels (e-mail, Slack)
- **محدودیت‌ها**: Currently only supports HTTP/HTTPS monitoring, not possible to customise the monitoring location
- **پس از عبور از سهمیه رایگان**: Not possible - users aren't able to add resources beyond the free limits.

## PingPong

[Product page](https://pingpong.one/) - [قیمت‌گذاری](https://pingpong.one/pricing/)

* **پلن رایگان**: Public, customizable status page with custom subdomain with SSL
* **مزایا**: Includes unlimited components, incident reports and scheduled maintenance. With badges and integrations to showcase system status on users' website
* **محدودیت‌ها**: No service monitoring, team members, subscribers, custom domain, only e-mail notifications, Slack manager, sync subscribers with customer service software like Intercom

## Phare

[Product page](https://phare.io) - [قیمت‌گذاری](https://phare.io/pricing)

* **پلن رایگان**: 100k monthly monitoring events, 30s intervals, unlimited users, unlimited projects, unlimited status pages
* **مزایا**: Bootstrapped european company, 11 monitoring regions, no feature gating with affordable paid tier.
* **محدودیت‌ها**: No IP filtering, TCP monitoring on ports 25, 465, 587 and 2525 is restricted.
* **پس از عبور از سهمیه رایگان**: You will get alerted before consuming all your quota, an overage of 10% is allowed before locking your resources. 

## Waitcher

[Product page](https://waitcher.dev) - [قیمت‌گذاری](https://waitcher.dev/pricing)

* **پلن رایگان**: 10 monitors (website, certificate and heartbeat checks every 30 minutes), including 1 API or browser test monitor that runs every 2 hours or less often, 12 test runs a day, run reports kept for 7 days and run history for 14 days
* **مزایا**: API and browser tests kept in your repository run as scheduled monitors, with screenshots, traces and logs for each run; monitors managed from a CLI or the web app; alerts by email, Slack or webhook
* **محدودیت‌ها**: test monitors run at least 2 hours apart; free accounts share part of the hosted runner's daily capacity
* **پس از عبور از سهمیه رایگان**: Not possible - monitors over the limit are refused, and test runs past the daily cap are skipped until midnight UTC
* **نیاز به کارت بانکی**: No

## ZoneBI

[قیمت‌گذاری](https://zonebi.com/en/?src=stackonabudget-en-01#pricing)

* **پلن رایگان**: 3 domains with 290+ checks (domain expiry, DNS, SSL certificates, uptime, SPF/DKIM/DMARC, Spamhaus blocklists), alerts by email, browser notifications, Slack, Discord, Teams, Chatwork and Telegram, and 1 automated phone call per month. No time limit.
* **مزایا**: explains each finding and how to fix it in plain words, shared status pages, monthly reports, DMARC aggregate reports, API, 10 languages.
* **محدودیت‌ها**: 3 domains; SMS and LINE alerts are only on paid plans; phone calls are limited to 1 per month.
* **پس از عبور از سهمیه رایگان**: more domains need a paid plan (from $12/month, excluding tax). Phone calls and SMS stop for the rest of the period once the plan's limit is reached; there are no overage charges.
* **نیاز به کارت بانکی**: No

</div>
