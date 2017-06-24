This is the order of ModSecurity actions used in the ModSecurity Handbook, 2nd edition:

```
id
phase
disruptive-action (pass,block,deny)
status
capture
t:xxx (all the transformations in the order they are applied)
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
setenv
setvar
chain
skip
skipAfter
```

The cleanup of the rules is happening for 3.1-dev and tied to issue 808: https://github.com/SpiderLabs/owasp-modsecurity-crs/issues/808