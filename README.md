# boxos-uptime

External uptime monitor for https://receptionist.boxos.dev (/health and /ready), run every 5 minutes by GitHub Actions (public repo = free minutes).
Alerts go to ryan@boxos.dev through Resend (Actions secret RESEND_API_KEY, a send-only key limited to boxos.dev). State is a GitHub issue labelled `outage`.

Test the alert path: Actions > uptime > Run workflow with base_url=https://down.invalid, then run it again with the field empty to see the recovery email.
