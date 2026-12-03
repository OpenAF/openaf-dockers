```yaml
╭ [0] ╭ Target         : openaf/ojobrt:nightly (alpine 3.24.4) 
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
│                       │     ├ Layer            ╭ Digest: sha256:ca6738daef5008c61e387003b9b04e01e57a3906d266b
│                       │     │                  │         fcf1b792f6a29490dad 
│                       │     │                  ╰ DiffID: sha256:31b6a8e70941778a089a969fe2ace74da05da7ac92cd7
│                       │     │                            d2c6a30324ab11a790d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:ec0b3e9cf7948eed28157089ffeb6b7174567c23ad191fb13befbb
│                       │     │                   691b28f636 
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
│                       │     ├ Layer            ╭ Digest: sha256:ca6738daef5008c61e387003b9b04e01e57a3906d266b
│                       │     │                  │         fcf1b792f6a29490dad 
│                       │     │                  ╰ DiffID: sha256:31b6a8e70941778a089a969fe2ace74da05da7ac92cd7
│                       │     │                            d2c6a30324ab11a790d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:0f6bf78b6ebf12006c47bf4b4ac517453a8c740e9e53ea83982d8d
│                       │     │                   d18c29fbb4 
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
│                       │     ├ Layer            ╭ Digest: sha256:ca6738daef5008c61e387003b9b04e01e57a3906d266b
│                       │     │                  │         fcf1b792f6a29490dad 
│                       │     │                  ╰ DiffID: sha256:31b6a8e70941778a089a969fe2ace74da05da7ac92cd7
│                       │     │                            d2c6a30324ab11a790d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:00b77c20f966ce620bdb8db525522acb0cad61a02dd95080f74b77
│                       │     │                   dc4d19b6c5 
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
│                             ├ Layer            ╭ Digest: sha256:ca6738daef5008c61e387003b9b04e01e57a3906d266b
│                             │                  │         fcf1b792f6a29490dad 
│                             │                  ╰ DiffID: sha256:31b6a8e70941778a089a969fe2ace74da05da7ac92cd7
│                             │                            d2c6a30324ab11a790d 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:c5f81e8ae82d96e802a1fa36ca54cd9db3b04745ec3a3ea60510b3
│                             │                   0d4c466805 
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
