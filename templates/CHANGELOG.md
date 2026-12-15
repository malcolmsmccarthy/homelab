# example-host: change log

One line per change, appended at the time of the change. Format:

    YYYY-MM-DD HH:MM <local zone> (HH:MM UTC)  <who made it>  <what changed, and on whose approval>.  undo: <the exact step>

Example:

    2026-01-15 14:02 CST (20:02 UTC)  agent session, on the owner's go  /etc/example/example.conf, 1 line, match count asserted: max_connections 100 to 200. Backup /etc/example/example.conf.bak-20260115T200200Z; service reloaded.  undo: cp -p /etc/example/example.conf.bak-20260115T200200Z /etc/example/example.conf, then reload the service
