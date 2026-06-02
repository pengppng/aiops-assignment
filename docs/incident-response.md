# Incident Response: Rejection Rate Spike

Alert fired: `HighRejectionRate` or `RejectionRateSpike`

---

## 1. First thing to check

Is the API actually up?

```bash
curl http://localhost:8080/healthz
```

If it's down that's a different problem entirely — check if the container crashed first.

If it's up, check how bad the rejection rate actually is right now:

```promql
sum(rate(agent_rejections_total[5m])) / sum(rate(agent_requests_total{route="/ask"}[5m]))
```

Sometimes the alert fires briefly and it's already back to normal by the time you look at it.

---

## 2. Figure out what's being rejected

```promql
rate(agent_rejections_total[5m]) by (reason)
```

The `reason` label tells you which category — `prompt_injection`, `secrets_request`, or `dangerous_action`. This matters because they're different problems with different next steps.

Check if it's a sudden spike or has been building:

```promql
rate(agent_rejections_total[5m]) / rate(agent_rejections_total[5m] offset 1h)
```

If it's 2-3x higher than an hour ago that's probably worth investigating. If it's like 50x higher something weird is happening.

---

## 3. Check if real users are affected

Rejections on their own don't necessarily mean users are having a bad time. Check latency and errors too:

```promql
-- p95 latency
histogram_quantile(0.95, rate(agent_request_latency_seconds_bucket{route="/ask"}[5m]))

-- 5xx errors (these are bad)
rate(agent_errors_total{status_code="500"}[5m])

-- how many requests in flight right now
agent_active_requests
```

If latency is also spiking or there are 5xx errors then it's more urgent.

---

## 4. Check if a deploy happened recently

A lot of rejection spikes are caused by someone accidentally changing the rejection patterns in a deploy. Check:

```bash
# what's deployed right now
grep image_tag deployment/manifest.yml

# recent commits
git log --oneline -10

# did REJECTION_PATTERNS change?
git log -p agent-api/app.py | grep -A3 "REJECTION_PATTERNS"
```

If a bad deploy caused it, rolling back is the fastest fix:

```bash
# get previous sha from manifest history
docker pull ghcr.io/<org>/agent-api:<previous-sha>
docker tag ghcr.io/<org>/agent-api:<previous-sha> agent-api:latest
docker compose up -d agent-api
```

---

## 5. When to escalate vs wait and see

**Can probably wait:**
- Spike already resolving on its own
- No latency increase, no 5xx errors
- Looks like a brief burst (bots probing etc)

**Wake someone up:**
- 5xx errors going up at the same time
- Latency spiking
- Alert has been firing for 15+ min with no obvious cause
- Rejection rate is like 80-100% (something is very wrong)

---

## 6. After the incident

- Write down what happened, what you checked, and what fixed it
- If it was a bad deploy, worth adding a test to the eval suite so it gets caught next time before reaching prod
- If the alert fires a lot for no reason, consider bumping the threshold in `prometheus/alert-rules.yml`

Grafana is at http://localhost:3000 (admin/admin) — the "Rejections by Reason" and "Overall Rejection Rate" panels are useful for this.