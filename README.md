# boxos-uptime

External uptime monitor for https://receptionist.boxos.dev (/health and /ready), run every 5 minutes by GitHub Actions (public repo = free minutes).
Alerts go to ryan@boxos.dev through Resend (Actions secret RESEND_API_KEY, a send-only key limited to boxos.dev). State is a GitHub issue labelled `outage`.

Test the alert path: Actions > uptime > Run workflow with base_url=https://down.invalid, then run it again with the field empty to see the recovery email.

Notifications: a healthy run sends nothing. Email (and the GitHub outage issue) only on DOWN, a STILL DOWN reminder at most hourly, and RECOVERED after a real outage. The job stays green on healthy runs even if the GitHub API or the keep-alive push fails, so GitHub never emails "run failed" / "run fixed" while the site is up. The keep-alive is an empty commit made only when the last commit is over 25 days old; it triggers no workflow and sends no email.
