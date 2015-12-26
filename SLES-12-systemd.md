Main interface to systemd is: **systemctl**

Recommended to create a shorter alias in the _~/.alias_ file.


|Pre SLES 12 runlevel | systemd target|
|---|---|
| 0 | poweroff.target |
| 1 | rescue.target |
| 2, 3, 4 | multi-user.target |
| 5 | graphical.target |
| 6 | reboot.target |

Change to a new target (runlevel):

` #systemctl isolate multi-user.target `

Reboot:

`#systemctl reboot `

Default runlevel:

`#systemctl default `

systemd aliases:

| Alias | Target |
|---|---|
| runlevel0.target | poweroff.target |
| runlevel1.target | rescue.target |
| runlevel2.target | multi-user.target |
| runlevel3.target | multi-user.target |
| runlevel4.target | multi-user.target |
| runlevel5.target | graphical.target |
| runlevel6.target | reboot.target |

Get default target:

`#systemctl get-default`

Set default target:

`# systemctl set-default multi-user.target`

Enable/disable services:

`systemctl enable xinetd.service`

`systemctl disable xinetd.service`

Check if service is enabled:

`#systemctl is-enabled xinetd.service`

Starting, stopping, restarting services:

`#systemctl start cupsd.service`

`#systemctl stop cupsd.service`

`#systemctl restart cupsd.service`

Checking status of a service:

`#systemctl status cupsd.service`

`#systemctl -l status cupsd.service`

systemd reload:

`#systemctl daemon-reload`

systemd restart:

`#systemctl daemon-rexec`


