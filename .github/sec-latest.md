```yaml
╭ [0] ╭ Target         : openaf/oaf:latest (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:83e41c55e08c01f8b4a0b922413dac8ab720aab615731e04f85cb
│                       │      │                   ede11046a60 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : A flaw was found in curl. Calling the curl_easy_pause
│                       │      │                   function from within an application callback triggers a
│                       │      │                   use-after-free (UAF) condition, where the system attempts to
│                       │      │                    access memory that has already been released. An attacker
│                       │      │                   capable of influencing application callback execution could
│                       │      │                   exploit this issue to crash the application, causing a
│                       │      │                   denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111480
│                       │                         https://curl.se/docs/CVE-2026-111480.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111480      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111480      
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:458cfa76f84fcaf27a88d4b5b5897b615bcf3fbfc410d139b3b7e
│                       │      │                   9fd4adab2b9 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : A flaw was found in curl. When verifying security
│                       │      │                   certificates using Apple SecTrust, curl defers Online
│                       │      │                   Certificate Status Protocol (OCSP) staple evaluation
│                       │      │                   entirely to the system framework without conducting its own
│                       │      │                   validation checks. A remote server or network attacker can
│                       │      │                   exploit this weakness by serving unverified, stale, or
│                       │      │                   forged certificate status information during connection
│                       │      │                   setup. This flaw allows the connection to succeed despite
│                       │      │                   invalid status data, leading to improper certificate
│                       │      │                   validation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111484
│                       │                         https://curl.se/docs/CVE-2026-111484.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111484      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111484      
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:51b3cda8cbebbb3ef474cf554c24d47f9882a81cd19102abc0b3a
│                       │      │                   98e9547cfc3 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A flaw was found in curl. When tearing down a network
│                       │      │                   connection that uses an OpenSSL provider via the multi
│                       │      │                   interface, curl can access memory after it has been freed. A
│                       │      │                    remote attacker could exploit this Use-After-Free (UAF)
│                       │      │                   memory corruption vulnerability to crash the application,
│                       │      │                   resulting in a denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111878
│                       │                         https://curl.se/docs/CVE-2026-111878.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111878      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111878      
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:83cc53011e29607fd145d323e374669ec9a55476efcfb2b686be5
│                       │      │                   88a2a1e09ef 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : A flaw was found in curl. An attacker could cause a denial
│                       │      │                   of service (DoS) or potentially execute arbitrary code when
│                       │      │                   an application shuts down reusable secure network
│                       │      │                   connections. This issue occurs when libcurl improperly
│                       │      │                   manages memory context references for reusable Transport
│                       │      │                   Layer Security (TLS) connections configured with OpenSSL.
│                       │      │                   When a transfer handle is destroyed prematurely, the active
│                       │      │                   connection retains a pointer to freed memory, resulting in a
│                       │      │                    use-after-free condition upon connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111952
│                       │                         https://curl.se/docs/CVE-2026-111952.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111952      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111952      
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0796bfede618264e8267b048cb0dd8b746389b76985eb68b827af
│                       │      │                   f4a6c4db5a7 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : A flaw was found in curl. When curl reuses a session handle
│                       │      │                   after a redirected request fails, it does not properly clear
│                       │      │                    the internal request state. A subsequent transfer using a
│                       │      │                   non-HTTP protocol on the reused handle can trigger a read of
│                       │      │                    previously freed memory. A remote attacker could exploit
│                       │      │                   this issue to cause an application crash, leading to a
│                       │      │                   denial of service, or potentially expose sensitive memory
│                       │      │                   contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111954
│                       │                         https://curl.se/docs/CVE-2026-111954.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111954      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111954      
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:18e435dfe736ab0489f7f162ce340bfea03e397a4ff9c62db5fef
│                       │      │                   4dba1dafddb 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw was found in curl. When performing email transfers
│                       │      │                   over Simple Mail Transfer Protocol (SMTP) or Internet
│                       │      │                   Message Access Protocol (IMAP), clearing the header list and
│                       │      │                    subsequently duplicating the session handle causes curl to
│                       │      │                   access previously freed memory. An attacker could exploit
│                       │      │                   this vulnerability to crash the application, resulting in a
│                       │      │                   denial of service (DoS), or potentially access unauthorized
│                       │      │                   memory contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-125700
│                       │                         https://curl.se/docs/CVE-2026-125700.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-125700      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125700      
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0e6bbf9c964b1aed6f78e8b237e471f8986df34b9cf53495580e4
│                       │      │                   55ea2533cae 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : A flaw was found in curl. A remote HTTP (Hypertext Transfer
│                       │      │                   Protocol) server can supply an excessively long cookie name
│                       │      │                   and value, causing curl to save a record in its cookie
│                       │      │                   storage file that exceeds line-length parsing limits.
│                       │      │                   Consequently, subsequent curl operations reading from that
│                       │      │                   cookie storage file prematurely stop parsing and ignore all
│                       │      │                   remaining valid cookies. This can result in unexpected
│                       │      │                   session or authentication failures for applications that
│                       │      │                   rely on saved cookies. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111481
│                       │                         https://curl.se/docs/CVE-2026-111481.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111481      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111481      
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2537f33c9b3952d2f2f3bfd435bb833fa0e8e84468f3fe6dd7abf
│                       │      │                   bba1dfa6ecb 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : A flaw was found in curl. When establishing secure
│                       │      │                   connections, curl may improperly reuse a Transport Layer
│                       │      │                   Security (TLS) session created for one URL scheme when
│                       │      │                   connecting to the same hostname and port using a different
│                       │      │                   scheme. An unauthenticated remote attacker could exploit
│                       │      │                   this flaw by triggering requests across different protocols,
│                       │      │                    leading to connection failures and a denial of service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111950
│                       │                         https://curl.se/docs/CVE-2026-111950.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111950      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111950      
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b4264975aa11c1059cb841bf34744438289b6e083c23674982f00
│                       │      │                   07e76ebdf7a 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : A flaw was found in curl. When curl is instructed to save
│                       │      │                   downloads using server-provided filenames, a malicious
│                       │      │                   remote server can supply crafted HTTP response headers. This
│                       │      │                    flaw allows the server to trigger the unintended truncation
│                       │      │                    of existing local files, resulting in data loss. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111951
│                       │                         https://curl.se/docs/CVE-2026-111951.html             
│                       │                         https://github.com/curl/curl-www/pull/660             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111951      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111951      
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7474a211e9e41d31211422a8b271e6be05cf2bb4e3624f5e47d8c
│                       │      │                   e4ff126a71d 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124333
│                       │                         https://curl.se/docs/CVE-2026-124333.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124333      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124333      
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:da9dc815aa1cd293d58ae234bcb920c401de852ef2b98a9d2de23
│                       │      │                   7f5e67574a0 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : A flaw was found in curl. An on-path attacker (a network
│                       │      │                   attacker positioned between the client and server) can
│                       │      │                   truncate a Secure Copy Protocol (SCP) file upload when curl
│                       │      │                   uses the libssh2 backend. By prematurely terminating the
│                       │      │                   transfer stream, the attacker causes curl to incorrectly
│                       │      │                   report a successful upload, leading to undetected incomplete
│                       │      │                    file transfers. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124334
│                       │                         https://curl.se/docs/CVE-2026-124334.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124334      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124334      
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e521bf3746e45b1904b5ddf6c589ea410c2b540ca326eb58c9959
│                       │      │                   5afed7c2b4a 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A flaw was found in curl. A malicious remote server can
│                       │      │                   improperly receive the user name and password configured for
│                       │      │                    a user's proxy server. This issue occurs when curl connects
│                       │      │                    to an HTTPS destination using the HTTP/3 protocol through
│                       │      │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                       │      │                   destination server can obtain proxy authentication
│                       │      │                   credentials, resulting in information disclosure. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-125701
│                       │                         https://curl.se/docs/CVE-2026-125701.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-125701      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125701      
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2c72ad1ba62ad747ba2cf82a1fa7486c10b45af3af0f3b9cf054f
│                       │      │                   ca4f13c9252 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : A flaw was found in curl. Calling the curl_easy_pause
│                       │      │                   function from within an application callback triggers a
│                       │      │                   use-after-free (UAF) condition, where the system attempts to
│                       │      │                    access memory that has already been released. An attacker
│                       │      │                   capable of influencing application callback execution could
│                       │      │                   exploit this issue to crash the application, causing a
│                       │      │                   denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111480
│                       │                         https://curl.se/docs/CVE-2026-111480.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111480      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111480      
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3398e06d804170799417591605f823a474576f470be838cad3d3c
│                       │      │                   eff69ea6ae0 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : A flaw was found in curl. When verifying security
│                       │      │                   certificates using Apple SecTrust, curl defers Online
│                       │      │                   Certificate Status Protocol (OCSP) staple evaluation
│                       │      │                   entirely to the system framework without conducting its own
│                       │      │                   validation checks. A remote server or network attacker can
│                       │      │                   exploit this weakness by serving unverified, stale, or
│                       │      │                   forged certificate status information during connection
│                       │      │                   setup. This flaw allows the connection to succeed despite
│                       │      │                   invalid status data, leading to improper certificate
│                       │      │                   validation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111484
│                       │                         https://curl.se/docs/CVE-2026-111484.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111484      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111484      
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:800e5dbaf93891df70e9a73d78dfe88efd6ae7756108e0f8c08a3
│                       │      │                   b979022cd7b 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A flaw was found in curl. When tearing down a network
│                       │      │                   connection that uses an OpenSSL provider via the multi
│                       │      │                   interface, curl can access memory after it has been freed. A
│                       │      │                    remote attacker could exploit this Use-After-Free (UAF)
│                       │      │                   memory corruption vulnerability to crash the application,
│                       │      │                   resulting in a denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111878
│                       │                         https://curl.se/docs/CVE-2026-111878.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111878      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111878      
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2aea1a0e40a9aeff19c8ccbdf3b38d0a7b71ff56addf574e8d8fe
│                       │      │                   e24150e9420 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : A flaw was found in curl. An attacker could cause a denial
│                       │      │                   of service (DoS) or potentially execute arbitrary code when
│                       │      │                   an application shuts down reusable secure network
│                       │      │                   connections. This issue occurs when libcurl improperly
│                       │      │                   manages memory context references for reusable Transport
│                       │      │                   Layer Security (TLS) connections configured with OpenSSL.
│                       │      │                   When a transfer handle is destroyed prematurely, the active
│                       │      │                   connection retains a pointer to freed memory, resulting in a
│                       │      │                    use-after-free condition upon connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111952
│                       │                         https://curl.se/docs/CVE-2026-111952.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111952      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111952      
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bfc12420e2e75db9d42c35bca3cbda034157b83a9d2f7d1b9bee9
│                       │      │                   e9698566c91 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : A flaw was found in curl. When curl reuses a session handle
│                       │      │                   after a redirected request fails, it does not properly clear
│                       │      │                    the internal request state. A subsequent transfer using a
│                       │      │                   non-HTTP protocol on the reused handle can trigger a read of
│                       │      │                    previously freed memory. A remote attacker could exploit
│                       │      │                   this issue to cause an application crash, leading to a
│                       │      │                   denial of service, or potentially expose sensitive memory
│                       │      │                   contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111954
│                       │                         https://curl.se/docs/CVE-2026-111954.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111954      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111954      
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0660f37fa88881a2fe7c5e9a0c9005fcf51cd2b811eefc8235592
│                       │      │                   57aa1ef4c68 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw was found in curl. When performing email transfers
│                       │      │                   over Simple Mail Transfer Protocol (SMTP) or Internet
│                       │      │                   Message Access Protocol (IMAP), clearing the header list and
│                       │      │                    subsequently duplicating the session handle causes curl to
│                       │      │                   access previously freed memory. An attacker could exploit
│                       │      │                   this vulnerability to crash the application, resulting in a
│                       │      │                   denial of service (DoS), or potentially access unauthorized
│                       │      │                   memory contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-125700
│                       │                         https://curl.se/docs/CVE-2026-125700.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-125700      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125700      
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5f433020978a6053c75fc6e98a52d741d32a907a5509e350dbb5a
│                       │      │                   9b181edbb9e 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : A flaw was found in curl. A remote HTTP (Hypertext Transfer
│                       │      │                   Protocol) server can supply an excessively long cookie name
│                       │      │                   and value, causing curl to save a record in its cookie
│                       │      │                   storage file that exceeds line-length parsing limits.
│                       │      │                   Consequently, subsequent curl operations reading from that
│                       │      │                   cookie storage file prematurely stop parsing and ignore all
│                       │      │                   remaining valid cookies. This can result in unexpected
│                       │      │                   session or authentication failures for applications that
│                       │      │                   rely on saved cookies. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111481
│                       │                         https://curl.se/docs/CVE-2026-111481.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111481      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111481      
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:eafe86e28df8dd13be131fe4e6ed571e8554d47c4d9c104810c31
│                       │      │                   514ebc2c772 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : A flaw was found in curl. When establishing secure
│                       │      │                   connections, curl may improperly reuse a Transport Layer
│                       │      │                   Security (TLS) session created for one URL scheme when
│                       │      │                   connecting to the same hostname and port using a different
│                       │      │                   scheme. An unauthenticated remote attacker could exploit
│                       │      │                   this flaw by triggering requests across different protocols,
│                       │      │                    leading to connection failures and a denial of service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111950
│                       │                         https://curl.se/docs/CVE-2026-111950.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111950      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111950      
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:71576cc07d984411b4b2c280915786cdde049c06857a330d01b8e
│                       │      │                   eadd7a8da41 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : A flaw was found in curl. When curl is instructed to save
│                       │      │                   downloads using server-provided filenames, a malicious
│                       │      │                   remote server can supply crafted HTTP response headers. This
│                       │      │                    flaw allows the server to trigger the unintended truncation
│                       │      │                    of existing local files, resulting in data loss. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111951
│                       │                         https://curl.se/docs/CVE-2026-111951.html             
│                       │                         https://github.com/curl/curl-www/pull/660             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111951      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111951      
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a6e6f6d5a9ab8731dd59d483432b3ead70b746cbbc95f4a39d338
│                       │      │                   f7e3aed49ca 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124333
│                       │                         https://curl.se/docs/CVE-2026-124333.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124333      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124333      
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cec039e1eb9ed18581d33b00f28ec396e024c85fe775251de6ffa
│                       │      │                   520f94c4f9a 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : A flaw was found in curl. An on-path attacker (a network
│                       │      │                   attacker positioned between the client and server) can
│                       │      │                   truncate a Secure Copy Protocol (SCP) file upload when curl
│                       │      │                   uses the libssh2 backend. By prematurely terminating the
│                       │      │                   transfer stream, the attacker causes curl to incorrectly
│                       │      │                   report a successful upload, leading to undetected incomplete
│                       │      │                    file transfers. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124334
│                       │                         https://curl.se/docs/CVE-2026-124334.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124334      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124334      
│                       ╰ [23] ╭ VulnerabilityID : CVE-2026-125701 
│                              ├ PkgID           : libcurl@8.23.0-r0 
│                              ├ PkgName         : libcurl 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                              │                  │       .25.0 
│                              │                  ╰ UID : f47dd287e80a9d1f 
│                              ├ InstalledVersion: 8.23.0-r0 
│                              ├ FixedVersion    : 8.24.0-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                              │                  │         7dd4da15ee8176279525 
│                              │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                              │                            acbcc6007b1aecd0b385 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:38a94f8cc34fe7247e7718545dc4edc7f853484d9d4107bce6f99
│                              │                   02cb033c3b4 
│                              ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                              ├ Description     : A flaw was found in curl. A malicious remote server can
│                              │                   improperly receive the user name and password configured for
│                              │                    a user's proxy server. This issue occurs when curl connects
│                              │                    to an HTTPS destination using the HTTP/3 protocol through
│                              │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                              │                   destination server can obtain proxy authentication
│                              │                   credentials, resulting in information disclosure. 
│                              ├ Severity        : LOW 
│                              ├ VendorSeverity   ─ redhat: 1 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                              │                           │           /A:H 
│                              │                           ╰ V3Score : 5.9 
│                              ╰ References                                                             
│                                                 ──────────────────────────────────────────────────────
│                                                 https://access.redhat.com/security/cve/CVE-2026-125701
│                                                 https://curl.se/docs/CVE-2026-125701.html             
│                                                 https://nvd.nist.gov/vuln/detail/CVE-2026-125701      
│                                                 https://www.cve.org/CVERecord?id=CVE-2026-125701      
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
