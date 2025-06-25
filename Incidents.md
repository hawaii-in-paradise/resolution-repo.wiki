## Incident #1 (2025-06-01)
**Title:** Example Outage in Service A  
**Summary:**  
A major outage occurred in Service A due to a misconfigured load balancer.  
Root cause was traced to a recent deployment that did not update the health check path.  
Mitigation steps included rolling back the deployment and updating the health check configuration.  
[View Issue on GitHub](https://github.com/hawaii-in-paradise/inc-problem-solver/issues/101)

---

## Incident #2 (2025-06-10)
**Title:** Database Latency Spike  
**Summary:**  
A spike in database latency was observed, impacting user logins.  
Investigation revealed a long-running query introduced by a new feature.  
The query was optimized and indexes were added to resolve the issue.  
[View Issue on GitHub](https://github.com/hawaii-in-paradise/inc-problem-solver/issues/102)

---

# Instructions:
# - Add new incidents by copying the format above and incrementing the incident number and date.
# - Place this file in the root of your wiki repo (resolution-repo.wiki.git) as Incidents.md.

