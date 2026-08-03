The configuration snippets we provide are grouped into the following sections:

50-59 (50-rules-*.conf)
Window rules (for_window, assign and related configuration).

60-69 (60-bindings-*.conf, 65-mode-*.conf)
Key bindings and binding modes.

90-94 (90-*.conf)
System applications: bars, idle daemons and other components.

95-99 (95-*.conf)
Autostart applications.

Overrides and load precedence
Fedora configuration abuses the implementation details of the Sway configuration parser ([wordexp(3p)](https://man7.org/linux/man-pages/man3/wordexp.3p.html)) to implement an overrides mechanism for the snippets.


The priority increases from the packaged configuration to a system-wide configuration and an user configuration directories:

/usr/share/sway/config.d/*.conf

/etc/sway/config.d/*.conf

$XDG_CONFIG_HOME/sway/config.d/*.conf (defaults to ~/.config/sway/config.d/*.conf)


source : https://docs.fedoraproject.org/en-US/atomic-desktops/sway-configuration-guide/