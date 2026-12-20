```yaml
╭ [0] ╭ Target         : openaf/ojobrt:latest (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4ff47ca8d1610484eeb7e09c6a8a97730a0755518a28773d1a44c
│                       │      │                   c77d34f1a7a 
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
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:74068ba2ffc583386c120e14e2c63aa29fcd087117f97a977f918
│                       │      │                   aa1df072c2d 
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
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7b4005489c98cf2a5879da764a2ef168121c3aff12a76dbcec9a1
│                       │      │                   d82bc61ed84 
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
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e84128e945d6c72b8b869d09337ab012b953c0d45e5d1f710159d
│                       │      │                   56ed9012b1e 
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
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fc42cc6a8e82480c4f460bb05090a095ac3d86fac3e113ccf875e
│                       │      │                   eaa0054e9fd 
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
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1f229fc7d7032ae22905f12c4d5e66f36d26bfbdc9e3f796c502c
│                       │      │                   fb707017cfe 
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
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a02c8771f006bfa8615a8148ca37e1826c9d16a134baa3e426b20
│                       │      │                   4362dbe0f66 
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
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:515b7ba8cf8c5ab39924055aacfb3a3c9dc06fa47efcbfc24a639
│                       │      │                   bd6e6d81d28 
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
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:63bf508988c0fc4ed87b33721a92413204b591eaf1426adbbfe30
│                       │      │                   8de90d7b7ed 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111480      
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cf4adedba628787be30464dfd1e275b6ca77d4ca83990b7388d6f
│                       │      │                   cff0afbf046 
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
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c890c6ad23372641b8a8c7ee61a6bb8ee57e2a2ee615e7996ab03
│                       │      │                   d88207b1349 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111878      
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:637fb798ec1ba0dba3c63db95b25803a290ed2578f1a483a8654c
│                       │      │                   3d5bd437af9 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111952      
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6b0ca72fb3e1f73af0ecce625e11450c3dc22c72fb022171dabb8
│                       │      │                   85c9cd9dbce 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111954      
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bf315638011e727bf38ca3319e817eafb191c80547e59c45c87ed
│                       │      │                   81c4658a194 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125700      
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2471e67e4e7a579fdf7ac46215ff5fe857bd96cb4727eba7c0f01
│                       │      │                   38358250625 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111481      
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:46ace04217c3864920a0409a6de2dd15706e6b07e9715604d2006
│                       │      │                   39c7cc08a58 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111950      
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fb448f47353a402f4df125c796d6c803186022f4db40ca394e8e3
│                       │      │                   b72d9a8ea4e 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111951      
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:389729cded4eae3a986d6e597d0217035320de7f55967d5c00592
│                       │      │                   182d40d41a0 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124333      
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fad25f9f25deda408c4121c7223bf7d6b2d814cbc77600e55dcb1
│                       │      │                   0dbc3a5a770 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124334      
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:57b025b09ff0fdfba1a8e1139328620e3a8a4d62e7dd8238b8bfa
│                       │      │                   0686cb4f0a0 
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
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fcb196001fe40d6b69f6430bbfae6b471bd098533954b501846b8
│                       │      │                   08e149ba1a3 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111480      
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ccc8caa68d1e0fd7c68c16987097fd3eff14a33518b30ea6e667e
│                       │      │                   6cbf1d4c1eb 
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
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2b75ce9646fd2d099807934873db127bdc6a539d78816ef36fdf1
│                       │      │                   0be13dd9cdc 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111878      
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cff3308b4034595e3f5766bda245d1d3c44d666e91ab4405cc5a2
│                       │      │                   aaabda2a7fa 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111952      
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:60bbd4522f8137cb387e63eff5696d2f5821faa2a6a1759d65265
│                       │      │                   0ac2a5faba0 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111954      
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:56bf1e4fbafa5ba9b45caeff4a806d26a1c93ee669d9987b19178
│                       │      │                   43f755b04a6 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125700      
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:db9ce2d8ee7b81575317498aeec408668935e1cc61d7d8b8dd657
│                       │      │                   58b6b6c42af 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111481      
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:25056e6c6036bbf5371acec8fe261fa777bf438cd9c58c3dffcac
│                       │      │                   6dd346f2c15 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111950      
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:34fb2c623de2aedf41ae47a9a6a91a2e2f2f2669a8a8eec0f91b8
│                       │      │                   ff14e35f5a8 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111951      
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0fc1be249d20982069d743a71d54f23346dd4536fa11874a3b9b1
│                       │      │                   0157d36c791 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124333      
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:106516fd8a53089af787d49d7213a9192141c2474cabd0d46c059
│                       │      │                   4948c41cec6 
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
│                       │                         https://ubuntu.com/security/notices/USN-9886-1        
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124334      
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:40643df5c755ebca51239a4b17e6aac8efd67a4258539b18b3b1c
│                       │      │                   8082e4efaae 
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
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:11fd53fa5473deb99ab2baf396563e954a7ae5dcae9c1ce025445
│                       │      │                   2d7ee91b3f4 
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
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:61eef418a8512d5984035655bf2ad367859f8c113add8b3a7b65f
│                       │      │                   e9a3b1849e1 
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
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                       │      │                  │         1b0b3ce1efc24995697d 
│                       │      │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                       │      │                            0e4281ea1ef6a690db7d 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ea3d50be52967a9191b90712398249e3aa03d76e2c499552082b1
│                       │      │                   c8d5cbe21a7 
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
│                       ╰ [35] ╭ VulnerabilityID : CVE-2025-60876 
│                              ├ PkgID           : ssl_client@1.38.0-r9 
│                              ├ PkgName         : ssl_client 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                              │                  │       o=3.25.0 
│                              │                  ╰ UID : ec82c431ba667847 
│                              ├ InstalledVersion: 1.38.0-r9 
│                              ├ FixedVersion    : 1.38.0-r11 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:482e832a5f2157f51137cdca056ccf9d07368b2676f7
│                              │                  │         1b0b3ce1efc24995697d 
│                              │                  ╰ DiffID: sha256:61892e222640194f2a067a83b2e44c553ecbe91bd12c
│                              │                            0e4281ea1ef6a690db7d 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:e21be83605238cb36b4a288fb3bd465168ce3b93e4f22b4ad6370
│                              │                   53870dcd1ff 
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
