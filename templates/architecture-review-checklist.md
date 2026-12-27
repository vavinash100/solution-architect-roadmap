# Architecture review: <solution>

- **Date:** <...>  |  **Reviewers:** <...>  |  **Stage:** Before build | Before go-live

Answer **Yes**, **No** or **Not needed (why)**. A "No" needs an owner and a date, not a debate.

## Purpose
- [ ] The problem and the users are clear in one paragraph.
- [ ] Targets have numbers: availability, speed, load, RTO, RPO.
- [ ] A simpler option was considered, and the reason against it is written down.

## Reliability
- [ ] Each dependency has a timeout, a retry limit and a plan when it is down.
- [ ] Retried operations are safe to repeat.
- [ ] Zone failure is covered, and region failure is covered or accepted in writing.
- [ ] A restore was tested, not only a backup taken.

## Security and privacy
- [ ] Services use managed identities, and there are no secrets in code or settings.
- [ ] Permissions are checked on the server for each object.
- [ ] Data is classified, and region and retention are agreed.
- [ ] A threat model exists for the main flow.
- [ ] Logs contain no passwords, tokens or unneeded personal data.

## Cost
- [ ] The main cost drivers and the monthly range are known.
- [ ] Budgets, alerts and tags are in place.
- [ ] Non-production resources stop when unused.

## Operations
- [ ] Everything is built from code, and a new environment can be created.
- [ ] A release can be undone, including its database change.
- [ ] Alerts reflect user impact and reach a named person.
- [ ] A runbook covers the three most likely failures.

## Performance
- [ ] A load test passed at expected peak with headroom.
- [ ] The next bottleneck is known.

## If AI is used
- [ ] A test set, a pass mark and an owner for quality exist.
- [ ] Permissions are applied before data reaches the model.
- [ ] Actions that change data need approval or can be undone.
- [ ] Token use is limited and measured.

## Result
**Approved | Approved with actions | Not yet**

| Action | Owner | Due |
|---|---|---|
| <...> | <...> | <...> |
