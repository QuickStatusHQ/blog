---
title: "Kubernetes ingress monitoring from outside"
description: "Kubernetes probes never see your ingress, DNS, or load balancer. Check /readyz from outside the cluster, assert the body, and alert only on confirmed failures."
section: Monitoring
cover:
  label: "/readyz"
  chain:
    steps:
      - { text: "probe", state: ok }
      - { text: "LB", state: ok }
      - { text: "ingress", state: fail }
      - { text: "pods", state: ok }
next:
  - slug: a-200-that-is-still-down
    when: "/readyz says ok while the app is broken"
  - slug: one-failed-check-is-noise
    when: "Rollouts trigger alerts"
date: "2026-11-03"
updated: "2026-12-16"
validated: "2026-11-12"
# Target keyword: kubernetes ingress monitoring (secondary: external kubernetes uptime monitoring, monitor kubernetes endpoints from outside).
# Facts checked against content/docs/6-checks.md, 7-check-results.md, app/src/CheckForm.tsx, data_pipeline/engine/api/mcp.py and /pricing/ on 2026-11-03. See validation/kubernetes-ingress-monitoring.md.
# 2026-11-12: heartbeat checks, certificate expiry warnings, and slow alerts shipped (content/changelog.md 2026-11-12); console labels match the one-list Checks pages.
# MCP create_check/update_check take body_contains but not JSONPath assertions, headers, or auth. Keep the post saying those are set in the console.
# 2026-11-18: "What an outside check does not cover" now names heartbeat checks (links /kubernetes-cronjob-monitoring/) and the 7/14/30-day certificate warning (issue #230).
# Structure follows docs/marketing/blog-post-structure.md: no product until "Setting it up in QuickStatus".
---

Monitor a Kubernetes ingress with one check per public host, run from outside the cluster against a readiness URL that goes through the ingress, such as `/readyz`. Check a field in the body, keep certificate verification on, and alert after 2 or 3 failures in a row.

Your pods are Ready. That does not mean anyone can reach them.

Kubernetes is good at checking itself. The kubelet runs liveness, readiness, and startup probes against each container, restarts the ones that hang, and takes the unready ones out of their Service. But those probes never leave the cluster. The kubelet calls the pod's IP directly, so a probe never touches the path your users take: public DNS, the cloud load balancer, TLS termination, the ingress controller, the ingress rule, and the Service in front of your pods.

That path is where a lot of "everything is green and nobody can reach us" outages happen:

- An ingress rule points at the wrong Service name or port after a rename. The ingress returns 404 or 503 while every pod is Ready.
- A TLS secret is replaced with the wrong certificate, or the controller falls back to its default self-signed one.
- The ingress controller itself is unhealthy, and every host behind it returns 502 or 504 at once.
- external-dns, or a manual change, leaves the public record pointing at an old load balancer.
- A security group or `loadBalancerSourceRanges` change blocks traffic from the internet while traffic inside the cluster keeps working.

More probes won't catch these. What catches them is one check per public host, run from outside the cluster, the way a customer's browser or API client reaches you.

## What to check from outside

**A readiness URL that goes through the ingress.** Expose a route such as `https://api.example.com/readyz` on the normal ingress path. Have it return a small JSON body only when the app can serve traffic. A 200 from that URL means DNS, TLS, the load balancer, the ingress rule, and the Service all worked for that request.

**The body, not only the status.** Proxies and default backends can answer 200 with an error page or the wrong app. Check for something only your app returns, such as a `status` field that equals `ok`. Match on the parsed field rather than raw text: `"status":"ok"` and `"status": "ok"` are the same JSON and different strings.

**The certificate.** Make the check fail on an invalid certificate. A wrong secret or the controller's self-signed fallback then shows up as a failure, not a green check behind a browser warning.

**The public DNS record.** If external-dns manages the record, or you move between load balancers, check that the name still resolves to what you expect. A record can resolve while the site behind it fails, and the reverse. For a one-off look at how a change has spread, the free [DNS propagation checker](/tools/dns-checker/) reads a record from 16 locations.

**Ports you expose without HTTP.** A `LoadBalancer` Service for Postgres, Redis, or MQTT can be checked with a TCP connect.

**More than one region.** A cloud or routing problem in one region looks like a full outage from there and like nothing from anywhere else. Checking from several regions tells you which one you have. See [why we check from different regions](/blog/why-we-ping-from-different-regions/).

## Alert on confirmed failures, not on rollouts

A rolling deploy, an HPA scale-up, or a node drain can drop a single request. That should not page anyone.

- **Wait for a pattern.** Alert after 2 or 3 failures in a row, not the first one. A real outage keeps failing; a rollout blip does not.
- **Set the timeout from real numbers.** Put it a little above your readiness endpoint's normal response time. A slow response that still works is not an outage.
- **Expect flapping.** A check that goes down, up, and down again within minutes should send one message, not one per change.

## What an outside check does not cover

- **CronJobs and background workers.** They have no public URL. Use a heartbeat check instead: the job pings a URL when it finishes, and you get an alert when the pings stop. See [Kubernetes CronJob monitoring](/kubernetes-cronjob-monitoring/).
- **Certificate expiry ahead of time.** A failing check tells you the certificate is already invalid. QuickStatus.dev HTTPS checks can warn 7, 14 or 30 days before expiry (14 is the default). Keep cert-manager's own alerts on too, and look up days remaining with the free [SSL certificate checker](/tools/ssl-checker/).
- **Internal Services.** Anything without a public endpoint stays with in-cluster monitoring: your probes and Prometheus alerts.

## A starting checklist

1. Add a `/readyz` route that goes through the ingress and returns JSON only when the app can serve.
2. Add one check per public host, with a check on a body field and certificate verification on.
3. Add one DNS check per hostname that external-dns manages or that moves between load balancers.
4. Add one TCP check per non-HTTP port you expose.
5. Alert after 2 or 3 failures in a row, with the timeout just above normal response time.
6. Put each public host on your status page as its own component.

Probes keep your pods healthy. A check from outside tells you whether anyone can reach them.

## Setting it up in QuickStatus

The checklist works with any external monitor. Here is how each step maps to QuickStatus checks, which run from outside your infrastructure. Saving a check rejects private, loopback, and non-http(s) targets, so use the public ingress hostname, not a cluster-internal name like `api.default.svc.cluster.local`.

### An API check for each readiness URL

Open **Checks**, click **Add check**, pick **Website or API**, and enter `https://api.example.com/readyz`. Set **Up when** to **Status is 200 OK**, an exact match.

Under **Assertions**, add **JSONPath equals**, for example `$.status` equals `ok`. **Body contains** also works, but it is an exact, case-sensitive text match, so it has the spacing problem above.

If the route needs a header or basic auth, add it under **HTTP request**. Under **HTTPS**, leave **Verify the certificate** on (the default), and **Warn before the certificate expires** at 14 days, so you hear about an expiring certificate before the check fails on it.

The default, **Any response below 500**, is looser. That catches a dead controller, but not a 404 from a broken ingress rule. For a readiness URL, use the exact match.

### A DNS check for the public record

Click **Add check**, pick **DNS**, and add `api.example.com` with record type A, AAAA, or CNAME. Under **Assertions**, list the values the lookup must include. The check fails when the answer stops including them.

### A TCP check for non-HTTP ports

Click **Add check**, pick **TCP port**, and enter the load balancer's public hostname and port. You can send a payload and require **Response contains**, or set **Connect under ms** as a maximum connect time.

### Alerts, interval, and regions

**Mark down after** is the number of failures in a row before the check is down (1, 2, 3, or 5; default 3), and **Mark up again after** is the number of passes to come back up (1, 2, or 3). A single failure is stored and nothing is sent. If a check goes down again soon after it recovers, you get one message that it is flapping, and further down and up alerts pause until it settles. **Request timeout** is 5, 10, 15, or 30 seconds.

On Free, checks run every 5, 15, 30, or 60 minutes from 1 region, with email alerts. Pro adds 1- and 2-minute intervals, any 5 of the 17 regions, and Slack, Discord, PagerDuty, Pushover, and webhook alerts.

### Status page and incidents

Link each check to a component on a [status page](/free-status-page/). One check links to one component. Under **When the check is down**, pick **Create an incident automatically** if a confirmed failure should open an incident, or **Ask me to review first** to get a draft you approve. The default is **Don't create an incident**. See [Incidents](/docs/incidents/).

### Let your agent read the manifests

If your Ingress manifests live in the repo, an agent in Claude Code, Cursor, or Codex can do most of the setup over [MCP](/docs/mcp/). Ask it to read the Ingress hosts and health paths and create one check per host, with a **Body contains** assertion and a link to a component. JSONPath assertions, request headers, and HTTP auth are set in the console, since the MCP server leaves secrets there. The same API key works with the [REST API](/docs/api/) if you would rather do it from CI. More on the [MCP uptime monitoring](/mcp-uptime-monitoring/) page.

### A heartbeat for each CronJob

Click **Add check**, pick **Heartbeat**, and set **Expected every** to the CronJob's schedule and **Grace** to how long a run may take. Copy the ping URL (it is shown once) and end the job's command with `curl -fsS -m 10 --retry 3 <ping URL>`, or call `<ping URL>/fail` when the job fails. If no ping arrives in time, you get a down alert.

### Slow responses

Under **Slow responses**, set **Slow above (ms)** a little over the readiness endpoint's normal time. A run that works but is slower marks the check **Slow**, not down: you get an alert, a linked component shows Degraded performance, and uptime is not affected.

When the ingress breaks and every pod is still Ready, your users should hear it from you. Start with the free plan: 10 checks and a status page, no card. See [pricing](/pricing/).
