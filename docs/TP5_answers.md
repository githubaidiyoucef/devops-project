# TP5 answers: GitOps, Error Budgets and a Canary

Team members:
- Aidi Youcef Abdelkader
- Hadji Youcef Houssem Eddine
- Zernouh Lakhdar

---

## Exercise 1: Argo CD and the cluster with no public address

**(a) Direction of the connection.**
The connection goes from the cluster to GitHub (outbound, a "pull"). The Argo CD agent runs inside the cluster, contacts GitHub over HTTPS and reads the `deploy` branch. GitHub never has to connect to the cluster, which is why it works even if the cluster has no public address.

**(b) Credentials.**
- GitHub Actions running `kubectl apply` needs a kubeconfig or token with write access to the cluster, stored as a secret in GitHub. The cluster API must also be reachable from the internet.
- Argo CD needs nothing to read a public repository (no password). Its write access to the cluster is a service account that stays inside the cluster.

**(c) Smaller target for an attacker.**
The Argo CD (pull) method. No powerful cluster credential is stored outside the cluster, and the cluster API does not have to accept connections from outside. With the push method, an attacker who steals the GitHub secret, or who can change the workflow, gets write access to the cluster.

---

## Exercise 2: Changing the cluster by hand

**(a)** After 20 seconds there is **1 replica** (`READY 1/1`), not the 5 that I asked for. The 4 new pods were created, then terminated after a few seconds.

**(b)** The setting `selfHeal: true` in the `syncPolicy.automated` section of `cluster/argocd-app.yaml`. Argo CD compares the cluster with Git, sees the difference (5 replicas against 1 in Git) and puts the cluster back.

**(c)** Any manual repair is temporarily applied and then cancelled by Argo CD within seconds. The engineer cannot fix production by hand: the fix disappears, and the incident can come back.

**(d)** The engineer must make the change in Git (a commit, or `git revert` of the bad commit) on the `deploy` branch and push it. Argo CD then applies it and keeps it. The change also leaves a record.

---

## Exercise 3: Error budget

**(a) Error budget.**
30 days = 30 × 24 × 60 = 43 200 minutes. The objective allows 0.5 % of failures: 43 200 × 0.005 = **216 minutes** of total failure.

**(b) Measured ratio.**
I measured `ok=163 err=37` out of 200 requests, so the error ratio is 37 / 200 = **0.185** (18.5 %). The metric agrees (`5xx` = 37, `2xx` = 163). It is close to the injected 0.2. The small difference is normal, because each request fails at random and 200 requests is a small sample.

**(c) Time to spend the whole month's budget.**
The allowed ratio is 0.005 and the measured ratio is 0.185. The budget burns 0.185 / 0.005 = 37 times faster than allowed. So the budget of 30 days (720 hours) lasts 720 / 37 ≈ **19.5 hours**. (With exactly 0.2, it would be 18 hours.)

**(d) Prometheus alert.**
The metric is `scoreboard_http_requests_total`, with the labels `method`, `route` and `status` (`2xx`, `5xx`, ...).

    sum(rate(scoreboard_http_requests_total{route="/scoreboard",status="5xx"}[5m]))
    /
    sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m]))
    > 0.005

This fires when the error ratio is above the 0.5 % allowed by the objective. In practice, a burn-rate alert is better (for example `> 14.4 * 0.005` over 5 minutes and 1 hour), because it warns before the whole budget is spent.

---

## Exercise 4: `git revert` against `kubectl rollout undo`

**(a) Record left.**
- `git revert` creates a new commit (`73d64ab`) with the author, the date and a message, and it points to the commit that it cancels (`46fa6f7`). It is permanent, reviewable, and visible to everyone who reads the repository. The history stays complete.
- `kubectl rollout undo` only adds a revision number in the cluster history (`rollout history` shows revisions 2 and 3 with `CHANGE-CAUSE <none>`). It has no author, no reason and no link to a commit. It lives only in the cluster, and Kubernetes keeps a limited number of revisions.

**(b) `kubectl apply -f k8s/` from `main` one minute later.**
`main` does not contain the `deploy:` changes. The apply would change the cluster for a short time to what `main` says. But Argo CD has `selfHeal: true`: it sees that the cluster differs from the `deploy` branch and puts it back. So the manual apply does not last (same as Part B). Also, with `rollout undo`, Git would still contain the bad version, and Argo CD would put it back; the real fix has to be in Git.

---

## Exercise 5: Canary

**(a)** The 20 answers: **16 `decay` and 4 `static`**.

**(b)** The number of pods behind the Service decided the ratio. The Service selects `app: scoreboard`, so it matches the 3 stable pods and the 1 canary pod, and it spreads connections over the 4 pods. The canary gets about 1/4 of the traffic (25 %). 4 out of 20 (20 %) is close to that; the difference is random.

**(c)** Change the replica counts. For about 10 % of the traffic, set `replicas: 9` in `k8s/deployment.yaml` and keep `replicas: 1` in `k8s/deployment-canary.yaml`. That gives 1 canary pod out of 10. (A finer split needs a tool that weights traffic, such as an ingress controller or a service mesh.)

**(d)** With `kubectl delete`, I would change the cluster by hand. Argo CD (`selfHeal: true`) sees that Git still contains `deployment-canary.yaml` and creates it again. Only a change in Git lasts. `git rm` removes the file from the source of truth, and with `prune: true` Argo CD then deletes the canary. It also leaves a commit that shows who rejected the canary, when, and why.

**(e)** Automated canary analysis uses the **error ratio** (the `5xx` share of `scoreboard_http_requests_total`), and can also use latency. The rule compares the canary with the stable version over a few minutes. For example: if the canary's error ratio is higher than the stable pods' ratio (or above the 0.5 % objective), roll back automatically; if it stays at or below the stable ratio, increase the canary's share. The metric needs a label that tells the two tracks apart (for example the pod name or the `track` label).
