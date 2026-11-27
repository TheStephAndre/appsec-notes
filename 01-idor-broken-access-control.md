# Unauthorized Access to User Data Through Broken Access Control (IDOR)

## Finding — What Is the Problem?

### Summary
The application does not properly verify whether a logged-in user is authorized to access a requested resource. As a result, an authenticated user can view another user's private information simply by changing an identifier inside an HTTP request. This flaw is known as an **Insecure Direct Object Reference (IDOR)** and is a common form of broken access control.

In plain terms: logging into your own account should never give you access to another customer's data.

### Where It Occurs
An authenticated account feature, such as:

```http
GET /api/account/details?id=USER_ID
```

### Severity: High (Context-Dependent)
If users can view sensitive personal data belonging to other customers, this issue can result in a serious privacy breach. Severity in practice depends on the sensitivity of the exposed data, how many records/users are affected, and whether the endpoint is exposed broadly.

---

## Evidence — How Was It Identified?

In an authorized test environment, the issue is verified as follows:

1. Log in using a test account (**User A**).
2. Access the account details endpoint and note the identifier associated with **User A**.
3. Using the same authenticated session, replace that identifier with the identifier of a second test account (**User B**).
4. Observe whether the application returns **User B**'s data instead of rejecting the request.

### Illustrative Request

```http
GET /api/account/details?id=1002 HTTP/1.1
Host: example.test
Cookie: session=USER_A_SESSION
```

### Expected vs. Vulnerable Behavior
* **Expected behavior:** The server verifies that the authenticated user owns or is explicitly authorized to access the requested record. If **User A** requests **User B**'s data, the application denies access (for example, returning `403 Forbidden` or `404 Not Found` depending on the endpoint's design).
* **Vulnerable behavior:** The server returns **User B**'s private account data even though the session belongs to **User A**, proving missing authorization checks.

*(Note: These HTTP examples are illustrative representations from a controlled test scenario, not a live production target.)*

---

## Impact — Why Should a Business Care?

Broken access control threatens core business guarantees:

* **Confidentiality:** Attackers may expose customer names, email addresses, personal details, or financial records.
* **Integrity:** If similar missing checks affect write or update endpoints, attackers could alter another user's data.
* **Availability:** Depending on the functionality, unauthorized requests could disrupt service or delete user resources.

For a company—particularly in the case of a SaaS product—access to data across different users breaks the fundamental promise of customer and account isolation, leading to a loss of customer trust, regulatory risks, costs associated with incident management, and potential damage to the company’s reputation.---

## Fix — How Should It Be Resolved?

### Immediate Action
Review every endpoint that reads, updates, or deletes user-owned resources, and enforce server-side authorization checks on every request. Never trust an object ID supplied by the client on its own.

### Before: Vulnerable Python Example

```python
user_id = request.args.get("id")
account = db.get_account(user_id)
return jsonify(account)
```

The endpoint fetches an account using a client-supplied ID without checking whether the current user owns it.

### After: Safer Python Example

```python
if not current_user.is_authenticated:
    abort(401)

raw_id = request.args.get("id")
try:
    account_id = int(raw_id)
except (TypeError, ValueError):
    abort(400)

account = Account.query.filter_by(id=account_id, owner_id=current_user.id).first()
if account is None:
    abort(404)

return jsonify(account.to_dict())
```

Key improvements in this example:
* Verify authentication first (`current_user.is_authenticated`) before checking resource access.
* Validate and cast `id` at the input boundary so malformed values fail cleanly with `400 Bad Request` instead of triggering unhandled errors.
* Scope the query by `owner_id=current_user.id` so unauthorized records are not loaded in the first place. In production, enforce authorization consistently across queries or via a centralized authorization layer.

### Verification After Applying the Fix
1. Sign in as a test user and confirm you can still access your own account data.
2. Attempt to request another test user's account ID and confirm access is blocked.
3. Repeat verification across related read, update, and delete endpoints.

---

## Connection to AI Security

The same authorization gap exists in AI applications that rely on **Retrieval-Augmented Generation (RAG)**. If an internal assistant searches through corporate documents or vector representations (embeddings) without accounting for user access rights, an employee could potentially access confidential files belonging to another team or client. The root cause is the same: data is retrieved without first verifying whether the user is authorized to access it.

---

## Conclusion

IDOR is more than a mismatched ID—it is a breakdown in boundaries between users. Authentication proves *who* someone is; authorization decides *what* they can access. Both must be enforced reliably.

## References
* OWASP Top 10 — A01: Broken Access Control: https://owasp.org/Top10/A01_2021-Broken_Access_Control/index.html
* PortSwigger Web Security Academy — Insecure Direct Object References (IDOR): https://portswigger.net/web-security/access-control/idor
* OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
