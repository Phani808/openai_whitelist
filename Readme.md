# Network Whitelisting Guide

This guide provides instructions for whitelisting the domains required to access OpenAI services and related storage.

---

## Required Domains

* **OpenAI API**

  * `api.openai.com`
  * Used for all API requests to OpenAI services.

* **Azure Blob Storage**

  * `*.blob.core.windows.net`
  * Used for file storage and retrieval by OpenAI and related integrations.

---

## Ports

* **443 (HTTPS)** – Must be open for secure communication.

---

## Whitelisting Instructions

### Firewall / Network Security

1. Log in to your firewall or network security management console.
2. Navigate to the **Allowlist / Whitelist** configuration.
3. Add the following domains:

   * `api.openai.com`
   * `*.blob.core.windows.net`
4. Save and apply the configuration.

### Proxy Configuration

If your organization uses a proxy:

* Ensure outbound HTTPS traffic to these domains is allowed.

---

## Testing Connectivity

After whitelisting, you can verify connectivity with `curl`.

### Test OpenAI API

```bash
curl -v https://api.openai.com/v1/models \
  -H "Authorization: Bearer <token>"
```

* Replace `<token>` with your actual **OpenAI API key**.
* A successful response will return a list of available models.
* If you see a connection error, the domain may still be blocked.

### Test Azure Blob Storage

```bash
curl -v https://<your-storage-account>.blob.core.windows.net
```

* Replace `<your-storage-account>` with your Azure storage account name.
* A valid response (or authentication error for private containers) confirms connectivity.

---
