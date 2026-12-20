```yaml
╭ [0] ╭ Target         : openaf/oaf:nightly (alpine 3.25.1) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b76b8abd55e4a6cb6759f8024e86b845a9f07b33a59272c0622e8
│                       │      │                   69bd34b1b5d 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                             
│                       │      │                  ──────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-124747
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569520   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124747      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-124747      
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f6ae5adbc9ad101ae78eac4dae23fa5dad32899a5144125a96b26
│                       │      │                   14667a5d2a9 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://busybox.com                                           
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38753        
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092352.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38753              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38753              
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3c1a13728f989959e228313888c152af7fd0b74e58188b4045d17
│                       │      │                   e6750b81e47 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-674
│                       │      │                  CWE-122
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38755        
│                       │      │                  https://busybox.com                                          
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092354.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38755              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38755              
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:dc438dfd7a90ac0408d2f634b89e9fdd70bb08dc55ab65fb3756e
│                       │      │                   2c1e59ec3f0 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-284
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2025-60876        
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-253495.h
│                       │      │                  tml                                                          
│                       │      │                  https://gist.github.com/subyumatest/41554af6a72aedaacaec026ad
│                       │      │                  c311092                                                      
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2025-November/091
│                       │      │                  817.html                                                     
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2025-November/091
│                       │      │                  818.html                                                     
│                       │      │                  https://lists.busybox.net/pipermail/busybox/attachments/20250
│                       │      │                  823/ccdc96ef/attachment-0001.htm                             
│                       │      │                  https://lists.busybox.net/pipermail/busybox/attachments/20250
│                       │      │                  828/e7f90492/attachment.htm                                  
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2025-60876              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2025-60876              
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e136a3a3e7a54eee8019f5e344b12335606860c8e60def98c5fbd
│                       │      │                   35d3c49c9a0 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                             
│                       │      │                  ──────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-124747
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569520   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124747      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-124747      
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ad393f500a1503d3db04182a292a3ff1249639ac1881f14795bbc
│                       │      │                   82f3228970d 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://busybox.com                                           
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38753        
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092352.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38753              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38753              
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cd3b6d8405078358327c1adf8232cc4e62d6e6caaee49f869d5ae
│                       │      │                   160409f7e52 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-674
│                       │      │                  CWE-122
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38755        
│                       │      │                  https://busybox.com                                          
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092354.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38755              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38755              
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:080138bc265da71459ae41b94c55be0284efd778b5d87f119b77b
│                       │      │                   bc964db4b29 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-284
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2025-60876        
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-253495.h
│                       │      │                  tml                                                          
│                       │      │                  https://gist.github.com/subyumatest/41554af6a72aedaacaec026ad
│                       │      │                  c311092                                                      
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2025-November/091
│                       │      │                  817.html                                                     
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2025-November/091
│                       │      │                  818.html                                                     
│                       │      │                  https://lists.busybox.net/pipermail/busybox/attachments/20250
│                       │      │                  823/ccdc96ef/attachment-0001.htm                             
│                       │      │                  https://lists.busybox.net/pipermail/busybox/attachments/20250
│                       │      │                  828/e7f90492/attachment.htm                                  
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2025-60876              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2025-60876              
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.1 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:573ec4bd9c359e987c02493500c9cbb16e64d249be8cdac68b4d8
│                       │      │                   4ac33fe5dcc 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                             
│                       │      │                  ──────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-124747
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569520   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124747      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-124747      
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.1 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2870f9a59d990b62f22f5d434ac3b4b5c005a9e1902823bba39b2
│                       │      │                   ef5c5ce1d6c 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://busybox.com                                           
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38753        
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092352.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38753              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38753              
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.1 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                       │      │                  │         66112338b75f003ed31e 
│                       │      │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                       │      │                            d745461a3f13c647445e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:72b19de05dfe97e732edc0a386064f7275b6dd46c3cb880dc1984
│                       │      │                   470095dd7d8 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-674
│                       │      │                  CWE-122
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38755        
│                       │      │                  https://busybox.com                                          
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092354.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38755              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38755              
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ╰ [11] ╭ VulnerabilityID : CVE-2025-60876 
│                              ├ PkgID           : ssl_client@1.38.0-r9 
│                              ├ PkgName         : ssl_client 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                              │                  │       o=3.25.1 
│                              │                  ╰ UID : ec82c431ba667847 
│                              ├ InstalledVersion: 1.38.0-r9 
│                              ├ FixedVersion    : 1.38.0-r11 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:c2b0aeb4b4650327f3266382141863cd5762ae8a8c58
│                              │                  │         66112338b75f003ed31e 
│                              │                  ╰ DiffID: sha256:8631ad5a42ef5c72c1d70bd06f59b13ac893b82db575
│                              │                            d745461a3f13c647445e 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:b3ce49e20456b3db5afadf15828e2fd81e26109e9da88b569fe13
│                              │                   684354aae99 
│                              ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                              │                   injection 
│                              ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                              │                    other C0 control bytes in the HTTP request-target
│                              │                   (path/query), allowing the request line to be split and
│                              │                   attacker-controlled headers to be injected. To preserve the
│                              │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                              │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                              │                    be rejected (clients should use %20). 
│                              ├ Severity        : LOW 
│                              ├ CweIDs                  
│                              │                  ───────
│                              │                  CWE-284
│                              ├ VendorSeverity   ╭ redhat: 1 
│                              │                  ╰ ubuntu: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 5.4 
│                              ├ References                                                                    
│                              │                  ─────────────────────────────────────────────────────────────
│                              │                  https://access.redhat.com/security/cve/CVE-2025-60876        
│                              │                  https://cert-portal.siemens.com/productcert/html/ssa-253495.h
│                              │                  tml                                                          
│                              │                  https://gist.github.com/subyumatest/41554af6a72aedaacaec026ad
│                              │                  c311092                                                      
│                              │                  https://lists.busybox.net/pipermail/busybox/2025-November/091
│                              │                  817.html                                                     
│                              │                  https://lists.busybox.net/pipermail/busybox/2025-November/091
│                              │                  818.html                                                     
│                              │                  https://lists.busybox.net/pipermail/busybox/attachments/20250
│                              │                  823/ccdc96ef/attachment-0001.htm                             
│                              │                  https://lists.busybox.net/pipermail/busybox/attachments/20250
│                              │                  828/e7f90492/attachment.htm                                  
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2025-60876              
│                              │                                                                               
│                              │                  https://www.cve.org/CVERecord?id=CVE-2025-60876              
│                              ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                              ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
