# Stored Cross-Site Scripting: When User Content Becomes Executable Code

## Finding — What Is the Problem?

### Summary
The application allows users to submit content that is stored and subsequently displayed to other users, without properly handling potentially executable HTML or JavaScript code. An attacker can exploit this behavior by submitting malicious content that executes when another user views the affected page.

Unlike *reflected* XSS attacks, where malicious content is typically delivered via a specific request, *stored* XSS attacks persist within the application and can affect multiple visitors.

### Where It Occurs
Features built around user-generated content, such as:
* Product reviews
* Public comments
* User profiles
* Discussion forums

### Severity: High (Context-Dependent)
Because stored XSS can affect multiple visitors—including administrators—it can lead to exposed sensitive data or unauthorized actions in a victim's session. Actual severity depends on where the code executes, who views the page (such as privileged staff), and what browser defenses are active.

---

## Evidence — How Was It Identified?

In an authorized test environment or local lab, verification follows this sequence:

1. Locate a feature that accepts, stores, and renders user-submitted content.
2. Submit a harmless proof-of-concept payload using an HTML event handler.
3. Load the page using a separate test account.
4. Check whether the browser executes the submitted malicious content (malicious script) instead of displaying it as harmless text.

### Illustrative Proof of Concept

```html
<img src="x" onerror="alert('XSS')">
```


### Expected vs. Vulnerable Behavior
* **Expected behavior:** User input is treated as plain text or safely sanitized according to strict formatting rules. The browser never executes untrusted script submitted by another user.
* **Vulnerable behavior:** The application renders the input as active HTML, causing the `onerror` handler to execute when another user views the page.

### Evidence to Capture
* Initial payload submission
* Stored value returned by the application
* Page view from a separate test account
* Browser behavior showing whether code executed or stayed inert

*(Note: These steps describe a controlled verification process and do not claim testing against any specific real-world target.)*

---

## Impact — Why Should a Business Care?

Stored XSS puts both users and the business at risk:

* **Confidentiality:** Malicious scripts running in a victim's browser may access data exposed on the page or accessible within that origin, subject to browser controls.
* **Integrity:** Attackers may alter displayed content or trigger unauthorized actions using the victim's active session.
* **Availability:** Malicious scripts can compromise user interface workflows or repeatedly disrupt users who are viewing the page.

For a company, the consequences include account compromise, fraudulent activity, a loss of customer trust, and costs associated with incident management. The risk increases significantly when moderators or administrators review user-submitted content: a vulnerability in a public comment section can quickly affect accounts with elevated privileges.

---

## Fix — How Should It Be Resolved?

### Immediate Action
Encode untrusted user data for its output context before inserting it into HTML, and avoid insecure DOM sinks like `innerHTML` when secure text-based APIs will work instead.

### Before: Vulnerable JavaScript Example

```javascript
const comment = userInput;
document.getElementById("comments").innerHTML = comment;
```

Setting `innerHTML` parses the string as HTML, allowing injected tags and event handlers to execute.

### After: Safer JavaScript Example

```javascript
const comment = userInput;
document.getElementById("comments").textContent = comment;
```

Using `textContent` renders the input as literal text rather than executable markup. If rich HTML formatting is genuinely required, pass the content through a well-maintained HTML sanitizer configured for your allowed tags and attributes before rendering.

### Additional Protections
* Apply context-appropriate output encoding everywhere data is rendered
* Deploy a restrictive Content Security Policy (CSP) as defense in depth
* Set appropriate cookie flags (such as `HttpOnly` on session cookies where applicable)
* Validate and sanitize rich-text inputs according to intended use

### Verification After Applying the Fix
1. Submit the same harmless test input.
2. Open the page from a different test account.
3. Confirm the text displays safely without executing.
4. Check other places where user-generated content is displayed.

---

## Connection to AI Security

"Stored XSS" (Stored Cross-Site Scripting) attacks pose a direct risk to products based on artificial intelligence. Consider an application that uses a language model to summarize tickets, generate recommendations, or format responses, and then displays this output to other users. If the application treats the model's output as safe HTML, a manipulated or unexpected response could allow for the injection of executable scripts into the visitors' browsers.

It is important to distinguish between two concepts: "prompt injection" influences the behavior of an AI model, whereas an "XSS" attack occurs when untrusted content is executed by a browser. In both cases, content generated by an AI should be treated as untrusted input data.

---

## Conclusion

Stored XSS attacks occur when an application blurs the line between data and executable code. Never assume that content is safe simply because it originates from your database or an AI model; it is how that content is handled when displayed that determines whether it is safe.

## References
* OWASP — Cross-Site Scripting (XSS): https://community.owasp.org/attacks/xss/
* PortSwigger Web Security Academy — Stored XSS: https://portswigger.net/web-security/cross-site-scripting/stored
* OWASP — Cross-Site Scripting Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
