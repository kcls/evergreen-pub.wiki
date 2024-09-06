# KCLS Rust Migration

KCLS is in the process of re-implementing and replacing some Evergreen components (mostly Perl and C) with Rust variants.  This page tracks our plans and progress.

## Live in Production

* On Order MARC Audience Repair Script
  * https://github.com/kcls/evergreen-universe-rs/blob/main/kcls/src/bin/on-order-audience-repairs.rs
* Call Number Repair Utility Script (likely a one-off)
  * https://github.com/kcls/evergreen-universe-rs/blob/main/kcls/src/bin/repair-call-numbers.rs
* `egsh`
  * Replaces `srfsh`
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/egsh.rs

## Staging / Pending Production Migration

* Bib-to-Auth linker
  * https://github.com/kcls/evergreen-universe-rs/blob/main/kcls/src/bin/bib-to-auth-linker.rs
* SIP2 Mediator
  * Front-end for SIPServer replacement
  * https://github.com/kcls/evergreen-universe-rs/tree/main/sip2-mediator
* SIP2 OpenSRF Service
  * Band-end for SIPServer replacement.  Called by SIP2 mediator.
  * https://github.com/kcls/evergreen-universe-rs/tree/main/evergreen/src/services/sip2

## Future

* HTTP Gateway
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/http-gateway.rs
* Webscockets Gateway
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/websockets.rs
* OpenSRF Router
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/router.rs
