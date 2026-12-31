# Final Report: Matrix Server as a communication platform for the DMI

**Authors:** Noah Klaholz, Vincent Schall, Chris Jacomet

**Date:** TODO

## Problem Statement / Goals

The DMI at the University of Basel currently uses Discord as a communication platform. Discord is proprietary, externally hosted and has no integration into university identity management.

The project aimed to design, implement and deploy a production-ready, self-hosted Matrix server as infrastructure for the DMI. Built on the Matrix open communication protocol, it was to serve as a privacy-focused, in-house alternative to Discord.

The intended result was a fully operational service, running on a VM provided by the ITS, with integration into the Switch edu-ID authentication infrastructure already used. The project was also to include complete hand-off documentation enabling IT Services or other groups to maintain and extend the system.

**Core goals:**
- Containerised deployment stack (Docker Compose) on a single VM
  - Synapse (Matrix homeserver) with a PostgreSQL database backend and rate limiting
  - Element Web as a self-hosted, preconfigured web client, to make onboarding easier while still letting users choose their own Matrix client
  - Nginx reverse proxy with TLS
  - Switch edu-ID integration, so users can log in with their existing credentials and the server never needs to authenticate users itself
  - Discord-Matrix bridge (mautrix-discord) to migrate or mirror existing content
- Playbook for ITS (e.g. Ansible) for setup and maintenance
- Automated backup procedure and tested restore process

**Optional goals:**
- Coturn (TURN/STUN server) for voice and video calls
- Prometheus and Grafana for operational monitoring and alerting
- User guide in the form of a website

## What Was Achieved

MARVIN (Matrix Academic Real-time, Versatile Instant-messaging Network) runs on the ITS VM and is available at <https://matrix.dmi.unibas.ch>. Users can chat in direct messages, groups and course spaces, either in the browser or with any Matrix client. The main goal that was not reached is the Switch edu-ID login. Accounts are created through personal signup links instead.

### Status of the original goals

| Goal | Status | Result |
|---|---|---|
| Docker Compose stack | Done | All services run in one stack on the VM, set up by scripts |
| Synapse with PostgreSQL | Done | Closed server: no federation, no open registration |
| Rate limiting | Done | Synapse's default limits, plus a stricter limit on the signup and password reset pages |
| Element Web | Done | Preconfigured for our server and served on the main domain |
| Nginx with TLS | Done | Let's Encrypt certificate, issued and renewed by ITS |
| Switch edu-ID login | Not done | Onboarding with ITS started and integration steps documented, but login is not connected |
| Discord bridge | Not done | Not part of the deployed stack |
| Playbook for ITS | Partly done | Setup scripts and technical documentation instead of an Ansible playbook |
| Backup and restore | Partly done | One script each for backup and restore. Backups are started by hand and stay on the VM |
| Hand-off documentation | Done | [Technical documentation](technical-documentation.md) covering setup, administration, extension and troubleshooting |
| Coturn (optional) | Partly done | Deployed for 1:1 calls, but calls are not reliable |
| Prometheus and Grafana (optional) | Not done | Not part of the deployed stack |
| User guide website (optional) | Done | Live at <https://matrix.dmi.unibas.ch/guide> |

### Additional work

These parts were not in the original project description:

- **Admin bot:** our own bot lets professors and TAs run their courses through chat commands. It creates course spaces and rooms, invites students from an email list, manages exercise groups, and posts messages such as points to each group or student. The code is in a [separate repository](https://github.com/matrix-unibas/adminBot).
- **Accounts without edu-ID:** the admin bot issues personal signup links and provides web pages for signup and password recovery.
- **Bots for professors:** professors can upload their own bots, which an admin approves by default. They run in a separate maubot instance with its own restricted database role, so they cannot reach the admin bot's credentials or the Synapse database.
- **Administration:** global admins manage users, rooms and media in the Ketesa web interface. The admin API behind it is only reachable from the university network or VPN.
- **Terms and Conditions:** users must accept them before they can send messages.
- **Group calls:** the LiveKit backend is deployed, but group calls are disabled in Element because they did not work reliably enough.

### Open points

- Connect the login to the university identity provider
- Schedule the backups and copy them off the VM.
- Make 1:1 calls reliable, then test and enable group calls.
- Add monitoring and alerting.

## Individual Contributions

### Noah Klaholz

TODO

### Vincent Schall

My work focused on the server and its deployment, the web client, voice and video calls, and the documentation.

**Server and deployment.** I requested the VM and domain from ITS and prepared the storage and the repository for the first deployment. The first attempt failed: clients could not sync, and later the services could not log in to the database. Together with Chris, I traced this to nginx using the certificate of the wrong hostname and to a database volume left over from an earlier test. Fixing both gave us the first working deployment. I later fixed a Synapse crash that occurred when the containers were started without our setup script, because Synapse then ran as a user who could not read its own signing key. In November, we reset the server to a clean state as a team, and I disabled open registration.

**Element Web and administration.** I added a self-hosted Element Web on the main domain, so users can start without installing a client. I also replaced the admin interface on the server, where login worked but users and rooms could not be loaded, with a locally run Ketesa. The admin API it needs is only reachable from university and VPN addresses.

**Voice and video calls.** Chris integrated coturn, and I hardened its configuration, for example by blocking most private address ranges and limiting usage. When 1:1 calls had no audio or video, I analysed the network traffic with tcpdump. It indicated that the university firewall was filtering the call traffic by content, so I opened a ticket with ITS. I also switched Element from Element Call to 1:1 calls over coturn. Calls worked for a time, but are still not reliable.

**University login.** I started the ITS onboarding for the edu-ID login and documented the integration steps and open decisions. The login itself is not connected yet.

**Documentation.** I wrote the technical documentation, the user guide website and a comparison of options for production use.

### Chris Jacomet

TODO
