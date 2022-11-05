# Illegal instruction
`WARNING!!!!!!!! AVX instruction set not detected`

yeah, you use x86 machine without AVX instruction set, did you use hosting platform ? better get refund.

# Blocked Host 403

`{"error":"Host is blocked","status":403}`

Of course, you either forgot to set `ALLOW_ALL_HOST=true` or `ALLOWED_HOST=host` on .env or have that host inside `BLOCKED_HOST=` , else there's no explanation unless you messed with NSFWModel.js or your dns server being dogshit, better check your DNS.