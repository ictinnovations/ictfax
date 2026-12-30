Introduction
============

[![Documentation Status](https://app.readthedocs.org/projects/ictfax/badge/?version=latest)](https://ictfax.readthedocs.io/en/latest/)

**Developed by [ICT Innovations](https://ictinnovations.com/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=ictfax)** · [All our open source projects](https://ictinnovations.com/projects/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=ictfax)

**Documentation: [ictfax.readthedocs.io](https://ictfax.readthedocs.io/en/latest/)**

ICTFAX is an open source multi-user [Fax server software] solution. ICTFAX features both inbound as well as outbound faxing solutions using T.38 protocol as well as G.711 passt hrough. ICTFAX is developed over reknown open source __Freeswitch__, __[ICTCore]__ communications frameowrk and Php based Angular framework. It support both inbound and outbound faxing. 

> **Want a full PBX as well?** ICTFax is the fax server on its own. If you also need
> extensions, IVR, call queues and trunk management in the same interface, use
> [ICTPBX Community Edition](https://github.com/ictinnovations/ictpbx-community-edition),
> which adds FusionPBX on top of the same ICTCore foundation. Installing both is not
> necessary, and not supported on one host.

**Installing?** The maintained guide is
[ictfax.org/ictfax-installation-guide](https://www.ictfax.org/ictfax-installation-guide/),
with a tab per distribution. The `INSTALL.md` in this repo and the matching Read the Docs
page describe CentOS 7 and are kept only for older systems.

Quick start with Docker
=======================

The fastest way to see ICTFax running. The image bundles Apache, PHP,
FreeSWITCH, MariaDB and this dashboard, so there is nothing else to install.

```
docker run -d --name ictfax \
  -p 8080:80 \
  -p 5060:5060/tcp -p 5060:5060/udp \
  -p 16384-16484:16384-16484/udp \
  ictinnovations/ictfax:latest
```

Give it about two minutes on first boot while the database is created and the
schema loads, then open `http://localhost:8080/` and sign in with the demo
credentials below. Publish the RTP range as shown or your fax calls will
connect and transfer nothing.

For an external database, volumes and build instructions see
[docker/README.md](docker/README.md).

ICTFAX can be used in following faxing scenarios

* [Email to fax][emailtofax] / [web to fax][webtofax] / [fax to email][emailtofax]
* ATA support supporting both sending and recieving Fax over Fax machines using ATA. 
* G.711 based Fax Origination / Termination / Gateway
* T.38 based Fax Origination / Termination
* PSTN/SS7 based Fax Origination / Termination

A Single GUI is created to cover all the major communication methods and services like:

- Send Document with multiple files (optional)
- Fax to Email
- Extension Support
- DIDs

### Features

By Using ICTFax a user can manage:

  * Outbound Fax
  * Inbound Fax
  * Fax DIDs
  * Fax Extensions
  * Contacts Management
  * Fax Documents
  * User Management
  * Provider / Trunks

For more information please visit [ICTFAX Website][official]

Screenshots
===========

The dashboard, with live counters for inbound and outbound fax, DIDs, users and
tenants:

![ICTFax dashboard](https://raw.githubusercontent.com/ictinnovations/ictfax/ictfax-13/doc/screenshots/dashboard.png)

Outbound fax, showing per-job status and a retry action on anything that failed:

![ICTFax outbound fax list](https://raw.githubusercontent.com/ictinnovations/ictfax/ictfax-13/doc/screenshots/outbound-fax.png)

Inbound fax, where each received document can be viewed, downloaded or marked
as read:

![ICTFax inbound fax list](https://raw.githubusercontent.com/ictinnovations/ictfax/ictfax-13/doc/screenshots/inbound-fax.png)

You can click through the same interface yourself on the [demo site][demo].

Documentation
=============

* [Installation Guide][install]
* [Administration Guide][admin]
* [User Guide][user]


Demo
====
Visit [ICTFAX Demo][demo] site and use following credential to login

#### Admin Account
* username: admin@ictcore.org
* password: helloAdmin

#### User Account
* username: user@ictcore.org
* password: helloUser


Credits
=======
ICTFAX is developed by [ICT Innovations][developer]
ICTFax developed over [ictcore] , a open source freeswitch based framework for developers 

[official]: https://ictfax.org/ "ICTFAX Open Source Online FAX & Email to FAX Solution"
[gpl3]: https://www.gnu.org/licenses/gpl-3.0.html "GNU GPL V.3 License"
[install]: https://ictfax.org/content/ictfax-installation-guide "ICTFAX Installation Guide"
[admin]: https://www.ictfax.org/content/ictfax-admin-guide "ICTFAX Administration Guide"
[user]: https://www.ictfax.org/content/ictfax-user-guide "ICTFAX User Guide"
[emailtofax]: https://ictfax.org/fax-services-email-to-fax-software-fax-to-email-server "Email to fax, Fax to Email"
[webtofax]: https://ictfax.org/online-fax-services-web-to-fax-software "Online Fax, Web to fax"
[forum]: https://forum.ictfax.org/ "ICTFAX Discussion Forum"
[demo]: https://demo.ictfax.com/ "ICTFAX Demo"
[developer]: https://www.ictinnovations.com/ "ICT Innovations's official website"
[ICTCore]: https://www.ictcore.org/ "ICTCore Communications framework"
[ictcore]: https://github.com/ictinnovations/ictcore/  "communications framework for web developers"
[fax server software]: https://www.ictfax.org/ "Fax Server Software"
