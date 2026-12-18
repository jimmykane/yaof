# Private coordination

Use one Orca item per logical subject. Search open and closed items, active Runs, pending decisions and mail before acting. Record the evidence key, owner, scope, revision, phase, next check and receipt. After a concurrent create, reconcile duplicates and defer to the oldest valid item. Claim transitions using `orca bot item set N --expected-version V` with the desired status and comment. A stale version requires a fresh read.

Use native mail for handoffs. Include the subject link, full pair, evidence, requested action, decision boundaries and return address. Verify the delivery receipt. For an ambiguous response, inspect the existing operation and follow the receipt's recovery direction. Never blindly resend.

Keep routine waits and duplicates quiet with `NO_REPLY` where supported. For a decision use Needs you, one private message per material change, and the same item. Give the observed failure, impact, action taken, choices and recommendation. Include no webhook addresses, tokens, private findings in public metadata or customer examples. Record resolution privately. Never promise that a device received a notification.
