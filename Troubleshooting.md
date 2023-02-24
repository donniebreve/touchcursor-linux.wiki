# 1. Check the journal logs
`journalctl --user-unit touchcursor --since -10m`
`journalctl --user-unit touchcursor --follow`

# 2. Try debugging
`cd ~/{downloaded path}`
`make debug`
