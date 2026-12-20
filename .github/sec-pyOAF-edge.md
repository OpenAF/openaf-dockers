```yaml
╭ [0] ╭ Target         : openaf/pyoaf:edge (alpine 3.25.0) 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9fdc8a2ec9a6464abc488835fde97bb3435b879d617dfcd638646
│                       │      │                   bc9c3697066 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1e3f392a1343856210c2d33e935e78ea745ed0f36d1a3172b7ab5
│                       │      │                   32fe8d8bf64 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ce4518fdb82c81f0f7204844cbacb5b184a8386bcdab7cc0d8ea3
│                       │      │                   7b4e3113e0a 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:67294d1e4a4d2cb3d283692b301021fff54c345d56c414b07c8c0
│                       │      │                   14805de4604 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e7a707a89340c29a4b25bb64a61a5937927b04e0bfe3842ebabb4
│                       │      │                   2b24a5778bc 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:755126439a48b032390f33afb3e1fad5f1f3062eed04aca07aa9d
│                       │      │                   adbf5e5258f 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:99ec640f9cf93179c4716336b8770d144423ab8a139b833a5464e
│                       │      │                   97a2aff5a78 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:30fc09820ef4f497ba4dddc9eb0900e7c5b2d2007a3843ca08dc2
│                       │      │                   1b2cd0b9bec 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:88886884183e0edc1cbdbcbfd9f1e04c69856931ad8bd529e7b6e
│                       │      │                   e3405c81bbe 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:143b04dfa74b789c34e84d49c09a3b2cbcd2fb842f77f7dd8821c
│                       │      │                   4f950d98402 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:553da23bf47f973fe9f8564e47ae9d20f83e7bbfa42b1f1dff164
│                       │      │                   887c42a105c 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:89e5949119e324936a0e285a79a0ad25d60375061a986119fc243
│                       │      │                   863c96bec67 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4febceb65d98c08d88ec9544e3d2d120c8e58924ba8b8201c6a72
│                       │      │                   535417297a2 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2d7f82076eb214f6c30df15e2b1c0b8c69b3cc62120bdf88712ca
│                       │      │                   af1fba8b207 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9a6c5f691d004a9f85b29cf217c8542bd5b7dfeff5d67e8144332
│                       │      │                   6c40874976a 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:13e30527d768e3aae3ff72e5bb517ff3e62e778e49ecaa17dc915
│                       │      │                   fef834b7271 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fa3c8cf09f522fd262c196e40bec9f82688af4d71e36eeedb851d
│                       │      │                   d1560efb864 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e00d18abaf4ea5a793a8a5b0d53eac99114099f7d4ecfcdaf4983
│                       │      │                   6e3918c3119 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2c9f019f8e6561d90ed0883eee8ab9ef8ba02f38e0018645c0780
│                       │      │                   951d8b793cc 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cf91a337e5cfa2484f89e159c593e5b9832f8f95a1b5f5a1bf9f1
│                       │      │                   97534d0e4dc 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:84e27bd97cc50340d13884b59d6d0ba17f47aa2bea623358cbd69
│                       │      │                   cc41aca9701 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:84135e47f278bb63bcbcb69c735ddfb623def4ce7eb3331fc50fa
│                       │      │                   7d02b02d76d 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:09f41d0c1b6cd3031120eeabcaf16a27ea9e4bfa06724d4628bff
│                       │      │                   0fcf267b596 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5b3d7a4959b35873e73b1d96c8327781e058bb6c8d442553d7c5f
│                       │      │                   e838e97ec4a 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3c39dc6741a3c8b0d718cdd22d2cf59e954fcf5143f9a6277f4ad
│                       │      │                   77f719a5e6b 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fd70caeb8eb85d521141cb383aacd3ba0ac25bc1eb16dbe62cb80
│                       │      │                   29ed8c9e69b 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1ab3ae685ccee2ac897e42b6d03fef504d97aafd16e5e9ff0bd52
│                       │      │                   e16d8767e01 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4d68a94c15ec39c804e282e9b5c36ecc3189d2a0fcc5cb4c1bb37
│                       │      │                   9b390eb6e7a 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d40a1e407d3195f59a2aa8544e6e1a4649d170ea8d41419136d38
│                       │      │                   cf9b4eccb99 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c77e8b9642eecc1331c609f319db69ee8680c3213ac08d205191e
│                       │      │                   1bc0e4cac2c 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2d29fb3d191c74d6a2708c18041feabf54f639fe4488de221a079
│                       │      │                   080bbbff29a 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e32597808b8ca9d7ec2771b005b387f93af6f3edc1dce04ec93f7
│                       │      │                   819dc6a429f 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f0a8aaee4bea1114ee1924065bbd2ab1ebfebf5584dd32076c3c7
│                       │      │                   55e84e1ad59 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2996425391b0d856f54ce133f3dfad55743d06830ad96e7754949
│                       │      │                   14ad6d4c064 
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
│                       │      ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                       │      │                  │         7dd4da15ee8176279525 
│                       │      │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                       │      │                            acbcc6007b1aecd0b385 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cfb12ce08280a2704e967377db3dcecfafa58e1277f1c1e5dbdf5
│                       │      │                   e39226305b0 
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
│                              ├ Layer            ╭ Digest: sha256:3d1f64187fc2b4c521f642c297e90e79eba26232e6f9
│                              │                  │         7dd4da15ee8176279525 
│                              │                  ╰ DiffID: sha256:dc26a97ed1ab751b3c2e63f4f1161ad833c32afc05e3
│                              │                            acbcc6007b1aecd0b385 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:aaf53cb5854f5232661a03b8ee71d98414e398d13be35b23370e9
│                              │                   9626ce45a54 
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
