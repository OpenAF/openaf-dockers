```yaml
╭ [0] ╭ Target         : openaf/ojobrt:nightly (alpine 3.25.1) 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:87ccee0176296f8477536cf39d4750b864571835b996075d8089a
│                       │      │                   c91cd1f1bec 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c0be8da1c61e4719d97ebff8949fab83af562d876b6728432f15d
│                       │      │                   aa9d5d69446 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:696f2e2ec4633c10d4b9dfde1b074718b348a8de82df7401c5771
│                       │      │                   74c6776d675 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e28a65b4212e991e7c978a92d4122d0a07d28624a16879a26fdde
│                       │      │                   5b84b2a7c08 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:080c24217575b4b07e4f3e4744756ea2f232061ea573dbbb60bdc
│                       │      │                   28e849a4b4e 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:06b7c6b2393610ed1bf2b320f2d66c48d91ba3cefbae88006af7f
│                       │      │                   62b025ab8cd 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:eb805c7547a31d543fa5958901c7895cf817aeb58cb720da0221b
│                       │      │                   c4363156b12 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:aebaf456245ccc76611d8b45ad35916d11933ac5ed1643366ef99
│                       │      │                   f4683f3f337 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:994e81bb736a100f596c92fcc46dd2c438e581be65c74beb17947
│                       │      │                   239d653144b 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0c914513c8b13579502e56825e8c52e13c53c02b99d206d01a615
│                       │      │                   63f6d13c350 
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
│                       │      ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                       │      │                  │         11a983a73dad199ddb21 
│                       │      │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                       │      │                            834bfd753025fd8e4665 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bac2d7532c05699c38a6cbe9397a1de6fc7fc6c96e51074a397c7
│                       │      │                   cfa8dc56127 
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
│                              ├ Layer            ╭ Digest: sha256:de17b402553c47b33319fbd5621498b4842838afdd9f
│                              │                  │         11a983a73dad199ddb21 
│                              │                  ╰ DiffID: sha256:498851b2f4158575994154151b67bd75a5f22d7194f3
│                              │                            834bfd753025fd8e4665 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:bc447b344e894976189b6a0305fe43bf35497b84c573a5fdc027b
│                              │                   ccf26244e80 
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
