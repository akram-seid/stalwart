# Stalwart 1.2.4 — PosteCert outbound recipient grouping

A narrowly scoped source patch for the Stalwart 1.2.4 Windows x64 server.
This branch contains the applied source patch and build automation.
The original and patched delivery.rs Git blobs have been verified against
Stalwart 1.2.4. The Windows compilation and regression tests must pass before deployment.

## Scope

Upstream: https://github.com/stalwartlabs/stalwart/tree/efe45e298babd96a7c20118bdb465990ff73a754

Stalwart normally groups queued recipients by destination domain, routing
strategy and recipient-specific message copy. This can cause an SMTP relay to
receive only some of the message's To/Cc envelope recipients in each SMTP
transaction.

The patch substitutes mail.postecert.it for the domain grouping key only when:
- the queued message is from an authenticated submission;
- the route is an authenticated SMTP relay to mail.postecert.it:465, with
  implicit TLS and certificate validation enabled;
- connection and TLS strategy expressions each consist of one constant string;
- no outbound recipient or remote rate limiters are configured.

The exact route (including authentication and TLS configuration) and existing
message copy key remain part of the grouping key. Recipients must also be due
for delivery in the same queue, as before. Other routes, local delivery and MX
routing retain normal grouping. The delivery log's Domain field may show the
relay hostname for the combined transaction.

The expected normal-case SMTP transaction is one MAIL FROM, one RCPT TO for
each eligible recipient, and one message submission (DATA or BDAT as supported
by the server). No database, IMAP, storage, SMTP authentication, TLS policy,
header rewriting or retry logic is changed. Distinct message copies or queues,
different due times, partial recipient rejection and retries can still cause
separate submissions. The patch is not a guarantee of acceptance by PosteCert.

## Build this branch

Open **Actions**, select **Build patched Stalwart 1.2.4 for Windows**, and
open the run triggered by the workflow commit on
`postecert-1.2.4-windows`. Hosted Windows minutes may consume GitHub Actions
allowance. After both compilation and tests pass, download the artifact
`stalwart-1.2.4-postecert-windows-x64` from the run summary.

Extract stalwart.exe, SHA256SUMS.txt and BUILD.txt. Verify:
```powershell
Get-FileHash .\stalwart.exe -Algorithm SHA256
.\stalwart.exe --version
```
Compare the hash against SHA256SUMS.txt and check version 1.2.4.

The workflow verifies the branch's exact 1.2.4 source and modified delivery.rs,
checks that the patch is reversible, runs the grouping regression tests, then
compiles the same Windows MSVC target and feature list as upstream CI. Cargo
is locked to the upstream dependency lockfile. No production files or credentials
are needed. The executable will be a custom, unsigned build, not an official release.

## Test and deployment

Test on an isolated Stalwart instance first. Configure your existing relay
settings and use three controlled PEC recipients on different domains. Send a
single new test message with one To recipient and two Cc recipients. Verify
one combined outbound transaction in Stalwart's delivery logs, one successful
PosteCert acceptance receipt for all intended recipients and delivery receipts.
Also test one recipient, same-domain recipients and a normal non-PosteCert
route if present. The unit tests validate grouping, not live PEC acceptance.

Before touching the production server:
- Confirm the original executable is Stalwart 1.2.4 x64 and the new artifact's
  tests have passed. Make a consistent backup of configuration, data, queue,
  and original executable; keep backups secured.
- Confirm the exact NSSM service name, executable path and service parameters.
  Do not overwrite any data directory. Schedule a maintenance window.
- Stop the Stalwart service, preserve the original executable, replace only
  stalwart.exe, restart the service and check logs and IMAP/SMTP availability.
- If the service fails or PEC acceptance is not as expected, stop the service,
  restore the original executable and restart. Do not blindly resend previous
  PEC messages: inspect acceptance/delivery receipts first to avoid duplicates.

Stalwart is distributed under upstream licensing terms. This patch is a
custom modification against the matching 1.2.4 source, not a vendor-supported
release. Keep the patch and build metadata with the executable and comply with
applicable source and license requirements if redistributing the binary.
