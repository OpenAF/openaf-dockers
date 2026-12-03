```yaml
╭ [0] ╭ Target         : openaf/oaf:deb (ubuntu 26.10) 
│     ├ Class          : os-pkgs 
│     ├ Type           : ubuntu 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-109518 
│                       │      ├ PkgID           : apt@3.3.3 
│                       │      ├ PkgName         : apt 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/apt@3.3.3?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 40b854d3c10a506c 
│                       │      ├ InstalledVersion: 3.3.3 
│                       │      ├ FixedVersion    : 3.3.3ubuntu0.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-109518 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a6526478a7eed0224c85c87f13261ed69f8f93a50a0c67540248a
│                       │      │                   f87596c2141 
│                       │      ├ Title           : apt: apt: Remote code execution via hard link reuse during
│                       │      │                   package download retries 
│                       │      ├ Description     : On Debian, Ubuntu, and derivative Linux distributions, an
│                       │      │                   on-path attacker who can manipulate the HTTP traffic
│                       │      │                   (including a malicious mirror or proxy) between an APT
│                       │      │                   client and an archive server triggered by a package install
│                       │      │                   can trick the client into installing an attacker-controlled
│                       │      │                   unverified package and achieve remote code execution with
│                       │      │                   root privileges.
│                       │      │                   
│                       │      │                   The vulnerability is caused by the reuse of hard links and
│                       │      │                   requires the client to follow redirects and retry the
│                       │      │                   download of package files. It requires the client to have a
│                       │      │                   non-zero Acquire::Retries configuration setting; the value 3
│                       │      │                    is the default starting with Debian 12 (bookworm) and
│                       │      │                   Ubuntu 22.04 LTS (Jammy Jellyfish), so older releases are
│                       │      │                   unaffected in a default configuration 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-62 
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 8.1 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/11/04/12     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-109518       
│                       │      │                  https://lists.debian.org/debian-lts-announce/2026/11/msg00004
│                       │      │                  .html                                                        
│                       │      │                  https://lists.debian.org/debian-security-announce/2026/msg005
│                       │      │                  26.html                                                      
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-109518             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/blog/apt-vulnerability-fixes-available    
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8996-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-109518             
│                       │      ├ PublishedDate   : 2026-11-04T16:17:33.01Z 
│                       │      ╰ LastModifiedDate: 2026-11-12T20:04:52.377Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-102473 
│                       │      ├ PkgID           : dash@0.5.12-12ubuntu3 
│                       │      ├ PkgName         : dash 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dash@0.5.12-12ubuntu3?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : db5312db4f972f4f 
│                       │      ├ InstalledVersion: 0.5.12-12ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102473 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3fbd00ee17f0b6f618f8e5dea2aca0ce72ceeff3978c186f1b3ff
│                       │      │                   1c8cc902913 
│                       │      ├ Title           : dash: dash: Super-polynomial backtracking in pmatch when
│                       │      │                   libc fnmatch is disabled 
│                       │      ├ Description     : A flaw was found in dash. When built without libc fnmatch,
│                       │      │                   the internal pmatch() matcher implements * by unbounded
│                       │      │                   recursion over candidate positions. A local user who can
│                       │      │                   plant filenames, or otherwise feed that matcher, can make a
│                       │      │                   short multi-star pattern such as *.*.*.*.*.tar.gz consume
│                       │      │                   excessive CPU. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                   
│                       │      │                  ────────
│                       │      │                  CWE-1333
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References                                                             
│                       │      │                  ──────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-102473
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543005   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-102473      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-102473      
│                       │      ├ PublishedDate   : 2026-09-29T10:17:10.383Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T17:17:31.79Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-102474 
│                       │      ├ PkgID           : dash@0.5.12-12ubuntu3 
│                       │      ├ PkgName         : dash 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dash@0.5.12-12ubuntu3?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : db5312db4f972f4f 
│                       │      ├ InstalledVersion: 0.5.12-12ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102474 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0a8ebac9e80608bbff04fdc68e58600b5804a179c758bab65e4f4
│                       │      │                   f719f9972ab 
│                       │      ├ Title           : dash: dash: Heap out-of-bounds write in conv_escape via
│                       │      │                   undersized Unicode escape reservation 
│                       │      ├ Description     : A flaw was found in dash. The printf builtin reserves four
│                       │      │                   bytes before converting a Unicode \u or \U escape, but the
│                       │      │                   multi-byte token can need five or six bytes. A local user
│                       │      │                   who can supply such an escape to dash printf or echo %b,
│                       │      │                   including through dash -c and a positional argument, can
│                       │      │                   write one or two bytes past that reservation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4 
│                       │      ├ References                                                             
│                       │      │                  ──────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-102474
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543004   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-102474      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-102474      
│                       │      ├ PublishedDate   : 2026-09-29T10:17:10.707Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T17:17:31.94Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-19617 
│                       │      ├ PkgID           : dmsetup@2:1.02.205-2ubuntu4 
│                       │      ├ PkgName         : dmsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dmsetup@1.02.205-2ubuntu4?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 413de0bb9d21957c 
│                       │      ├ InstalledVersion: 2:1.02.205-2ubuntu4 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-19617 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:420840e602a023152d7449f8fa471eaac878c9a155cadb5aeb4df
│                       │      │                   ac96e0adeb6 
│                       │      ├ Title           : libdm: lvm2: libdm: Denial of Service via uncontrolled
│                       │      │                   recursion in config parser 
│                       │      ├ Description     : A flaw was found in libdm. A local attacker could craft a
│                       │      │                   malicious Logical Volume Manager (LVM) metadata
│                       │      │                   configuration with deeply nested structures. This could lead
│                       │      │                    to uncontrolled recursion in the libdm configuration file
│                       │      │                   parser, exhausting the stack and causing any LVM command
│                       │      │                   reading the metadata to crash. This vulnerability results in
│                       │      │                    a Denial of Service (DoS) for affected systems. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References                                                            
│                       │      │                  ─────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:73989     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-19617
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2514626  
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-19617      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-19617      
│                       │      ├ PublishedDate   : 2026-08-14T06:17:14.41Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T11:17:17.687Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-109518 
│                       │      ├ PkgID           : libapt-pkg7.0@3.3.3 
│                       │      ├ PkgName         : libapt-pkg7.0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libapt-pkg7.0@3.3.3?arch=amd64&distro=
│                       │      │                  │       ubuntu-26.10 
│                       │      │                  ╰ UID : b0161d587c20bb70 
│                       │      ├ InstalledVersion: 3.3.3 
│                       │      ├ FixedVersion    : 3.3.3ubuntu0.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-109518 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:6ecb093cd6cd65d5767846ea1ea6259bb60b8fbadca3cf6cd3f6b
│                       │      │                   d8a768fd4a7 
│                       │      ├ Title           : apt: apt: Remote code execution via hard link reuse during
│                       │      │                   package download retries 
│                       │      ├ Description     : On Debian, Ubuntu, and derivative Linux distributions, an
│                       │      │                   on-path attacker who can manipulate the HTTP traffic
│                       │      │                   (including a malicious mirror or proxy) between an APT
│                       │      │                   client and an archive server triggered by a package install
│                       │      │                   can trick the client into installing an attacker-controlled
│                       │      │                   unverified package and achieve remote code execution with
│                       │      │                   root privileges.
│                       │      │                   
│                       │      │                   The vulnerability is caused by the reuse of hard links and
│                       │      │                   requires the client to follow redirects and retry the
│                       │      │                   download of package files. It requires the client to have a
│                       │      │                   non-zero Acquire::Retries configuration setting; the value 3
│                       │      │                    is the default starting with Debian 12 (bookworm) and
│                       │      │                   Ubuntu 22.04 LTS (Jammy Jellyfish), so older releases are
│                       │      │                   unaffected in a default configuration 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-62 
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 8.1 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/11/04/12     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-109518       
│                       │      │                  https://lists.debian.org/debian-lts-announce/2026/11/msg00004
│                       │      │                  .html                                                        
│                       │      │                  https://lists.debian.org/debian-security-announce/2026/msg005
│                       │      │                  26.html                                                      
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-109518             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/blog/apt-vulnerability-fixes-available    
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8996-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-109518             
│                       │      ├ PublishedDate   : 2026-11-04T16:17:33.01Z 
│                       │      ╰ LastModifiedDate: 2026-11-12T20:04:52.377Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc-bin@2.44-1ubuntu2 
│                       │      ├ PkgName         : libc-bin 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-bin@2.44-1ubuntu2?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 446d78701461b2bb 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:ff1a2bfc7a976259ee5a224102bde87949b0b6804d5f08762ad9c
│                       │      │                   ebecf74244b 
│                       │      ├ Title           : glibc: glibc: Denial of Service via out-of-bounds read in
│                       │      │                   CP949 character conversion 
│                       │      ├ Description     : Converting crafted CP949 input to UTF-8 character encoding
│                       │      │                   and ignoring invalid characters, in the GNU C Library
│                       │      │                   version 2.1 or later may result in the converter reading
│                       │      │                   past the end of the input buffer, causing the calling
│                       │      │                   application to crash.
│                       │      │                   
│                       │      │                   When the CP949 decoder encounters an invalid input byte
│                       │      │                   sequence like '\xa2\xe8' it ends up advancing the pointer
│                       │      │                   tracking the read buffer position twice.  If //IGNORE is set
│                       │      │                    on the destination encoding and this sequence is at the end
│                       │      │                    of the input buffer, the decoder may then end up reading
│                       │      │                   past the bounds of the input buffer.  To exploit this, the
│                       │      │                   target iconv function needs to set //IGNORE on the
│                       │      │                   destination of the conversion and the input and encoding
│                       │      │                   needs to be attacker controlled. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-126
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121757       
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121757             
│                       │      │                  https://sourceware.org/bugzilla/show_bug.cgi?id=35016        
│                       │      │                  https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=adviso
│                       │      │                  ries/GLIBC-SA-2026-0029                                      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121757             
│                       │      │                                                                               
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/11/17/32    
│                       │      ├ PublishedDate   : 2026-11-17T23:17:45.723Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:22:17.953Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-84243 
│                       │      ├ PkgID           : libc-bin@2.44-1ubuntu2 
│                       │      ├ PkgName         : libc-bin 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-bin@2.44-1ubuntu2?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 446d78701461b2bb 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2 
│                       │      ├ FixedVersion    : 2.44-1ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84243 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5a0182a42b004562a732b59b02bb658bd63817d4980a3eb5f3bd2
│                       │      │                   6ad50d88b47 
│                       │      ├ Title           : glibc: glibc: Arbitrary code execution via directory
│                       │      │                   traversal in LANGUAGE environment variable 
│                       │      ├ Description     : The gettext family of functions in the GNU C Library version
│                       │      │                    2.0 and later accept LANGUAGE environment variable entries
│                       │      │                   that contain '/' or that are equal to "..", unless the
│                       │      │                   program is setuid or setgid (AT_SECURE).  An attacker who
│                       │      │                   can set LANGUAGE in the environment of a program that uses
│                       │      │                   gettext can make it load a message catalog (.mo file) from
│                       │      │                   an arbitrary location in the file system.  A crafted .mo
│                       │      │                   file can crash the program through out-of-range offsets, or
│                       │      │                   supply translations whose format directives do not match the
│                       │      │                    arguments passed by the program.  That causes undefined
│                       │      │                   behaviour in the printf family of functions and may allow
│                       │      │                   arbitrary code execution with the privileges of the program.
│                       │      │                     The safety of message catalogs relies on them being
│                       │      │                   installed in trusted, read-only locations, and the directory
│                       │      │                    traversal bypasses this.
│                       │      │                   
│                       │      │                   The fix for CVE-2014-0475 rejects ".." path components in
│                       │      │                   locale names passed to setlocale or taken from the LC_ALL,
│                       │      │                   LC_* and LANG environment variables.  gettext reads LANGUAGE
│                       │      │                    directly and appends each colon-separated entry to the
│                       │      │                   message catalog directory, so that fix did not cover
│                       │      │                   LANGUAGE.
│                       │      │                   LANGUAGE is only used when the LC_MESSAGES locale is not
│                       │      │                   "C", "C.<encoding>" or "POSIX", so the attacker must also be
│                       │      │                    able to select another installed locale, for example
│                       │      │                   through LANG or LC_ALL.  Exploitation also requires that the
│                       │      │                    attacker can place the crafted file in a location readable
│                       │      │                   by the target program, and that the environment crosses a
│                       │      │                   trust boundary without the program running as AT_SECURE.  An
│                       │      │                    example is an SSH server that accepts LANGUAGE and LANG
│                       │      │                   from clients through the AcceptEnv directive and restricts
│                       │      │                   an account to a forced command; the attacker may use this to
│                       │      │                    escape the restriction. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-22
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84243        
│                       │      │                  https://inbox.sourceware.org/libc-alpha/20261012112453.47383-
│                       │      │                  1-avinal.xlvii@gmail.com                                     
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84243              
│                       │      │                                                                               
│                       │      │                  https://sourceware.org/bugzilla/show_bug.cgi?id=17142        
│                       │      │                                                                               
│                       │      │                  https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=adviso
│                       │      │                  ries/GLIBC-SA-2026-0025                                      
│                       │      │                  https://ubuntu.com/security/notices/USN-9065-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84243              
│                       │      ├ PublishedDate   : 2026-10-30T18:18:13.65Z 
│                       │      ╰ LastModifiedDate: 2026-10-31T04:18:21.89Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc-gconv-modules-extra@2.44-1ubuntu2 
│                       │      ├ PkgName         : libc-gconv-modules-extra 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-gconv-modules-extra@2.44-1ubuntu2
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 574dc021dc4cf920 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:822ef1d72779dca1ab211c83ccd0a2b04a9764f1a1d171211421d
│                       │      │                   d27a0bf65bf 
│                       │      ├ Title           : glibc: glibc: Denial of Service via out-of-bounds read in
│                       │      │                   CP949 character conversion 
│                       │      ├ Description     : Converting crafted CP949 input to UTF-8 character encoding
│                       │      │                   and ignoring invalid characters, in the GNU C Library
│                       │      │                   version 2.1 or later may result in the converter reading
│                       │      │                   past the end of the input buffer, causing the calling
│                       │      │                   application to crash.
│                       │      │                   
│                       │      │                   When the CP949 decoder encounters an invalid input byte
│                       │      │                   sequence like '\xa2\xe8' it ends up advancing the pointer
│                       │      │                   tracking the read buffer position twice.  If //IGNORE is set
│                       │      │                    on the destination encoding and this sequence is at the end
│                       │      │                    of the input buffer, the decoder may then end up reading
│                       │      │                   past the bounds of the input buffer.  To exploit this, the
│                       │      │                   target iconv function needs to set //IGNORE on the
│                       │      │                   destination of the conversion and the input and encoding
│                       │      │                   needs to be attacker controlled. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-126
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121757       
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121757             
│                       │      │                  https://sourceware.org/bugzilla/show_bug.cgi?id=35016        
│                       │      │                  https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=adviso
│                       │      │                  ries/GLIBC-SA-2026-0029                                      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121757             
│                       │      │                                                                               
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/11/17/32    
│                       │      ├ PublishedDate   : 2026-11-17T23:17:45.723Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:22:17.953Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-84243 
│                       │      ├ PkgID           : libc-gconv-modules-extra@2.44-1ubuntu2 
│                       │      ├ PkgName         : libc-gconv-modules-extra 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-gconv-modules-extra@2.44-1ubuntu2
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 574dc021dc4cf920 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2 
│                       │      ├ FixedVersion    : 2.44-1ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84243 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:22a6117f0e839d5f05d3606e9778da35e52c85aac25df70137a0b
│                       │      │                   edb5fc39f1b 
│                       │      ├ Title           : glibc: glibc: Arbitrary code execution via directory
│                       │      │                   traversal in LANGUAGE environment variable 
│                       │      ├ Description     : The gettext family of functions in the GNU C Library version
│                       │      │                    2.0 and later accept LANGUAGE environment variable entries
│                       │      │                   that contain '/' or that are equal to "..", unless the
│                       │      │                   program is setuid or setgid (AT_SECURE).  An attacker who
│                       │      │                   can set LANGUAGE in the environment of a program that uses
│                       │      │                   gettext can make it load a message catalog (.mo file) from
│                       │      │                   an arbitrary location in the file system.  A crafted .mo
│                       │      │                   file can crash the program through out-of-range offsets, or
│                       │      │                   supply translations whose format directives do not match the
│                       │      │                    arguments passed by the program.  That causes undefined
│                       │      │                   behaviour in the printf family of functions and may allow
│                       │      │                   arbitrary code execution with the privileges of the program.
│                       │      │                     The safety of message catalogs relies on them being
│                       │      │                   installed in trusted, read-only locations, and the directory
│                       │      │                    traversal bypasses this.
│                       │      │                   
│                       │      │                   The fix for CVE-2014-0475 rejects ".." path components in
│                       │      │                   locale names passed to setlocale or taken from the LC_ALL,
│                       │      │                   LC_* and LANG environment variables.  gettext reads LANGUAGE
│                       │      │                    directly and appends each colon-separated entry to the
│                       │      │                   message catalog directory, so that fix did not cover
│                       │      │                   LANGUAGE.
│                       │      │                   LANGUAGE is only used when the LC_MESSAGES locale is not
│                       │      │                   "C", "C.<encoding>" or "POSIX", so the attacker must also be
│                       │      │                    able to select another installed locale, for example
│                       │      │                   through LANG or LC_ALL.  Exploitation also requires that the
│                       │      │                    attacker can place the crafted file in a location readable
│                       │      │                   by the target program, and that the environment crosses a
│                       │      │                   trust boundary without the program running as AT_SECURE.  An
│                       │      │                    example is an SSH server that accepts LANGUAGE and LANG
│                       │      │                   from clients through the AcceptEnv directive and restricts
│                       │      │                   an account to a forced command; the attacker may use this to
│                       │      │                    escape the restriction. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-22
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84243        
│                       │      │                  https://inbox.sourceware.org/libc-alpha/20261012112453.47383-
│                       │      │                  1-avinal.xlvii@gmail.com                                     
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84243              
│                       │      │                                                                               
│                       │      │                  https://sourceware.org/bugzilla/show_bug.cgi?id=17142        
│                       │      │                                                                               
│                       │      │                  https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=adviso
│                       │      │                  ries/GLIBC-SA-2026-0025                                      
│                       │      │                  https://ubuntu.com/security/notices/USN-9065-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84243              
│                       │      ├ PublishedDate   : 2026-10-30T18:18:13.65Z 
│                       │      ╰ LastModifiedDate: 2026-10-31T04:18:21.89Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc6@2.44-1ubuntu2 
│                       │      ├ PkgName         : libc6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc6@2.44-1ubuntu2?arch=amd64&distro=
│                       │      │                  │       ubuntu-26.10 
│                       │      │                  ╰ UID : 9afc1ff37409d58e 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:6e3ac46f6269c3957e673c7664cbc42c6b45dd664b6b22be6118c
│                       │      │                   33c847cf8e5 
│                       │      ├ Title           : glibc: glibc: Denial of Service via out-of-bounds read in
│                       │      │                   CP949 character conversion 
│                       │      ├ Description     : Converting crafted CP949 input to UTF-8 character encoding
│                       │      │                   and ignoring invalid characters, in the GNU C Library
│                       │      │                   version 2.1 or later may result in the converter reading
│                       │      │                   past the end of the input buffer, causing the calling
│                       │      │                   application to crash.
│                       │      │                   
│                       │      │                   When the CP949 decoder encounters an invalid input byte
│                       │      │                   sequence like '\xa2\xe8' it ends up advancing the pointer
│                       │      │                   tracking the read buffer position twice.  If //IGNORE is set
│                       │      │                    on the destination encoding and this sequence is at the end
│                       │      │                    of the input buffer, the decoder may then end up reading
│                       │      │                   past the bounds of the input buffer.  To exploit this, the
│                       │      │                   target iconv function needs to set //IGNORE on the
│                       │      │                   destination of the conversion and the input and encoding
│                       │      │                   needs to be attacker controlled. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-126
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121757       
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121757             
│                       │      │                  https://sourceware.org/bugzilla/show_bug.cgi?id=35016        
│                       │      │                  https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=adviso
│                       │      │                  ries/GLIBC-SA-2026-0029                                      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121757             
│                       │      │                                                                               
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/11/17/32    
│                       │      ├ PublishedDate   : 2026-11-17T23:17:45.723Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:22:17.953Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-84243 
│                       │      ├ PkgID           : libc6@2.44-1ubuntu2 
│                       │      ├ PkgName         : libc6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc6@2.44-1ubuntu2?arch=amd64&distro=
│                       │      │                  │       ubuntu-26.10 
│                       │      │                  ╰ UID : 9afc1ff37409d58e 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2 
│                       │      ├ FixedVersion    : 2.44-1ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84243 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:702294b991633f80ea5ca71245a06dac4037669eb61d8e867d3b3
│                       │      │                   760e4956ee0 
│                       │      ├ Title           : glibc: glibc: Arbitrary code execution via directory
│                       │      │                   traversal in LANGUAGE environment variable 
│                       │      ├ Description     : The gettext family of functions in the GNU C Library version
│                       │      │                    2.0 and later accept LANGUAGE environment variable entries
│                       │      │                   that contain '/' or that are equal to "..", unless the
│                       │      │                   program is setuid or setgid (AT_SECURE).  An attacker who
│                       │      │                   can set LANGUAGE in the environment of a program that uses
│                       │      │                   gettext can make it load a message catalog (.mo file) from
│                       │      │                   an arbitrary location in the file system.  A crafted .mo
│                       │      │                   file can crash the program through out-of-range offsets, or
│                       │      │                   supply translations whose format directives do not match the
│                       │      │                    arguments passed by the program.  That causes undefined
│                       │      │                   behaviour in the printf family of functions and may allow
│                       │      │                   arbitrary code execution with the privileges of the program.
│                       │      │                     The safety of message catalogs relies on them being
│                       │      │                   installed in trusted, read-only locations, and the directory
│                       │      │                    traversal bypasses this.
│                       │      │                   
│                       │      │                   The fix for CVE-2014-0475 rejects ".." path components in
│                       │      │                   locale names passed to setlocale or taken from the LC_ALL,
│                       │      │                   LC_* and LANG environment variables.  gettext reads LANGUAGE
│                       │      │                    directly and appends each colon-separated entry to the
│                       │      │                   message catalog directory, so that fix did not cover
│                       │      │                   LANGUAGE.
│                       │      │                   LANGUAGE is only used when the LC_MESSAGES locale is not
│                       │      │                   "C", "C.<encoding>" or "POSIX", so the attacker must also be
│                       │      │                    able to select another installed locale, for example
│                       │      │                   through LANG or LC_ALL.  Exploitation also requires that the
│                       │      │                    attacker can place the crafted file in a location readable
│                       │      │                   by the target program, and that the environment crosses a
│                       │      │                   trust boundary without the program running as AT_SECURE.  An
│                       │      │                    example is an SSH server that accepts LANGUAGE and LANG
│                       │      │                   from clients through the AcceptEnv directive and restricts
│                       │      │                   an account to a forced command; the attacker may use this to
│                       │      │                    escape the restriction. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-22
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84243        
│                       │      │                  https://inbox.sourceware.org/libc-alpha/20261012112453.47383-
│                       │      │                  1-avinal.xlvii@gmail.com                                     
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84243              
│                       │      │                                                                               
│                       │      │                  https://sourceware.org/bugzilla/show_bug.cgi?id=17142        
│                       │      │                                                                               
│                       │      │                  https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=adviso
│                       │      │                  ries/GLIBC-SA-2026-0025                                      
│                       │      │                  https://ubuntu.com/security/notices/USN-9065-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84243              
│                       │      ├ PublishedDate   : 2026-10-30T18:18:13.65Z 
│                       │      ╰ LastModifiedDate: 2026-10-31T04:18:21.89Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-19617 
│                       │      ├ PkgID           : libdevmapper1.02.1@2:1.02.205-2ubuntu4 
│                       │      ├ PkgName         : libdevmapper1.02.1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libdevmapper1.02.1@1.02.205-2ubuntu4?a
│                       │      │                  │       rch=amd64&distro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : e8cc33b982b99351 
│                       │      ├ InstalledVersion: 2:1.02.205-2ubuntu4 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-19617 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:08f467da80d1799642f8502b062e18c1ff6a9ab6e4f311c51a48e
│                       │      │                   a213bb37515 
│                       │      ├ Title           : libdm: lvm2: libdm: Denial of Service via uncontrolled
│                       │      │                   recursion in config parser 
│                       │      ├ Description     : A flaw was found in libdm. A local attacker could craft a
│                       │      │                   malicious Logical Volume Manager (LVM) metadata
│                       │      │                   configuration with deeply nested structures. This could lead
│                       │      │                    to uncontrolled recursion in the libdm configuration file
│                       │      │                   parser, exhausting the stack and causing any LVM command
│                       │      │                   reading the metadata to crash. This vulnerability results in
│                       │      │                    a Denial of Service (DoS) for affected systems. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References                                                            
│                       │      │                  ─────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:73989     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-19617
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2514626  
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-19617      
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-19617      
│                       │      ├ PublishedDate   : 2026-08-14T06:17:14.41Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T11:17:17.687Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2025-66382 
│                       │      ├ PkgID           : libexpat1@2.8.3-1ubuntu1 
│                       │      ├ PkgName         : libexpat1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libexpat1@2.8.3-1ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : cb64dfb59d8b8def 
│                       │      ├ InstalledVersion: 2.8.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-66382 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:af4832d403d6b5a6d51b1fc9403197d9a90b288a7bb38f1707575
│                       │      │                   26439ba525d 
│                       │      ├ Title           : libexpat: libexpat: Denial of service via crafted file
│                       │      │                   processing 
│                       │      ├ Description     : In libexpat through 2.7.3, a crafted file with an
│                       │      │                   approximate size of 2 MiB can lead to dozens of seconds of
│                       │      │                   processing time. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-407
│                       │      ├ VendorSeverity   ╭ azure : 1 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ nvd   : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2025/12/02/1      
│                       │      │                  https://access.redhat.com/security/cve/CVE-2025-66382        
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-082556.h
│                       │      │                  tml                                                          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-253495.h
│                       │      │                  tml                                                          
│                       │      │                  https://github.com/libexpat/libexpat/issues/1076             
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2025-66382              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2025-66382              
│                       │      ├ PublishedDate   : 2025-11-28T07:15:57.9Z 
│                       │      ╰ LastModifiedDate: 2026-10-19T13:10:00.11Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libnss-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libnss-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libnss-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d44e4fad873a247a 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:70cece5f4a09aacf14d54d55c493b9528bdc1eefebd4b0bbed066
│                       │      │                   d63d3ebe32a 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libnss-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libnss-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libnss-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d44e4fad873a247a 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d60de9bd95b4ea6d2a1d42a206809e2d2cbc9bbe1f0184fdcfc1d
│                       │      │                   8b7757e4e19 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libpam-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libpam-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpam-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 249a347253350869 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8001dbd3ea8ec310daf517f3672488f809174a2f971c59a98fc5a
│                       │      │                   c327fcf4b1b 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libpam-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libpam-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpam-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 249a347253350869 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8dc9b15c637734928cedf2cad9e8d1087495ad54d6625f79e3166
│                       │      │                   2d09e028b4b 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-103111 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-103111 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f6fc601129dc105ce2ab26bdf2044fbe3e47d89ca1cf525b66a62
│                       │      │                   75eb050eff1 
│                       │      ├ Title           : pcre2: pcre2: Out-of-bounds write via crafted regular
│                       │      │                   expression 
│                       │      ├ Description     : PCRE2 before 10.49, when there is an attacker-controlled
│                       │      │                   regular expression and certain JIT API usage, allows an
│                       │      │                   out-of-bounds write with arbitrary data. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 7.6 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 7.6 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81522             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81613             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-103111       
│                       │      │                  https://bugzilla.redhat.com/2528993                          
│                       │      │                  https://bugzilla.redhat.com/2531744                          
│                       │      │                  https://bugzilla.redhat.com/2531746                          
│                       │      │                  https://bugzilla.redhat.com/2543797                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528993          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531743          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531744          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531745          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531746          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531747          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543797          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10311
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89156
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89157
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89158
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89160
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89161
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/8/ALSA-2026-81613.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:81522                
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/security/advisories/GHS
│                       │      │                  A-r9hj-j2rw-4q3m                                             
│                       │      │                  https://github.com/advisories/GHSA-mq4r-p73m-gphj            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-103111.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-95371.html         
│                       │      │                                                                               
│                       │      │                  https://lists.debian.org/debian-lts-announce/2026/10/msg00008
│                       │      │                  .html                                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-103111             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-103111             
│                       │      ├ PublishedDate   : 2026-09-30T05:16:45.863Z 
│                       │      ╰ LastModifiedDate: 2026-10-04T00:16:35.563Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-86145 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86145 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:fc8a79132c11b2a3417588cbca0d569f9a63420b6cebd0b8ca5f9
│                       │      │                   81a4ae44612 
│                       │      ├ Title           : pcre2: PCRE2: Out-of-bounds write allows arbitrary code
│                       │      │                   execution via crafted regular expressions 
│                       │      ├ Description     : PCRE2 before 10.48 allows a pcre2_dfa_match out-of-bounds
│                       │      │                   write because reuse of a cached workspace block, in a
│                       │      │                   recursive DFA matching workspace, lacks a size check (even
│                       │      │                   though a newly allocated block, for the same purpose, does
│                       │      │                   have a size check). This outcome requires an
│                       │      │                   attacker-controlled regular expression, or a recursive
│                       │      │                   pattern in conjunction with a small heap limit (this can be
│                       │      │                   set through the API). 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-424
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 2 
│                       │      │                  ├ julia       : 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 8.2 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 8.2 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/3      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81522             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81613             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-86145        
│                       │      │                  https://bugzilla.redhat.com/2528993                          
│                       │      │                  https://bugzilla.redhat.com/2531744                          
│                       │      │                  https://bugzilla.redhat.com/2531746                          
│                       │      │                  https://bugzilla.redhat.com/2543797                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528993          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531743          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531744          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531745          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531746          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531747          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543797          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10311
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89156
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89157
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89158
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89160
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89161
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/8/ALSA-2026-81613.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:81522                
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.4
│                       │      │                  8                                                            
│                       │      │                  https://github.com/PCRE2Project/pcre2/security/advisories/GHS
│                       │      │                  A-3r4p-g7gg-ppmf                                             
│                       │      │                  https://github.com/advisories/GHSA-hmq6-c24m-v98g            
│                       │      │                                                                               
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/17.1.0/BRSA-xqvt0yt0g9rb.toml            
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket/security/advi
│                       │      │                  sories/GHSA-3r4p-g7gg-ppmf                                   
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-86145.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-84799.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-86145              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-86145              
│                       │      ├ PublishedDate   : 2026-09-05T06:17:10.37Z 
│                       │      ╰ LastModifiedDate: 2026-09-09T16:04:24.933Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-89156 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-89156 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3894cd15438faedc7f8f8582e6dd08d963f5e317b5cf36d8ca26d
│                       │      │                   cc3bbb576ba 
│                       │      ├ Title           : PCRE2: PCRE2: Out-of-bounds read via invalid UTF data during
│                       │      │                    JIT fallback 
│                       │      ├ Description     : PCRE2 before 10.48 has a pcre2_match out-of-bounds read
│                       │      │                   after a JIT fallback when an attacker can provide invalid
│                       │      │                   UTF data. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-125
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ nvd        : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.9 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.9 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81522             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-89156        
│                       │      │                  https://bugzilla.redhat.com/2528993                          
│                       │      │                  https://bugzilla.redhat.com/2531743                          
│                       │      │                  https://bugzilla.redhat.com/2531744                          
│                       │      │                  https://bugzilla.redhat.com/2531745                          
│                       │      │                  https://bugzilla.redhat.com/2531746                          
│                       │      │                  https://bugzilla.redhat.com/2531747                          
│                       │      │                  https://bugzilla.redhat.com/2543797                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528993          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531743          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531744          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531745          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531746          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531747          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543797          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10311
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89156
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89157
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89158
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89160
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89161
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-81522.html         
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:81522                
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.4
│                       │      │                  8                                                            
│                       │      │                  https://github.com/PCRE2Project/pcre2/security/advisories/GHS
│                       │      │                  A-2p8c-ff85-vh9x                                             
│                       │      │                  https://github.com/advisories/GHSA-p3mm-8g7f-gg7r            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-89156.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-81532.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-89156              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-89156              
│                       │      ├ PublishedDate   : 2026-09-11T04:18:03.23Z 
│                       │      ╰ LastModifiedDate: 2026-09-16T19:27:01.327Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-89157 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-89157 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:b247f84ed2d4a009d02d7896056d83f8c2e737ecdc11cf08f6674
│                       │      │                   0a5ea13acfd 
│                       │      ├ Title           : pcre2: PCRE2: Out-of-bounds write via large pattern input 
│                       │      ├ Description     : PCRE2 before 10.48, on 32-bit platforms, has a
│                       │      │                   pcre2_pattern_convert out-of-bounds write when an attacker
│                       │      │                   can provide a large pattern. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-190
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.4 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.4 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81522             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81613             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-89157        
│                       │      │                  https://bugzilla.redhat.com/2528993                          
│                       │      │                  https://bugzilla.redhat.com/2531744                          
│                       │      │                  https://bugzilla.redhat.com/2531746                          
│                       │      │                  https://bugzilla.redhat.com/2543797                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528993          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531743          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531744          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531745          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531746          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531747          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543797          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10311
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89156
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89157
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89158
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89160
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89161
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/8/ALSA-2026-81613.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:81522                
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.4
│                       │      │                  8                                                            
│                       │      │                  https://github.com/PCRE2Project/pcre2/security/advisories/GHS
│                       │      │                  A-q8g2-wprr-34m9                                             
│                       │      │                  https://github.com/advisories/GHSA-797w-fgfq-r75v            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-89157.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-81613.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-89157              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-89157              
│                       │      ├ PublishedDate   : 2026-09-11T04:18:03.753Z 
│                       │      ╰ LastModifiedDate: 2026-09-16T19:25:08.88Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-89158 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-89158 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8510ce1a10c8626fe4a7ddc22922f7d436c1a7c6eb07446ef43c9
│                       │      │                   38774446c90 
│                       │      ├ Title           : PCRE2: PCRE2: Out-of-bounds write via integer overflow on
│                       │      │                   32-bit platforms 
│                       │      ├ Description     : PCRE2 before 10.48, on 32-bit platforms, has a
│                       │      │                   pcre2_compile_32 integer overflow and resultant
│                       │      │                   out-of-bounds write. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-190
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ nvd        : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81522             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81613             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-89158        
│                       │      │                  https://bugzilla.redhat.com/2528993                          
│                       │      │                  https://bugzilla.redhat.com/2531744                          
│                       │      │                  https://bugzilla.redhat.com/2531746                          
│                       │      │                  https://bugzilla.redhat.com/2543797                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528993          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531743          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531744          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531745          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531746          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531747          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543797          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10311
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89156
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89157
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89158
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89160
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89161
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/8/ALSA-2026-81613.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:81522                
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.4
│                       │      │                  8                                                            
│                       │      │                  https://github.com/PCRE2Project/pcre2/security/advisories/GHS
│                       │      │                  A-fmgr-6ggq-9859                                             
│                       │      │                  https://github.com/advisories/GHSA-9v67-x694-f2jr            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-89158.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-81613.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-89158              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-89158              
│                       │      ├ PublishedDate   : 2026-09-11T04:18:03.97Z 
│                       │      ╰ LastModifiedDate: 2026-09-16T19:23:41.45Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-89160 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-89160 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1fe0ff5a7c0eaee36051079f0bda23ef6ecd168af2b3ff4e8b51b
│                       │      │                   121ab168ade 
│                       │      ├ Title           : pcre2: PCRE2: Denial of Service via out-of-bounds read
│                       │      │                   during invalid UTF matching 
│                       │      ├ Description     : PCRE2 before 10.48 has a pcre2_match out-of-bounds read
│                       │      │                   during the PCRE2_MATCH_INVALID_UTF matching of an invalid
│                       │      │                   UTF subject. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-125
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ nvd        : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81522             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-89160        
│                       │      │                  https://bugzilla.redhat.com/2528993                          
│                       │      │                  https://bugzilla.redhat.com/2531743                          
│                       │      │                  https://bugzilla.redhat.com/2531744                          
│                       │      │                  https://bugzilla.redhat.com/2531745                          
│                       │      │                  https://bugzilla.redhat.com/2531746                          
│                       │      │                  https://bugzilla.redhat.com/2531747                          
│                       │      │                  https://bugzilla.redhat.com/2543797                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528993          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531743          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531744          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531745          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531746          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531747          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543797          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10311
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89156
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89157
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89158
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89160
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89161
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-81522.html         
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:81522                
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.4
│                       │      │                  8                                                            
│                       │      │                  https://github.com/PCRE2Project/pcre2/security/advisories/GHS
│                       │      │                  A-9qww-pwc4-77qq                                             
│                       │      │                  https://github.com/advisories/GHSA-cv45-8fc2-7w58            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-89160.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-81532.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-89160              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-89160              
│                       │      ├ PublishedDate   : 2026-09-11T04:18:04.343Z 
│                       │      ╰ LastModifiedDate: 2026-09-16T19:15:29.443Z 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-89161 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-89161 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9731f7247859f83a0d128e7ef2742d862c614debb41be270d2866
│                       │      │                   8e82e98faa4 
│                       │      ├ Title           : pcre2: PCRE2: Memory corruption vulnerability in
│                       │      │                   pcre2_jit_match 
│                       │      ├ Description     : In PCRE2 before 10.48, pcre2_jit_match mishandles a
│                       │      │                   previously copied subject being passed in as a context. An
│                       │      │                   incorrect free operation can occur. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-590
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.4 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:81522             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:84799             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-89161        
│                       │      │                  https://bugzilla.redhat.com/2528993                          
│                       │      │                  https://bugzilla.redhat.com/2531747                          
│                       │      │                  https://bugzilla.redhat.com/2543797                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528993          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531743          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531744          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531745          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531746          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2531747          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543797          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10311
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-86145
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89156
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89157
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89158
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89160
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89161
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-84799.html         
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:81522                
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/commit/1dcd0cf42a6a7cb6
│                       │      │                  2cc9a7c024196733abcfda95%20%28pcre2-10.48-RC1%29             
│                       │      │                  https://github.com/PCRE2Project/pcre2/pull/937               
│                       │      │                                                                               
│                       │      │                  https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.4
│                       │      │                  8                                                            
│                       │      │                  https://github.com/advisories/GHSA-7g92-94jm-fx5f            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-89161.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-84799.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-89161              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-89161              
│                       │      ├ PublishedDate   : 2026-09-11T04:18:04.47Z 
│                       │      ╰ LastModifiedDate: 2026-09-16T19:10:47.78Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-89162 
│                       │      ├ PkgID           : libpcre2-8-0@10.46-1build1 
│                       │      ├ PkgName         : libpcre2-8-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpcre2-8-0@10.46-1build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9f474382bec6b3fb 
│                       │      ├ InstalledVersion: 10.46-1build1 
│                       │      ├ FixedVersion    : 10.46-1ubuntu1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-89162 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7321f3c09b837c0964a60bf41f26c5c3fab70c83905f6b1b31526
│                       │      │                   8b5524be89a 
│                       │      ├ Title           : pcre2: PCRE2: Information disclosure via
│                       │      │                   pcre2_serialize_encode 
│                       │      ├ Description     : In PCRE2 before 10.48, pcre2_serialize_encode might disclose
│                       │      │                    two bytes to an adversary, typically in a situation where
│                       │      │                   the access available to the adversary is already unsafe. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ julia : 1 
│                       │      │                  ├ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-89162        
│                       │      │                  https://github.com/PCRE2Project/pcre2/commit/edc111a6831591f6
│                       │      │                  8b5355a08cc9df8be8f35304%20%28pcre2-10.48-RC1%29             
│                       │      │                  https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.4
│                       │      │                  8                                                            
│                       │      │                  https://github.com/PCRE2Project/pcre2/security/advisories/GHS
│                       │      │                  A-q7rw-r7qq-2hx6                                             
│                       │      │                  https://github.com/advisories/GHSA-mv4q-849q-vg78            
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-89162              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8974-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-89162              
│                       │      ├ PublishedDate   : 2026-09-11T05:16:38.697Z 
│                       │      ╰ LastModifiedDate: 2026-09-16T18:56:28.643Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-107161 
│                       │      ├ PkgID           : libsasl2-2@2.1.28+dfsg1-11ubuntu2 
│                       │      ├ PkgName         : libsasl2-2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsasl2-2@2.1.28%2Bdfsg1-11ubuntu2?ar
│                       │      │                  │       ch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : ab7966bcd0daad60 
│                       │      ├ InstalledVersion: 2.1.28+dfsg1-11ubuntu2 
│                       │      ├ FixedVersion    : 2.1.28+dfsg1-11ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107161 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:43ad2579cb461a71a9b49c7ef73ae62a8956262035a6f13971697
│                       │      │                   460372fc61e 
│                       │      ├ Title           : cyrus-sasl: Heap buffer overflow in cyrus-sasl
│                       │      │                   add_to_challenge() allows malicious server to crash or
│                       │      │                   compromise DIGEST-MD5 clients 
│                       │      ├ Description     : A heap-based buffer overflow flaw was found in Cyrus SASL.
│                       │      │                   The add_to_challenge() function in the DIGEST-MD5 plugin
│                       │      │                   computes the size of the buffer needed for a
│                       │      │                   challenge/response field before DIGEST-MD5 quoting is
│                       │      │                   applied, but does not recompute that size when quoting
│                       │      │                   (escaping special characters) makes the value longer. The
│                       │      │                   under-sized buffer is then passed to strcat(), causing a
│                       │      │                   heap-based out-of-bounds write whose size depends on
│                       │      │                   attacker-controlled input. A malicious or on-path DIGEST-MD5
│                       │      │                    (or HTTP Digest) server can trigger this flaw in a
│                       │      │                   connecting client by supplying a crafted challenge field,
│                       │      │                   such as realm or nonce, most likely resulting in a crash of
│                       │      │                   the client application. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-122
│                       │      ├ VendorSeverity   ╭ amazon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/10/09/20     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107161       
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2460420          
│                       │      │                  https://github.com/cyrusimap/cyrus-sasl/pull/892             
│                       │      │                  https://lists.debian.org/debian-lts-announce/2026/10/msg00064
│                       │      │                  .html                                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107161             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9275-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107161             
│                       │      ├ PublishedDate   : 2026-10-07T20:17:10.977Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T10:17:41.92Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-107161 
│                       │      ├ PkgID           : libsasl2-modules@2.1.28+dfsg1-11ubuntu2 
│                       │      ├ PkgName         : libsasl2-modules 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsasl2-modules@2.1.28%2Bdfsg1-11ubun
│                       │      │                  │       tu2?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : bd01b62b5bd5d174 
│                       │      ├ InstalledVersion: 2.1.28+dfsg1-11ubuntu2 
│                       │      ├ FixedVersion    : 2.1.28+dfsg1-11ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107161 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e06cad4de1fc96414ea8618e6b04c0440b681680d96944ade5986
│                       │      │                   fc06eb5a062 
│                       │      ├ Title           : cyrus-sasl: Heap buffer overflow in cyrus-sasl
│                       │      │                   add_to_challenge() allows malicious server to crash or
│                       │      │                   compromise DIGEST-MD5 clients 
│                       │      ├ Description     : A heap-based buffer overflow flaw was found in Cyrus SASL.
│                       │      │                   The add_to_challenge() function in the DIGEST-MD5 plugin
│                       │      │                   computes the size of the buffer needed for a
│                       │      │                   challenge/response field before DIGEST-MD5 quoting is
│                       │      │                   applied, but does not recompute that size when quoting
│                       │      │                   (escaping special characters) makes the value longer. The
│                       │      │                   under-sized buffer is then passed to strcat(), causing a
│                       │      │                   heap-based out-of-bounds write whose size depends on
│                       │      │                   attacker-controlled input. A malicious or on-path DIGEST-MD5
│                       │      │                    (or HTTP Digest) server can trigger this flaw in a
│                       │      │                   connecting client by supplying a crafted challenge field,
│                       │      │                   such as realm or nonce, most likely resulting in a crash of
│                       │      │                   the client application. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-122
│                       │      ├ VendorSeverity   ╭ amazon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/10/09/20     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107161       
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2460420          
│                       │      │                  https://github.com/cyrusimap/cyrus-sasl/pull/892             
│                       │      │                  https://lists.debian.org/debian-lts-announce/2026/10/msg00064
│                       │      │                  .html                                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107161             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9275-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107161             
│                       │      ├ PublishedDate   : 2026-10-07T20:17:10.977Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T10:17:41.92Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-107161 
│                       │      ├ PkgID           : libsasl2-modules-db@2.1.28+dfsg1-11ubuntu2 
│                       │      ├ PkgName         : libsasl2-modules-db 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsasl2-modules-db@2.1.28%2Bdfsg1-11u
│                       │      │                  │       buntu2?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3f7cc535bb4dc389 
│                       │      ├ InstalledVersion: 2.1.28+dfsg1-11ubuntu2 
│                       │      ├ FixedVersion    : 2.1.28+dfsg1-11ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107161 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:01a542a3599f2deaf7ea863b581da67f7805ac72fa12fc0279b2f
│                       │      │                   3348961be50 
│                       │      ├ Title           : cyrus-sasl: Heap buffer overflow in cyrus-sasl
│                       │      │                   add_to_challenge() allows malicious server to crash or
│                       │      │                   compromise DIGEST-MD5 clients 
│                       │      ├ Description     : A heap-based buffer overflow flaw was found in Cyrus SASL.
│                       │      │                   The add_to_challenge() function in the DIGEST-MD5 plugin
│                       │      │                   computes the size of the buffer needed for a
│                       │      │                   challenge/response field before DIGEST-MD5 quoting is
│                       │      │                   applied, but does not recompute that size when quoting
│                       │      │                   (escaping special characters) makes the value longer. The
│                       │      │                   under-sized buffer is then passed to strcat(), causing a
│                       │      │                   heap-based out-of-bounds write whose size depends on
│                       │      │                   attacker-controlled input. A malicious or on-path DIGEST-MD5
│                       │      │                    (or HTTP Digest) server can trigger this flaw in a
│                       │      │                   connecting client by supplying a crafted challenge field,
│                       │      │                   such as realm or nonce, most likely resulting in a crash of
│                       │      │                   the client application. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-122
│                       │      ├ VendorSeverity   ╭ amazon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/10/09/20     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107161       
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2460420          
│                       │      │                  https://github.com/cyrusimap/cyrus-sasl/pull/892             
│                       │      │                  https://lists.debian.org/debian-lts-announce/2026/10/msg00064
│                       │      │                  .html                                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107161             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9275-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107161             
│                       │      ├ PublishedDate   : 2026-10-07T20:17:10.977Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T10:17:41.92Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libsystemd-shared@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd-shared 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd-shared@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 963c1d954206098c 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:fb0eb0868866a087dae032fcde4ac726fa8a7df54ce4c0abbf06c
│                       │      │                   6a16f1d1bb9 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libsystemd-shared@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd-shared 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd-shared@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 963c1d954206098c 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:eac2c28b517987e75e933048281124dd4a5be37d38154c77d64a0
│                       │      │                   e1ddf7d822f 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libsystemd0@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd0@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fbf1174ac83f9388 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d47963fd9be1b21107acf20461a0be04389af56d021d5e7d7ed26
│                       │      │                   8cec7e25476 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libsystemd0@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd0@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fbf1174ac83f9388 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e2d03b5cdf3318dfa2d7c0cfd79b5402a0d42ef2939a38015b306
│                       │      │                   5f62b49e7ad 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libudev1@261.3-0ubuntu3 
│                       │      ├ PkgName         : libudev1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libudev1@261.3-0ubuntu3?arch=amd64&dis
│                       │      │                  │       tro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3fbb1bb122f96fdd 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:08208a1f5406992ecff7d755697c7205b62ecad7cdab0c673a62a
│                       │      │                   ac8daeed61f 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libudev1@261.3-0ubuntu3 
│                       │      ├ PkgName         : libudev1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libudev1@261.3-0ubuntu3?arch=amd64&dis
│                       │      │                  │       tro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3fbb1bb122f96fdd 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:6f5e29ade0e4d21ea5ee231d0cb2bc0fa888a234a30543f5499ac
│                       │      │                   04bd72f9625 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2024-56433 
│                       │      ├ PkgID           : login.defs@1:4.19.3-2ubuntu2 
│                       │      ├ PkgName         : login.defs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/login.defs@4.19.3-2ubuntu2?arch=all&di
│                       │      │                  │       stro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : a9f7b5ed6b29e142 
│                       │      ├ InstalledVersion: 1:4.19.3-2ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2024-56433 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:306b586937970edf17c617f154076dd9d5ec3c56b311dbf71a8d8
│                       │      │                   b4c1a525d69 
│                       │      ├ Title           : shadow-utils: Default subordinate ID configuration in
│                       │      │                   /etc/login.defs could lead to compromise 
│                       │      ├ Description     : shadow-utils (aka shadow) 4.4 through 4.17.0 establishes a
│                       │      │                   default /etc/subuid behavior (e.g., uid 100000 through
│                       │      │                   165535 for the first user account) that can realistically
│                       │      │                   conflict with the uids of users defined on locally
│                       │      │                   administered networks, potentially leading to account
│                       │      │                   takeover, e.g., by leveraging newuidmap for access to an NFS
│                       │      │                    home directory (or same-host resources in the case of
│                       │      │                   remote logins by these local network users). NOTE: it may
│                       │      │                   also be argued that system administrators should not have
│                       │      │                   assigned uids, within local networks, that are within the
│                       │      │                   range that can occur in /etc/subuid. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                   
│                       │      │                  ────────
│                       │      │                  CWE-1188
│                       │      ├ VendorSeverity   ╭ alma       : 1 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ oracle-oval: 1 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 1 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.6 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2025:20145             
│                       │      │                  https://access.redhat.com/errata/RHSA-2025:20559             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2024-56433        
│                       │      │                  https://bugzilla.redhat.com/2334165                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2334165          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-398330.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-56433
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2025-20559.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2025:20145                
│                       │      │                                                                               
│                       │      │                  https://github.com/shadow-maint/shadow/blob/e2512d5741d4a44bd
│                       │      │                  d81a8c2d0029b6222728cf0/etc/login.defs#L238-L241             
│                       │      │                  https://github.com/shadow-maint/shadow/issues/1157           
│                       │      │                                                                               
│                       │      │                  https://github.com/shadow-maint/shadow/releases/tag/4.4      
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2024-56433.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2025-20559-0.html       
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2024-56433              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2024-56433              
│                       │      ├ PublishedDate   : 2024-12-26T09:15:07.267Z 
│                       │      ╰ LastModifiedDate: 2026-10-15T01:19:16.297Z 
│                       ├ [35] ╭ VulnerabilityID : CVE-2024-56433 
│                       │      ├ PkgID           : passwd@1:4.19.3-2ubuntu2 
│                       │      ├ PkgName         : passwd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/passwd@4.19.3-2ubuntu2?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 802143e5855796f2 
│                       │      ├ InstalledVersion: 1:4.19.3-2ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2024-56433 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f0f1556df7f482f9614d2c7a0c3ad290e65857d6e3ff51e97df31
│                       │      │                   1ab6f865a8b 
│                       │      ├ Title           : shadow-utils: Default subordinate ID configuration in
│                       │      │                   /etc/login.defs could lead to compromise 
│                       │      ├ Description     : shadow-utils (aka shadow) 4.4 through 4.17.0 establishes a
│                       │      │                   default /etc/subuid behavior (e.g., uid 100000 through
│                       │      │                   165535 for the first user account) that can realistically
│                       │      │                   conflict with the uids of users defined on locally
│                       │      │                   administered networks, potentially leading to account
│                       │      │                   takeover, e.g., by leveraging newuidmap for access to an NFS
│                       │      │                    home directory (or same-host resources in the case of
│                       │      │                   remote logins by these local network users). NOTE: it may
│                       │      │                   also be argued that system administrators should not have
│                       │      │                   assigned uids, within local networks, that are within the
│                       │      │                   range that can occur in /etc/subuid. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                   
│                       │      │                  ────────
│                       │      │                  CWE-1188
│                       │      ├ VendorSeverity   ╭ alma       : 1 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ oracle-oval: 1 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 1 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.6 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2025:20145             
│                       │      │                  https://access.redhat.com/errata/RHSA-2025:20559             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2024-56433        
│                       │      │                  https://bugzilla.redhat.com/2334165                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2334165          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-398330.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-56433
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2025-20559.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2025:20145                
│                       │      │                                                                               
│                       │      │                  https://github.com/shadow-maint/shadow/blob/e2512d5741d4a44bd
│                       │      │                  d81a8c2d0029b6222728cf0/etc/login.defs#L238-L241             
│                       │      │                  https://github.com/shadow-maint/shadow/issues/1157           
│                       │      │                                                                               
│                       │      │                  https://github.com/shadow-maint/shadow/releases/tag/4.4      
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2024-56433.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2025-20559-0.html       
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2024-56433              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2024-56433              
│                       │      ├ PublishedDate   : 2024-12-26T09:15:07.267Z 
│                       │      ╰ LastModifiedDate: 2026-10-15T01:19:16.297Z 
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-15534 
│                       │      ├ PkgID           : perl-base@5.42.3-1 
│                       │      ├ PkgName         : perl-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/perl-base@5.42.3-1?arch=amd64&distro=u
│                       │      │                  │       buntu-26.10 
│                       │      │                  ╰ UID : e02bfb35112635c0 
│                       │      ├ InstalledVersion: 5.42.3-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-15534 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:36f7eb0e763c22dc89600d3e7970cc14100512208c4d6f3a2b481
│                       │      │                   b18da54cc45 
│                       │      ├ Title           : perl: Perl: Arbitrary code execution via out-of-bounds
│                       │      │                   memory access in regular expression engine. 
│                       │      ├ Description     : Perl versions through 5.45.1 have out-of-bounds heap reads
│                       │      │                   and writes during regular expression matching via an
│                       │      │                   undersized superlinear cache in S_regmatch.
│                       │      │                   
│                       │      │                   The regex engine's superlinear cache holds one bit per
│                       │      │                   subject position for each participating WHILEM node, so the
│                       │      │                   bit count is the subject length plus one times the number of
│                       │      │                    nodes. Nothing checks that product for positive overflow of
│                       │      │                    the signed 32-bit count: a 286331153 byte subject matched
│                       │      │                   against a pattern with 15 participating nodes stores the
│                       │      │                   count as 14, leaving a two byte cache. The cache is then
│                       │      │                   indexed from the real match position and node number, so
│                       │      │                   reads go past the end of the allocation, and on failure
│                       │      │                   CACHEsayNO sets a bit past it.
│                       │      │                   A caller that matches an attacker controlled subject of this
│                       │      │                    size against a pattern of this shape can crash the process
│                       │      │                   or corrupt heap memory. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-125
│                       │      │                  CWE-190
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/08/09/12     
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/08/09/13     
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-15534        
│                       │      │                  https://github.com/Perl/perl5/commit/54cf3d44cbbedd17d774e9a3
│                       │      │                  7921963e8fd5d0cb.patch                                       
│                       │      │                  https://github.com/Perl/perl5/commit/568e6fd238867bb9e99fa3f4
│                       │      │                  7cba3169009239e0.patch                                       
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-15534              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8736-1               
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-8736-2               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-15534              
│                       │      ├ PublishedDate   : 2026-08-09T18:16:42.8Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:10:00.16Z 
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-82560 
│                       │      ├ PkgID           : perl-base@5.42.3-1 
│                       │      ├ PkgName         : perl-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/perl-base@5.42.3-1?arch=amd64&distro=u
│                       │      │                  │       buntu-26.10 
│                       │      │                  ╰ UID : e02bfb35112635c0 
│                       │      ├ InstalledVersion: 5.42.3-1 
│                       │      ├ FixedVersion    : 5.42.3-1ubuntu0.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-82560 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:cb36cac2dac8a59fa76fe33768ae0182b2b04400ac069fd443cf9
│                       │      │                   5e05f169d6a 
│                       │      ├ Title           : Pod::Text versions before 6.1.1 for Perl allow CPU and
│                       │      │                   memory exhausti ... 
│                       │      ├ Description     : Pod::Text versions before 6.1.1 for Perl allow CPU and
│                       │      │                   memory exhaustion formatting a POD document whose =over
│                       │      │                   nesting drives the margin to the output width.
│                       │      │                   
│                       │      │                   Each =over adds its indent to the margin, which wrap()
│                       │      │                   subtracts from the output width to get the space available
│                       │      │                   for text. When that space reaches zero, the line-splitting
│                       │      │                   substitution matches the empty string, and the loop consumes
│                       │      │                    no input while appending the margin padding on every pass.
│                       │      │                   Formatting an attacker-supplied POD document never returns,
│                       │      │                   and the output grows until memory is exhausted. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-835
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/19/6      
│                       │      │                  https://github.com/rra/podlators/commit/70510174f69eb54aa6d61
│                       │      │                  7bde4e1402cd9b7c61f.patch                                    
│                       │      │                  https://lists.security.metacpan.org/cve-announce/msg/43682367
│                       │      │                  /                                                            
│                       │      │                  https://metacpan.org/release/RRA/podlators-v6.1.0/source/lib/
│                       │      │                  Pod/Text.pm#L245-261                                         
│                       │      │                  https://metacpan.org/release/RRA/podlators-v6.1.1/changes    
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-82560              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9006-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-82560              
│                       │      ├ PublishedDate   : 2026-09-19T16:16:32.14Z 
│                       │      ╰ LastModifiedDate: 2026-09-22T19:07:00.983Z 
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd@261.3-0ubuntu3?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : a89cf99ad37d0661 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:209b2e5f6ab52453e228426bb648d79b19c0e121563cfde6082e8
│                       │      │                   9ba4d2da439 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [39] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd@261.3-0ubuntu3?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : a89cf99ad37d0661 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0347bac4094a7727e1ea9dd5dc09be758fe9c5cc626a9d5dc8ad9
│                       │      │                   956a40d9859 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [40] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-cryptsetup@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-cryptsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-cryptsetup@261.3-0ubuntu3?arch
│                       │      │                  │       =amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3cdac39006442f7b 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5e2ee074ae77746bd82ba96a64e538355523f668e7f991cd7262d
│                       │      │                   28d4cebae68 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [41] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-cryptsetup@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-cryptsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-cryptsetup@261.3-0ubuntu3?arch
│                       │      │                  │       =amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3cdac39006442f7b 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0e666f296bd9371a869cd0bff01e5cc715654e3f3faab67a95abd
│                       │      │                   224159e673f 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [42] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-resolved@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-resolved 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-resolved@261.3-0ubuntu3?arch=a
│                       │      │                  │       md64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 4eb01799c57e1ffe 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1ea1a76e6ba8895169496e72cde9e5142492cd16f6ee17f5d0cc4
│                       │      │                   839575b9b9b 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [43] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-resolved@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-resolved 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-resolved@261.3-0ubuntu3?arch=a
│                       │      │                  │       md64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 4eb01799c57e1ffe 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1b98a37270ad952eb3baef0dd929707cd2b9cec929f607ca65ca8
│                       │      │                   d17f65ecf7f 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [44] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-sysv@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-sysv 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-sysv@261.3-0ubuntu3?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fc38e9e705f3b713 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f80b9558a2a38211ab6d856bee4c3c2b2183395915211652f356b
│                       │      │                   3d273aa9476 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [45] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-sysv@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-sysv 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-sysv@261.3-0ubuntu3?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fc38e9e705f3b713 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5d5e4053e6fcc4f9732a0f3d7e35eb68c02f87762e376d2182e95
│                       │      │                   460aee995c0 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [46] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-timesyncd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-timesyncd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-timesyncd@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 1ebd76a38ab977f0 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9440ca1536de9f2397e964ee74993cbd322ab5677b383990e7d00
│                       │      │                   54aeaecae05 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [47] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-timesyncd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-timesyncd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-timesyncd@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 1ebd76a38ab977f0 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:b7f5ae7a2ab9edf28027d5a20e561533747cae882ab404b060570
│                       │      │                   636cd5c9736 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [48] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-tpm@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-tpm 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-tpm@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 554b8a312651e2d 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:26f4c43743184f2718fd138e57b9e4f7cd9f21c9860d562fe2057
│                       │      │                   92f5b3e0c10 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-359
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2507051                           
│                       │      │                  https://bugzilla.redhat.com/2507085                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507795                           
│                       │      │                  https://bugzilla.redhat.com/2513211                           
│                       │      │                  https://bugzilla.redhat.com/2516250                           
│                       │      │                  https://bugzilla.redhat.com/2516417                           
│                       │      │                  https://bugzilla.redhat.com/2516430                           
│                       │      │                  https://bugzilla.redhat.com/2516437                           
│                       │      │                  https://bugzilla.redhat.com/2516869                           
│                       │      │                  https://bugzilla.redhat.com/2516878                           
│                       │      │                  https://bugzilla.redhat.com/2516915                           
│                       │      │                  https://bugzilla.redhat.com/2521501                           
│                       │      │                  https://bugzilla.redhat.com/2532164                           
│                       │      │                  https://bugzilla.redhat.com/2532446                           
│                       │      │                  https://bugzilla.redhat.com/2532454                           
│                       │      │                  https://bugzilla.redhat.com/2532459                           
│                       │      │                  https://bugzilla.redhat.com/2536267                           
│                       │      │                  https://bugzilla.redhat.com/2536280                           
│                       │      │                  https://bugzilla.redhat.com/2536295                           
│                       │      │                  https://bugzilla.redhat.com/2536521                           
│                       │      │                  https://bugzilla.redhat.com/2540179                           
│                       │      │                  https://bugzilla.redhat.com/2540228                           
│                       │      │                  https://bugzilla.redhat.com/2540337                           
│                       │      │                  https://bugzilla.redhat.com/2540363                           
│                       │      │                  https://bugzilla.redhat.com/2540411                           
│                       │      │                  https://bugzilla.redhat.com/2540491                           
│                       │      │                  https://bugzilla.redhat.com/2540541                           
│                       │      │                  https://bugzilla.redhat.com/2541010                           
│                       │      │                  https://bugzilla.redhat.com/2546355                           
│                       │      │                  https://bugzilla.redhat.com/2546490                           
│                       │      │                  https://bugzilla.redhat.com/2555002                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2559696                           
│                       │      │                  https://bugzilla.redhat.com/2562676                           
│                       │      │                  https://bugzilla.redhat.com/2565278                           
│                       │      │                  https://bugzilla.redhat.com/2570103                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507051           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507085           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513211           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516250           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516417           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516430           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516437           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516869           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516915           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521501           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532164           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532446           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532454           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532459           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536267           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536280           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536295           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536521           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540179           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540228           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540363           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540411           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540491           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2540541           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541010           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546490           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2555002           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2559696           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562676           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565278           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2570103           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64313 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64458 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68148 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72053 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72084 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72220 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72242 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72499 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72500 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74316 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-74637 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89700 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89708 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89713 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90102 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90255 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90347 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-92495 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93221 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93224 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93250 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93283 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93800 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93813 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97415 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97528 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98232 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98281 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98549 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99064 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99167 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99227 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99288 
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-102168.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:102168                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-102168.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [49] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-tpm@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-tpm 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-tpm@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 554b8a312651e2d 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:00989103b08d86534d656df491b0383f832af2254c0f84bf817d8
│                       │      │                   837995f2852 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-669
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References                                                               
│                       │      │                  ────────────────────────────────────────────────────────
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-40228   
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-40228         
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-40228         
│                       │      │                  https://www.openwall.com/lists/oss-security/2026/04/08/1
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [50] ╭ VulnerabilityID : CVE-2026-18477 
│                       │      ├ PkgID           : tar@1.35+dfsg-5ubuntu1 
│                       │      ├ PkgName         : tar 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/tar@1.35%2Bdfsg-5ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 44fb156c8aa724a2 
│                       │      ├ InstalledVersion: 1.35+dfsg-5ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                       │      │                  │         136d50e2b4b2028b0518 
│                       │      │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                       │      │                            f14e7864d946fd2cfc14 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-18477 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1d18831a9284a63f7a3abac5f90e4a866d2476a1438807152e0a8
│                       │      │                   7e05c561389 
│                       │      ├ Title           : tar: tar: TOCTOU in incremental dumpdir 'X' rename handling
│                       │      │                   allows restore path escape 
│                       │      ├ Description     : A TOCTOU (Time-of-Check Time-of-Use) vulnerability in GNU
│                       │      │                   tar's incremental dumpdir 'X' rename handling allows a local
│                       │      │                    attacker with write access to a directory being backed up
│                       │      │                   to influence the restore process if the attacker has access
│                       │      │                   to the system where the restore is being performed. During
│                       │      │                   restoration, files or directories may be created, renamed or
│                       │      │                    overwritten outside the intended extraction directory. This
│                       │      │                    could lead to unauthorized file modification or, in some
│                       │      │                   cases, privilege escalation. Exploitation does not require
│                       │      │                   the attacker to modify or craft the archive, and standard
│                       │      │                   backup and restore workflows—including extracting into a
│                       │      │                   newly created directory without using the -P option do not
│                       │      │                   mitigate the issue. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 4.4 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:U/C:N/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4.4 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:49361             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:61581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:61586             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:61783             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:66018             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:70390             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-18477        
│                       │      │                  https://bugzilla.redhat.com/2379592                          
│                       │      │                  https://bugzilla.redhat.com/2455360                          
│                       │      │                  https://bugzilla.redhat.com/2509735                          
│                       │      │                  https://bugzilla.redhat.com/2509843                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2455360          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2509735          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2509843          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-18477
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-18508
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5704 
│                       │      │                  https://errata.almalinux.org/8/ALSA-2026-70390.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:61586                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-18477.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-70390.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-18477              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-18477              
│                       │      ├ PublishedDate   : 2026-08-03T17:16:33.897Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T20:17:52.39Z 
│                       ╰ [51] ╭ VulnerabilityID : CVE-2026-18508 
│                              ├ PkgID           : tar@1.35+dfsg-5ubuntu1 
│                              ├ PkgName         : tar 
│                              ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/tar@1.35%2Bdfsg-5ubuntu1?arch=amd64&di
│                              │                  │       stro=ubuntu-26.10 
│                              │                  ╰ UID : 44fb156c8aa724a2 
│                              ├ InstalledVersion: 1.35+dfsg-5ubuntu1 
│                              ├ Status          : affected 
│                              ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d
│                              │                  │         136d50e2b4b2028b0518 
│                              │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2
│                              │                            f14e7864d946fd2cfc14 
│                              ├ SeveritySource  : ubuntu 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-18508 
│                              ├ DataSource       ╭ ID  : ubuntu 
│                              │                  ├ Name: Ubuntu CVE Tracker 
│                              │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                              ├ Fingerprint     : sha256:1706297a5f12b0c87d66e9c6822dc28ee078d144de93051b629fa
│                              │                   8ff125c5552 
│                              ├ Title           : tar: tar: --one-top-level hardlink targets not confined to
│                              │                   top-level directory enabling arbitrary file overwrite 
│                              ├ Description     : A flaw was found in GNU tar. When extracting an archive with
│                              │                    the --one-top-level option, hardlink targets are not
│                              │                   confined to the designated top-level directory and may
│                              │                   resolve relative to the extraction working directory. A
│                              │                   crafted archive can create hardlinks that escape the
│                              │                   intended boundary and, when combined with a preexisting
│                              │                   symbolic link under the working directory, may allow writing
│                              │                    outside that boundary during a single extraction. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                 
│                              │                  ──────
│                              │                  CWE-59
│                              ├ VendorSeverity   ╭ alma       : 2 
│                              │                  ├ julia      : 2 
│                              │                  ├ oracle-oval: 2 
│                              │                  ├ redhat     : 2 
│                              │                  ├ rocky      : 2 
│                              │                  ╰ ubuntu     : 2 
│                              ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                              │                  │        │           /A:N 
│                              │                  │        ╰ V3Score : 4.4 
│                              │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 4.4 
│                              ├ References                                                                    
│                              │                  ─────────────────────────────────────────────────────────────
│                              │                  https://access.redhat.com/errata/RHSA-2026:50807             
│                              │                  https://access.redhat.com/errata/RHSA-2026:61581             
│                              │                  https://access.redhat.com/errata/RHSA-2026:61586             
│                              │                  https://access.redhat.com/errata/RHSA-2026:61783             
│                              │                  https://access.redhat.com/errata/RHSA-2026:66018             
│                              │                  https://access.redhat.com/errata/RHSA-2026:70390             
│                              │                  https://access.redhat.com/security/cve/CVE-2026-18508        
│                              │                  https://bugzilla.redhat.com/2379592                          
│                              │                  https://bugzilla.redhat.com/2455360                          
│                              │                  https://bugzilla.redhat.com/2509735                          
│                              │                  https://bugzilla.redhat.com/2509843                          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2455360          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2509735          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2509843          
│                              │                  https://creativecommons.org/licenses/by/4.0/                 
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-18477
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-18508
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5704 
│                              │                  https://errata.almalinux.org/8/ALSA-2026-70390.html          
│                              │                  https://errata.rockylinux.org/RLSA-2026:61586                
│                              │                  https://linux.oracle.com/cve/CVE-2026-18508.html             
│                              │                  https://linux.oracle.com/errata/ELSA-2026-70390.html         
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-18508              
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-18508              
│                              ├ PublishedDate   : 2026-08-03T16:16:28.387Z 
│                              ╰ LastModifiedDate: 2026-11-05T20:17:52.95Z 
├ [1] ╭ Target  : Java 
│     ├ Class   : lang-pkgs 
│     ├ Type    : jar 
│     ╰ Packages 
╰ [2] ╭ Target         : usr/bin/pebble 
      ├ Class          : lang-pkgs 
      ├ Type           : gobinary 
      ├ Packages        
      ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : CVE-2026-97054 
                              ├ VendorIDs                    
                              │                  ────────────
                              │                  GO-2026-6859
                              ├ PkgID           : stdlib@v1.27.3 
                              ├ PkgName         : stdlib 
                              ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                              │                  ╰ UID : e374b4c8f0056732 
                              ├ InstalledVersion: v1.27.3 
                              ├ FixedVersion    : 1.26.11, 1.27.4 
                              ├ Status          : fixed 
                              ├ Layer            ╭ Digest: sha256:13c433772ca27ee74bfa89a5a96dc947db3e9e68337d1
                              │                  │         36d50e2b4b2028b0518 
                              │                  ╰ DiffID: sha256:af97ab1e7061c1ab6023b3373eeb41f991a54c9a49b2f
                              │                            14e7864d946fd2cfc14 
                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97054 
                              ├ DataSource       ╭ ID  : govulndb 
                              │                  ├ Name: The Go Vulnerability Database 
                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
                              ├ Fingerprint     : sha256:76d9faf39d21a8adb1aa8f95c0d243d0cc1dec0f81f8a76c5c4a90
                              │                   889cd678bd 
                              ├ Title           : net/http: golang: net/http: Denial of Service via race
                              │                   condition when handling oversized HTTP/1 requests 
                              ├ Description     : For HTTP/1 servers, when MaxBytesReader's limit is exceeded,
                              │                   "Connection: close" header is automatically set without
                              │                   synchronization, which might race with another header being
                              │                   set explicitly in the server handler. As a result, an HTTP/1
                              │                   server that utilizes MaxBytesReader or MaxBytesHandler can
                              │                   crash due to runtime panic if its handler reads the request
                              │                   body concurrently with writing the response header. 
                              ├ Severity        : MEDIUM 
                              ├ CweIDs                  
                              │                  ───────
                              │                  CWE-362
                              │                  CWE-820
                              ├ VendorSeverity   ╭ alma       : 2 
                              │                  ├ amazon     : 2 
                              │                  ├ bitnami    : 2 
                              │                  ├ oracle-oval: 2 
                              │                  ├ photon     : 2 
                              │                  ├ redhat     : 2 
                              │                  ╰ rocky      : 2 
                              ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
                              │                  │         │           /A:H 
                              │                  │         ╰ V3Score : 5.9 
                              │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
                              │                            │           /A:H 
                              │                            ╰ V3Score : 5.9 
                              ├ References                                                                    
                              │                  ─────────────────────────────────────────────────────────────
                              │                  https://access.redhat.com/errata/RHSA-2026:102587            
                              │                  https://access.redhat.com/errata/RHSA-2026:102592            
                              │                  https://access.redhat.com/security/cve/CVE-2026-97054        
                              │                  https://bugzilla.redhat.com/2571442                          
                              │                  https://bugzilla.redhat.com/2571443                          
                              │                  https://bugzilla.redhat.com/2571444                          
                              │                  https://bugzilla.redhat.com/2571445                          
                              │                  https://bugzilla.redhat.com/2571446                          
                              │                  https://bugzilla.redhat.com/2571447                          
                              │                  https://bugzilla.redhat.com/2571448                          
                              │                  https://bugzilla.redhat.com/2571449                          
                              │                  https://bugzilla.redhat.com/2571450                          
                              │                  https://bugzilla.redhat.com/2571451                          
                              │                  https://bugzilla.redhat.com/2571452                          
                              │                  https://bugzilla.redhat.com/2571453                          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571442          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571443          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571444          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571445          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571446          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571447          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571448          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571449          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571450          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571451          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571452          
                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571453          
                              │                  https://creativecommons.org/licenses/by/4.0/                 
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97033
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97034
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97035
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97036
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97037
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97038
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97039
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97040
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97041
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97042
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97043
                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97054
                              │                  https://errata.almalinux.org/8/ALSA-2026-102592.html         
                              │                  https://errata.rockylinux.org/RLSA-2026:102587               
                              │                  https://go.dev/cl/862185                                     
                              │                  https://go.dev/issue/82563                                   
                              │                  https://groups.google.com/g/golang-announce/c/iY8TY0wWgbM    
                              │                  https://linux.oracle.com/cve/CVE-2026-97054.html             
                              │                  https://linux.oracle.com/errata/ELSA-2026-102592.html        
                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97054              
                              │                  https://pkg.go.dev/vuln/GO-2026-6859                         
                              │                  https://www.cve.org/CVERecord?id=CVE-2026-97054              
                              ├ PublishedDate   : 2026-11-11T05:19:58.943Z 
                              ╰ LastModifiedDate: 2026-11-16T16:17:56.29Z 
```
