# PAM integration (manual step)

The Gaokun3 sensor is exposed to fprintd by the installed systemd drop-in.
PAM is intentionally not modified by this package; enable it only after
fingerprint verification works.

The DMS lock screen authenticates through the PAM service `login`, which
includes `system-local-login` -> `system-login` -> `system-auth`.  The greetd
login greeter uses the same `system-login` chain.  Add the fingerprint module
to `/etc/pam.d/system-login` immediately before the `auth include system-auth`
line:

    auth       sufficient pam_fprintd.so max-tries=3 timeout=10

Keep a root shell open while testing so a broken PAM stack cannot lock you out.
`sufficient` means a failed fingerprint falls through to the normal password
prompt.

If you only want the lock screen (and not greetd login), edit the `login`
service instead of `system-login`; if you only want the login greeter, edit
`greetd`.
