# What is AppJail?

AppJail is an open-source BSD-3 licensed framework entirely written in `sh(1)` and C to create isolated, portable and easy to deploy environments using FreeBSD jails that behaves like an application.

Its goals are to simplify life for sysadmins and developers by providing a unified interface that automates the jail workflow by combining the base FreeBSD tools.

AppJail offers simple ways to do complex things.

# Comparing AppJail

| | AppJail | bastille | pot | iocage | ezjail | |
| --- | --- | --- | --- | --- | --- | --- |
| ZFS support | supported | supported | required | required | supported | ZFS support |
| Language | C, Bourne Shell | Bourne Shell | Rust, Bourne Shell | Python | Bourne Shell | Language |
| Automation | Makejail, Initscripts, Images | Templates | Flavours, Images | Plugins | Flavours | Automation |
| Jail Type | clone, copy, tiny, thin, thick, empty, linux+debootstrap | thin, thick, vnet, Linux, empty | thick | clone, basejail, template, empty, thick | basejail | Jail Type |
| VNET | Supported | Supported | Supported | Supported | Not Supported | VNET |
| Dynamic firewall | Yes | Requires a loopback interface | Yes | No | No | Dynamic firewall |
| Resource control | Full support | Yes, but it does not support statistics and all `rctl(8)` actions and does not support actions by rule | Basic: CPU and memory only | Legacy only | Not Supported | Resource control |
| CPU Sets | Yes | No | Yes | Yes | Yes | CPU Sets |
| IPv6 support | Yes (+SLAAC) | Yes | Yes | Yes | Yes | IPv6 support |
| Linux containers | Yes  | Yes | ?? | Yes | ?? | Linux containers |
| Network management | Virtual networks, Bridges  | No | Subnet, requires `sysutils/potnet` | No | No | Network management |
| Jail dependency | Yes | No | Yes | Yes | No | Jail dependency |
| Supervisor | Yes (Healthcheckers) | No | No | No | No | Supervisor |
| Log management | Yes | No | No | No | No | Log management |
| Parse `jail.conf(5)` file for syntax errors | Yes | Not supported | Yes | Yes | Yes | Parse `jail.conf(5)` file for syntax errors |
| Volume management | Yes | No | Basic, Only supported when using the `fscomp` feature | Basic | No | Volume management |
| Parallel startup | Yes (Healthcheckers, jails & NAT) | No | No | No | No | Parallel startup |
| Netgraph | Yes  | No | No | No | No | Netgraph |
| Startup order control | Yes  | No | Yes, but don't support priorities | Yes | Yes, using `rcorder(8)` | Startup order control |
| X11 support | Yes  | No | No | No | No | X11 support |
| import/export | Yes  | Yes | Yes | Yes | Yes | import/export |

# How-to...

* [...run an application from a FreeBSD jail like a host application](./app_jail)
* [...use a custom repository in a jail with poudriere](./repo)
* [...migrate FreeBSD jails from other frameworks to AppJail](./migrate)
* [...develop a Python application with AppJail](./pyapp)
* [...use tmpfs as AppJail's temporary directory](./tmpdir)

# Support

* [Telegram](https://t.me/appjail)
* [Issues](../issues)
