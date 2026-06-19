### Post-push verification (MANDATORY)

The exit code from `git push` is NOT enough. An expired token, network blip, or server-side rejection can produce a non-zero exit that the agent's error-handling catches, BUT the agent can also encounter subtle failures where push appears to succeed but the remote didn't actually accept the commits.

**Verify commits actually landed on remote:**

```bash
cd /root/newsfeed
git fetch origin main
LOCAL=$(git rev-parse HEAD)
REMOTE=$(git rev-parse origin/main)
if [ "$LOCAL" != "$REMOTE" ]; then
  echo "PUSH VERIFICATION FAILED: local HEAD ($LOCAL) != origin/main ($REMOTE)"
  echo "Commits were NOT pushed to remote."
  notify_discord_failure "Push verification failed — local/remote divergent"
  exit 1
fi
echo "Push verified: local HEAD matches origin/main ($LOCAL)"
```

The cron's `last_status: ok` means the agent loop completed, NOT that data reached GitHub. **The only reliable indicator that the newsfeed is live on GitHub Pages is `git log origin/main..HEAD` returning zero lines after push** — if you cannot verify this, the TV screen may still show yesterday's content despite a green cron status.

### Push retry logic

If push fails:
- Wait 30s, retry (attempt 2)
- Wait 30s, retry (attempt 3)
- If still failing: leave commits in local branch, notify Discord with error, exit without rolling back

If `git pull --rebase` later gives conflict because someone else pushed during your work:
- For news JSON files: keep your version (`git checkout --ours <file>`)
- For active.json: keep your version (you set date_test)
- For anything else: stop, notify Discord, do not auto-resolve

---

## Step 9: Patch Vault

Mark used items in the vault as `status: newsfeed` so future runs don't re-pick them.

For each item written to the newsfeed, find its block in the vault file and change `status: available` → `status: newsfeed`.

```bash
# Per item, using sed with anchor to the item's URL to avoid wrong matches
sed -i "/url: <item_url>/,/^## /{s/status: available/status: newsfeed/}" "$VAULT_FILE"
```

Verify after: `grep -c 'status: available' "$VAULT_FILE"` should equal the count of items NOT picked.

---
