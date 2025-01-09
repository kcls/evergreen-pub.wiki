# KCLS Rust Migration

KCLS is re-implementing and replacing various Evergreen components (mostly Perl and C) with Rust variants.  This page tracks our plans and progress.

## Rust Repository

https://github.com/kcls/evergreen-universe-rs

## Rust Code Live in Production

* `egsh`
  * Replacement `srfsh`
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/egsh.rs
* On Order MARC Audience Repair Script
  * Local utility script
  * https://github.com/kcls/evergreen-universe-rs/blob/main/kcls/src/bin/on-order-audience-repairs.rs
* Call Number Repair Utility Script
  * Local utility script / likely a one-off
  * https://github.com/kcls/evergreen-universe-rs/blob/main/kcls/src/bin/repair-call-numbers.rs
* HTTP Gateway
  * Replacement for OpenSRF osrf_json_gateway.c / Currently augmenting
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/http-gateway.rs
  * [https://evgmobile.kcls.org/eg-http-gateway?service=open-ils.pcrud&method=open-ils.pcrud.retrieve.aou&param=%22ANONYMOUS%22&param=1&param={%22flesh%22:-1,%22flesh_fields%22:{%22aou%22:[%22children%22,%22ou_type%22]}}&format=hashfull](Gateway Hash Format Example)
* SIP2 Mediator
  * Front-end for SIPServer replacement / Currently augmenting
  * https://github.com/kcls/evergreen-universe-rs/tree/main/sip2-mediator
* SIP2 OpenSRF Service
  * Back-end for SIPServer replacement.
  * https://github.com/kcls/evergreen-universe-rs/tree/main/evergreen/src/services/sip2

## Pre-Production

* Bib-to-Auth linker
  * Replacement authority_control_fields.pl
  * https://github.com/kcls/evergreen-universe-rs/blob/main/kcls/src/bin/bib-to-auth-linker.rs
* EDI File Fetcher
  * Partial replacement for edi_fetcher.pl
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/edi-file-fetcher.rs

## Future

* Webscockets Gateway
  * Replaces websocketd + OpenSRF websocket-stdio.c
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/websockets.rs
* OpenSRF Router
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/router.rs
* Auth-to-Auth linker (thanks, Jane!)
  * Replacement authority_authority_linker.pl
  * https://github.com/kcls/evergreen-universe-rs/blob/main/evergreen/src/bin/auth-to-auth-linker.rs

