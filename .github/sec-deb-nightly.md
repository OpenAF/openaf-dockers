```yaml
╭ [0] ╭ Target         : openaf/oaf:deb-nightly (ubuntu 26.10) 
│     ├ Class          : os-pkgs 
│     ├ Type           : ubuntu 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : bsdutils@1:2.42.2-1ubuntu2 
│                       │      ├ PkgName         : bsdutils 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/bsdutils@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 3fe3d376e1792123 
│                       │      ├ InstalledVersion: 1:2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8dcd20a2e09ee1ef21afa544f668a2a167b9e99f07ca44bdcf330
│                       │      │                   1dfc59a61bb 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : bsdutils@1:2.42.2-1ubuntu2 
│                       │      ├ PkgName         : bsdutils 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/bsdutils@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 3fe3d376e1792123 
│                       │      ├ InstalledVersion: 1:2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:24617b22925c5c17382df995b77e897ca5afe4e959af8cdcba2d1
│                       │      │                   e3bc4cf6389 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : bsdutils@1:2.42.2-1ubuntu2 
│                       │      ├ PkgName         : bsdutils 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/bsdutils@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 3fe3d376e1792123 
│                       │      ├ InstalledVersion: 1:2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:74dc4714933197fa9d0168d45ac2d882942f8c3ff20fdec5bb096
│                       │      │                   69e213a65e4 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-78410 
│                       │      ├ PkgID           : bsdutils@1:2.42.2-1ubuntu2 
│                       │      ├ PkgName         : bsdutils 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/bsdutils@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 3fe3d376e1792123 
│                       │      ├ InstalledVersion: 1:2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:82ab7a1d2d53f2eb6ca0abf949db739d4a923c2e5972d5f5763bc
│                       │      │                   18bbc5c58bc 
│                       │      ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                       │      │                   the source, allowing X-mount.owner/group/mode redirection 
│                       │      ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                       │      │                   the source path from fstab but do not pin that source before
│                       │      │                    the privileged mount. A local unprivileged user who can
│                       │      │                   replace the authorized source or a writable ancestor can
│                       │      │                   redirect SUID mount(8) to bind another host directory. If
│                       │      │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                       │      │                   X-mount.mode, root then changes ownership or mode on that
│                       │      │                   redirected inode. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-rh77-686x-2f2m                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-102473 
│                       │      ├ PkgID           : dash@0.5.12-12ubuntu3 
│                       │      ├ PkgName         : dash 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dash@0.5.12-12ubuntu3?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : db5312db4f972f4f 
│                       │      ├ InstalledVersion: 0.5.12-12ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102473 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:cedf24e083a18f4f8b3d83d8a0d2c0f226c685291b1d1e2f8b533
│                       │      │                   a520d148244 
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
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-102474 
│                       │      ├ PkgID           : dash@0.5.12-12ubuntu3 
│                       │      ├ PkgName         : dash 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dash@0.5.12-12ubuntu3?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : db5312db4f972f4f 
│                       │      ├ InstalledVersion: 0.5.12-12ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102474 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9846880a647fcf875cb1101dc1863cbe9d845a70f2d86b22cef92
│                       │      │                   0a1044c30bd 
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
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-19617 
│                       │      ├ PkgID           : dmsetup@2:1.02.205-2ubuntu4 
│                       │      ├ PkgName         : dmsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dmsetup@1.02.205-2ubuntu4?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 90c63644a1e4fb40 
│                       │      ├ InstalledVersion: 2:1.02.205-2ubuntu4 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-19617 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1d97a34ff8941182b7227b92b40b06522232f1783a93556801a5c
│                       │      │                   edfa3e5b4d8 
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
│                       │      ╰ LastModifiedDate: 2026-12-10T07:18:08.293Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-102010 
│                       │      ├ PkgID           : gcc-16-base@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : gcc-16-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gcc-16-base@16.2.0-3ubuntu1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 314f94fc9b2c39a8 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102010 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3c7ab676d9c7a087aa99d42c88c75e72b93a67afacf3296ed6893
│                       │      │                   f5843f64c61 
│                       │      ├ Title           : gcc-toolset-15-gcc: gcc: gcc-toolset-16: gcc: Denial of
│                       │      │                   Service via use-after-free in binary heap erase_if 
│                       │      ├ Description     : A flaw was found in GCC. When an application calls the
│                       │      │                   erase_if function on a binary heap priority queue in
│                       │      │                   libstdc++, the library reallocates storage but fails to
│                       │      │                   update its internal entry pointer. An attacker capable of
│                       │      │                   triggering this operation can exploit this use-after-free
│                       │      │                   condition, leading to a Denial of Service (DoS) via an
│                       │      │                   application crash or potential memory corruption. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-825
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102895            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111139            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111140            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111173            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111227            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111229            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:73642             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:74569             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:89830             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:89891             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:90915             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98474             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98475             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98483             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98576             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98577             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98580             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99041             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99089             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-102010       
│                       │      │                  https://bugzilla.redhat.com/2478395                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478395          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2537811          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10201
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-95619
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98483.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98475                
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-102010.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-98580.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-102010             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-102010             
│                       │      ├ PublishedDate   : 2026-09-28T19:16:48.83Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:56.39Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-114690 
│                       │      ├ PkgID           : gcc-16-base@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : gcc-16-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gcc-16-base@16.2.0-3ubuntu1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 314f94fc9b2c39a8 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114690 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:4a4a8f3abe9317e936f2b1b69a3b36dbde0bcb6272254a4af278f
│                       │      │                   b35e3c79c9c 
│                       │      ├ Title           : gcc: Confirmed out-of-bounds read/write in libstdc++
│                       │      │                   parallel `std 
│                       │      ├ Description     : A flaw was found in GCC. An out-of-bounds memory access
│                       │      │                   vulnerability exists in the libstdc++ parallel search
│                       │      │                   implementation due to an undersized internal buffer. A local
│                       │      │                    attacker can exploit this flaw by providing crafted search
│                       │      │                   data to an application compiled with parallel mode, causing
│                       │      │                   the process to crash and leading to a Denial of Service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98115              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632              
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-114690        
│                       │      │                  https://bugzilla.redhat.com/2478508                           
│                       │      │                  https://bugzilla.redhat.com/2478652                           
│                       │      │                  https://bugzilla.redhat.com/2562933                           
│                       │      │                  https://bugzilla.redhat.com/2563044                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114690
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114691
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-115456
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html           
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                 
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-114690.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-114690              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-114690              
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.047Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:58.3Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-114691 
│                       │      ├ PkgID           : gcc-16-base@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : gcc-16-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gcc-16-base@16.2.0-3ubuntu1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 314f94fc9b2c39a8 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114691 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:6139bd36db63a750cd2c16db8150021973300d411c720e8dd0365
│                       │      │                   9dabfa04c65 
│                       │      ├ Title           : gcc: Integer wrap in `std 
│                       │      ├ Description     : A flaw was found in the libstdc++ component of GCC. An
│                       │      │                   attacker who can provide an excessively large element count
│                       │      │                   to a boolean vector (std::vector<bool>) constructor can
│                       │      │                   trigger an integer wrap during internal memory calculations.
│                       │      │                    This issue leaves the container in an inconsistent state,
│                       │      │                   leading to out-of-bounds memory access and resulting in an
│                       │      │                   application crash or a Denial of Service (DoS) during
│                       │      │                   subsequent operations. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-190
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98115              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632              
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-114691        
│                       │      │                  https://bugzilla.redhat.com/2478508                           
│                       │      │                  https://bugzilla.redhat.com/2478652                           
│                       │      │                  https://bugzilla.redhat.com/2562933                           
│                       │      │                  https://bugzilla.redhat.com/2563044                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114690
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114691
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-115456
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html           
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                 
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-114691.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-114691              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-114691              
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.257Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:58.69Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-115455 
│                       │      ├ PkgID           : gcc-16-base@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : gcc-16-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gcc-16-base@16.2.0-3ubuntu1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 314f94fc9b2c39a8 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115455 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2669103eb10a54c05440e348ca8bb7d95346cfb303230313c0dac
│                       │      │                   e4600d18ca6 
│                       │      ├ Title           : gcc: Stack overflow in std::bitset on libstdc++ 
│                       │      ├ Description     : A flaw was found in GCC libstdc++. When an application
│                       │      │                   extracts data into a bitset from a wide-character stream,
│                       │      │                   internal stack memory allocation fails to properly account
│                       │      │                   for character size and alignment. An attacker capable of
│                       │      │                   supplying crafted input to an affected application could
│                       │      │                   trigger a stack-based buffer overflow leading denial of
│                       │      │                   service (DoS). 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:94989             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-115455       
│                       │      │                  https://bugzilla.redhat.com/2478508                          
│                       │      │                  https://bugzilla.redhat.com/2478652                          
│                       │      │                  https://bugzilla.redhat.com/2562933                          
│                       │      │                  https://bugzilla.redhat.com/2563044                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562933          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  6                                                            
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98534                
│                       │      │                                                                               
│                       │      │                  https://gcc.gnu.org/cgit/gcc/commit/?id=5d419c69ce2e6b86d7da7
│                       │      │                  5f18736904885674219                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-115455.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-115455             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-115455             
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.463Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:59.09Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-115456 
│                       │      ├ PkgID           : gcc-16-base@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : gcc-16-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gcc-16-base@16.2.0-3ubuntu1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 314f94fc9b2c39a8 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115456 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5780b8e5bc81dade26c1d99828476d7c14c13cec9b2ae9b702d30
│                       │      │                   cef5b85e364 
│                       │      ├ Title           : gcc: Out-of-bounds read in std::from_chars 
│                       │      ├ Description     : A flaw was found in gcc. An attacker could cause a Denial of
│                       │      │                    Service (DoS) by passing a string that is not
│                       │      │                   null-terminated to the std::from_chars() function in the
│                       │      │                   libstdc++ library. This issue triggers an out-of-bounds read
│                       │      │                    beyond the allocated buffer, potentially leading to invalid
│                       │      │                    data parsing or an application crash. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-125
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-115456       
│                       │      │                  https://bugzilla.redhat.com/2478508                          
│                       │      │                  https://bugzilla.redhat.com/2478652                          
│                       │      │                  https://bugzilla.redhat.com/2562933                          
│                       │      │                  https://bugzilla.redhat.com/2563044                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  6                                                            
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-115456.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-115456             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-115456             
│                       │      ├ PublishedDate   : 2026-10-30T09:17:14.413Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T10:17:25.877Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-125709 
│                       │      ├ PkgID           : gcc-16-base@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : gcc-16-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gcc-16-base@16.2.0-3ubuntu1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 314f94fc9b2c39a8 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125709 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d10054fa47d0cb69ed10f355d9db6156c38d3ec685016f74e74e6
│                       │      │                   79e54744465 
│                       │      ├ Title           : libstdc++: overflow leaves streambuf in inconsistent state
│                       │      │                   on I/O error. 
│                       │      ├ Description     : A flaw was found in libstdc++. When a byte-by-byte write
│                       │      │                   operation fails during file stream processing, the library
│                       │      │                   may still append data into the internal memory buffer. An
│                       │      │                   attacker capable of inducing repeated write failures in an
│                       │      │                   affected service can trigger a buffer overflow, potentially
│                       │      │                   resulting in a Denial of Service (DoS) or memory
│                       │      │                   corruption. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.2 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:100125            
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-125709       
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569390          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-125709             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-125709             
│                       │      ├ PublishedDate   : 2026-11-10T12:17:18.407Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T13:19:00.403Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-107708 
│                       │      ├ PkgID           : krb5-locales@1.22.1-3ubuntu2.1 
│                       │      ├ PkgName         : krb5-locales 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/krb5-locales@1.22.1-3ubuntu2.1?arch=al
│                       │      │                  │       l&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 31a6172182eba980 
│                       │      ├ InstalledVersion: 1.22.1-3ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107708 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:07199a1ecb4b7baf6d2123877fe4ca97ec84278f454b46e5285dd
│                       │      │                   0795fae3562 
│                       │      ├ Title           : krb5: krb5: Denial of Service via malformed PAC in S4U2Proxy
│                       │      │                    requests 
│                       │      ├ Description     : MIT krb5 through 1.22.2 contains a NULL pointer dereference
│                       │      │                   vulnerability in the KDC's get_pac_princ_with_realm() that
│                       │      │                   returns success while leaving the client principal NULL on
│                       │      │                   malformed names. A malicious or compromised cross-realm
│                       │      │                   trusted KDC can send an S4U2Proxy request with a PAC
│                       │      │                   carrying a malformed client name to crash krb5kdc and deny
│                       │      │                   authentication. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 4.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99715             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107708       
│                       │      │                  https://bugzilla.redhat.com/2478440                          
│                       │      │                  https://bugzilla.redhat.com/2478445                          
│                       │      │                  https://bugzilla.redhat.com/2478446                          
│                       │      │                  https://bugzilla.redhat.com/2478447                          
│                       │      │                  https://bugzilla.redhat.com/2478448                          
│                       │      │                  https://bugzilla.redhat.com/2478449                          
│                       │      │                  https://bugzilla.redhat.com/2478672                          
│                       │      │                  https://bugzilla.redhat.com/2478684                          
│                       │      │                  https://bugzilla.redhat.com/2478792                          
│                       │      │                  https://bugzilla.redhat.com/2479209                          
│                       │      │                  https://bugzilla.redhat.com/2479231                          
│                       │      │                  https://bugzilla.redhat.com/2479331                          
│                       │      │                  https://bugzilla.redhat.com/2479394                          
│                       │      │                  https://bugzilla.redhat.com/2479403                          
│                       │      │                  https://bugzilla.redhat.com/2548262                          
│                       │      │                  https://bugzilla.redhat.com/2548269                          
│                       │      │                  https://bugzilla.redhat.com/2563453                          
│                       │      │                  https://bugzilla.redhat.com/2563461                          
│                       │      │                  https://bugzilla.redhat.com/2569161                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478440          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478445          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478446          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478447          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478448          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478449          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478672          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478792          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479209          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479231          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479331          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479394          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479403          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548262          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548269          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563453          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563461          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569161          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10736
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10770
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10777
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10788
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11142
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  6                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  7                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  2                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11838
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11907
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71199
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71200
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-99715.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:99715                
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5                                 
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5/blob/krb5-1.22.2-final/src/kdc/k
│                       │      │                  dc_util.c#L639-L676                                          
│                       │      │                  https://github.com/krb5/krb5/commit/a88a18cafa1040a0c4f9c8d08
│                       │      │                  288fc98831ec86d                                              
│                       │      │                  https://github.com/krb5/krb5/commit/f6e2c397ceda6467ebbaab8ed
│                       │      │                  66d4895c9f1d6a7                                              
│                       │      │                  https://github.com/krb5/krb5/pull/1510                       
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-107708.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99715.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9202-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/mit-krb5-through-1.22.2-
│                       │      │                  kdc-null-pointer-dereference-via-s4u2proxy-pac               
│                       │      ├ PublishedDate   : 2026-10-08T21:17:52.223Z 
│                       │      ╰ LastModifiedDate: 2026-10-14T02:16:57.58Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : libblkid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libblkid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libblkid1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : f88d614865757e7f 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f91a3d0b7d6cbd3c2fcf806d5e552c85860ecee8c34141f097cd6
│                       │      │                   c26f9272290 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : libblkid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libblkid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libblkid1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : f88d614865757e7f 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9a138d995dbce10d07414d00d648b19c795509a10428f14d4756a
│                       │      │                   38d053787b5 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : libblkid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libblkid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libblkid1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : f88d614865757e7f 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:57b07560904ff41eb143a88fa8fbb032a173167aad4b92a8af8a0
│                       │      │                   50750c27d1c 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-78410 
│                       │      ├ PkgID           : libblkid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libblkid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libblkid1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : f88d614865757e7f 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3e77432d446dc3fbebc379e80452c3946a7f64ea0081dbd1d2a99
│                       │      │                   078b279b2f6 
│                       │      ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                       │      │                   the source, allowing X-mount.owner/group/mode redirection 
│                       │      ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                       │      │                   the source path from fstab but do not pin that source before
│                       │      │                    the privileged mount. A local unprivileged user who can
│                       │      │                   replace the authorized source or a writable ancestor can
│                       │      │                   redirect SUID mount(8) to bind another host directory. If
│                       │      │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                       │      │                   X-mount.mode, root then changes ownership or mode on that
│                       │      │                   redirected inode. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-rh77-686x-2f2m                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc-bin@2.44-1ubuntu2.2 
│                       │      ├ PkgName         : libc-bin 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-bin@2.44-1ubuntu2.2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : b20a9287a9d48dfe 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2.2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:6faffd68af98b5d399a0445c32fbec944780947ce5c1818673bd0
│                       │      │                   f9e0cabb817 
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
│                       │      ╰ LastModifiedDate: 2026-12-03T22:17:28.08Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc-gconv-modules-extra@2.44-1ubuntu2.2 
│                       │      ├ PkgName         : libc-gconv-modules-extra 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-gconv-modules-extra@2.44-1ubuntu2
│                       │      │                  │       .2?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : dddf0e6ce15cf3d8 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2.2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9c538bf75fc6e1c6a1c70efe27345a8bd9da7c8a4322118c37ac3
│                       │      │                   38f3a1a94ee 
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
│                       │      ╰ LastModifiedDate: 2026-12-03T22:17:28.08Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc6@2.44-1ubuntu2.2 
│                       │      ├ PkgName         : libc6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc6@2.44-1ubuntu2.2?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : ec7b95ec845cccdb 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2.2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d09e356aa732b9ab52408ef0c0595220c635b0998e2bd858978b6
│                       │      │                   6c6b3b0e3e6 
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
│                       │      ╰ LastModifiedDate: 2026-12-03T22:17:28.08Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-19617 
│                       │      ├ PkgID           : libdevmapper1.02.1@2:1.02.205-2ubuntu4 
│                       │      ├ PkgName         : libdevmapper1.02.1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libdevmapper1.02.1@1.02.205-2ubuntu4?a
│                       │      │                  │       rch=amd64&distro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : f3c741e49cdce901 
│                       │      ├ InstalledVersion: 2:1.02.205-2ubuntu4 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-19617 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f0e3836b061f3b6aa67a830d40c6498a715e4710504cbcf500b16
│                       │      │                   68a5ea491fe 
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
│                       │      ╰ LastModifiedDate: 2026-12-10T07:18:08.293Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2025-66382 
│                       │      ├ PkgID           : libexpat1@2.8.3-1ubuntu1 
│                       │      ├ PkgName         : libexpat1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libexpat1@2.8.3-1ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : cb64dfb59d8b8def 
│                       │      ├ InstalledVersion: 2.8.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-66382 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e4a3af7cfe03f8136babbf8e614b787ed385a5d43cbbf9d3e5eaa
│                       │      │                   cdc0dae26bc 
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
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-102633 
│                       │      ├ PkgID           : libexpat1@2.8.3-1ubuntu1 
│                       │      ├ PkgName         : libexpat1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libexpat1@2.8.3-1ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : cb64dfb59d8b8def 
│                       │      ├ InstalledVersion: 2.8.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102633 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0f2efc7619630e2929ada386f2d37ea4ae60216280357c64eb6eb
│                       │      │                   06e2676c243 
│                       │      ├ Title           : expat: expat: Denial of Service via integer overflow in
│                       │      │                   expat_realloc 
│                       │      ├ Description     : libexpat versions 2.7.2 through 2.8.5 contain an integer
│                       │      │                   overflow vulnerability in expat_realloc() function on 32-bit
│                       │      │                    platforms when computing allocation sizes. Attackers
│                       │      │                   supplying malicious XML to applications parsing with
│                       │      │                   vulnerable libexpat can cause heap buffer overflow, memory
│                       │      │                   corruption, or denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-190
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98478             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-102633       
│                       │      │                  https://bugzilla.redhat.com/2517901                          
│                       │      │                  https://bugzilla.redhat.com/2538967                          
│                       │      │                  https://bugzilla.redhat.com/2543288                          
│                       │      │                  https://bugzilla.redhat.com/2547476                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2517901          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2538967          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2543288          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2547476          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10263
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-66046
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-77214
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-93990
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98478.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98478                
│                       │      │                                                                               
│                       │      │                  https://github.com/libexpat/libexpat                         
│                       │      │                                                                               
│                       │      │                  https://github.com/libexpat/libexpat/blob/R_2_8_5/expat/lib/x
│                       │      │                  mlparse.c#L1003                                              
│                       │      │                  https://github.com/libexpat/libexpat/commit/209801d7fbaf07ab7
│                       │      │                  4bae8cb32dd2ab9e5846118                                      
│                       │      │                  https://github.com/libexpat/libexpat/pull/1392               
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-102633.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-98582.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-102633             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9196-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-102633             
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/libexpat-2.7.2-through-2
│                       │      │                  .8.5-integer-overflow-in-expat-realloc                       
│                       │      ├ PublishedDate   : 2026-09-29T17:17:06.98Z 
│                       │      ╰ LastModifiedDate: 2026-11-10T13:18:18.873Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-102010 
│                       │      ├ PkgID           : libgcc-s1@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libgcc-s1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgcc-s1@16.2.0-3ubuntu1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 53eb89382737fe28 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102010 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:4b04b763f4c7f8a714c730910be6659d668fc837929edc19694e0
│                       │      │                   4a3b24b2abd 
│                       │      ├ Title           : gcc-toolset-15-gcc: gcc: gcc-toolset-16: gcc: Denial of
│                       │      │                   Service via use-after-free in binary heap erase_if 
│                       │      ├ Description     : A flaw was found in GCC. When an application calls the
│                       │      │                   erase_if function on a binary heap priority queue in
│                       │      │                   libstdc++, the library reallocates storage but fails to
│                       │      │                   update its internal entry pointer. An attacker capable of
│                       │      │                   triggering this operation can exploit this use-after-free
│                       │      │                   condition, leading to a Denial of Service (DoS) via an
│                       │      │                   application crash or potential memory corruption. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-825
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102895            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111139            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111140            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111173            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111227            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111229            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:73642             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:74569             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:89830             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:89891             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:90915             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98474             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98475             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98483             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98576             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98577             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98580             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99041             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99089             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-102010       
│                       │      │                  https://bugzilla.redhat.com/2478395                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478395          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2537811          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10201
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-95619
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98483.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98475                
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-102010.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-98580.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-102010             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-102010             
│                       │      ├ PublishedDate   : 2026-09-28T19:16:48.83Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:56.39Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-114690 
│                       │      ├ PkgID           : libgcc-s1@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libgcc-s1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgcc-s1@16.2.0-3ubuntu1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 53eb89382737fe28 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114690 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:fc1ad557b57adb355682aeb4d209f0b8cbc7d2bf099f16dd0838b
│                       │      │                   ad175ffca59 
│                       │      ├ Title           : gcc: Confirmed out-of-bounds read/write in libstdc++
│                       │      │                   parallel `std 
│                       │      ├ Description     : A flaw was found in GCC. An out-of-bounds memory access
│                       │      │                   vulnerability exists in the libstdc++ parallel search
│                       │      │                   implementation due to an undersized internal buffer. A local
│                       │      │                    attacker can exploit this flaw by providing crafted search
│                       │      │                   data to an application compiled with parallel mode, causing
│                       │      │                   the process to crash and leading to a Denial of Service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98115              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632              
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-114690        
│                       │      │                  https://bugzilla.redhat.com/2478508                           
│                       │      │                  https://bugzilla.redhat.com/2478652                           
│                       │      │                  https://bugzilla.redhat.com/2562933                           
│                       │      │                  https://bugzilla.redhat.com/2563044                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114690
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114691
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-115456
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html           
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                 
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-114690.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-114690              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-114690              
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.047Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:58.3Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-114691 
│                       │      ├ PkgID           : libgcc-s1@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libgcc-s1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgcc-s1@16.2.0-3ubuntu1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 53eb89382737fe28 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114691 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:4b167bfec45042a1083df7afbe28b15b7c7e8435e9ade45e2c3f7
│                       │      │                   21f68b2f542 
│                       │      ├ Title           : gcc: Integer wrap in `std 
│                       │      ├ Description     : A flaw was found in the libstdc++ component of GCC. An
│                       │      │                   attacker who can provide an excessively large element count
│                       │      │                   to a boolean vector (std::vector<bool>) constructor can
│                       │      │                   trigger an integer wrap during internal memory calculations.
│                       │      │                    This issue leaves the container in an inconsistent state,
│                       │      │                   leading to out-of-bounds memory access and resulting in an
│                       │      │                   application crash or a Denial of Service (DoS) during
│                       │      │                   subsequent operations. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-190
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98115              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632              
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-114691        
│                       │      │                  https://bugzilla.redhat.com/2478508                           
│                       │      │                  https://bugzilla.redhat.com/2478652                           
│                       │      │                  https://bugzilla.redhat.com/2562933                           
│                       │      │                  https://bugzilla.redhat.com/2563044                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114690
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114691
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-115456
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html           
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                 
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-114691.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-114691              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-114691              
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.257Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:58.69Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-115455 
│                       │      ├ PkgID           : libgcc-s1@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libgcc-s1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgcc-s1@16.2.0-3ubuntu1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 53eb89382737fe28 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115455 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2db607d0862425491c64101e777972afc9b5f3d6b822dfa1e38d2
│                       │      │                   d1d2bc6263f 
│                       │      ├ Title           : gcc: Stack overflow in std::bitset on libstdc++ 
│                       │      ├ Description     : A flaw was found in GCC libstdc++. When an application
│                       │      │                   extracts data into a bitset from a wide-character stream,
│                       │      │                   internal stack memory allocation fails to properly account
│                       │      │                   for character size and alignment. An attacker capable of
│                       │      │                   supplying crafted input to an affected application could
│                       │      │                   trigger a stack-based buffer overflow leading denial of
│                       │      │                   service (DoS). 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:94989             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-115455       
│                       │      │                  https://bugzilla.redhat.com/2478508                          
│                       │      │                  https://bugzilla.redhat.com/2478652                          
│                       │      │                  https://bugzilla.redhat.com/2562933                          
│                       │      │                  https://bugzilla.redhat.com/2563044                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562933          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  6                                                            
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98534                
│                       │      │                                                                               
│                       │      │                  https://gcc.gnu.org/cgit/gcc/commit/?id=5d419c69ce2e6b86d7da7
│                       │      │                  5f18736904885674219                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-115455.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-115455             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-115455             
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.463Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:59.09Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-115456 
│                       │      ├ PkgID           : libgcc-s1@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libgcc-s1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgcc-s1@16.2.0-3ubuntu1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 53eb89382737fe28 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115456 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:758df69fd59385f51a81efba37b083f7cd843c8784d3177cf4299
│                       │      │                   5804d6467f7 
│                       │      ├ Title           : gcc: Out-of-bounds read in std::from_chars 
│                       │      ├ Description     : A flaw was found in gcc. An attacker could cause a Denial of
│                       │      │                    Service (DoS) by passing a string that is not
│                       │      │                   null-terminated to the std::from_chars() function in the
│                       │      │                   libstdc++ library. This issue triggers an out-of-bounds read
│                       │      │                    beyond the allocated buffer, potentially leading to invalid
│                       │      │                    data parsing or an application crash. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-125
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-115456       
│                       │      │                  https://bugzilla.redhat.com/2478508                          
│                       │      │                  https://bugzilla.redhat.com/2478652                          
│                       │      │                  https://bugzilla.redhat.com/2562933                          
│                       │      │                  https://bugzilla.redhat.com/2563044                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  6                                                            
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-115456.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-115456             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-115456             
│                       │      ├ PublishedDate   : 2026-10-30T09:17:14.413Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T10:17:25.877Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-125709 
│                       │      ├ PkgID           : libgcc-s1@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libgcc-s1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgcc-s1@16.2.0-3ubuntu1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 53eb89382737fe28 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125709 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:873092bbcee6814f107b29363bc46ceeb71ce0d1c5396b253ee7e
│                       │      │                   0e32c548032 
│                       │      ├ Title           : libstdc++: overflow leaves streambuf in inconsistent state
│                       │      │                   on I/O error. 
│                       │      ├ Description     : A flaw was found in libstdc++. When a byte-by-byte write
│                       │      │                   operation fails during file stream processing, the library
│                       │      │                   may still append data into the internal memory buffer. An
│                       │      │                   attacker capable of inducing repeated write failures in an
│                       │      │                   affected service can trigger a buffer overflow, potentially
│                       │      │                   resulting in a Denial of Service (DoS) or memory
│                       │      │                   corruption. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.2 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:100125            
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-125709       
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569390          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-125709             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-125709             
│                       │      ├ PublishedDate   : 2026-11-10T12:17:18.407Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T13:19:00.403Z 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-107708 
│                       │      ├ PkgID           : libgssapi-krb5-2@1.22.1-3ubuntu2.1 
│                       │      ├ PkgName         : libgssapi-krb5-2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgssapi-krb5-2@1.22.1-3ubuntu2.1?arc
│                       │      │                  │       h=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 625cd91015628550 
│                       │      ├ InstalledVersion: 1.22.1-3ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107708 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5ce4d2d48b0968958f1f6c7e743a9d2bc224d72a198b8d599107b
│                       │      │                   13e73bc694e 
│                       │      ├ Title           : krb5: krb5: Denial of Service via malformed PAC in S4U2Proxy
│                       │      │                    requests 
│                       │      ├ Description     : MIT krb5 through 1.22.2 contains a NULL pointer dereference
│                       │      │                   vulnerability in the KDC's get_pac_princ_with_realm() that
│                       │      │                   returns success while leaving the client principal NULL on
│                       │      │                   malformed names. A malicious or compromised cross-realm
│                       │      │                   trusted KDC can send an S4U2Proxy request with a PAC
│                       │      │                   carrying a malformed client name to crash krb5kdc and deny
│                       │      │                   authentication. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 4.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99715             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107708       
│                       │      │                  https://bugzilla.redhat.com/2478440                          
│                       │      │                  https://bugzilla.redhat.com/2478445                          
│                       │      │                  https://bugzilla.redhat.com/2478446                          
│                       │      │                  https://bugzilla.redhat.com/2478447                          
│                       │      │                  https://bugzilla.redhat.com/2478448                          
│                       │      │                  https://bugzilla.redhat.com/2478449                          
│                       │      │                  https://bugzilla.redhat.com/2478672                          
│                       │      │                  https://bugzilla.redhat.com/2478684                          
│                       │      │                  https://bugzilla.redhat.com/2478792                          
│                       │      │                  https://bugzilla.redhat.com/2479209                          
│                       │      │                  https://bugzilla.redhat.com/2479231                          
│                       │      │                  https://bugzilla.redhat.com/2479331                          
│                       │      │                  https://bugzilla.redhat.com/2479394                          
│                       │      │                  https://bugzilla.redhat.com/2479403                          
│                       │      │                  https://bugzilla.redhat.com/2548262                          
│                       │      │                  https://bugzilla.redhat.com/2548269                          
│                       │      │                  https://bugzilla.redhat.com/2563453                          
│                       │      │                  https://bugzilla.redhat.com/2563461                          
│                       │      │                  https://bugzilla.redhat.com/2569161                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478440          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478445          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478446          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478447          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478448          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478449          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478672          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478792          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479209          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479231          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479331          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479394          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479403          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548262          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548269          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563453          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563461          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569161          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10736
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10770
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10777
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10788
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11142
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  6                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  7                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  2                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11838
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11907
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71199
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71200
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-99715.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:99715                
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5                                 
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5/blob/krb5-1.22.2-final/src/kdc/k
│                       │      │                  dc_util.c#L639-L676                                          
│                       │      │                  https://github.com/krb5/krb5/commit/a88a18cafa1040a0c4f9c8d08
│                       │      │                  288fc98831ec86d                                              
│                       │      │                  https://github.com/krb5/krb5/commit/f6e2c397ceda6467ebbaab8ed
│                       │      │                  66d4895c9f1d6a7                                              
│                       │      │                  https://github.com/krb5/krb5/pull/1510                       
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-107708.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99715.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9202-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/mit-krb5-through-1.22.2-
│                       │      │                  kdc-null-pointer-dereference-via-s4u2proxy-pac               
│                       │      ├ PublishedDate   : 2026-10-08T21:17:52.223Z 
│                       │      ╰ LastModifiedDate: 2026-10-14T02:16:57.58Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-107708 
│                       │      ├ PkgID           : libk5crypto3@1.22.1-3ubuntu2.1 
│                       │      ├ PkgName         : libk5crypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libk5crypto3@1.22.1-3ubuntu2.1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 2cc20910b793dfb6 
│                       │      ├ InstalledVersion: 1.22.1-3ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107708 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7f4620267f291de0ed20046670c9ea360456f4bfbf27c155ede81
│                       │      │                   1d2bb20d485 
│                       │      ├ Title           : krb5: krb5: Denial of Service via malformed PAC in S4U2Proxy
│                       │      │                    requests 
│                       │      ├ Description     : MIT krb5 through 1.22.2 contains a NULL pointer dereference
│                       │      │                   vulnerability in the KDC's get_pac_princ_with_realm() that
│                       │      │                   returns success while leaving the client principal NULL on
│                       │      │                   malformed names. A malicious or compromised cross-realm
│                       │      │                   trusted KDC can send an S4U2Proxy request with a PAC
│                       │      │                   carrying a malformed client name to crash krb5kdc and deny
│                       │      │                   authentication. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 4.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99715             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107708       
│                       │      │                  https://bugzilla.redhat.com/2478440                          
│                       │      │                  https://bugzilla.redhat.com/2478445                          
│                       │      │                  https://bugzilla.redhat.com/2478446                          
│                       │      │                  https://bugzilla.redhat.com/2478447                          
│                       │      │                  https://bugzilla.redhat.com/2478448                          
│                       │      │                  https://bugzilla.redhat.com/2478449                          
│                       │      │                  https://bugzilla.redhat.com/2478672                          
│                       │      │                  https://bugzilla.redhat.com/2478684                          
│                       │      │                  https://bugzilla.redhat.com/2478792                          
│                       │      │                  https://bugzilla.redhat.com/2479209                          
│                       │      │                  https://bugzilla.redhat.com/2479231                          
│                       │      │                  https://bugzilla.redhat.com/2479331                          
│                       │      │                  https://bugzilla.redhat.com/2479394                          
│                       │      │                  https://bugzilla.redhat.com/2479403                          
│                       │      │                  https://bugzilla.redhat.com/2548262                          
│                       │      │                  https://bugzilla.redhat.com/2548269                          
│                       │      │                  https://bugzilla.redhat.com/2563453                          
│                       │      │                  https://bugzilla.redhat.com/2563461                          
│                       │      │                  https://bugzilla.redhat.com/2569161                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478440          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478445          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478446          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478447          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478448          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478449          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478672          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478792          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479209          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479231          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479331          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479394          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479403          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548262          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548269          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563453          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563461          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569161          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10736
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10770
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10777
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10788
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11142
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  6                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  7                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  2                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11838
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11907
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71199
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71200
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-99715.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:99715                
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5                                 
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5/blob/krb5-1.22.2-final/src/kdc/k
│                       │      │                  dc_util.c#L639-L676                                          
│                       │      │                  https://github.com/krb5/krb5/commit/a88a18cafa1040a0c4f9c8d08
│                       │      │                  288fc98831ec86d                                              
│                       │      │                  https://github.com/krb5/krb5/commit/f6e2c397ceda6467ebbaab8ed
│                       │      │                  66d4895c9f1d6a7                                              
│                       │      │                  https://github.com/krb5/krb5/pull/1510                       
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-107708.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99715.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9202-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/mit-krb5-through-1.22.2-
│                       │      │                  kdc-null-pointer-dereference-via-s4u2proxy-pac               
│                       │      ├ PublishedDate   : 2026-10-08T21:17:52.223Z 
│                       │      ╰ LastModifiedDate: 2026-10-14T02:16:57.58Z 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-107708 
│                       │      ├ PkgID           : libkrb5-3@1.22.1-3ubuntu2.1 
│                       │      ├ PkgName         : libkrb5-3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libkrb5-3@1.22.1-3ubuntu2.1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : bc518f842e15da96 
│                       │      ├ InstalledVersion: 1.22.1-3ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107708 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:eaed981cc759bc91a353907f328a53850e7e54cf0dd574dd16552
│                       │      │                   c7eccbc78a8 
│                       │      ├ Title           : krb5: krb5: Denial of Service via malformed PAC in S4U2Proxy
│                       │      │                    requests 
│                       │      ├ Description     : MIT krb5 through 1.22.2 contains a NULL pointer dereference
│                       │      │                   vulnerability in the KDC's get_pac_princ_with_realm() that
│                       │      │                   returns success while leaving the client principal NULL on
│                       │      │                   malformed names. A malicious or compromised cross-realm
│                       │      │                   trusted KDC can send an S4U2Proxy request with a PAC
│                       │      │                   carrying a malformed client name to crash krb5kdc and deny
│                       │      │                   authentication. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 4.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99715             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107708       
│                       │      │                  https://bugzilla.redhat.com/2478440                          
│                       │      │                  https://bugzilla.redhat.com/2478445                          
│                       │      │                  https://bugzilla.redhat.com/2478446                          
│                       │      │                  https://bugzilla.redhat.com/2478447                          
│                       │      │                  https://bugzilla.redhat.com/2478448                          
│                       │      │                  https://bugzilla.redhat.com/2478449                          
│                       │      │                  https://bugzilla.redhat.com/2478672                          
│                       │      │                  https://bugzilla.redhat.com/2478684                          
│                       │      │                  https://bugzilla.redhat.com/2478792                          
│                       │      │                  https://bugzilla.redhat.com/2479209                          
│                       │      │                  https://bugzilla.redhat.com/2479231                          
│                       │      │                  https://bugzilla.redhat.com/2479331                          
│                       │      │                  https://bugzilla.redhat.com/2479394                          
│                       │      │                  https://bugzilla.redhat.com/2479403                          
│                       │      │                  https://bugzilla.redhat.com/2548262                          
│                       │      │                  https://bugzilla.redhat.com/2548269                          
│                       │      │                  https://bugzilla.redhat.com/2563453                          
│                       │      │                  https://bugzilla.redhat.com/2563461                          
│                       │      │                  https://bugzilla.redhat.com/2569161                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478440          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478445          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478446          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478447          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478448          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478449          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478672          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478792          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479209          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479231          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479331          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479394          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479403          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548262          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548269          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563453          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563461          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569161          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10736
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10770
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10777
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10788
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11142
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  6                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  7                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  2                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11838
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11907
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71199
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71200
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-99715.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:99715                
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5                                 
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5/blob/krb5-1.22.2-final/src/kdc/k
│                       │      │                  dc_util.c#L639-L676                                          
│                       │      │                  https://github.com/krb5/krb5/commit/a88a18cafa1040a0c4f9c8d08
│                       │      │                  288fc98831ec86d                                              
│                       │      │                  https://github.com/krb5/krb5/commit/f6e2c397ceda6467ebbaab8ed
│                       │      │                  66d4895c9f1d6a7                                              
│                       │      │                  https://github.com/krb5/krb5/pull/1510                       
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-107708.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99715.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9202-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/mit-krb5-through-1.22.2-
│                       │      │                  kdc-null-pointer-dereference-via-s4u2proxy-pac               
│                       │      ├ PublishedDate   : 2026-10-08T21:17:52.223Z 
│                       │      ╰ LastModifiedDate: 2026-10-14T02:16:57.58Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-107708 
│                       │      ├ PkgID           : libkrb5support0@1.22.1-3ubuntu2.1 
│                       │      ├ PkgName         : libkrb5support0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libkrb5support0@1.22.1-3ubuntu2.1?arch
│                       │      │                  │       =amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a9134baf349dfa79 
│                       │      ├ InstalledVersion: 1.22.1-3ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107708 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:56d60b2905f39ea28080d7de8812d40a524819ca252b0c0fd6533
│                       │      │                   563848e9d89 
│                       │      ├ Title           : krb5: krb5: Denial of Service via malformed PAC in S4U2Proxy
│                       │      │                    requests 
│                       │      ├ Description     : MIT krb5 through 1.22.2 contains a NULL pointer dereference
│                       │      │                   vulnerability in the KDC's get_pac_princ_with_realm() that
│                       │      │                   returns success while leaving the client principal NULL on
│                       │      │                   malformed names. A malicious or compromised cross-realm
│                       │      │                   trusted KDC can send an S4U2Proxy request with a PAC
│                       │      │                   carrying a malformed client name to crash krb5kdc and deny
│                       │      │                   authentication. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 4.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99715             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107708       
│                       │      │                  https://bugzilla.redhat.com/2478440                          
│                       │      │                  https://bugzilla.redhat.com/2478445                          
│                       │      │                  https://bugzilla.redhat.com/2478446                          
│                       │      │                  https://bugzilla.redhat.com/2478447                          
│                       │      │                  https://bugzilla.redhat.com/2478448                          
│                       │      │                  https://bugzilla.redhat.com/2478449                          
│                       │      │                  https://bugzilla.redhat.com/2478672                          
│                       │      │                  https://bugzilla.redhat.com/2478684                          
│                       │      │                  https://bugzilla.redhat.com/2478792                          
│                       │      │                  https://bugzilla.redhat.com/2479209                          
│                       │      │                  https://bugzilla.redhat.com/2479231                          
│                       │      │                  https://bugzilla.redhat.com/2479331                          
│                       │      │                  https://bugzilla.redhat.com/2479394                          
│                       │      │                  https://bugzilla.redhat.com/2479403                          
│                       │      │                  https://bugzilla.redhat.com/2548262                          
│                       │      │                  https://bugzilla.redhat.com/2548269                          
│                       │      │                  https://bugzilla.redhat.com/2563453                          
│                       │      │                  https://bugzilla.redhat.com/2563461                          
│                       │      │                  https://bugzilla.redhat.com/2569161                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478440          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478445          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478446          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478447          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478448          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478449          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478672          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478792          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479209          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479231          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479331          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479394          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2479403          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548262          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548269          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563453          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563461          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569161          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10736
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10770
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10777
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10788
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11142
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  4                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  6                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  7                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  8                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11231
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  2                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11232
│                       │      │                  3                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11838
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11907
│                       │      │                  9                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71199
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-71200
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-99715.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:99715                
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5                                 
│                       │      │                                                                               
│                       │      │                  https://github.com/krb5/krb5/blob/krb5-1.22.2-final/src/kdc/k
│                       │      │                  dc_util.c#L639-L676                                          
│                       │      │                  https://github.com/krb5/krb5/commit/a88a18cafa1040a0c4f9c8d08
│                       │      │                  288fc98831ec86d                                              
│                       │      │                  https://github.com/krb5/krb5/commit/f6e2c397ceda6467ebbaab8ed
│                       │      │                  66d4895c9f1d6a7                                              
│                       │      │                  https://github.com/krb5/krb5/pull/1510                       
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-107708.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99715.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9202-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107708             
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/mit-krb5-through-1.22.2-
│                       │      │                  kdc-null-pointer-dereference-via-s4u2proxy-pac               
│                       │      ├ PublishedDate   : 2026-10-08T21:17:52.223Z 
│                       │      ╰ LastModifiedDate: 2026-10-14T02:16:57.58Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : libmount1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libmount1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libmount1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8705d58f11d2a395 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:84a3baabb7bf23c42cb6fccecaf94a6049524411c245f5e357f67
│                       │      │                   8dd8ea5a199 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [35] ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : libmount1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libmount1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libmount1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8705d58f11d2a395 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:85ff99bb4a392ce15ed1ba31c4df11ed1f699baf7a359496d8fa4
│                       │      │                   16ddedd9317 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : libmount1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libmount1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libmount1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8705d58f11d2a395 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:ab2310330a706fd1c35aa4758bcddde03976e8f6d0fdfcec46663
│                       │      │                   a993b3c092f 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-78410 
│                       │      ├ PkgID           : libmount1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libmount1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libmount1@2.42.2-1ubuntu2?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8705d58f11d2a395 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:42e0f9849891d1e668385bbc5c60646806788a2cc705604e9eeb3
│                       │      │                   242939dbf8a 
│                       │      ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                       │      │                   the source, allowing X-mount.owner/group/mode redirection 
│                       │      ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                       │      │                   the source path from fstab but do not pin that source before
│                       │      │                    the privileged mount. A local unprivileged user who can
│                       │      │                   replace the authorized source or a writable ancestor can
│                       │      │                   redirect SUID mount(8) to bind another host directory. If
│                       │      │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                       │      │                   X-mount.mode, root then changes ownership or mode on that
│                       │      │                   redirected inode. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-rh77-686x-2f2m                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libnss-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libnss-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libnss-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fee1f932dd3f9466 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e264e0580020b974015deac98afd62bc9dbcc0e4854a4bc37fc7a
│                       │      │                   c7ffe5856de 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [39] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libnss-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libnss-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libnss-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fee1f932dd3f9466 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:330d55d3484ab88b062e7f913ae35f9785c9b954decdb254ef1fa
│                       │      │                   442f5211c4c 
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
│                       │      ├ PkgID           : libpam-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libpam-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpam-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : bc1c0903adf9c238 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:42a6da33711abfb412ed80de2b4c18a9d815ffae7454e0f7a61dd
│                       │      │                   aed8100b6b1 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [41] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libpam-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libpam-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpam-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : bc1c0903adf9c238 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3c35fddabaa1ec0dcbadca5e541473c388d845624e18898bf2d46
│                       │      │                   159d339c128 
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
│                       ├ [42] ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : libsmartcols1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libsmartcols1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsmartcols1@2.42.2-1ubuntu2?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3509bbf10bde9e2d 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:60f76e8eb54db391d3dc1dddf6ae05cb7bacf88fda7757e5c2c55
│                       │      │                   533785e9183 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [43] ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : libsmartcols1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libsmartcols1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsmartcols1@2.42.2-1ubuntu2?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3509bbf10bde9e2d 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7fb24d7e73e76bc102fb075a252b3547970fc7497a32c8385c04f
│                       │      │                   1fc6bc9c909 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [44] ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : libsmartcols1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libsmartcols1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsmartcols1@2.42.2-1ubuntu2?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3509bbf10bde9e2d 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:b6a40eb9403801b47177e1015f2d6a7b702a4bb779060dc7218a9
│                       │      │                   fb322d1bb24 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ├ [45] ╭ VulnerabilityID : CVE-2026-78410 
│                       │      ├ PkgID           : libsmartcols1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libsmartcols1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsmartcols1@2.42.2-1ubuntu2?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3509bbf10bde9e2d 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:da1718aef221590b965817d0a0ea1c0ad13de2b646a76b9555603
│                       │      │                   b8fcc65bb0a 
│                       │      ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                       │      │                   the source, allowing X-mount.owner/group/mode redirection 
│                       │      ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                       │      │                   the source path from fstab but do not pin that source before
│                       │      │                    the privileged mount. A local unprivileged user who can
│                       │      │                   replace the authorized source or a writable ancestor can
│                       │      │                   redirect SUID mount(8) to bind another host directory. If
│                       │      │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                       │      │                   X-mount.mode, root then changes ownership or mode on that
│                       │      │                   redirected inode. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-rh77-686x-2f2m                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
│                       ├ [46] ╭ VulnerabilityID : CVE-2026-120665 
│                       │      ├ PkgID           : libssl4@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : libssl4 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libssl4@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 6645296b61544e94 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120665 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f876cf7983a89729b5445d21c2602d27a50d1bb2d97fd49f90154
│                       │      │                   7942a8763c5 
│                       │      ├ Title           : openssl: OpenSSL: Server impersonation via improper ECH
│                       │      │                   certificate validation 
│                       │      ├ Description     : Issue summary: A TLS client using Encrypted Client Hello
│                       │      │                   (ECH) can be made to
│                       │      │                   accept a certificate for a domain chosen by an attacker as
│                       │      │                   valid for the
│                       │      │                   server name the application requested.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can forge DNS responses to a
│                       │      │                    client can
│                       │      │                   impersonate any server the client connects to using ECH. The
│                       │      │                    client then sends
│                       │      │                   its application data to the attacker and accepts the
│                       │      │                   attacker's responses as
│                       │      │                   coming from the requested server.
│                       │      │                   CWE: CWE-295: Improper Certificate Validation
│                       │      │                   Description: When ECH is rejected, a client verifies the
│                       │      │                   server's certificate
│                       │      │                   against the public name in the ECH configuration, so that it
│                       │      │                    can obtain a
│                       │      │                   corrected configuration, and then aborts the handshake. The
│                       │      │                   server's first
│                       │      │                   message decides whether ECH was accepted. If that message is
│                       │      │                    a
│                       │      │                   HelloRetryRequest which rejects ECH, the OpenSSL client
│                       │      │                   switches certificate
│                       │      │                   verification to the public name but does not treat the
│                       │      │                   rejection as final. A
│                       │      │                   following ServerHello which signals ECH acceptance then
│                       │      │                   causes the client to
│                       │      │                   complete the handshake and report ECH success, while the
│                       │      │                   certificate is still
│                       │      │                   checked against the public name instead of the name the
│                       │      │                   application set with
│                       │      │                   SSL_set1_dnsname(), SSL_set1_host() or
│                       │      │                   X509_VERIFY_PARAM_set1_host().
│                       │      │                   ECH configurations are normally obtained from DNS HTTPS
│                       │      │                   records, which are not
│                       │      │                   authenticated unless DNSSEC is used. An attacker who can
│                       │      │                   forge those records
│                       │      │                   can give the client an ECH configuration for which it holds
│                       │      │                   the private key,
│                       │      │                   with a public name for a domain it controls and holds a
│                       │      │                   valid certificate
│                       │      │                   for. The same forged DNS responses can direct the client to
│                       │      │                   connect to the
│                       │      │                   attacker's own server. That server can then send a
│                       │      │                   HelloRetryRequest that
│                       │      │                   rejects ECH followed by a ServerHello that accepts it, and
│                       │      │                   the client will
│                       │      │                   accept its certificate as authenticating the requested
│                       │      │                   server. The same
│                       │      │                   applies to a client-facing server in a split-mode ECH
│                       │      │                   deployment, which holds
│                       │      │                   the ECH private key and a certificate for the public name
│                       │      │                   but must not be able
│                       │      │                   to impersonate the backend servers.
│                       │      │                   Only TLS clients that are configured to use ECH are
│                       │      │                   affected. Clients that
│                       │      │                   send only GREASE ECH and servers are not affected. ECH
│                       │      │                   support was added in
│                       │      │                   OpenSSL 4.0, it must be explicitly configured by the
│                       │      │                   application, and the
│                       │      │                   attacker must be able to forge DNS responses to the client
│                       │      │                   or otherwise supply
│                       │      │                   it with an ECH configuration. For these reasons this issue
│                       │      │                   was assessed as
│                       │      │                   Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   No FIPS modules are affected by this issue as the affected
│                       │      │                   code is outside
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-295
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 6.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-120665       
│                       │      │                  https://github.com/openssl/openssl/commit/335f8ecac66d8fdb410
│                       │      │                  4f94a41fb81c582cf2de2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/d04683cbb0b31c64674
│                       │      │                  921d5eaee83bccd515144                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120665             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-120665             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.197Z 
│                       │      ╰ LastModifiedDate: 2026-12-07T19:17:29.783Z 
│                       ├ [47] ╭ VulnerabilityID : CVE-2026-120667 
│                       │      ├ PkgID           : libssl4@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : libssl4 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libssl4@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 6645296b61544e94 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120667 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:61544e5c82147c462093b903bb624fce2ca09f4edf43f4bd91f62
│                       │      │                   1cb00ff35c8 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via heap buffer overflow
│                       │      │                    during ASN.1 re-encoding 
│                       │      ├ Description     : Issue summary: An application that parses a maliciously
│                       │      │                   crafted DER CRL,
│                       │      │                   certificate or CSR from a buffer larger than 4 GiB may
│                       │      │                   trigger a heap buffer
│                       │      │                   overflow when OpenSSL re-encodes the item's cached
│                       │      │                   encoding.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who supplies a crafted CRL,
│                       │      │                   certificate or CSR to
│                       │      │                   an application that parses untrusted DER from a buffer
│                       │      │                   larger than 4 GiB
│                       │      │                   causes a heap out-of-bounds write of attacker-controlled
│                       │      │                   data, crashing the
│                       │      │                   process: Denial of Service.
│                       │      │                   CWE: CWE-787: Out-of-bounds Write
│                       │      │                   Description: ASN1_item_i2d() encodes an item in two passes,
│                       │      │                   sizing the buffer
│                       │      │                   first and writing it second. For an item with a cached DER
│                       │      │                   encoding,
│                       │      │                   ossl_asn1_enc_restore() reports that length through an int
│                       │      │                   while copying the
│                       │      │                   full long. A cached encoding longer than INT_MAX is reported
│                       │      │                    truncated, so the
│                       │      │                   caller allocates a small buffer and the second pass copies
│                       │      │                   the whole span into
│                       │      │                   it.
│                       │      │                   The cache is kept for the signed parts of CRLs, certificates
│                       │      │                    and CSRs. Parsing
│                       │      │                   a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and
│                       │      │                   re-encodes that
│                       │      │                   part, and a CRL inside PKCS#7 or CMS triggers it when the
│                       │      │                   container is parsed.
│                       │      │                   Certificates reach it at the first X509_verify() or
│                       │      │                   extension-cache
│                       │      │                   fingerprint, CSRs at X509_REQ_verify(). The attacker must
│                       │      │                   supply a DER object
│                       │      │                   whose signed part spans more than 2^32 bytes from a buffer
│                       │      │                   of at least 4 GiB,
│                       │      │                   on a platform with a 64-bit long. TLS, the HTTP CRL fetch,
│                       │      │                   the BIO, PEM,
│                       │      │                   decoder and store readers cap input below 4 GiB.
│                       │      │                   The oversized copy runs off the end of the heap mapping and
│                       │      │                   the process dies.
│                       │      │                   Nothing is read out of bounds or returned to the attacker,
│                       │      │                   and the fixed
│                       │      │                   overrun size leaves no partial overwrite to steer.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-120667       
│                       │      │                  https://github.com/openssl/openssl/commit/8257d58a42033fd7ea4
│                       │      │                  cc439cddcb0c71a879d47                                        
│                       │      │                  https://github.com/openssl/openssl/commit/e70e09fbecc5c1dc2dd
│                       │      │                  159cb63216bf06318e579                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120667             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-120667             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.51Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [48] ╭ VulnerabilityID : CVE-2026-123780 
│                       │      ├ PkgID           : libssl4@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : libssl4 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libssl4@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 6645296b61544e94 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-123780 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:001f6d303cc7d8e9b68f80d8f7f41223fe561ebf8c5547cf1ec99
│                       │      │                   03116ba238a 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via memory exhaustion
│                       │      │                   from repeated ClientHello messages 
│                       │      ├ Description     : Issue summary: A peer that can make an OpenSSL TLS or DTLS
│                       │      │                   server process
│                       │      │                   repeated ClientHellos on the same connection, causes the
│                       │      │                   server to append
│                       │      │                   every message to a per-connection buffer without any limit.
│                       │      │                   This happens even
│                       │      │                   if the server does not use ECH (Encrypted Client Hello)
│                       │      │                   support.
│                       │      │                   
│                       │      │                   Impact summary: An unauthenticated peer can exhaust a
│                       │      │                   server's memory by
│                       │      │                   sending ClientHellos that the server retains, causing Denial
│                       │      │                    of Service.
│                       │      │                   Servers in their default configuration are affected,
│                       │      │                   including TLS 1.2 only
│                       │      │                   servers. The attacker must send as much data as is retained,
│                       │      │                    and the memory is
│                       │      │                   released when the connection is freed.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: OpenSSL keeps a per-connection copy of the
│                       │      │                   inner ClientHello so
│                       │      │                   that ECH (Encrypted Client Hello) can confirm the handshake.
│                       │      │                    However,
│                       │      │                   the server appends every ClientHello carrying an
│                       │      │                   encrypted_client_hello
│                       │      │                   extension of type inner to that copy, including ones the
│                       │      │                   server goes on
│                       │      │                   to refuse, and the copy is only freed with the connection.
│                       │      │                   Although ECH is only defined for TLS 1.3, this code runs for
│                       │      │                    every ClientHello
│                       │      │                   a server receives, whether or not the server has an ECH
│                       │      │                   configuration and
│                       │      │                   whether or not it supports TLS 1.3. ECH support is built in
│                       │      │                   by default.
│                       │      │                   Any peer that can make a server read one ClientHello after
│                       │      │                   another on the same
│                       │      │                   connection therefore controls how much memory that
│                       │      │                   connection holds. By
│                       │      │                   default a TLS 1.2 or DTLS 1.2 server refuses a
│                       │      │                   client-initiated renegotiation
│                       │      │                   with a warning alert and keeps the connection open, so a
│                       │      │                   client that has
│                       │      │                   completed a handshake can repeat this indefinitely. A DTLS
│                       │      │                   server doing cookie
│                       │      │                   exchange (as openssl s_server -dtls does, and as a DTLS
│                       │      │                   listener created with
│                       │      │                   SSL_new_listener() does by default in OpenSSL 4.1) reads
│                       │      │                   ClientHellos the same
│                       │      │                   way before the peer's address is validated, as does a TLS
│                       │      │                   1.3 server that
│                       │      │                   calls SSL_stateless() repeatedly on one SSL object. Servers
│                       │      │                   using
│                       │      │                   DTLSv1_listen() are not affected by the cookie exchange
│                       │      │                   path, but are affected
│                       │      │                   through renegotiation.
│                       │      │                   Each ClientHello can add up to about 128 KB. The attacker
│                       │      │                   must send as much
│                       │      │                   data as the server retains, so there is no amplification,
│                       │      │                   and the memory is
│                       │      │                   freed when the application frees the connection. Because a
│                       │      │                   single connection
│                       │      │                   can grow without limit and servers in their default
│                       │      │                   configuration are
│                       │      │                   affected, this issue was assessed as Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-123780       
│                       │      │                  https://github.com/openssl/openssl/commit/467a4a7f6095e65eb99
│                       │      │                  25b64493073063c62f03f                                        
│                       │      │                  https://github.com/openssl/openssl/commit/e268c987b15c19e01df
│                       │      │                  b9151fe2083c61be87e40                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-123780             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-123780             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:22.563Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [49] ╭ VulnerabilityID : CVE-2026-102010 
│                       │      ├ PkgID           : libstdc++6@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libstdc++6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libstdc%2B%2B6@16.2.0-3ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a442da2a19666f4d 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102010 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:582a30860066fdae10d88c64af97d5135bd0103784db9072e780f
│                       │      │                   48c3cab2e3b 
│                       │      ├ Title           : gcc-toolset-15-gcc: gcc: gcc-toolset-16: gcc: Denial of
│                       │      │                   Service via use-after-free in binary heap erase_if 
│                       │      ├ Description     : A flaw was found in GCC. When an application calls the
│                       │      │                   erase_if function on a binary heap priority queue in
│                       │      │                   libstdc++, the library reallocates storage but fails to
│                       │      │                   update its internal entry pointer. An attacker capable of
│                       │      │                   triggering this operation can exploit this use-after-free
│                       │      │                   condition, leading to a Denial of Service (DoS) via an
│                       │      │                   application crash or potential memory corruption. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-825
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102895            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111139            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111140            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111173            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111227            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111229            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:73642             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:74569             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:89830             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:89891             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:90915             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98474             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98475             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98483             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98576             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98577             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98580             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99041             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99089             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-102010       
│                       │      │                  https://bugzilla.redhat.com/2478395                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478395          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2537811          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-10201
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-95619
│                       │      │                                                                               
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98483.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98475                
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-102010.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-98580.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-102010             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-102010             
│                       │      ├ PublishedDate   : 2026-09-28T19:16:48.83Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:56.39Z 
│                       ├ [50] ╭ VulnerabilityID : CVE-2026-114690 
│                       │      ├ PkgID           : libstdc++6@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libstdc++6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libstdc%2B%2B6@16.2.0-3ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a442da2a19666f4d 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114690 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1ee6d3e7215071524bffa12b9d806496875eb2d84f1576f62c89d
│                       │      │                   e54ea73e4ed 
│                       │      ├ Title           : gcc: Confirmed out-of-bounds read/write in libstdc++
│                       │      │                   parallel `std 
│                       │      ├ Description     : A flaw was found in GCC. An out-of-bounds memory access
│                       │      │                   vulnerability exists in the libstdc++ parallel search
│                       │      │                   implementation due to an undersized internal buffer. A local
│                       │      │                    attacker can exploit this flaw by providing crafted search
│                       │      │                   data to an application compiled with parallel mode, causing
│                       │      │                   the process to crash and leading to a Denial of Service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98115              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632              
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-114690        
│                       │      │                  https://bugzilla.redhat.com/2478508                           
│                       │      │                  https://bugzilla.redhat.com/2478652                           
│                       │      │                  https://bugzilla.redhat.com/2562933                           
│                       │      │                  https://bugzilla.redhat.com/2563044                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114690
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114691
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-115456
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html           
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                 
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-114690.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-114690              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-114690              
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.047Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:58.3Z 
│                       ├ [51] ╭ VulnerabilityID : CVE-2026-114691 
│                       │      ├ PkgID           : libstdc++6@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libstdc++6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libstdc%2B%2B6@16.2.0-3ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a442da2a19666f4d 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114691 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d2f73b9099776f09701fe13c8ff46707c98f25f067f7c7753a8d5
│                       │      │                   5ed812e6800 
│                       │      ├ Title           : gcc: Integer wrap in `std 
│                       │      ├ Description     : A flaw was found in the libstdc++ component of GCC. An
│                       │      │                   attacker who can provide an excessively large element count
│                       │      │                   to a boolean vector (std::vector<bool>) constructor can
│                       │      │                   trigger an integer wrap during internal memory calculations.
│                       │      │                    This issue leaves the container in an inconsistent state,
│                       │      │                   leading to out-of-bounds memory access and resulting in an
│                       │      │                   application crash or a Denial of Service (DoS) during
│                       │      │                   subsequent operations. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-190
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98115              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648              
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632              
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-114691        
│                       │      │                  https://bugzilla.redhat.com/2478508                           
│                       │      │                  https://bugzilla.redhat.com/2478652                           
│                       │      │                  https://bugzilla.redhat.com/2562933                           
│                       │      │                  https://bugzilla.redhat.com/2563044                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114690
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114691
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-115456
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html           
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                 
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-114691.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-114691              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-114691              
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.257Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:58.69Z 
│                       ├ [52] ╭ VulnerabilityID : CVE-2026-115455 
│                       │      ├ PkgID           : libstdc++6@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libstdc++6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libstdc%2B%2B6@16.2.0-3ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a442da2a19666f4d 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115455 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:bbfc4a34ab0acb5962366bce9037712d64593b33318d9905bd5ac
│                       │      │                   21a6244cb09 
│                       │      ├ Title           : gcc: Stack overflow in std::bitset on libstdc++ 
│                       │      ├ Description     : A flaw was found in GCC libstdc++. When an application
│                       │      │                   extracts data into a bitset from a wide-character stream,
│                       │      │                   internal stack memory allocation fails to properly account
│                       │      │                   for character size and alignment. An attacker capable of
│                       │      │                   supplying crafted input to an affected application could
│                       │      │                   trigger a stack-based buffer overflow leading denial of
│                       │      │                   service (DoS). 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111862            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:94989             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-115455       
│                       │      │                  https://bugzilla.redhat.com/2478508                          
│                       │      │                  https://bugzilla.redhat.com/2478652                          
│                       │      │                  https://bugzilla.redhat.com/2562933                          
│                       │      │                  https://bugzilla.redhat.com/2563044                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2562933          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  5                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  6                                                            
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98534                
│                       │      │                                                                               
│                       │      │                  https://gcc.gnu.org/cgit/gcc/commit/?id=5d419c69ce2e6b86d7da7
│                       │      │                  5f18736904885674219                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-115455.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-115455             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-115455             
│                       │      ├ PublishedDate   : 2026-10-30T08:16:55.463Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T07:17:59.09Z 
│                       ├ [53] ╭ VulnerabilityID : CVE-2026-115456 
│                       │      ├ PkgID           : libstdc++6@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libstdc++6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libstdc%2B%2B6@16.2.0-3ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a442da2a19666f4d 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115456 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7d3fa81b7784ae55d8339630ba0d11fa923fbcd75038e1ffbe97f
│                       │      │                   ad614cde231 
│                       │      ├ Title           : gcc: Out-of-bounds read in std::from_chars 
│                       │      ├ Description     : A flaw was found in gcc. An attacker could cause a Denial of
│                       │      │                    Service (DoS) by passing a string that is not
│                       │      │                   null-terminated to the std::from_chars() function in the
│                       │      │                   libstdc++ library. This issue triggers an out-of-bounds read
│                       │      │                    beyond the allocated buffer, potentially leading to invalid
│                       │      │                    data parsing or an application crash. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-125
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102947            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104803            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:111088            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95981             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98524             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98526             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98534             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98633             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98640             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:98648             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:99632             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-115456       
│                       │      │                  https://bugzilla.redhat.com/2478508                          
│                       │      │                  https://bugzilla.redhat.com/2478652                          
│                       │      │                  https://bugzilla.redhat.com/2562933                          
│                       │      │                  https://bugzilla.redhat.com/2563044                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478508          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2478652          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2563044          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                                                                               
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  0                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11469
│                       │      │                  1                                                            
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-11545
│                       │      │                  6                                                            
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-98534.html          
│                       │      │                                                                               
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:98524                
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-115456.html            
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-99632.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-115456             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-115456             
│                       │      ├ PublishedDate   : 2026-10-30T09:17:14.413Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T10:17:25.877Z 
│                       ├ [54] ╭ VulnerabilityID : CVE-2026-125709 
│                       │      ├ PkgID           : libstdc++6@16.2.0-3ubuntu1 
│                       │      ├ PkgName         : libstdc++6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libstdc%2B%2B6@16.2.0-3ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a442da2a19666f4d 
│                       │      ├ InstalledVersion: 16.2.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125709 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a9e52d88b24fae55133b1f45638e3d461c091248aa4125d535193
│                       │      │                   4cd986c3ebc 
│                       │      ├ Title           : libstdc++: overflow leaves streambuf in inconsistent state
│                       │      │                   on I/O error. 
│                       │      ├ Description     : A flaw was found in libstdc++. When a byte-by-byte write
│                       │      │                   operation fails during file stream processing, the library
│                       │      │                   may still append data into the internal memory buffer. An
│                       │      │                   attacker capable of inducing repeated write failures in an
│                       │      │                   affected service can trigger a buffer overflow, potentially
│                       │      │                   resulting in a Denial of Service (DoS) or memory
│                       │      │                   corruption. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.2 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:100125            
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-125709       
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2569390          
│                       │      │                  https://cert-portal.siemens.com/productcert/html/ssa-457936.h
│                       │      │                  tml                                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-125709             
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-125709             
│                       │      ├ PublishedDate   : 2026-11-10T12:17:18.407Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T13:19:00.403Z 
│                       ├ [55] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libsystemd-shared@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd-shared 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd-shared@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d14c48c15cef677 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5aebb6e6ec6c715d96a6b36554250c76336d526b5c75eb353a018
│                       │      │                   584e1b0d81a 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [56] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libsystemd-shared@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd-shared 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd-shared@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d14c48c15cef677 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a4dd9367d21a0317e981c5655e5e11cbf029ded52414ad59ccce5
│                       │      │                   0e683455216 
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
│                       ├ [57] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libsystemd0@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd0@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 955671817bb9f4aa 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7915332dd06aa747279c19441a550584986a22656014491fc0b94
│                       │      │                   7d767326342 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [58] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libsystemd0@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd0@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 955671817bb9f4aa 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5bc3d235cb24a326777a1c1564c08f897b766b8a40180f0d1048b
│                       │      │                   673bc62b985 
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
│                       ├ [59] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libudev1@261.3-0ubuntu3 
│                       │      ├ PkgName         : libudev1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libudev1@261.3-0ubuntu3?arch=amd64&dis
│                       │      │                  │       tro=ubuntu-26.10 
│                       │      │                  ╰ UID : de95c40081c053d6 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:c557a4eb9b9697f0d457c8f161cbe6659e130f8cbd3ec0d22a5d1
│                       │      │                   8f58dfb036f 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [60] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libudev1@261.3-0ubuntu3 
│                       │      ├ PkgName         : libudev1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libudev1@261.3-0ubuntu3?arch=amd64&dis
│                       │      │                  │       tro=ubuntu-26.10 
│                       │      │                  ╰ UID : de95c40081c053d6 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:87b05f1920e5c0038f5225d4065a2fed5fe6e05b37a5f85e19cab
│                       │      │                   96d24022b02 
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
│                       ├ [61] ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : libuuid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libuuid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libuuid1@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 15ed64c7f1a8cc17 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:250db62c14637978e6c253f5094816d9446d097557b76025d964b
│                       │      │                   ec1d1987996 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [62] ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : libuuid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libuuid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libuuid1@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 15ed64c7f1a8cc17 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1ef06393b724d8ca965d506775e8fd202d51a7699d37dc18cf8db
│                       │      │                   c1bb30ae116 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [63] ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : libuuid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libuuid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libuuid1@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 15ed64c7f1a8cc17 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0d1bab773ae83bfa010b6a6b71f25f8accc1d7be1c682020fae98
│                       │      │                   3f6c8729f5e 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ├ [64] ╭ VulnerabilityID : CVE-2026-78410 
│                       │      ├ PkgID           : libuuid1@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : libuuid1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libuuid1@2.42.2-1ubuntu2?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 15ed64c7f1a8cc17 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:93180dd0967f2ea5767ba38af80d47dd81e03fbd8cfa841fa8bad
│                       │      │                   26a7fb6d62a 
│                       │      ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                       │      │                   the source, allowing X-mount.owner/group/mode redirection 
│                       │      ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                       │      │                   the source path from fstab but do not pin that source before
│                       │      │                    the privileged mount. A local unprivileged user who can
│                       │      │                   replace the authorized source or a writable ancestor can
│                       │      │                   redirect SUID mount(8) to bind another host directory. If
│                       │      │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                       │      │                   X-mount.mode, root then changes ownership or mode on that
│                       │      │                   redirected inode. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-rh77-686x-2f2m                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
│                       ├ [65] ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : login@1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ PkgName         : login 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/login@4.16.0-2%2Breally2.42.2-1ubuntu2
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : aaef2763036c99 
│                       │      ├ InstalledVersion: 1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2ec5f7d02dfcb3079dfd7725eafbffea73e4c7b81b01732493c21
│                       │      │                   10d0e9ca572 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [66] ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : login@1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ PkgName         : login 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/login@4.16.0-2%2Breally2.42.2-1ubuntu2
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : aaef2763036c99 
│                       │      ├ InstalledVersion: 1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:646cf73d8e2af50990033b1865b23ad0abbccfaeea057f7267c22
│                       │      │                   3ca67dadee3 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [67] ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : login@1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ PkgName         : login 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/login@4.16.0-2%2Breally2.42.2-1ubuntu2
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : aaef2763036c99 
│                       │      ├ InstalledVersion: 1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0270c0d6aff8fdaed0be06ffa2a9ff71634fc30cf05963867c1cb
│                       │      │                   fd24d25694a 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ├ [68] ╭ VulnerabilityID : CVE-2026-78410 
│                       │      ├ PkgID           : login@1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ PkgName         : login 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/login@4.16.0-2%2Breally2.42.2-1ubuntu2
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : aaef2763036c99 
│                       │      ├ InstalledVersion: 1:4.16.0-2+really2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8de8c9ab79275a33e65da7f77a39d2ae31cfa242ca4b7576a96ae
│                       │      │                   0195ebf2075 
│                       │      ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                       │      │                   the source, allowing X-mount.owner/group/mode redirection 
│                       │      ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                       │      │                   the source path from fstab but do not pin that source before
│                       │      │                    the privileged mount. A local unprivileged user who can
│                       │      │                   replace the authorized source or a writable ancestor can
│                       │      │                   redirect SUID mount(8) to bind another host directory. If
│                       │      │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                       │      │                   X-mount.mode, root then changes ownership or mode on that
│                       │      │                   redirected inode. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-rh77-686x-2f2m                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
│                       ├ [69] ╭ VulnerabilityID : CVE-2024-56433 
│                       │      ├ PkgID           : login.defs@1:4.19.3-2ubuntu2.1 
│                       │      ├ PkgName         : login.defs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/login.defs@4.19.3-2ubuntu2.1?arch=all&
│                       │      │                  │       distro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 474621555a7e577c 
│                       │      ├ InstalledVersion: 1:4.19.3-2ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2024-56433 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:096f2fc75251ec0669163ad0c3203b67d616ed857d91549a0f649
│                       │      │                   65fb0e2b621 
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
│                       │      │                  https://errata.rockylinux.org/RLSA-2025:20559                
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
│                       ├ [70] ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : mount@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : mount 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/mount@2.42.2-1ubuntu2?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : f1ef8643e2787f11 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5539c165bdebef3ed2064f1cadd7b7682a1c169d0fa2c4306cd0c
│                       │      │                   41351a36230 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [71] ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : mount@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : mount 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/mount@2.42.2-1ubuntu2?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : f1ef8643e2787f11 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:52594cca41d6c2bb39c4962fb30f42460be849648060b9f3bc703
│                       │      │                   779722bce40 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [72] ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : mount@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : mount 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/mount@2.42.2-1ubuntu2?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : f1ef8643e2787f11 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:61afe5a31ef9ad5e4f7a3750754ac0f066eb4ec1f45d939b88411
│                       │      │                   01494f9ef83 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ├ [73] ╭ VulnerabilityID : CVE-2026-78410 
│                       │      ├ PkgID           : mount@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : mount 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/mount@2.42.2-1ubuntu2?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : f1ef8643e2787f11 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a8825498f1b2e8b1ab8780207ba3723fea34977b8f2ec878f13d5
│                       │      │                   5b2ec48f5b9 
│                       │      ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                       │      │                   the source, allowing X-mount.owner/group/mode redirection 
│                       │      ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                       │      │                   the source path from fstab but do not pin that source before
│                       │      │                    the privileged mount. A local unprivileged user who can
│                       │      │                   replace the authorized source or a writable ancestor can
│                       │      │                   redirect SUID mount(8) to bind another host directory. If
│                       │      │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                       │      │                   X-mount.mode, root then changes ownership or mode on that
│                       │      │                   redirected inode. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-367
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-rh77-686x-2f2m                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
│                       ├ [74] ╭ VulnerabilityID : CVE-2026-120665 
│                       │      ├ PkgID           : openssl@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : d7d0699bfce0478a 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120665 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5ccbe2c2d79385df22f7fa062ebda8d533351f0d5b1c048b65958
│                       │      │                   35c586ed22f 
│                       │      ├ Title           : openssl: OpenSSL: Server impersonation via improper ECH
│                       │      │                   certificate validation 
│                       │      ├ Description     : Issue summary: A TLS client using Encrypted Client Hello
│                       │      │                   (ECH) can be made to
│                       │      │                   accept a certificate for a domain chosen by an attacker as
│                       │      │                   valid for the
│                       │      │                   server name the application requested.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can forge DNS responses to a
│                       │      │                    client can
│                       │      │                   impersonate any server the client connects to using ECH. The
│                       │      │                    client then sends
│                       │      │                   its application data to the attacker and accepts the
│                       │      │                   attacker's responses as
│                       │      │                   coming from the requested server.
│                       │      │                   CWE: CWE-295: Improper Certificate Validation
│                       │      │                   Description: When ECH is rejected, a client verifies the
│                       │      │                   server's certificate
│                       │      │                   against the public name in the ECH configuration, so that it
│                       │      │                    can obtain a
│                       │      │                   corrected configuration, and then aborts the handshake. The
│                       │      │                   server's first
│                       │      │                   message decides whether ECH was accepted. If that message is
│                       │      │                    a
│                       │      │                   HelloRetryRequest which rejects ECH, the OpenSSL client
│                       │      │                   switches certificate
│                       │      │                   verification to the public name but does not treat the
│                       │      │                   rejection as final. A
│                       │      │                   following ServerHello which signals ECH acceptance then
│                       │      │                   causes the client to
│                       │      │                   complete the handshake and report ECH success, while the
│                       │      │                   certificate is still
│                       │      │                   checked against the public name instead of the name the
│                       │      │                   application set with
│                       │      │                   SSL_set1_dnsname(), SSL_set1_host() or
│                       │      │                   X509_VERIFY_PARAM_set1_host().
│                       │      │                   ECH configurations are normally obtained from DNS HTTPS
│                       │      │                   records, which are not
│                       │      │                   authenticated unless DNSSEC is used. An attacker who can
│                       │      │                   forge those records
│                       │      │                   can give the client an ECH configuration for which it holds
│                       │      │                   the private key,
│                       │      │                   with a public name for a domain it controls and holds a
│                       │      │                   valid certificate
│                       │      │                   for. The same forged DNS responses can direct the client to
│                       │      │                   connect to the
│                       │      │                   attacker's own server. That server can then send a
│                       │      │                   HelloRetryRequest that
│                       │      │                   rejects ECH followed by a ServerHello that accepts it, and
│                       │      │                   the client will
│                       │      │                   accept its certificate as authenticating the requested
│                       │      │                   server. The same
│                       │      │                   applies to a client-facing server in a split-mode ECH
│                       │      │                   deployment, which holds
│                       │      │                   the ECH private key and a certificate for the public name
│                       │      │                   but must not be able
│                       │      │                   to impersonate the backend servers.
│                       │      │                   Only TLS clients that are configured to use ECH are
│                       │      │                   affected. Clients that
│                       │      │                   send only GREASE ECH and servers are not affected. ECH
│                       │      │                   support was added in
│                       │      │                   OpenSSL 4.0, it must be explicitly configured by the
│                       │      │                   application, and the
│                       │      │                   attacker must be able to forge DNS responses to the client
│                       │      │                   or otherwise supply
│                       │      │                   it with an ECH configuration. For these reasons this issue
│                       │      │                   was assessed as
│                       │      │                   Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   No FIPS modules are affected by this issue as the affected
│                       │      │                   code is outside
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-295
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 6.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-120665       
│                       │      │                  https://github.com/openssl/openssl/commit/335f8ecac66d8fdb410
│                       │      │                  4f94a41fb81c582cf2de2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/d04683cbb0b31c64674
│                       │      │                  921d5eaee83bccd515144                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120665             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-120665             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.197Z 
│                       │      ╰ LastModifiedDate: 2026-12-07T19:17:29.783Z 
│                       ├ [75] ╭ VulnerabilityID : CVE-2026-120667 
│                       │      ├ PkgID           : openssl@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : d7d0699bfce0478a 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120667 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:682e8187b14a9fd4891d687484526e35e572bfccabafa7a8715e5
│                       │      │                   03c780fa195 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via heap buffer overflow
│                       │      │                    during ASN.1 re-encoding 
│                       │      ├ Description     : Issue summary: An application that parses a maliciously
│                       │      │                   crafted DER CRL,
│                       │      │                   certificate or CSR from a buffer larger than 4 GiB may
│                       │      │                   trigger a heap buffer
│                       │      │                   overflow when OpenSSL re-encodes the item's cached
│                       │      │                   encoding.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who supplies a crafted CRL,
│                       │      │                   certificate or CSR to
│                       │      │                   an application that parses untrusted DER from a buffer
│                       │      │                   larger than 4 GiB
│                       │      │                   causes a heap out-of-bounds write of attacker-controlled
│                       │      │                   data, crashing the
│                       │      │                   process: Denial of Service.
│                       │      │                   CWE: CWE-787: Out-of-bounds Write
│                       │      │                   Description: ASN1_item_i2d() encodes an item in two passes,
│                       │      │                   sizing the buffer
│                       │      │                   first and writing it second. For an item with a cached DER
│                       │      │                   encoding,
│                       │      │                   ossl_asn1_enc_restore() reports that length through an int
│                       │      │                   while copying the
│                       │      │                   full long. A cached encoding longer than INT_MAX is reported
│                       │      │                    truncated, so the
│                       │      │                   caller allocates a small buffer and the second pass copies
│                       │      │                   the whole span into
│                       │      │                   it.
│                       │      │                   The cache is kept for the signed parts of CRLs, certificates
│                       │      │                    and CSRs. Parsing
│                       │      │                   a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and
│                       │      │                   re-encodes that
│                       │      │                   part, and a CRL inside PKCS#7 or CMS triggers it when the
│                       │      │                   container is parsed.
│                       │      │                   Certificates reach it at the first X509_verify() or
│                       │      │                   extension-cache
│                       │      │                   fingerprint, CSRs at X509_REQ_verify(). The attacker must
│                       │      │                   supply a DER object
│                       │      │                   whose signed part spans more than 2^32 bytes from a buffer
│                       │      │                   of at least 4 GiB,
│                       │      │                   on a platform with a 64-bit long. TLS, the HTTP CRL fetch,
│                       │      │                   the BIO, PEM,
│                       │      │                   decoder and store readers cap input below 4 GiB.
│                       │      │                   The oversized copy runs off the end of the heap mapping and
│                       │      │                   the process dies.
│                       │      │                   Nothing is read out of bounds or returned to the attacker,
│                       │      │                   and the fixed
│                       │      │                   overrun size leaves no partial overwrite to steer.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-120667       
│                       │      │                  https://github.com/openssl/openssl/commit/8257d58a42033fd7ea4
│                       │      │                  cc439cddcb0c71a879d47                                        
│                       │      │                  https://github.com/openssl/openssl/commit/e70e09fbecc5c1dc2dd
│                       │      │                  159cb63216bf06318e579                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120667             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-120667             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.51Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [76] ╭ VulnerabilityID : CVE-2026-123780 
│                       │      ├ PkgID           : openssl@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : d7d0699bfce0478a 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-123780 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e1a37a08f157dbb9e06b7b10af00eed05a5a71ace17d1a2e17494
│                       │      │                   cd336ccb179 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via memory exhaustion
│                       │      │                   from repeated ClientHello messages 
│                       │      ├ Description     : Issue summary: A peer that can make an OpenSSL TLS or DTLS
│                       │      │                   server process
│                       │      │                   repeated ClientHellos on the same connection, causes the
│                       │      │                   server to append
│                       │      │                   every message to a per-connection buffer without any limit.
│                       │      │                   This happens even
│                       │      │                   if the server does not use ECH (Encrypted Client Hello)
│                       │      │                   support.
│                       │      │                   
│                       │      │                   Impact summary: An unauthenticated peer can exhaust a
│                       │      │                   server's memory by
│                       │      │                   sending ClientHellos that the server retains, causing Denial
│                       │      │                    of Service.
│                       │      │                   Servers in their default configuration are affected,
│                       │      │                   including TLS 1.2 only
│                       │      │                   servers. The attacker must send as much data as is retained,
│                       │      │                    and the memory is
│                       │      │                   released when the connection is freed.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: OpenSSL keeps a per-connection copy of the
│                       │      │                   inner ClientHello so
│                       │      │                   that ECH (Encrypted Client Hello) can confirm the handshake.
│                       │      │                    However,
│                       │      │                   the server appends every ClientHello carrying an
│                       │      │                   encrypted_client_hello
│                       │      │                   extension of type inner to that copy, including ones the
│                       │      │                   server goes on
│                       │      │                   to refuse, and the copy is only freed with the connection.
│                       │      │                   Although ECH is only defined for TLS 1.3, this code runs for
│                       │      │                    every ClientHello
│                       │      │                   a server receives, whether or not the server has an ECH
│                       │      │                   configuration and
│                       │      │                   whether or not it supports TLS 1.3. ECH support is built in
│                       │      │                   by default.
│                       │      │                   Any peer that can make a server read one ClientHello after
│                       │      │                   another on the same
│                       │      │                   connection therefore controls how much memory that
│                       │      │                   connection holds. By
│                       │      │                   default a TLS 1.2 or DTLS 1.2 server refuses a
│                       │      │                   client-initiated renegotiation
│                       │      │                   with a warning alert and keeps the connection open, so a
│                       │      │                   client that has
│                       │      │                   completed a handshake can repeat this indefinitely. A DTLS
│                       │      │                   server doing cookie
│                       │      │                   exchange (as openssl s_server -dtls does, and as a DTLS
│                       │      │                   listener created with
│                       │      │                   SSL_new_listener() does by default in OpenSSL 4.1) reads
│                       │      │                   ClientHellos the same
│                       │      │                   way before the peer's address is validated, as does a TLS
│                       │      │                   1.3 server that
│                       │      │                   calls SSL_stateless() repeatedly on one SSL object. Servers
│                       │      │                   using
│                       │      │                   DTLSv1_listen() are not affected by the cookie exchange
│                       │      │                   path, but are affected
│                       │      │                   through renegotiation.
│                       │      │                   Each ClientHello can add up to about 128 KB. The attacker
│                       │      │                   must send as much
│                       │      │                   data as the server retains, so there is no amplification,
│                       │      │                   and the memory is
│                       │      │                   freed when the application frees the connection. Because a
│                       │      │                   single connection
│                       │      │                   can grow without limit and servers in their default
│                       │      │                   configuration are
│                       │      │                   affected, this issue was assessed as Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-123780       
│                       │      │                  https://github.com/openssl/openssl/commit/467a4a7f6095e65eb99
│                       │      │                  25b64493073063c62f03f                                        
│                       │      │                  https://github.com/openssl/openssl/commit/e268c987b15c19e01df
│                       │      │                  b9151fe2083c61be87e40                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-123780             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-123780             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:22.563Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [77] ╭ VulnerabilityID : CVE-2026-120665 
│                       │      ├ PkgID           : openssl-provider-legacy@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl-provider-legacy 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl-provider-legacy@4.0.3-1ubuntu1
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : ff7c8f9f15dfff94 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120665 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d66faa3a0954483aaa31d9df24980947fede89a86c8a25608caca
│                       │      │                   0a178ce2896 
│                       │      ├ Title           : openssl: OpenSSL: Server impersonation via improper ECH
│                       │      │                   certificate validation 
│                       │      ├ Description     : Issue summary: A TLS client using Encrypted Client Hello
│                       │      │                   (ECH) can be made to
│                       │      │                   accept a certificate for a domain chosen by an attacker as
│                       │      │                   valid for the
│                       │      │                   server name the application requested.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can forge DNS responses to a
│                       │      │                    client can
│                       │      │                   impersonate any server the client connects to using ECH. The
│                       │      │                    client then sends
│                       │      │                   its application data to the attacker and accepts the
│                       │      │                   attacker's responses as
│                       │      │                   coming from the requested server.
│                       │      │                   CWE: CWE-295: Improper Certificate Validation
│                       │      │                   Description: When ECH is rejected, a client verifies the
│                       │      │                   server's certificate
│                       │      │                   against the public name in the ECH configuration, so that it
│                       │      │                    can obtain a
│                       │      │                   corrected configuration, and then aborts the handshake. The
│                       │      │                   server's first
│                       │      │                   message decides whether ECH was accepted. If that message is
│                       │      │                    a
│                       │      │                   HelloRetryRequest which rejects ECH, the OpenSSL client
│                       │      │                   switches certificate
│                       │      │                   verification to the public name but does not treat the
│                       │      │                   rejection as final. A
│                       │      │                   following ServerHello which signals ECH acceptance then
│                       │      │                   causes the client to
│                       │      │                   complete the handshake and report ECH success, while the
│                       │      │                   certificate is still
│                       │      │                   checked against the public name instead of the name the
│                       │      │                   application set with
│                       │      │                   SSL_set1_dnsname(), SSL_set1_host() or
│                       │      │                   X509_VERIFY_PARAM_set1_host().
│                       │      │                   ECH configurations are normally obtained from DNS HTTPS
│                       │      │                   records, which are not
│                       │      │                   authenticated unless DNSSEC is used. An attacker who can
│                       │      │                   forge those records
│                       │      │                   can give the client an ECH configuration for which it holds
│                       │      │                   the private key,
│                       │      │                   with a public name for a domain it controls and holds a
│                       │      │                   valid certificate
│                       │      │                   for. The same forged DNS responses can direct the client to
│                       │      │                   connect to the
│                       │      │                   attacker's own server. That server can then send a
│                       │      │                   HelloRetryRequest that
│                       │      │                   rejects ECH followed by a ServerHello that accepts it, and
│                       │      │                   the client will
│                       │      │                   accept its certificate as authenticating the requested
│                       │      │                   server. The same
│                       │      │                   applies to a client-facing server in a split-mode ECH
│                       │      │                   deployment, which holds
│                       │      │                   the ECH private key and a certificate for the public name
│                       │      │                   but must not be able
│                       │      │                   to impersonate the backend servers.
│                       │      │                   Only TLS clients that are configured to use ECH are
│                       │      │                   affected. Clients that
│                       │      │                   send only GREASE ECH and servers are not affected. ECH
│                       │      │                   support was added in
│                       │      │                   OpenSSL 4.0, it must be explicitly configured by the
│                       │      │                   application, and the
│                       │      │                   attacker must be able to forge DNS responses to the client
│                       │      │                   or otherwise supply
│                       │      │                   it with an ECH configuration. For these reasons this issue
│                       │      │                   was assessed as
│                       │      │                   Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   No FIPS modules are affected by this issue as the affected
│                       │      │                   code is outside
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-295
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 6.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-120665       
│                       │      │                  https://github.com/openssl/openssl/commit/335f8ecac66d8fdb410
│                       │      │                  4f94a41fb81c582cf2de2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/d04683cbb0b31c64674
│                       │      │                  921d5eaee83bccd515144                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120665             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-120665             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.197Z 
│                       │      ╰ LastModifiedDate: 2026-12-07T19:17:29.783Z 
│                       ├ [78] ╭ VulnerabilityID : CVE-2026-120667 
│                       │      ├ PkgID           : openssl-provider-legacy@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl-provider-legacy 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl-provider-legacy@4.0.3-1ubuntu1
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : ff7c8f9f15dfff94 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120667 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:c34d535aa7f3f39b95b82a09b1d570e72835979909a5b4532ddf0
│                       │      │                   e76fa7e22b7 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via heap buffer overflow
│                       │      │                    during ASN.1 re-encoding 
│                       │      ├ Description     : Issue summary: An application that parses a maliciously
│                       │      │                   crafted DER CRL,
│                       │      │                   certificate or CSR from a buffer larger than 4 GiB may
│                       │      │                   trigger a heap buffer
│                       │      │                   overflow when OpenSSL re-encodes the item's cached
│                       │      │                   encoding.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who supplies a crafted CRL,
│                       │      │                   certificate or CSR to
│                       │      │                   an application that parses untrusted DER from a buffer
│                       │      │                   larger than 4 GiB
│                       │      │                   causes a heap out-of-bounds write of attacker-controlled
│                       │      │                   data, crashing the
│                       │      │                   process: Denial of Service.
│                       │      │                   CWE: CWE-787: Out-of-bounds Write
│                       │      │                   Description: ASN1_item_i2d() encodes an item in two passes,
│                       │      │                   sizing the buffer
│                       │      │                   first and writing it second. For an item with a cached DER
│                       │      │                   encoding,
│                       │      │                   ossl_asn1_enc_restore() reports that length through an int
│                       │      │                   while copying the
│                       │      │                   full long. A cached encoding longer than INT_MAX is reported
│                       │      │                    truncated, so the
│                       │      │                   caller allocates a small buffer and the second pass copies
│                       │      │                   the whole span into
│                       │      │                   it.
│                       │      │                   The cache is kept for the signed parts of CRLs, certificates
│                       │      │                    and CSRs. Parsing
│                       │      │                   a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and
│                       │      │                   re-encodes that
│                       │      │                   part, and a CRL inside PKCS#7 or CMS triggers it when the
│                       │      │                   container is parsed.
│                       │      │                   Certificates reach it at the first X509_verify() or
│                       │      │                   extension-cache
│                       │      │                   fingerprint, CSRs at X509_REQ_verify(). The attacker must
│                       │      │                   supply a DER object
│                       │      │                   whose signed part spans more than 2^32 bytes from a buffer
│                       │      │                   of at least 4 GiB,
│                       │      │                   on a platform with a 64-bit long. TLS, the HTTP CRL fetch,
│                       │      │                   the BIO, PEM,
│                       │      │                   decoder and store readers cap input below 4 GiB.
│                       │      │                   The oversized copy runs off the end of the heap mapping and
│                       │      │                   the process dies.
│                       │      │                   Nothing is read out of bounds or returned to the attacker,
│                       │      │                   and the fixed
│                       │      │                   overrun size leaves no partial overwrite to steer.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-787
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-120667       
│                       │      │                  https://github.com/openssl/openssl/commit/8257d58a42033fd7ea4
│                       │      │                  cc439cddcb0c71a879d47                                        
│                       │      │                  https://github.com/openssl/openssl/commit/e70e09fbecc5c1dc2dd
│                       │      │                  159cb63216bf06318e579                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120667             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-120667             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.51Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [79] ╭ VulnerabilityID : CVE-2026-123780 
│                       │      ├ PkgID           : openssl-provider-legacy@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl-provider-legacy 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl-provider-legacy@4.0.3-1ubuntu1
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : ff7c8f9f15dfff94 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-123780 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e724621b214031e8f1a39fb1bf652cfb2aeb069ae0f8d572c10f7
│                       │      │                   a57ab946fd7 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via memory exhaustion
│                       │      │                   from repeated ClientHello messages 
│                       │      ├ Description     : Issue summary: A peer that can make an OpenSSL TLS or DTLS
│                       │      │                   server process
│                       │      │                   repeated ClientHellos on the same connection, causes the
│                       │      │                   server to append
│                       │      │                   every message to a per-connection buffer without any limit.
│                       │      │                   This happens even
│                       │      │                   if the server does not use ECH (Encrypted Client Hello)
│                       │      │                   support.
│                       │      │                   
│                       │      │                   Impact summary: An unauthenticated peer can exhaust a
│                       │      │                   server's memory by
│                       │      │                   sending ClientHellos that the server retains, causing Denial
│                       │      │                    of Service.
│                       │      │                   Servers in their default configuration are affected,
│                       │      │                   including TLS 1.2 only
│                       │      │                   servers. The attacker must send as much data as is retained,
│                       │      │                    and the memory is
│                       │      │                   released when the connection is freed.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: OpenSSL keeps a per-connection copy of the
│                       │      │                   inner ClientHello so
│                       │      │                   that ECH (Encrypted Client Hello) can confirm the handshake.
│                       │      │                    However,
│                       │      │                   the server appends every ClientHello carrying an
│                       │      │                   encrypted_client_hello
│                       │      │                   extension of type inner to that copy, including ones the
│                       │      │                   server goes on
│                       │      │                   to refuse, and the copy is only freed with the connection.
│                       │      │                   Although ECH is only defined for TLS 1.3, this code runs for
│                       │      │                    every ClientHello
│                       │      │                   a server receives, whether or not the server has an ECH
│                       │      │                   configuration and
│                       │      │                   whether or not it supports TLS 1.3. ECH support is built in
│                       │      │                   by default.
│                       │      │                   Any peer that can make a server read one ClientHello after
│                       │      │                   another on the same
│                       │      │                   connection therefore controls how much memory that
│                       │      │                   connection holds. By
│                       │      │                   default a TLS 1.2 or DTLS 1.2 server refuses a
│                       │      │                   client-initiated renegotiation
│                       │      │                   with a warning alert and keeps the connection open, so a
│                       │      │                   client that has
│                       │      │                   completed a handshake can repeat this indefinitely. A DTLS
│                       │      │                   server doing cookie
│                       │      │                   exchange (as openssl s_server -dtls does, and as a DTLS
│                       │      │                   listener created with
│                       │      │                   SSL_new_listener() does by default in OpenSSL 4.1) reads
│                       │      │                   ClientHellos the same
│                       │      │                   way before the peer's address is validated, as does a TLS
│                       │      │                   1.3 server that
│                       │      │                   calls SSL_stateless() repeatedly on one SSL object. Servers
│                       │      │                   using
│                       │      │                   DTLSv1_listen() are not affected by the cookie exchange
│                       │      │                   path, but are affected
│                       │      │                   through renegotiation.
│                       │      │                   Each ClientHello can add up to about 128 KB. The attacker
│                       │      │                   must send as much
│                       │      │                   data as the server retains, so there is no amplification,
│                       │      │                   and the memory is
│                       │      │                   freed when the application frees the connection. Because a
│                       │      │                   single connection
│                       │      │                   can grow without limit and servers in their default
│                       │      │                   configuration are
│                       │      │                   affected, this issue was assessed as Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-123780       
│                       │      │                  https://github.com/openssl/openssl/commit/467a4a7f6095e65eb99
│                       │      │                  25b64493073063c62f03f                                        
│                       │      │                  https://github.com/openssl/openssl/commit/e268c987b15c19e01df
│                       │      │                  b9151fe2083c61be87e40                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-123780             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-123780             
│                       │      ├ PublishedDate   : 2026-12-01T17:17:22.563Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [80] ╭ VulnerabilityID : CVE-2024-56433 
│                       │      ├ PkgID           : passwd@1:4.19.3-2ubuntu2.1 
│                       │      ├ PkgName         : passwd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/passwd@4.19.3-2ubuntu2.1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 27cc25ec250ff701 
│                       │      ├ InstalledVersion: 1:4.19.3-2ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2024-56433 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:75f5695d96e47ebddf600f150316cf915d849567b6bb882a6de58
│                       │      │                   eb2e43c5bf8 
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
│                       │      │                  https://errata.rockylinux.org/RLSA-2025:20559                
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
│                       ├ [81] ╭ VulnerabilityID : CVE-2026-15534 
│                       │      ├ PkgID           : perl-base@5.42.3-1ubuntu0.1 
│                       │      ├ PkgName         : perl-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/perl-base@5.42.3-1ubuntu0.1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : ab266d41469c41a7 
│                       │      ├ InstalledVersion: 5.42.3-1ubuntu0.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-15534 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:98e42bff4d1678459636d1a28e0ec0968c3baf46fb1dbbd72d26a
│                       │      │                   a807ded9fec 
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
│                       ├ [82] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd@261.3-0ubuntu3?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : a89cf99ad37d0661 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:038c13b83cb25c95947523811647bd567c2c4bfcc67305067e147
│                       │      │                   5f8697fa6b5 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [83] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd@261.3-0ubuntu3?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : a89cf99ad37d0661 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:87943402475455bcb846b482bc328f30b6ab0627f2f5d98e2e637
│                       │      │                   4796af2df8f 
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
│                       ├ [84] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-cryptsetup@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-cryptsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-cryptsetup@261.3-0ubuntu3?arch
│                       │      │                  │       =amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 92df076c475ee1dd 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:ae8058f0014ca9e88fe57bd494b255e1f7e6ace939a9c4bc11d26
│                       │      │                   633a677e083 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [85] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-cryptsetup@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-cryptsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-cryptsetup@261.3-0ubuntu3?arch
│                       │      │                  │       =amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 92df076c475ee1dd 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1043d0361026cb5f108b265846c2ff9cb013c0abd0d705bc6803f
│                       │      │                   79d39d0ac14 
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
│                       ├ [86] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-resolved@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-resolved 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-resolved@261.3-0ubuntu3?arch=a
│                       │      │                  │       md64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : bd574202e5500e3c 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:925beb999df5c0adbb1d59d21fec12a33478faa022c6403dad6ac
│                       │      │                   4ba497cb519 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [87] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-resolved@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-resolved 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-resolved@261.3-0ubuntu3?arch=a
│                       │      │                  │       md64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : bd574202e5500e3c 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:c799bd8caa2b169c295cb4eb92e2cc0dd9e2ef9f5cd6338f7c771
│                       │      │                   0465cd6f228 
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
│                       ├ [88] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-sysv@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-sysv 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-sysv@261.3-0ubuntu3?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fc38e9e705f3b713 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1af0b32e8c9edf630be964179a06f5d9b21f5c4cddd23f07e7dad
│                       │      │                   396d322cc91 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [89] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-sysv@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-sysv 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-sysv@261.3-0ubuntu3?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fc38e9e705f3b713 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3efc3d0033c4677255fe558cda3a089a94784fd621df49326aa4d
│                       │      │                   a15f3e48756 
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
│                       ├ [90] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-timesyncd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-timesyncd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-timesyncd@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : cb6c5fc6bfa09331 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:674b996f42fe4d3a42f8c5d7bedaafb4fb75990b269850a034961
│                       │      │                   be3c44cfa48 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [91] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-timesyncd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-timesyncd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-timesyncd@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : cb6c5fc6bfa09331 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:49dd2570d9cf2b3f92bd0ea475e9e6f3ae07cd739b8b90f557ee2
│                       │      │                   17644cd6032 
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
│                       ├ [92] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-tpm@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-tpm 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-tpm@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : e9550519f35f70c1 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e51a5b539bd8f3bff93e27268d77dee7a3919bc7cbdf47fc5759c
│                       │      │                   9af7a4fcfea 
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
│                       │      ├ VendorSeverity   ╭ alma       : 4 
│                       │      │                  ├ oracle-oval: 4 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 4 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                     
│                       │      │                  ──────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:102168             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104032             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:104044             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:109533             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121876        
│                       │      │                  https://bugzilla.redhat.com/2422665                           
│                       │      │                  https://bugzilla.redhat.com/2422812                           
│                       │      │                  https://bugzilla.redhat.com/2482621                           
│                       │      │                  https://bugzilla.redhat.com/2492337                           
│                       │      │                  https://bugzilla.redhat.com/2492355                           
│                       │      │                  https://bugzilla.redhat.com/2492709                           
│                       │      │                  https://bugzilla.redhat.com/2507086                           
│                       │      │                  https://bugzilla.redhat.com/2507093                           
│                       │      │                  https://bugzilla.redhat.com/2507186                           
│                       │      │                  https://bugzilla.redhat.com/2507746                           
│                       │      │                  https://bugzilla.redhat.com/2513163                           
│                       │      │                  https://bugzilla.redhat.com/2513197                           
│                       │      │                  https://bugzilla.redhat.com/2513285                           
│                       │      │                  https://bugzilla.redhat.com/2513385                           
│                       │      │                  https://bugzilla.redhat.com/2513428                           
│                       │      │                  https://bugzilla.redhat.com/2516276                           
│                       │      │                  https://bugzilla.redhat.com/2516561                           
│                       │      │                  https://bugzilla.redhat.com/2516623                           
│                       │      │                  https://bugzilla.redhat.com/2524511                           
│                       │      │                  https://bugzilla.redhat.com/2525427                           
│                       │      │                  https://bugzilla.redhat.com/2525861                           
│                       │      │                  https://bugzilla.redhat.com/2527878                           
│                       │      │                  https://bugzilla.redhat.com/2532101                           
│                       │      │                  https://bugzilla.redhat.com/2535202                           
│                       │      │                  https://bugzilla.redhat.com/2535212                           
│                       │      │                  https://bugzilla.redhat.com/2535215                           
│                       │      │                  https://bugzilla.redhat.com/2535219                           
│                       │      │                  https://bugzilla.redhat.com/2535372                           
│                       │      │                  https://bugzilla.redhat.com/2536143                           
│                       │      │                  https://bugzilla.redhat.com/2536327                           
│                       │      │                  https://bugzilla.redhat.com/2536568                           
│                       │      │                  https://bugzilla.redhat.com/2536769                           
│                       │      │                  https://bugzilla.redhat.com/2541018                           
│                       │      │                  https://bugzilla.redhat.com/2546376                           
│                       │      │                  https://bugzilla.redhat.com/2546414                           
│                       │      │                  https://bugzilla.redhat.com/2558210                           
│                       │      │                  https://bugzilla.redhat.com/2565285                           
│                       │      │                  https://bugzilla.redhat.com/2568632                           
│                       │      │                  https://bugzilla.redhat.com/2576800                           
│                       │      │                  https://bugzilla.redhat.com/2576937                           
│                       │      │                  https://bugzilla.redhat.com/2577577                           
│                       │      │                  https://bugzilla.redhat.com/2586354                           
│                       │      │                  https://bugzilla.redhat.com/2586988                           
│                       │      │                  https://bugzilla.redhat.com/2587230                           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422665           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2422812           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2482621           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492337           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492355           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2492709           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507086           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507093           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507186           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507746           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513163           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513197           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513385           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2513428           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516276           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516561           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2516623           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2524511           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525427           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2525861           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2527878           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2532101           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535202           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535212           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535215           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535219           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2535372           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536143           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536327           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536568           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2536769           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2541018           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546376           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2546414           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2558210           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2565285           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2568632           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576800           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2576937           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2577577           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586354           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2586988           
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2587230           
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68192 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68284 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-138867
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139281
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-139348
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-46119 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52956 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-52957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53236 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64487 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64491 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64526 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-64551 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68125 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68136 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68158 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68160 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-68397 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72029 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-72282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80561 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80710 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80725 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-80755 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89652 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89922 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89932 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89957 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89960 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90049 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90371 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90380 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90398 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-90399 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98050 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98197 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-98282 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99235 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99272 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99419 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99424 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-99659 
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-109533.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:109533                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-121876.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-109533.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121876              
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121876              
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-12-08T04:17:43.97Z 
│                       ├ [93] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-tpm@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-tpm 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-tpm@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : e9550519f35f70c1 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:aa59d4634ecd645ec6ae307638ecce23fe6f11187b2a1f7002d69
│                       │      │                   51235330f7c 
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
│                       ├ [94] ╭ VulnerabilityID : CVE-2026-18477 
│                       │      ├ PkgID           : tar@1.35+dfsg-5ubuntu1 
│                       │      ├ PkgName         : tar 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/tar@1.35%2Bdfsg-5ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 44fb156c8aa724a2 
│                       │      ├ InstalledVersion: 1.35+dfsg-5ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-18477 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7adcb93c100990b79556ba798443e8571d65cd65c077a8e0d9e74
│                       │      │                   712e940923a 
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
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-61581.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:61581                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-18477.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-70390.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-18477              
│                       │      │                  https://ubuntu.com/security/notices/USN-9755-1               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-18477              
│                       │      ├ PublishedDate   : 2026-08-03T17:16:33.897Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T20:17:52.39Z 
│                       ├ [95] ╭ VulnerabilityID : CVE-2026-18508 
│                       │      ├ PkgID           : tar@1.35+dfsg-5ubuntu1 
│                       │      ├ PkgName         : tar 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/tar@1.35%2Bdfsg-5ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 44fb156c8aa724a2 
│                       │      ├ InstalledVersion: 1.35+dfsg-5ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-18508 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:ff7c27ad5d83ab242e3d18e7aa88828e4436a59c0569e01eca76d
│                       │      │                   12a2d1e5e71 
│                       │      ├ Title           : tar: tar: --one-top-level hardlink targets not confined to
│                       │      │                   top-level directory enabling arbitrary file overwrite 
│                       │      ├ Description     : A flaw was found in GNU tar. When extracting an archive with
│                       │      │                    the --one-top-level option, hardlink targets are not
│                       │      │                   confined to the designated top-level directory and may
│                       │      │                   resolve relative to the extraction working directory. A
│                       │      │                   crafted archive can create hardlinks that escape the
│                       │      │                   intended boundary and, when combined with a preexisting
│                       │      │                   symbolic link under the working directory, may allow writing
│                       │      │                    outside that boundary during a single extraction. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 4.4 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4.4 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:50807             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:61581             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:61586             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:61783             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:66018             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:70390             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-18508        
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
│                       │      │                  https://errata.almalinux.org/9/ALSA-2026-61581.html          
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:61581                
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-18508.html             
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-70390.html         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-18508              
│                       │      │                  https://ubuntu.com/security/notices/USN-9755-1               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-18508              
│                       │      ├ PublishedDate   : 2026-08-03T16:16:28.387Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T20:17:52.95Z 
│                       ├ [96] ╭ VulnerabilityID : CVE-2026-76642 
│                       │      ├ PkgID           : util-linux@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : util-linux 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/util-linux@2.42.2-1ubuntu2?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8fc50731715a0b29 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-76642 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:388aa250f39985bfc7f554a8980a25bf9ff7aab600c13ce191ec0
│                       │      │                   8353624c6b0 
│                       │      ├ Title           : util-linux: util-linux: failed external mount helper still
│                       │      │                   runs privileged X-mount post-hooks 
│                       │      ├ Description     : util-linux versions through 2.41.5 and 2.42.2 fail to check
│                       │      │                   mount helper exit status before running post-mount hooks,
│                       │      │                   allowing unprivileged users to execute privileged operations
│                       │      │                    on pre-existing filesystems. Attackers can exploit
│                       │      │                   X-mount.idmap or X-mount.owner hooks to clone filesystems
│                       │      │                   with inherited suid bits or modify target inode permissions
│                       │      │                   after a helper fails, achieving privilege escalation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-390
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 2 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.8 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-76642        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-fdl5c89i6p2y.toml            
│                       │      │                  https://github.com/util-linux/util-linux                     
│                       │      │                                                                               
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L476                                   
│                       │      │                  https://github.com/util-linux/util-linux/blob/v2.42.2/libmoun
│                       │      │                  t/src/context_mount.c#L892                                   
│                       │      │                  https://github.com/util-linux/util-linux/commit/1d14676ea7000
│                       │      │                  3e9f5b2a6a76af0cadb1190411a                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/a15c00a9e545a
│                       │      │                  a8b9cf6ec0f888ff6c7b3eaeedc                                  
│                       │      │                  https://github.com/util-linux/util-linux/commit/f57cea130839c
│                       │      │                  0af8dc0525274267ae4cfd66bbf                                  
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-m25x-3hj9-m26f                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-76642.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-76642              
│                       │      │                                                                               
│                       │      │                  https://www.vulncheck.com/advisories/util-linux-libmount-priv
│                       │      │                  ilege-escalation-via-failed-mount-helper                     
│                       │      ├ PublishedDate   : 2026-09-03T13:06:08.44Z 
│                       │      ╰ LastModifiedDate: 2026-09-24T20:28:01.78Z 
│                       ├ [97] ╭ VulnerabilityID : CVE-2026-78408 
│                       │      ├ PkgID           : util-linux@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : util-linux 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/util-linux@2.42.2-1ubuntu2?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8fc50731715a0b29 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78408 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a9034892141d3646cabf2de44765c58b249235226a49c78c0df49
│                       │      │                   08c220ad4e5 
│                       │      ├ Title           : util-linux: util-linux: nsenter --join-cgroup leaks root
│                       │      │                   cgroup migration authority 
│                       │      ├ Description     : The nsenter --join-cgroup option opens the target
│                       │      │                   cgroup.procs file as root and leaves that file descriptor
│                       │      │                   open across later namespace and credential changes and
│                       │      │                   across execve(). Because the kernel checks later cgroup
│                       │      │                   migrations using the credentials from the original open, a
│                       │      │                   program run in an attacker-controlled target can inherit
│                       │      │                   root's ability to move host processes between cgroups. After
│                       │      │                    a privileged operator uses --join-cgroup against that
│                       │      │                   target, an unprivileged user can migrate and terminate
│                       │      │                   unrelated root processes. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-775
│                       │      ├ VendorSeverity   ╭ alma        : 3 
│                       │      │                  ├ amazon      : 3 
│                       │      │                  ├ azure       : 3 
│                       │      │                  ├ bottlerocket: 3 
│                       │      │                  ├ oracle-oval : 3 
│                       │      │                  ├ photon      : 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ├ rocky       : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:N/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408 
│                       │      │                  http://www.openwall.com/lists/oss-security/2026/09/05/2      
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78408        
│                       │      │                  https://bugzilla.redhat.com/2454956                          
│                       │      │                  https://bugzilla.redhat.com/2494101                          
│                       │      │                  https://bugzilla.redhat.com/2519646                          
│                       │      │                  https://bugzilla.redhat.com/2519647                          
│                       │      │                  https://bugzilla.redhat.com/2519648                          
│                       │      │                  https://bugzilla.redhat.com/2521999                          
│                       │      │                  https://bugzilla.redhat.com/2522497                          
│                       │      │                  https://bugzilla.redhat.com/2522684                          
│                       │      │                  https://bugzilla.redhat.com/2552551                          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                       │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                       │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                       │      │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                       │      │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-mrtb6gutu299.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-55fx-f4gg-cfhj                                          
│                       │      │                  https://linux.oracle.com/cve/CVE-2026-78408.html             
│                       │      │                                                                               
│                       │      │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78408              
│                       │      │                                                                               
│                       │      │                  https://ubuntu.com/security/notices/USN-9444-1               
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78408              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.687Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T18:19:58.54Z 
│                       ├ [98] ╭ VulnerabilityID : CVE-2026-78409 
│                       │      ├ PkgID           : util-linux@2.42.2-1ubuntu2 
│                       │      ├ PkgName         : util-linux 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/util-linux@2.42.2-1ubuntu2?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8fc50731715a0b29 
│                       │      ├ InstalledVersion: 2.42.2-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                       │      │                  │         335f7809d886286f6ca4 
│                       │      │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                       │      │                            edd10ffd02eb6d592530 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78409 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0e1c751b349e2e01aa27b39573fce0c79d0a77b91f86ac9cb9570
│                       │      │                   43e6412162c 
│                       │      ├ Title           : util-linux: util-linux: X-mount.subdir detached-tree
│                       │      │                   resolution can escape via intermediate symlinks 
│                       │      ├ Description     : The X-mount.subdir option uses a detached-tree fast path on
│                       │      │                   Linux 6.15 and later and passes the configured subdirectory
│                       │      │                   to open_tree() with AT_SYMLINK_NOFOLLOW. That flag does not
│                       │      │                   stop intermediate symlink traversal or keep resolution
│                       │      │                   inside the newly mounted filesystem. A local unprivileged
│                       │      │                   user with an fstab-authorized X-mount.subdir entry can
│                       │      │                   attach a host path at the intended mountpoint. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                 
│                       │      │                  ──────
│                       │      │                  CWE-59
│                       │      ├ VendorSeverity   ╭ bottlerocket: 3 
│                       │      │                  ├ redhat      : 3 
│                       │      │                  ╰ ubuntu      : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78409 
│                       │      │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-78409        
│                       │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522607          
│                       │      │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                       │      │                  /develop/advisories/18.0.0/BRSA-ohdd8mq75jp1.toml            
│                       │      │                  https://github.com/util-linux/util-linux/security/advisories/
│                       │      │                  GHSA-8f2p-47x3-43mv                                          
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78409              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78409              
│                       │      ├ PublishedDate   : 2026-09-02T16:17:23.833Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:18:00.067Z 
│                       ╰ [99] ╭ VulnerabilityID : CVE-2026-78410 
│                              ├ PkgID           : util-linux@2.42.2-1ubuntu2 
│                              ├ PkgName         : util-linux 
│                              ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/util-linux@2.42.2-1ubuntu2?arch=amd64&
│                              │                  │       distro=ubuntu-26.10 
│                              │                  ╰ UID : 8fc50731715a0b29 
│                              ├ InstalledVersion: 2.42.2-1ubuntu2 
│                              ├ Status          : affected 
│                              ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa
│                              │                  │         335f7809d886286f6ca4 
│                              │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996e
│                              │                            edd10ffd02eb6d592530 
│                              ├ SeveritySource  : ubuntu 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78410 
│                              ├ DataSource       ╭ ID  : ubuntu 
│                              │                  ├ Name: Ubuntu CVE Tracker 
│                              │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                              ├ Fingerprint     : sha256:327feaa015a1b4d2cb754cb3bcc16813202d63f555dd6579b8b95
│                              │                   ce08d1f47aa 
│                              ├ Title           : util-linux: util-linux: restricted bind mounts do not pin
│                              │                   the source, allowing X-mount.owner/group/mode redirection 
│                              ├ Description     : A flaw was found in util-linux. Restricted bind mounts take
│                              │                   the source path from fstab but do not pin that source before
│                              │                    the privileged mount. A local unprivileged user who can
│                              │                   replace the authorized source or a writable ancestor can
│                              │                   redirect SUID mount(8) to bind another host directory. If
│                              │                   the fstab entry also sets X-mount.owner, X-mount.group, or
│                              │                   X-mount.mode, root then changes ownership or mode on that
│                              │                   redirected inode. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                  
│                              │                  ───────
│                              │                  CWE-367
│                              ├ VendorSeverity   ╭ alma        : 3 
│                              │                  ├ amazon      : 3 
│                              │                  ├ azure       : 3 
│                              │                  ├ bottlerocket: 3 
│                              │                  ├ oracle-oval : 3 
│                              │                  ├ photon      : 3 
│                              │                  ├ redhat      : 3 
│                              │                  ├ rocky       : 3 
│                              │                  ╰ ubuntu      : 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                              │                           │           /A:H 
│                              │                           ╰ V3Score : 7.8 
│                              ├ References                                                                    
│                              │                  ─────────────────────────────────────────────────────────────
│                              │                  http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410 
│                              │                  https://access.redhat.com/errata/RHSA-2026:105061            
│                              │                  https://access.redhat.com/errata/RHSA-2026:63162             
│                              │                  https://access.redhat.com/errata/RHSA-2026:93461             
│                              │                  https://access.redhat.com/errata/RHSA-2026:95365             
│                              │                  https://access.redhat.com/security/cve/CVE-2026-78410        
│                              │                  https://bugzilla.redhat.com/2454956                          
│                              │                  https://bugzilla.redhat.com/2494101                          
│                              │                  https://bugzilla.redhat.com/2519646                          
│                              │                  https://bugzilla.redhat.com/2519647                          
│                              │                  https://bugzilla.redhat.com/2519648                          
│                              │                  https://bugzilla.redhat.com/2521999                          
│                              │                  https://bugzilla.redhat.com/2522497                          
│                              │                  https://bugzilla.redhat.com/2522684                          
│                              │                  https://bugzilla.redhat.com/2552551                          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2454956          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2494101          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519646          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519647          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2519648          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2521999          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522497          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2522684          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2552551          
│                              │                  https://creativecommons.org/licenses/by/4.0/                 
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-13595
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27456
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53613
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53614
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53615
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-76642
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78408
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78410
│                              │                  https://errata.almalinux.org/10/ALSA-2026-93461.html         
│                              │                  https://errata.rockylinux.org/RLSA-2026:93461                
│                              │                  https://github.com/bottlerocket-os/bottlerocket-core-kit/blob
│                              │                  /develop/advisories/18.0.0/BRSA-ldtjz3bcx3qo.toml            
│                              │                  https://github.com/util-linux/util-linux/security/advisories/
│                              │                  GHSA-rh77-686x-2f2m                                          
│                              │                  https://linux.oracle.com/cve/CVE-2026-78410.html             
│                              │                                                                               
│                              │                  https://linux.oracle.com/errata/ELSA-2026-93461.html         
│                              │                                                                               
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78410              
│                              │                                                                               
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-78410              
│                              ├ PublishedDate   : 2026-09-02T16:17:23.983Z 
│                              ╰ LastModifiedDate: 2026-11-30T18:19:58.773Z 
├ [1] ╭ Target  : Java 
│     ├ Class   : lang-pkgs 
│     ├ Type    : jar 
│     ╰ Packages 
╰ [2] ╭ Target         : usr/bin/pebble 
      ├ Class          : lang-pkgs 
      ├ Type           : gobinary 
      ├ Packages        
      ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-97054 
                        │     ├ VendorIDs                    
                        │     │                  ────────────
                        │     │                  GO-2026-6859
                        │     ├ PkgID           : stdlib@v1.27.3 
                        │     ├ PkgName         : stdlib 
                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                        │     │                  ╰ UID : e374b4c8f0056732 
                        │     ├ InstalledVersion: v1.27.3 
                        │     ├ FixedVersion    : 1.26.11, 1.27.4 
                        │     ├ Status          : fixed 
                        │     ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa3
                        │     │                  │         35f7809d886286f6ca4 
                        │     │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996ee
                        │     │                            dd10ffd02eb6d592530 
                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97054 
                        │     ├ DataSource       ╭ ID  : govulndb 
                        │     │                  ├ Name: The Go Vulnerability Database 
                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
                        │     ├ Fingerprint     : sha256:0035b9e3df418a83c58273a7feb4715c3bc1218a65ebd7b7f6d9ef
                        │     │                   217760a440 
                        │     ├ Title           : net/http: golang: net/http: Denial of Service via race
                        │     │                   condition when handling oversized HTTP/1 requests 
                        │     ├ Description     : For HTTP/1 servers, when MaxBytesReader's limit is exceeded,
                        │     │                   "Connection: close" header is automatically set without
                        │     │                   synchronization, which might race with another header being
                        │     │                   set explicitly in the server handler. As a result, an HTTP/1
                        │     │                   server that utilizes MaxBytesReader or MaxBytesHandler can
                        │     │                   crash due to runtime panic if its handler reads the request
                        │     │                   body concurrently with writing the response header. 
                        │     ├ Severity        : MEDIUM 
                        │     ├ CweIDs                  
                        │     │                  ───────
                        │     │                  CWE-362
                        │     │                  CWE-820
                        │     ├ VendorSeverity   ╭ alma       : 2 
                        │     │                  ├ amazon     : 3 
                        │     │                  ├ bitnami    : 2 
                        │     │                  ├ oracle-oval: 2 
                        │     │                  ├ photon     : 2 
                        │     │                  ├ redhat     : 2 
                        │     │                  ╰ rocky      : 2 
                        │     ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
                        │     │                  │         │           /A:H 
                        │     │                  │         ╰ V3Score : 5.9 
                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
                        │     │                            │           /A:H 
                        │     │                            ╰ V3Score : 5.9 
                        │     ├ References                                                                    
                        │     │                  ─────────────────────────────────────────────────────────────
                        │     │                  https://access.redhat.com/errata/RHSA-2026:102586            
                        │     │                  https://access.redhat.com/security/cve/CVE-2026-97054        
                        │     │                  https://bugzilla.redhat.com/2571442                          
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-53612
                        │     │                  https://bugzilla.redhat.com/2571444                          
                        │     │                  https://bugzilla.redhat.com/2571445                          
                        │     │                  https://bugzilla.redhat.com/2571446                          
                        │     │                  https://bugzilla.redhat.com/2571447                          
                        │     │                  https://bugzilla.redhat.com/2571448                          
                        │     │                  https://bugzilla.redhat.com/2571449                          
                        │     │                  https://bugzilla.redhat.com/2571450                          
                        │     │                  https://bugzilla.redhat.com/2571451                          
                        │     │                  https://bugzilla.redhat.com/2571452                          
                        │     │                  https://bugzilla.redhat.com/2571453                          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571442          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571443          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571444          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571445          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571446          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571447          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571448          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571449          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571450          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571451          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571452          
                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571453          
                        │     │                  https://creativecommons.org/licenses/by/4.0/                 
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97033
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97034
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97035
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97036
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97037
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97038
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97039
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97040
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97041
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97042
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97043
                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97054
                        │     │                  https://errata.almalinux.org/9/ALSA-2026-102586.html         
                        │     │                  https://errata.rockylinux.org/RLSA-2026:102586               
                        │     │                  https://go.dev/cl/862185                                     
                        │     │                  https://go.dev/issue/82563                                   
                        │     │                  https://groups.google.com/g/golang-announce/c/iY8TY0wWgbM    
                        │     │                  https://linux.oracle.com/cve/CVE-2026-97054.html             
                        │     │                  https://linux.oracle.com/errata/ELSA-2026-102592.html        
                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97054              
                        │     │                  https://pkg.go.dev/vuln/GO-2026-6859                         
                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-97054              
                        │     ├ PublishedDate   : 2026-11-11T05:19:58.943Z 
                        │     ╰ LastModifiedDate: 2026-11-16T16:17:56.29Z 
                        ├ [1] ╭ VulnerabilityID : CVE-2026-97044 
                        │     ├ VendorIDs                    
                        │     │                  ────────────
                        │     │                  GO-2026-7051
                        │     ├ PkgID           : stdlib@v1.27.3 
                        │     ├ PkgName         : stdlib 
                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                        │     │                  ╰ UID : e374b4c8f0056732 
                        │     ├ InstalledVersion: v1.27.3 
                        │     ├ FixedVersion    : 1.26.12, 1.27.5 
                        │     ├ Status          : fixed 
                        │     ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa3
                        │     │                  │         35f7809d886286f6ca4 
                        │     │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996ee
                        │     │                            dd10ffd02eb6d592530 
                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97044 
                        │     ├ DataSource       ╭ ID  : govulndb 
                        │     │                  ├ Name: The Go Vulnerability Database 
                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
                        │     ├ Fingerprint     : sha256:9c19782b28a97a83dd09d700bf39c2c0eea7de53defd674721b9fc
                        │     │                   fa933b937b 
                        │     ├ Title           : [x/net/idna, net/http: excessive CPU consumption in IDNA
                        │     │                   processing] 
                        │     ├ Description     : Conversion of Unicode hostnames to ASCII did not limit the
                        │     │                   maximum size of DNS labels, resulting in potential excessive
                        │     │                   CPU consumption while processing a long, invalid hostname.
                        │     │                   IDNA processing now checks the length of labels for validity
                        │     │                   before conversion. 
                        │     ├ Severity        : UNKNOWN 
                        │     ╰ References                                                                
                        │                        ─────────────────────────────────────────────────────────
                        │                        https://advisory.echohq.com/cve/CVE-2026-97044           
                        │                        https://go.dev/cl/851666                                 
                        │                        https://go.dev/cl/851765                                 
                        │                        https://go.dev/cl/868821                                 
                        │                        https://go.dev/cl/868822                                 
                        │                        https://go.dev/issue/82374                               
                        │                        https://groups.google.com/g/golang-announce/c/m-SiZ8ZdQyI
                        │                        https://pkg.go.dev/vuln/GO-2026-7051                     
                        ├ [2] ╭ VulnerabilityID : CVE-2026-97047 
                        │     ├ VendorIDs                    
                        │     │                  ────────────
                        │     │                  GO-2026-7052
                        │     ├ PkgID           : stdlib@v1.27.3 
                        │     ├ PkgName         : stdlib 
                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                        │     │                  ╰ UID : e374b4c8f0056732 
                        │     ├ InstalledVersion: v1.27.3 
                        │     ├ FixedVersion    : 1.26.12, 1.27.5 
                        │     ├ Status          : fixed 
                        │     ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa3
                        │     │                  │         35f7809d886286f6ca4 
                        │     │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996ee
                        │     │                            dd10ffd02eb6d592530 
                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97047 
                        │     ├ DataSource       ╭ ID  : govulndb 
                        │     │                  ├ Name: The Go Vulnerability Database 
                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
                        │     ├ Fingerprint     : sha256:9b31ac52e27da8c4d8124a627e106135d13d664f32793551f527b1
                        │     │                   f2def55e01 
                        │     ├ Title           : [http2: avoid O(N^2) in trailer deduplication] 
                        │     ├ Description     : A malicious backend returning a very large number of trailers
                        │     │                    could cause excessive consumption in ReverseProxy, due to
                        │     │                   inefficient trailer deduplication in the net/http server. The
                        │     │                    server now handles deduplication of large numbers of
                        │     │                   trailers more efficiently. 
                        │     ├ Severity        : UNKNOWN 
                        │     ╰ References                                                                
                        │                        ─────────────────────────────────────────────────────────
                        │                        https://advisory.echohq.com/cve/CVE-2026-97047           
                        │                        https://go.dev/cl/862201                                 
                        │                        https://go.dev/cl/868107                                 
                        │                        https://go.dev/cl/868481                                 
                        │                        https://go.dev/cl/868821                                 
                        │                        https://go.dev/issue/82948                               
                        │                        https://groups.google.com/g/golang-announce/c/m-SiZ8ZdQyI
                        │                        https://pkg.go.dev/vuln/GO-2026-7052                     
                        ├ [3] ╭ VulnerabilityID : CVE-2026-97048 
                        │     ├ VendorIDs                    
                        │     │                  ────────────
                        │     │                  GO-2026-7037
                        │     ├ PkgID           : stdlib@v1.27.3 
                        │     ├ PkgName         : stdlib 
                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                        │     │                  ╰ UID : e374b4c8f0056732 
                        │     ├ InstalledVersion: v1.27.3 
                        │     ├ FixedVersion    : 1.26.12, 1.27.5 
                        │     ├ Status          : fixed 
                        │     ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa3
                        │     │                  │         35f7809d886286f6ca4 
                        │     │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996ee
                        │     │                            dd10ffd02eb6d592530 
                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97048 
                        │     ├ DataSource       ╭ ID  : govulndb 
                        │     │                  ├ Name: The Go Vulnerability Database 
                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
                        │     ├ Fingerprint     : sha256:d81a35ed66f6afa00584e558ee13a2d82f4b300f45d02a9631e22e
                        │     │                   684391f9f3 
                        │     ├ Title           : [all: avoid excessive allocations in MIME media type decoding] 
                        │     ├ Description     : A maliciously-crafted Content-Type or Content-Disposition
                        │     │                   header could cause excessive allocations in parsing, by
                        │     │                   including large numbers of unused RFC 2231 continuation
                        │     │                   parameters. This affects net/http.Request form parsing,
                        │     │                   net/http/httputil.ReverseProxy, and mime/multipart.Reader. 
                        │     ├ Severity        : UNKNOWN 
                        │     ╰ References                                                                
                        │                        ─────────────────────────────────────────────────────────
                        │                        https://go.dev/cl/870223                                 
                        │                        https://go.dev/issue/83243                               
                        │                        https://groups.google.com/g/golang-announce/c/m-SiZ8ZdQyI
                        │                        https://pkg.go.dev/vuln/GO-2026-7037                     
                        ├ [4] ╭ VulnerabilityID : CVE-2026-97049 
                        │     ├ VendorIDs                    
                        │     │                  ────────────
                        │     │                  GO-2026-7039
                        │     ├ PkgID           : stdlib@v1.27.3 
                        │     ├ PkgName         : stdlib 
                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                        │     │                  ╰ UID : e374b4c8f0056732 
                        │     ├ InstalledVersion: v1.27.3 
                        │     ├ FixedVersion    : 1.26.12, 1.27.5 
                        │     ├ Status          : fixed 
                        │     ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa3
                        │     │                  │         35f7809d886286f6ca4 
                        │     │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996ee
                        │     │                            dd10ffd02eb6d592530 
                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97049 
                        │     ├ DataSource       ╭ ID  : govulndb 
                        │     │                  ├ Name: The Go Vulnerability Database 
                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
                        │     ├ Fingerprint     : sha256:0aea19d36164d1e75deaf3a1a833d8841ce21ee5842df5132ce124
                        │     │                   a110ec6f9b 
                        │     ├ Title           : [mime/multipart: don't pin a large content-disposition header] 
                        │     ├ Description     : A Content-Disposition header containing a small field and/or
                        │     │                   file name in a long header value (filled with spaces or other
                        │     │                    parameters) pinned the entire header in memory while only
                        │     │                   counting the field and file name against parsing limits. 
                        │     ├ Severity        : UNKNOWN 
                        │     ╰ References                                                                
                        │                        ─────────────────────────────────────────────────────────
                        │                        https://go.dev/cl/870224                                 
                        │                        https://go.dev/issue/83244                               
                        │                        https://groups.google.com/g/golang-announce/c/m-SiZ8ZdQyI
                        │                        https://pkg.go.dev/vuln/GO-2026-7039                     
                        ├ [5] ╭ VulnerabilityID : CVE-2026-97050 
                        │     ├ VendorIDs                    
                        │     │                  ────────────
                        │     │                  GO-2026-7038
                        │     ├ PkgID           : stdlib@v1.27.3 
                        │     ├ PkgName         : stdlib 
                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                        │     │                  ╰ UID : e374b4c8f0056732 
                        │     ├ InstalledVersion: v1.27.3 
                        │     ├ FixedVersion    : 1.27.5 
                        │     ├ Status          : fixed 
                        │     ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa3
                        │     │                  │         35f7809d886286f6ca4 
                        │     │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996ee
                        │     │                            dd10ffd02eb6d592530 
                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97050 
                        │     ├ DataSource       ╭ ID  : govulndb 
                        │     │                  ├ Name: The Go Vulnerability Database 
                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
                        │     ├ Fingerprint     : sha256:56e8ec21665107e6b997b56712c1242f557845b14c8ac01d195462
                        │     │                   77b591eedb 
                        │     ├ Title           : Excessive memory consumption from unused JSON errors in
                        │     │                   decoding in encoding/json 
                        │     ├ Description     : When using the ReportErrorsWithLegacySemantics(true) option
                        │     │                   (always set by encoding/json, off by default in
                        │     │                   encoding/json/v2), a malicious input could cause decoding to
                        │     │                   construct a large number of error values, leading to CPU
                        │     │                   and/or memory consumption disproportionate to the input
                        │     │                   size. 
                        │     ├ Severity        : UNKNOWN 
                        │     ╰ References                                                                
                        │                        ─────────────────────────────────────────────────────────
                        │                        https://go.dev/cl/870225                                 
                        │                        https://go.dev/cl/871243                                 
                        │                        https://go.dev/issue/83251                               
                        │                        https://groups.google.com/g/golang-announce/c/m-SiZ8ZdQyI
                        │                        https://pkg.go.dev/vuln/GO-2026-7038                     
                        ╰ [6] ╭ VulnerabilityID : CVE-2026-97053 
                              ├ VendorIDs                    
                              │                  ────────────
                              │                  GO-2026-7049
                              ├ PkgID           : stdlib@v1.27.3 
                              ├ PkgName         : stdlib 
                              ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                              │                  ╰ UID : e374b4c8f0056732 
                              ├ InstalledVersion: v1.27.3 
                              ├ FixedVersion    : 1.26.12, 1.27.5 
                              ├ Status          : fixed 
                              ├ Layer            ╭ Digest: sha256:ba710a5cff9930f5f8421c22bca9fdd96d9c92bdeffa3
                              │                  │         35f7809d886286f6ca4 
                              │                  ╰ DiffID: sha256:fd3df0e19f806960b2da6d1890657ea44fb435b9996ee
                              │                            dd10ffd02eb6d592530 
                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97053 
                              ├ DataSource       ╭ ID  : govulndb 
                              │                  ├ Name: The Go Vulnerability Database 
                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
                              ├ Fingerprint     : sha256:518e3b51e4b3a85edd294d54e8fd7d959afe9b5001d535a66cb349
                              │                   ff6f848ae5 
                              ├ Title           : [net/http: avoid using HTTP/2 for proxy connections] 
                              ├ Description     : Under certain circumstances, an HTTPS proxy could observe the
                              │                    content of HTTPS requests sent by a net/http client. If the
                              │                   client is configured to use an https:// proxy, and the client
                              │                    sends an unencrypted HTTP request to some target host via
                              │                   the proxy, the encrypted connection to the proxy was
                              │                   improperly placed in the client connection pool under the
                              │                   address of the target host. A subsequent encrypted HTTPS
                              │                   request to that target would then be sent directly to the
                              │                   proxy. 
                              ├ Severity        : UNKNOWN 
                              ╰ References                                                                
                                                 ─────────────────────────────────────────────────────────
                                                 https://go.dev/cl/865664                                 
                                                 https://go.dev/cl/865947                                 
                                                 https://go.dev/cl/867325                                 
                                                 https://go.dev/issue/83349                               
                                                 https://groups.google.com/g/golang-announce/c/m-SiZ8ZdQyI
                                                 https://pkg.go.dev/vuln/GO-2026-7049                     
```
