```yaml
╭ [0] ╭ Target         : openaf/ojobrt:nightly (alpine 3.24.4) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:386e68151b3561013ceea83589a1d504a96cef3041099a590ca4a
│                       │      │                   e30f72228e4 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-552
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://fluidattacks.com/advisories/pulp                     
│                       │      │                  https://gitlab.alpinelinux.org/alpine/aports/-/blob/064636742
│                       │      │                  36653aa3ba0795479b04675c29e668c/main/busybox/httpd.initd     
│                       │      │                  https://gitlab.alpinelinux.org/alpine/aports/-/commit/670c4c3
│                       │      │                  32e98ff2e88db95867c088c82161d1cf5                            
│                       │      │                  https://pkgs.alpinelinux.org/package/edge/main/x86_64/busybox
│                       │      │                  -extras-openrc                                               
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e74f127c86cae71a000e6db745856c8d77a5bb6bf59ea9b7f0088
│                       │      │                   2de5b362608 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-552
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://fluidattacks.com/advisories/pulp                     
│                       │      │                  https://gitlab.alpinelinux.org/alpine/aports/-/blob/064636742
│                       │      │                  36653aa3ba0795479b04675c29e668c/main/busybox/httpd.initd     
│                       │      │                  https://gitlab.alpinelinux.org/alpine/aports/-/commit/670c4c3
│                       │      │                  32e98ff2e88db95867c088c82161d1cf5                            
│                       │      │                  https://pkgs.alpinelinux.org/package/edge/main/x86_64/busybox
│                       │      │                  -extras-openrc                                               
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 42d36a5505a16919 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:731d85f707503a24398834caa3ba51f04326ea7d1a14b47b762a0
│                       │      │                   703c2d70467 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107494       
│                       │      │                  https://github.com/advisories/GHSA-9x26-7724-x23j            
│                       │      │                  https://github.com/openssl/openssl/commit/734c6cd7444bdbf589b
│                       │      │                  fec917e47598c1b21ddd3                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c94e74a0d6273109ac8
│                       │      │                  6ad98ce42354c60499d1d                                        
│                       │      │                  https://github.com/openssl/openssl/commit/dec00b87a89e8f81cef
│                       │      │                  0e50cbbecdfad4d377849                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33544                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107494             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107494             
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 42d36a5505a16919 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8a8af44491693dd85cbf2990bb5f4e4e9c585eee7c4846229c295
│                       │      │                   d11b7a259ca 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-401
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-124709       
│                       │      │                  https://github.com/advisories/GHSA-v2xh-2vwr-xq7g            
│                       │      │                  https://github.com/openssl/openssl/commit/22291a6af12f158fbb1
│                       │      │                  3bfbd572a33dbdbf290d2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/ead311df1037e7994a6
│                       │      │                  d86c7e862d71ad59c52c7                                        
│                       │      │                  https://github.com/openssl/openssl/commit/f3acb0a332804674147
│                       │      │                  9482c51cec815839e1b05                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124709             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261117.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-124709             
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 42d36a5505a16919 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7d4d75a15e495d691bfc38b28c958f0eb79a2ff6b0cc69fd4f7a9
│                       │      │                   f7ecc9bfb60 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-407
│                       │      │                  CWE-400
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121482       
│                       │      │                  https://github.com/advisories/GHSA-frqh-hqg8-j36v            
│                       │      │                  https://github.com/openssl/openssl/commit/14a9f9ad6e8a17437fb
│                       │      │                  75545f33e4fc56e9d41f6                                        
│                       │      │                  https://github.com/openssl/openssl/commit/468c287cf451a834b37
│                       │      │                  0b69ab321b8ffdfac23aa                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c37874e29c43e86f5ed
│                       │      │                  94d02275f1c31cf68afb3                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33546                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121482             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121482             
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 42d36a5505a16919 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:580f183cbecbebbaa86ab2955414f3b3a2688ce8d13fdf122ba05
│                       │      │                   11655f708c7 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84786        
│                       │      │                  https://github.com/advisories/GHSA-fwhc-6r4g-7gqw            
│                       │      │                  https://github.com/openssl/openssl/commit/1ad851363d5b8588b0d
│                       │      │                  40edcc045fd633e93f0c2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/a7e57082ccb27330a42
│                       │      │                  f5f116a4e125b13bdcfef                                        
│                       │      │                  https://github.com/openssl/openssl/commit/fecc9ee387f3be48afd
│                       │      │                  aced3aeef243dc1566aab                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33634                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84786              
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84786              
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 42d36a5505a16919 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:895ff00bfef227b32faee9e7b0e9d80917dab3980f7f270150a37
│                       │      │                   7b893bbf0d1 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107493       
│                       │      │                  https://github.com/advisories/GHSA-jvvm-vvmf-jf3r            
│                       │      │                  https://github.com/openssl/openssl/commit/0486dfadfec558e1808
│                       │      │                  f59d35a8d79e541c4e7d7                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c57a5ccf0c060755b54
│                       │      │                  94a6870922b7c6cdd7dd8                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c8f6d04f8e6d40b1bf8
│                       │      │                  3334e4a2ec9daf5943a3d                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107493             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261117.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107493             
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 42d36a5505a16919 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:dd5f2be2511f28c0f067e158428764190dab55575db0d0a10f063
│                       │      │                   d43c655cfa6 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84785        
│                       │      │                  https://github.com/advisories/GHSA-p7pj-vwgw-498c            
│                       │      │                  https://github.com/openssl/openssl/commit/05bfccf68184665b989
│                       │      │                  dc7001fc5f1f885f84194                                        
│                       │      │                  https://github.com/openssl/openssl/commit/7a14b6e410c88136588
│                       │      │                  1596231ea6f88e7d27c6e                                        
│                       │      │                  https://github.com/openssl/openssl/commit/fead004f52d6e5efffa
│                       │      │                  62019ea451218c0aa79e9                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84785              
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84785              
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 42d36a5505a16919 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5b3fd864c2670ef47a1f99b5122a387806462b5f3afe85f3987e3
│                       │      │                   d4c9b946fca 
│                       │      ├ Title           : [AES-SIV Silently Ignores Additional Authenticated Data
│                       │      │                   Supplied After Plaintext] 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-345
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://github.com/advisories/GHSA-jmxr-64pp-4vfg            
│                       │      │                  https://github.com/openssl/openssl/commit/429ed93eed02e337ac2
│                       │      │                  60d45a583353edab40070                                        
│                       │      │                  https://github.com/openssl/openssl/commit/a35cd3a5625b83643e4
│                       │      │                  896115683cc12f39a8df6                                        
│                       │      │                  https://github.com/openssl/openssl/commit/d48c5f13ade12430eb6
│                       │      │                  ada25224ba04261310c41                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120666             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T17:17:20.363Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : acfa3e6ea87fad24 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:968ef66c86c32ae98c091b1ad1623953290338c11fa3b4ca3c16b
│                       │      │                   14ff5c16b9b 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107494       
│                       │      │                  https://github.com/advisories/GHSA-9x26-7724-x23j            
│                       │      │                  https://github.com/openssl/openssl/commit/734c6cd7444bdbf589b
│                       │      │                  fec917e47598c1b21ddd3                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c94e74a0d6273109ac8
│                       │      │                  6ad98ce42354c60499d1d                                        
│                       │      │                  https://github.com/openssl/openssl/commit/dec00b87a89e8f81cef
│                       │      │                  0e50cbbecdfad4d377849                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33544                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107494             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107494             
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : acfa3e6ea87fad24 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9b7fce805deaed31c8cbe00fba1ae166aed6b252468319b4446d4
│                       │      │                   9d85018d2f7 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-401
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-124709       
│                       │      │                  https://github.com/advisories/GHSA-v2xh-2vwr-xq7g            
│                       │      │                  https://github.com/openssl/openssl/commit/22291a6af12f158fbb1
│                       │      │                  3bfbd572a33dbdbf290d2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/ead311df1037e7994a6
│                       │      │                  d86c7e862d71ad59c52c7                                        
│                       │      │                  https://github.com/openssl/openssl/commit/f3acb0a332804674147
│                       │      │                  9482c51cec815839e1b05                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124709             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261117.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-124709             
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : acfa3e6ea87fad24 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:321de811927f4e404aa92ee5c0681e2e5eed190fdb045acdc03f1
│                       │      │                   5a36f28b15d 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-407
│                       │      │                  CWE-400
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121482       
│                       │      │                  https://github.com/advisories/GHSA-frqh-hqg8-j36v            
│                       │      │                  https://github.com/openssl/openssl/commit/14a9f9ad6e8a17437fb
│                       │      │                  75545f33e4fc56e9d41f6                                        
│                       │      │                  https://github.com/openssl/openssl/commit/468c287cf451a834b37
│                       │      │                  0b69ab321b8ffdfac23aa                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c37874e29c43e86f5ed
│                       │      │                  94d02275f1c31cf68afb3                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33546                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121482             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121482             
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : acfa3e6ea87fad24 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:855b23b56aedcb52ef9b35273778f5ec873960f84ef951b8c0810
│                       │      │                   71856769a52 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84786        
│                       │      │                  https://github.com/advisories/GHSA-fwhc-6r4g-7gqw            
│                       │      │                  https://github.com/openssl/openssl/commit/1ad851363d5b8588b0d
│                       │      │                  40edcc045fd633e93f0c2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/a7e57082ccb27330a42
│                       │      │                  f5f116a4e125b13bdcfef                                        
│                       │      │                  https://github.com/openssl/openssl/commit/fecc9ee387f3be48afd
│                       │      │                  aced3aeef243dc1566aab                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33634                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84786              
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84786              
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : acfa3e6ea87fad24 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6c07a65e8aa6d3391b2b303175337dc667b1d99e376988de77c6c
│                       │      │                   6acf75dc3d8 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107493       
│                       │      │                  https://github.com/advisories/GHSA-jvvm-vvmf-jf3r            
│                       │      │                  https://github.com/openssl/openssl/commit/0486dfadfec558e1808
│                       │      │                  f59d35a8d79e541c4e7d7                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c57a5ccf0c060755b54
│                       │      │                  94a6870922b7c6cdd7dd8                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c8f6d04f8e6d40b1bf8
│                       │      │                  3334e4a2ec9daf5943a3d                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107493             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261117.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107493             
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : acfa3e6ea87fad24 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:14dbae09f5a9ae714f91825e578ae1dde036052d76f8ed14eccc7
│                       │      │                   676dc3cb4ea 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84785        
│                       │      │                  https://github.com/advisories/GHSA-p7pj-vwgw-498c            
│                       │      │                  https://github.com/openssl/openssl/commit/05bfccf68184665b989
│                       │      │                  dc7001fc5f1f885f84194                                        
│                       │      │                  https://github.com/openssl/openssl/commit/7a14b6e410c88136588
│                       │      │                  1596231ea6f88e7d27c6e                                        
│                       │      │                  https://github.com/openssl/openssl/commit/fead004f52d6e5efffa
│                       │      │                  62019ea451218c0aa79e9                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84785              
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84785              
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : acfa3e6ea87fad24 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:071b0d10c471f54e50d4d90bae8c5a1d82a0b8b36b7c8d8198cfe
│                       │      │                   0ef18b0c24c 
│                       │      ├ Title           : [AES-SIV Silently Ignores Additional Authenticated Data
│                       │      │                   Supplied After Plaintext] 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-345
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://github.com/advisories/GHSA-jmxr-64pp-4vfg            
│                       │      │                  https://github.com/openssl/openssl/commit/429ed93eed02e337ac2
│                       │      │                  60d45a583353edab40070                                        
│                       │      │                  https://github.com/openssl/openssl/commit/a35cd3a5625b83643e4
│                       │      │                  896115683cc12f39a8df6                                        
│                       │      │                  https://github.com/openssl/openssl/commit/d48c5f13ade12430eb6
│                       │      │                  ada25224ba04261310c41                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120666             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T17:17:20.363Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : e6d7a6210cf41dfc 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:14c9941a74bd9a325ab74f11841a08637adfac1d00e2abde4236b
│                       │      │                   65b0f59ad86 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107494       
│                       │      │                  https://github.com/advisories/GHSA-9x26-7724-x23j            
│                       │      │                  https://github.com/openssl/openssl/commit/734c6cd7444bdbf589b
│                       │      │                  fec917e47598c1b21ddd3                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c94e74a0d6273109ac8
│                       │      │                  6ad98ce42354c60499d1d                                        
│                       │      │                  https://github.com/openssl/openssl/commit/dec00b87a89e8f81cef
│                       │      │                  0e50cbbecdfad4d377849                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33544                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107494             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107494             
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : e6d7a6210cf41dfc 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0daebc5050fc6445017f8183f7e5f95f96033244595c45a5aafba
│                       │      │                   eca610c57e6 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-401
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-124709       
│                       │      │                  https://github.com/advisories/GHSA-v2xh-2vwr-xq7g            
│                       │      │                  https://github.com/openssl/openssl/commit/22291a6af12f158fbb1
│                       │      │                  3bfbd572a33dbdbf290d2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/ead311df1037e7994a6
│                       │      │                  d86c7e862d71ad59c52c7                                        
│                       │      │                  https://github.com/openssl/openssl/commit/f3acb0a332804674147
│                       │      │                  9482c51cec815839e1b05                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124709             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261117.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-124709             
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : e6d7a6210cf41dfc 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d315b9983e092dcc2a7f76e4ca2651d592313695c7017a5e0a520
│                       │      │                   6aac16b9d50 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-407
│                       │      │                  CWE-400
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-121482       
│                       │      │                  https://github.com/advisories/GHSA-frqh-hqg8-j36v            
│                       │      │                  https://github.com/openssl/openssl/commit/14a9f9ad6e8a17437fb
│                       │      │                  75545f33e4fc56e9d41f6                                        
│                       │      │                  https://github.com/openssl/openssl/commit/468c287cf451a834b37
│                       │      │                  0b69ab321b8ffdfac23aa                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c37874e29c43e86f5ed
│                       │      │                  94d02275f1c31cf68afb3                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33546                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-121482             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-121482             
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : e6d7a6210cf41dfc 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0d163f03a9793e1027860f09952706f8ef668aae77f0c532ef8fc
│                       │      │                   d6dd37acee2 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-476
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84786        
│                       │      │                  https://github.com/advisories/GHSA-fwhc-6r4g-7gqw            
│                       │      │                  https://github.com/openssl/openssl/commit/1ad851363d5b8588b0d
│                       │      │                  40edcc045fd633e93f0c2                                        
│                       │      │                  https://github.com/openssl/openssl/commit/a7e57082ccb27330a42
│                       │      │                  f5f116a4e125b13bdcfef                                        
│                       │      │                  https://github.com/openssl/openssl/commit/fecc9ee387f3be48afd
│                       │      │                  aced3aeef243dc1566aab                                        
│                       │      │                  https://github.com/openssl/openssl/pull/33634                
│                       │      │                                                                               
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84786              
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84786              
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : e6d7a6210cf41dfc 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9e96e8297c16f178b0e7bc21b764f028be30c727253fd29f96947
│                       │      │                   4b1b5c336f7 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-107493       
│                       │      │                  https://github.com/advisories/GHSA-jvvm-vvmf-jf3r            
│                       │      │                  https://github.com/openssl/openssl/commit/0486dfadfec558e1808
│                       │      │                  f59d35a8d79e541c4e7d7                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c57a5ccf0c060755b54
│                       │      │                  94a6870922b7c6cdd7dd8                                        
│                       │      │                  https://github.com/openssl/openssl/commit/c8f6d04f8e6d40b1bf8
│                       │      │                  3334e4a2ec9daf5943a3d                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107493             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261117.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-107493             
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : e6d7a6210cf41dfc 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0b49ba27815443beadcff8bbb087ccea6c29e62464933be56dec8
│                       │      │                   40478b23e39 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-770
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-84785        
│                       │      │                  https://github.com/advisories/GHSA-p7pj-vwgw-498c            
│                       │      │                  https://github.com/openssl/openssl/commit/05bfccf68184665b989
│                       │      │                  dc7001fc5f1f885f84194                                        
│                       │      │                  https://github.com/openssl/openssl/commit/7a14b6e410c88136588
│                       │      │                  1596231ea6f88e7d27c6e                                        
│                       │      │                  https://github.com/openssl/openssl/commit/fead004f52d6e5efffa
│                       │      │                  62019ea451218c0aa79e9                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84785              
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261124.txt         
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84785              
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : e6d7a6210cf41dfc 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:acd734b98bf5b7aea84659164396835b6d1a5e4dc06613250d3fb
│                       │      │                   055d667a4d5 
│                       │      ├ Title           : [AES-SIV Silently Ignores Additional Authenticated Data
│                       │      │                   Supplied After Plaintext] 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-345
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://github.com/advisories/GHSA-jmxr-64pp-4vfg            
│                       │      │                  https://github.com/openssl/openssl/commit/429ed93eed02e337ac2
│                       │      │                  60d45a583353edab40070                                        
│                       │      │                  https://github.com/openssl/openssl/commit/a35cd3a5625b83643e4
│                       │      │                  896115683cc12f39a8df6                                        
│                       │      │                  https://github.com/openssl/openssl/commit/d48c5f13ade12430eb6
│                       │      │                  ada25224ba04261310c41                                        
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-120666             
│                       │      │                                                                               
│                       │      │                  https://openssl-library.org/news/secadv/20261201.txt         
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T17:17:20.363Z 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : 6f442197b414e09b 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                       │      │                  │         ecd147400e666fb2988e 
│                       │      │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                       │      │                            37644f74f5a461028210 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:426823531bef74f1197ecb989e1640320c39bc4b1367a87442e8a
│                       │      │                   cb22b92527a 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-552
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  https://fluidattacks.com/advisories/pulp                     
│                       │      │                  https://gitlab.alpinelinux.org/alpine/aports/-/blob/064636742
│                       │      │                  36653aa3ba0795479b04675c29e668c/main/busybox/httpd.initd     
│                       │      │                  https://gitlab.alpinelinux.org/alpine/aports/-/commit/670c4c3
│                       │      │                  32e98ff2e88db95867c088c82161d1cf5                            
│                       │      │                  https://pkgs.alpinelinux.org/package/edge/main/x86_64/busybox
│                       │      │                  -extras-openrc                                               
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ╰ [24] ╭ VulnerabilityID : CVE-2026-4738 
│                              ├ PkgID           : zlib@1.3.2-r1 
│                              ├ PkgName         : zlib 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.24.4 
│                              │                  ╰ UID : a36f4f741c6a4024 
│                              ├ InstalledVersion: 1.3.2-r1 
│                              ├ FixedVersion    : 1.4-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:991aa3e56cf518cdb3770235d8920e05c31d557857c6
│                              │                  │         ecd147400e666fb2988e 
│                              │                  ╰ DiffID: sha256:73963ef8ffb5af7ebbe9eab9150237d0ff68657fdf7b
│                              │                            37644f74f5a461028210 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:afcf93a50bd25430dbffffd1553742fbbb8fccaf017d6a691ae3c
│                              │                   0aa8a582cd0 
│                              ├ Title           : Improper Restriction of Operations within the Bounds of a
│                              │                   Memory Buffe ... 
│                              ├ Description     : Improper Restriction of Operations within the Bounds of a
│                              │                   Memory Buffer vulnerability in OSGeo gdal
│                              │                   (frmts/zlib/contrib/infback9 modules). This vulnerability is
│                              │                    associated with program files inftree9.C‎.
│                              │                   
│                              │                   This issue affects gdal: before 3.11.0. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                  
│                              │                  ───────
│                              │                  CWE-119
│                              ├ VendorSeverity   ╭ bitnami: 4 
│                              │                  ├ julia  : 4 
│                              │                  ╰ ubuntu : 2 
│                              ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                              │                  │         │            /VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y
│                              │                  │         │            /R:U/V:C/RE:L/U:Amber 
│                              │                  │         ╰ V40Score : 9.4 
│                              │                  ╰ julia   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                              │                            │            /VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y
│                              │                            │            /R:U/V:C/RE:L/U:Amber 
│                              │                            ╰ V40Score : 9.4 
│                              ├ References                                                        
│                              │                  ─────────────────────────────────────────────────
│                              │                  https://github.com/OSGeo/gdal/pull/12244         
│                              │                  https://github.com/advisories/GHSA-hp6p-5qh5-w9fj
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-4738   
│                              │                  https://ubuntu.com/security/notices/USN-9224-1   
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-4738   
│                              ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                              ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
