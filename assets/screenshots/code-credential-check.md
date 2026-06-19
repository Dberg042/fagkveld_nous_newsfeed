## Step 0: Verify Git Credential (Fail Fast)

Before any work, confirm the stored git credential is still valid. An expired/revoked token causes push to succeed locally (commit + local ref update) but fail silently at remote — the agent reports `ok` but GitHub Pages never updates.

**CRITICAL: Public repos return 200 from unauthenticated API calls.** Do NOT use the public branch ref endpoint — it gives false positives. Always test against an authenticated endpoint.

```bash
cd /root/newsfeed
# Extract token from the first .git-credentials line and test via /user (requires auth)
# This catches empty files, expired tokens, and wrong format (e.g. "label:token")
TOKEN=$(sed -n 's|^https://[^:]*:\([^@]*\)@github.com$|\1|p' ~/.git-credentials 2>/dev/null | head -1)
if [ -z "$TOKEN" ]; then
  echo "CREDENTIAL CHECK FAILED: ~/.git-credentials has no valid token entry"
  echo "Expected format: https://<user>:<github_pat_...>@github.com"
  echo "Common mistake: writing 'label:token' instead of the https URL format."
  exit 1
fi
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: token $TOKEN" \
  "https://api.github.com/user" 2>&1)

if [ "$HTTP_CODE" != "200" ]; then
  echo "CREDENTIAL CHECK FAILED (HTTP $HTTP_CODE) — token expired or revoked"
  echo "Action: Generate a new github_pat at https://github.com/settings/tokens (scope: repo)"
  echo "Then update ~/.git-credentials to: https://Dberg042:<new_token>@github.com"
  exit 1
fi
echo "Credential valid (HTTP $HTTP_CODE)"
```

If this check fails: **stop immediately, notify Discord with the failure diagnosis, exit**. Do NOT read vault, do NOT build JSONs, do NOT create folders — all of that work is wasted if push will fail.