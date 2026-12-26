# VPN subscription files

## Files
- `MCI_subscription_base64.txt`: Base64 subscription payload for the three MCI-labelled profiles.
- `Irancell_subscription_base64.txt`: Base64 subscription payload for the three Irancell-labelled profiles.
- `Combined_6_profiles_base64.txt`: both groups (six entries).
- The `.txt` files without `base64` contain plain URI lines for manual clipboard/import use.

## GitHub setup
1. Create a **Public** repository only if you accept that anyone with the Raw URL can read these credentials. Prefer a **Private** repository, but note that many VPN clients cannot fetch private GitHub Raw URLs without authentication.
2. Upload the desired `*_base64.txt` file.
3. Open the file in GitHub and select **Raw**.
4. Copy the Raw URL and add it as a subscription URL in the client, if the client supports URL subscriptions.
5. After replacing the file in the repository, refresh/update the subscription in the client.

Raw URL pattern (replace USER, REPO, BRANCH and FILE):
`https://raw.githubusercontent.com/USER/REPO/BRANCH/FILE`

## Important limitations
- These are static subscriptions. GitHub hosts the file; it does not test, repair, speed up, or rotate the servers.
- The MCI and Irancell files contain the same three endpoints and connection parameters; only profile names differ. They do **not** bind traffic to a SIM/operator. On a dual-SIM phone, select the mobile-data SIM in Android before connecting.
- No server-side or transport parameters were changed because the server configuration is unknown. Unverified changes to ports, TLS/Reality keys, flow, XHTTP path/host, or Shadowsocks credentials could break working connections.
- Treat the files and Raw URLs as secrets: they contain working access credentials. Do not publish them in a public repository. If they have already been exposed publicly, ask the provider to rotate/revoke them.
