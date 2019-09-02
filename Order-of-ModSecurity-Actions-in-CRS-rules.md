This is the recommended order of ModSecurity actions:

```
id
phase
pass | block | deny | drop | allow | proxy | redirect
status
capture
t:xxx
log
nolog
auditlog
noauditlog
msg
logdata
tag
sanitiseArg
sanitiseRequestHeader
sanitiseMatched
sanitiseMatchedBytes
ctl
ver
severity
multiMatch
initcol
setenv
setvar
expirevar
chain
skip
skipAfter
```

The cleanup of the rules is happening for 3.2-dev and tied to issue 1532: https://github.com/SpiderLabs/owasp-modsecurity-crs/issues/1532