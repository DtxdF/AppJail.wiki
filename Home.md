# What is AppJail?

AppJail is an open-source BSD-3 licensed framework entirely written in `sh(1)` and C to create isolated, portable and easy to deploy environments using FreeBSD jails that behaves like an application.

Its goals are to simplify life for sysadmins and developers by providing a unified interface that automates the jail workflow by combining the base FreeBSD tools.

*AppJail offers simple ways to do complex things*

# How-to...

* [...run an application from a FreeBSD jail like a host application](./app_jail)
* [...use a custom repository in a jail with poudriere](./repo)
* [...migrate FreeBSD jails from other frameworks to AppJail](./migrate)
* [...develop a Python application with AppJail](./pyapp)
* [...use tmpfs as AppJail's temporary directory](./tmpdir)
* [...use ZFS inside a jail](./zfs)
* [...use geli(8) with AppJail](./geli)
* [...create a private AppJail mirror](./mirror)
* [...create a VM using an AppJail image](./vm_image)
* [...use tailscale and Virtual Networks](./tailnet)
* [...filter network traffic](./filter)
* [...create an aarch64 jail on a amd64 host](./aarch64)

# Support

* [Telegram](https://t.me/appjail)
* [Issues](../issues)
