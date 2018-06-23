Download a Reference Policy Release
===================================

## Dependencies

[Red Hat Enterprise Linux](http://www.redhat.com/rhel),
[CentOS](https://www.centos.org),
[Fedora](http://fedoraproject.org),
[Gentoo](http://hardened.gentoo.org/selinux), and
[Debian](http://www.debian.org) systems are already based on Reference
Policy; thus, these systems have all required dependencies.

### Build dependencies

Reference Policy has the following build-time dependencies for modular
policies:

-   Checkpolicy 2.6 or higher
-   Policycoreutils 2.6 or higher
-   Libsepol 2.7 or higher
-   Libsemanage 2.6 or higher
-   Python 2.6 or higher (only required to regenerate config files and documentation)

Reference Policy has the following build-time dependencies for
monolithic policies:

-   Checkpolicy 2.6 or higher
-   Libsepol 2.6 or higher
-   Python 2.6 or higher (only required to regenerate config files and documentation)
-   gcc

### Run-time dependencies

Reference Policy has the following run-time dependencies:

-   Kernel that can support at least a version 16 policy, or higher for
    standard TE-only policy
-   Kernel that can support at least a version 19 policy, or higher for
    MLS or MCS policy

# Current Release

| **File** | **SHA256SUM** |
| --- | --- |
| [refpolicy-2.20180114.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20180114.tar.bz2) | e826f7d7f899a548e538964487e9fc1bc67ca94756ebdce0bfb6532b4eb0d06b |

# Previous Releases

| **File** | **SHA256SUM** |
| --- | --- |
| [refpolicy-2.20170805.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20170805.tar.bz2) | 045709f5e44199f402149b31c6aab9666bdb1540a5c5ed0312a46c90dedfa52d |
| [refpolicy-2.20170204.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20170204.tar.bz2) | 5e4daee61d89dfdc8c7bf369f81c99845931e337916dc6401e301c5de57ea336 |
| [refpolicy-2.20161023-1.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20161023-1.tar.bz2) | f056de551c17bbbd2775dfa63a94434538548c90ed1e0f0b6c2be6bf9b123e4f |
| [refpolicy-2.20141203.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20141203.tar.bz2) | f438209c430d8a2d4ddcbe4bdd3edb46f6af7dc4913637af0b73c635e40c1522 |
| [refpolicy-2.20140311.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20140311.tar.bz2) | f69437db95548c78a5dec44c236397146b144153149009ea554d2e536e5436f7 |
| [refpolicy-2.20130424.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20130424.tar.bz2) | 6039ba854f244a39dc727cc7db25632f7b933bb271c803772d754d4354f5aef4 |
| [refpolicy-2.20120725.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20120725.tar.bz2) | 7cd46ed908a4001368e6509d93e306ec6c9af2bfa6b70db88c9eaaefe257c635 |
| [refpolicy-2.20120215.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20120215.tar.bz2) | 6df77faf62f73bd1f6e3bfca3fa2f77cdfd2cada94a7dcc4816ed9bbcf3545dc |
| [refpolicy-2.20110726.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20110726.tar.bz2) | 8159b7535aa0f805510e4e3504b1317d7083b227f0ef3df51c6f002ed70ecedb |

| **File** | **MD5SUM** |
| --- | --- |
| [refpolicy-2.20101213.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20101213.tar.bz2) | 260a9fea8893734d1818d1ed22d748b1 |
| [refpolicy-2.20100524.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20100524.tar.bz2) | c257b118ad404539600e9f71711467b7 |
| [refpolicy-2.20091117.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20091117.tar.bz2) | 679f1ef00a6f9af170e5e358f5c44e63 |
| [refpolicy-2.20090730.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20090730.tar.bz2) | 16f80a278df219fe7308e0c925822bf5 |
| [refpolicy-2.20081210.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-2.20081210.tar.bz2) | 1c2996051ab0912dbfab4998c8edb1d8 |
| [refpolicy-20081014.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20081014.tar.bz2) | 72ed40ac829048ddead4b7c064cedebe |
| [refpolicy-20080702.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20080702.tar.bz2) | 9457ab2722aa3cc9e6661a200ea582b7 |
| [refpolicy-20080402.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20080402.tar.bz2) | 99d7359e5967fa4707472dbbb31b99be |
| [refpolicy-20071214.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20071214.tar.bz2) | 63ec05e97e5ce914c73a459d1929cad5 |
| [refpolicy-20070928.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20070928.tar.bz2) | a74953fe5c25a2629855b52906fc9c69 |
| [refpolicy-20070629.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20070629.tar.bz2) | 8762233602b1e660636373102e6f6db4 |
| [refpolicy-20070417.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20070417.tar.bz2) | 6d34764580b8e29175ef278f1df87baa |
| [refpolicy-20061212.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20061212.tar.bz2) | a08ee36892348bc4370db55452505879 |
| [refpolicy-20061018.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20061018.tar.bz2) | 84e417d2510ee92b31a89f9fc97d750d |
| [refpolicy-20060307.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20060307.tar.bz2) | 37e1d4125304485b17bb7731f62d6bab |
| [refpolicy-20060117.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20060117.tar.bz2) | c7ba9b2a2baec7c1e716f4cf628e7534 |
| [refpolicy-20051207.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20051207.tar.bz2) | 91512759ff39065b5f9fc8894190ebbd |
| [refpolicy-20051019.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20051019.tar.bz2) | bac2ec06bc821a09cd07506a603de762 |
| [refpolicy-20050922.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20050922.tar.bz2) | a33bd0b85c7d6578c831fb55b0c39dc5 |
| [refpolicy-20050907.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20050907.tar.bz2) | 99470ca84798ad8bf09c8d1847583ea4 |
| [refpolicy-20050826.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20050826.tar.bz2) | 05b2b8614749f9be90dd446054427bce |
| [refpolicy-20050802.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20050802.tar.bz2) | e0639ddc6e1f6393a31a1f87eb0ca4ae |
| [refpolicy-20050707.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20050707.tar.bz2) | 1a42fefea00a4173f46d65049714be97 |
| [refpolicy-20050615.tar.bz2](https://raw.githubusercontent.com/wiki/SELinuxProject/refpolicy/files/refpolicy-20050615.tar.bz2) | 8b50ab1a2ab99ecde90119039530e864 |
