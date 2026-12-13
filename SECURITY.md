# Security policy — CHIVE

CHIVE is a product with digital elements under the EU Cyber Resilience Act (CRA). This policy describes
how to report a vulnerability and how we handle it. See `docs/CRA-compliance.md` for the wider compliance roadmap.

## Reporting a vulnerability

- **Email:** security@chive.cc (encrypt with PGP key `DB38 17E5 6621 4A02 4AB1  D928 0872 C8FF CDB8 444B` if the report is
  sensitive; the key is published at <https://hcm.chive.cc/.well-known/pgp-key.asc>, the contact details at
  <https://hcm.chive.cc/.well-known/security.txt>)
- Please include the affected version (About page), the configuration involved, reproduction steps, and the impact you expect.
- Do **not** open a public issue for a vulnerability, and do not test against systems you do not own.

We follow coordinated disclosure:

| Step | Target |
|------|--------|
| Acknowledge the report | 3 working days |
| Initial assessment and severity (CVSS) | 10 working days |
| Fix released — critical / high | 7 / 30 days after confirmation |
| Fix released — medium / low | next regular release (max. 90 days) |
| Public advisory | when the fix is available, crediting the reporter unless they prefer otherwise |

If a vulnerability is **actively exploited**, we notify ENISA and the national CSIRT through the CRA Single Reporting
Platform within 24 hours (early warning), 72 hours (notification) and 14 days after the fix (final report), and inform
affected customers.

## Supported versions

Security fixes are released for the latest stable release line. **Support period:** 5 years from the release date of
each stable version (CRA: at least 5 years from placing on the market); the end of support is announced in the release notes.

Security releases are marked as such in the signed update manifest. Every customer can install them, including
licenses without the update entitlement — online (update check, About page, install API) and offline (an archive placed
next to the application or uploaded on the About page, and the air-gapped download through the browser). Only a release
whose security flag comes from a validly signed manifest is accepted this way. Container installations update by
pulling the new image.

## What we do continuously

- Every Release build audits all NuGet packages (direct and transitive) against the GitHub Advisory Database and
  **fails on high or critical** findings. The gate is in the root `Directory.Build.props`, so it covers every project:
  the application, the Windows helpers shipped with it (`tools/*`), the build tools (`BuildTools/*`) and the tests.
- Every release carries a software bill of materials: each instance exports it as CycloneDX (Vulnerabilities → This
  application), and the management server stores it per release (Vulnerabilities → Our releases) and checks its
  components daily against OSV.dev and Microsoft's CSAF feed.
- Update manifests are signed and carry the archive's SHA-256; the application verifies the signature (on download and
  on manual upload) and the hash before installing. The trusted keys are a list, so a signing key can be replaced
  without interrupting updates.
- License check-ins are signed both ways: each installation signs its check-in with its own key (bound to its license
  on the management server), and the management server signs every answer, bound to that request by a one-time nonce.
  An answer that does not verify — for example one altered or replayed by a browser that relays it on an air-gapped
  network — is not used and is reported on the installation.
- Credentials in the configuration are encrypted at rest (`[SensitiveData]`, ASP.NET Core Data Protection).
