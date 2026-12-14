
`<h3>` Part 1 - contact point `<h3>`
---

contact-point name : task-2-55-contact-point
Integration : Slack
URL : https://hooks.slack.com/services/<webhook-url>
Receipient Channel Name : task-2-55-test-channel

```
The Alert I got in the slack channel
---
Grafana  [11:04 AM]
[FIRING:1] TestAlert Grafana**Firing**

Value: [no value]
Labels:
 - alertname = TestAlert
 - instance = Grafana
Annotations:
 - summary = Notification test
Silence: http://localhost:3000/alerting/silence/new?alertmanager=grafana&matcher=alertname%3DTestAlert&matcher>

```

<h3> Part 2 - CPU alert </h3>
---

alert rule name : task-2-55-cpu-alert
Datasource : Prometheus
Folder : task-2-55
Evaluation group : task-2-55
Evaluation interval : 1m
Pending period : 2m

Query A :

100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

Alert condition : WHEN QUERY IS ABOVE 80

The query already returns busy CPU in percent. 80 means 80 percent. No extra * 100.

Labels :
- severity = warning
- team = platform

Annotations :
- summary : High CPU usage on {{ $labels.instance }}

- description : CPU usage on {{ $labels.instance }} has been above 80% for more than 2 minutes. Current value: {{ $values.A }}%


No data : set to Normal if the form shows "Configure no data and error handling". This Grafana form has no that control on the notification page. Runbook URL left empty.

Preview value : 
```
{instance="10.42.0.116:9100"}
0
Normal
{instance="10.42.1.127:9100"}
0
Normal
{instance="10.42.3.190:9100"}
0
Normal
```

Why the pending period is 2 minutes :

The query is true as soon as CPU is above 80%. With pending period 0, the first true evaluation becomes Firing and sends the Slack message. A deploy, a scrape, or a short compile can cross 80% for one sample and then fall back. That page is noise.


Pending period 2m keeps the rule in Pending while the condition stays true. Grafana evaluates the group every 1 minute, so the condition must still be above 80% on the checks inside those 2 minutes before the state becomes Firing. A spike that clears inside 2 minutes goes back to Normal and Slack stays quiet. A node that is actually stuck above 80% still pages, 2 minutes later.

<h3> Part 3 - Pod restart alert </h3>
---

alert rule name : task-2-55-pod-restart-alert
Datasource : Prometheus
Folder : task-2-55
Evaluation group : task-2-55
Evaluation interval : 1m
Pending period : 0

Query A :

increase(kube_pod_container_status_restarts_total[15m]) > 3

Prometheus drops any container that restarted 3 times or fewer. A container that restarted 5 times comes back as 5, not 1.

Alert condition : WHEN QUERY IS ABOVE 0

The comparison is already in the query. Above 0 means a series is still present.

Labels :
- severity = critical
- team = platform

Annotations :
- summary : Pod {{ $labels.pod }} in {{ $labels.namespace }} is crash-looping
- description : Pod {{ $labels.pod }} has restarted {{ $values.A }} times in the last 15 minutes

Why the pending period is 0 :

The 15 minute window and the "> 3" are already the filter. The pod is crash-looping now. The CPU rule waits 2 minutes because a short CPU spike is often noise and the process is still up. Waiting another 2 minutes on a crash loop only adds downtime.

Crashed pod example. Pod `task-2-55-crash` in namespace `anas-c` exited on purpose and Kubernetes restarted it. `pod` and `namespace` name the broken pod. `A` is the restart count over 15 minutes. `4.33` means about 4 restarts. `increase()` returns a decimal. `C=1` means the threshold matched. `instance` port `8080` is kube-state-metrics, the reporter, not the crashing pod.

```
Grafana  [11:34 PM]
[FIRING:2] task-2-55-pod-restart-alert task-2-55 (crash http 10.42.0.117:8080 kube-state-metrics anas-c task-2-55-crash task-2-51-anas-kube-state-metrics critical platform)**Firing**

Value: A=4.335833333333333, C=1
Labels:
 - alertname = task-2-55-pod-restart-alert
 - container = crash
 - endpoint = http
 - grafana_folder = task-2-55
 - instance = 10.42.0.117:8080
 - job = kube-state-metrics
 - namespace = anas-c
 - pod = task-2-55-crash
 - service = task-2-51-anas-kube-state-metrics
 - severity = critical
 - team = platform
 - uid = 2ae7d28f-52e5-4148-836f-d10e8a810d45
Annotations:
 - description = Pod task-2-55-crash has restarted 4.335833333333333 times in the last 15 minutes
 - summary = Pod task-2-55-crash in anas-c is crash-looping
```

<h3> Part 4 - notification policy </h3>
---

Default policy
- child routes : 1
- contact point : empty
- group by : grafana_folder, alertname
- group wait : 30s
- group interval : 5m
- repeat interval : 4h

Child route
- matcher : severity = critical
- contact point : task-2-55-cpu-alert
- group by : grafana_folder, alertname
- group wait : 30s
- group interval : 5m
- repeat interval : 1h

Both rows showed 0 instances when the policy was saved. No firing alert was on either route at that moment.

Why the child route matches severity = critical :

The pod restart rule is labeled severity=critical. That is the only matcher, so a firing crash-loop is delivered to contact point task-2-55-cpu-alert and then to Slack.

The CPU rule is labeled severity=warning. It does not match this route, so it stays on the default policy. The default policy is delivered to empty, so a high-CPU firing does not go to the Slack channel.

Why group by grafana_folder, alertname :

Instances of the same rule share one Slack message. Three nodes above 80% are one CPU alert, not three pages. Two crash-looping pods under the same rule are one message. A different alertname, or the same alertname in another folder, is its own group.

Why group wait is 30s :

The first firing instance in a group waits 30 seconds before Slack. Other instances of that same group that fire inside those 30 seconds go out in the same message. This wait applies to the first send only.

Why group interval is 5m :

After that first message, a new instance joining the same group waits 5 minutes before Grafana sends an update. A burst of nodes or pods does not page every 30 seconds.

Why repeat is 4h on the default and 1h on critical :

Repeat is the reminder while the same group stays Firing. It is not a delay on the first message. The first Slack message still goes out after the 30s group wait.

The default policy holds the warnings. A warning that is still firing is reminded every 4 hours. The critical route holds the crash loop. A crash loop that is still broken is reminded every hour. Four hours is too long to wait before reminding about a down pod. A one-minute repeat would resend the same page while nothing about the alert has changed.

<h3> Part 5 - States </h3>
---

Seen on Alerting → Alert rules, after running the query :

- task-2-55-cpu-alert — Normal — 42, 23, and 17. Three nodes, all under 80.
- task-2-55-pod-restart-alert — Firing — A=4.33 on pod task-2-55-crash in namespace anas-c. Above 3.
- task-2-55-pod-restart-alert with no crashing pod — No data — no number. Slack called it DatasourceNoData and printed [no value].

Pending was not seen. No node stayed above 80%.

Normal :

The condition is false right now. CPU at 42, 23, and 17 is not above 80, so task-2-55-cpu-alert stays Normal and Slack stays quiet.

Pending :

The condition is true, and the pending period is not finished. Only the CPU rule can sit here. Pending means a node is above 80% and the 2 minutes are not up. The restart rule has pending period 0, so it does not stay Pending.

Firing :

The condition has been true long enough. task-2-55-crash restarted about 4 times in 15 minutes, the line is above 3, and the pending period is 0, so the next evaluation fires. CPU would fire only after it stays above 80% for 2 minutes.

No data :

The query returned no series. For the restart rule that means no container restarted more than 3 times in 15 minutes. That is a quiet cluster, not a broken rule. The summary template has no pod or count to fill in, so Slack shows [no value].


<h3> Part 6 - Silence </h3>
---

Created on Alerting → Silences → New silence.

- matcher : team = platform
- duration : 1 hour
- comment : Silencing platform team alerts for Task 2.55 testing

Why this matcher :

Both rules carry team=platform. One silence covers task-2-55-cpu-alert and task-2-55-pod-restart-alert. A tighter matcher, alertname=task-2-55-cpu-alert, would mute only the CPU rule.

What a silence does :

The rule still evaluates. It can stay Pending or Firing on the Alert rules page. Slack is not sent. The silence does not lower CPU and it does not restart a pod.

Resolved is different. Resolved means the condition became false and the rule went back to Normal. Deleting task-2-55-crash did that for the restart rule. The silence only keeps the channel quiet.

Where this is used :

A node drain or a load test will hold CPU above 80%. The CPU rule is right to notice it. On-call should not be paged for a spike that was planned. Silence team=platform for that window. Expire the silence when the window ends, so a later real failure can page again.

This lab silence should be expired after the notes are written, so a later test is not muted.

<h3> Part 7 - Inhibition </h3>
---

Document only. Alertmanager is off on the task 2.51 release (`alertmanager.enabled: false`). This YAML was not applied.

```yaml
inhibit_rules:
  - source_matchers:
      - alertname="task-2-55-cpu-alert"
      - severity="warning"
    target_matchers:
      - alertname="task-2-55-pod-restart-alert"
    equal:
      - instance
```

What it would do :

When the CPU alert is firing, Alertmanager would suppress the pod-restart alert, but only when both alerts have the same `instance` label. A hot node would not mute a crash-loop on a different node.

Why `equal: instance` rarely matches here :

The two rules do not share `instance`. On the CPU alert, `instance` is the node-exporter target, for example `10.42.0.116:9100`. On the restart alert, `instance` is kube-state-metrics, `10.42.0.117:8080`. The node name is on other labels. As written, the rule almost never matches. That is safe, because a CPU page will not accidentally hide a crash-loop. It also means this rule would not stop the noise it describes until both alerts carry one shared label.