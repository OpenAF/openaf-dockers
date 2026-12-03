```yaml
╭ [0] ╭ Target         : openaf/pyoaf:nightly (alpine 3.24.4) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox@1.37.0-r31 
│                       │     ├ PkgName         : busybox 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=3
│                       │     │                  │       .24.4 
│                       │     │                  ╰ UID : 63ae16521d12b65a 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:15a7cc5383074248809e888ea18d810ec338ef04ce041
│                       │     │                  │         690ef4b53cb7afc7acb 
│                       │     │                  ╰ DiffID: sha256:0df6339c8811a8139599243e4b641364de3dcbc50af97
│                       │     │                            dd8d9d0b21d2b867abe 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:b126b5035dcc624d680d767955d8e453b90458e1c164a6ce68ba4d
│                       │     │                   0d84ced578 
│                       │     ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │     │                   HTTP daemon document root 
│                       │     ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │     │                   httpd without an explicit document root or reduced-privilege
│                       │     │                   user when HTTPD_OPTS is unset. In the validated standard
│                       │     │                   OpenRC boot path, the service runs as UID/GID 0 with / as its
│                       │     │                    working directory and listens on port 80. Because BusyBox
│                       │     │                   uses its current directory as the default HTTP home, an
│                       │     │                   unauthenticated network client can retrieve URL-addressable
│                       │     │                   files and special filesystem objects that the root process
│                       │     │                   can open. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-552
│                       │     ├ VendorSeverity   ─ redhat: 3 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/
│                       │     │                           │           A:N 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-140044        
│                       │     │                  https://fluidattacks.com/advisories/pulp                      
│                       │     │                  https://gitlab.alpinelinux.org/alpine/aports/-/blob/0646367423
│                       │     │                  6653aa3ba0795479b04675c29e668c/main/busybox/httpd.initd       
│                       │     │                  https://gitlab.alpinelinux.org/alpine/aports/-/commit/670c4c33
│                       │     │                  2e98ff2e88db95867c088c82161d1cf5                              
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-140044              
│                       │     │                                                                                
│                       │     │                  https://pkgs.alpinelinux.org/package/edge/main/x86_64/busybox-
│                       │     │                  extras-openrc                                                 
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-140044              
│                       │     ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │     ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [1] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │     ├ PkgName         : busybox-binsh 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&di
│                       │     │                  │       stro=3.24.4 
│                       │     │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:15a7cc5383074248809e888ea18d810ec338ef04ce041
│                       │     │                  │         690ef4b53cb7afc7acb 
│                       │     │                  ╰ DiffID: sha256:0df6339c8811a8139599243e4b641364de3dcbc50af97
│                       │     │                            dd8d9d0b21d2b867abe 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:b568d8a96421a7d26f1769d6c1e57e01387b01300348a257190153
│                       │     │                   d0008d71b2 
│                       │     ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │     │                   HTTP daemon document root 
│                       │     ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │     │                   httpd without an explicit document root or reduced-privilege
│                       │     │                   user when HTTPD_OPTS is unset. In the validated standard
│                       │     │                   OpenRC boot path, the service runs as UID/GID 0 with / as its
│                       │     │                    working directory and listens on port 80. Because BusyBox
│                       │     │                   uses its current directory as the default HTTP home, an
│                       │     │                   unauthenticated network client can retrieve URL-addressable
│                       │     │                   files and special filesystem objects that the root process
│                       │     │                   can open. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-552
│                       │     ├ VendorSeverity   ─ redhat: 3 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/
│                       │     │                           │           A:N 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-140044        
│                       │     │                  https://fluidattacks.com/advisories/pulp                      
│                       │     │                  https://gitlab.alpinelinux.org/alpine/aports/-/blob/0646367423
│                       │     │                  6653aa3ba0795479b04675c29e668c/main/busybox/httpd.initd       
│                       │     │                  https://gitlab.alpinelinux.org/alpine/aports/-/commit/670c4c33
│                       │     │                  2e98ff2e88db95867c088c82161d1cf5                              
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-140044              
│                       │     │                                                                                
│                       │     │                  https://pkgs.alpinelinux.org/package/edge/main/x86_64/busybox-
│                       │     │                  extras-openrc                                                 
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-140044              
│                       │     ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │     ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [2] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : ssl_client@1.37.0-r31 
│                       │     ├ PkgName         : ssl_client 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&distr
│                       │     │                  │       o=3.24.4 
│                       │     │                  ╰ UID : d9c42a66b6b0697 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:15a7cc5383074248809e888ea18d810ec338ef04ce041
│                       │     │                  │         690ef4b53cb7afc7acb 
│                       │     │                  ╰ DiffID: sha256:0df6339c8811a8139599243e4b641364de3dcbc50af97
│                       │     │                            dd8d9d0b21d2b867abe 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:ea253b5bfcba5ed5455240f455b4f549a4d181127285faa334624d
│                       │     │                   f935611574 
│                       │     ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │     │                   HTTP daemon document root 
│                       │     ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │     │                   httpd without an explicit document root or reduced-privilege
│                       │     │                   user when HTTPD_OPTS is unset. In the validated standard
│                       │     │                   OpenRC boot path, the service runs as UID/GID 0 with / as its
│                       │     │                    working directory and listens on port 80. Because BusyBox
│                       │     │                   uses its current directory as the default HTTP home, an
│                       │     │                   unauthenticated network client can retrieve URL-addressable
│                       │     │                   files and special filesystem objects that the root process
│                       │     │                   can open. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-552
│                       │     ├ VendorSeverity   ─ redhat: 3 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/
│                       │     │                           │           A:N 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-140044        
│                       │     │                  https://fluidattacks.com/advisories/pulp                      
│                       │     │                  https://gitlab.alpinelinux.org/alpine/aports/-/blob/0646367423
│                       │     │                  6653aa3ba0795479b04675c29e668c/main/busybox/httpd.initd       
│                       │     │                  https://gitlab.alpinelinux.org/alpine/aports/-/commit/670c4c33
│                       │     │                  2e98ff2e88db95867c088c82161d1cf5                              
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-140044              
│                       │     │                                                                                
│                       │     │                  https://pkgs.alpinelinux.org/package/edge/main/x86_64/busybox-
│                       │     │                  extras-openrc                                                 
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-140044              
│                       │     ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │     ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ╰ [3] ╭ VulnerabilityID : CVE-2026-4738 
│                             ├ PkgID           : zlib@1.3.2-r1 
│                             ├ PkgName         : zlib 
│                             ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.24.4 
│                             │                  ╰ UID : a36f4f741c6a4024 
│                             ├ InstalledVersion: 1.3.2-r1 
│                             ├ FixedVersion    : 1.4-r0 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:15a7cc5383074248809e888ea18d810ec338ef04ce041
│                             │                  │         690ef4b53cb7afc7acb 
│                             │                  ╰ DiffID: sha256:0df6339c8811a8139599243e4b641364de3dcbc50af97
│                             │                            dd8d9d0b21d2b867abe 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:4303705dfb21177d91fb2cc5bddc054cc75d7e3335c20b258dac9c
│                             │                   6746a8971b 
│                             ├ Title           : Improper Restriction of Operations within the Bounds of a
│                             │                   Memory Buffe ... 
│                             ├ Description     : Improper Restriction of Operations within the Bounds of a
│                             │                   Memory Buffer vulnerability in OSGeo gdal
│                             │                   (frmts/zlib/contrib/infback9 modules). This vulnerability is
│                             │                   associated with program files inftree9.C‎.
│                             │                   
│                             │                   This issue affects gdal: before 3.11.0. 
│                             ├ Severity        : MEDIUM 
│                             ├ CweIDs                  
│                             │                  ───────
│                             │                  CWE-119
│                             ├ VendorSeverity   ╭ bitnami: 4 
│                             │                  ├ julia  : 4 
│                             │                  ╰ ubuntu : 2 
│                             ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/
│                             │                  │         │            VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y/R
│                             │                  │         │            :U/V:C/RE:L/U:Amber 
│                             │                  │         ╰ V40Score : 9.4 
│                             │                  ╰ julia   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/
│                             │                            │            VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y/R
│                             │                            │            :U/V:C/RE:L/U:Amber 
│                             │                            ╰ V40Score : 9.4 
│                             ├ References                                                        
│                             │                  ─────────────────────────────────────────────────
│                             │                  https://github.com/OSGeo/gdal/pull/12244         
│                             │                  https://github.com/advisories/GHSA-hp6p-5qh5-w9fj
│                             │                  https://nvd.nist.gov/vuln/detail/CVE-2026-4738   
│                             │                  https://ubuntu.com/security/notices/USN-9224-1   
│                             │                  https://www.cve.org/CVERecord?id=CVE-2026-4738   
│                             ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                             ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
