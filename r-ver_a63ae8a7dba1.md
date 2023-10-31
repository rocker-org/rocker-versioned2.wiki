a63ae8a7dba1
================
2023-10-31 14:48:24 UTC

- [Image info](#image-info)
  - [Platforms](#platforms)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)

*This report was generated from
[`ea4f9f8`](https://github.com/rocker-org/rocker-versioned2/tree/ea4f9f882a1562d7443eb06326e43517d3802395),
and based on the amd64 architecture image.*

## Image info

| name          | value                                                                                                                                                                                                                |
|:--------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID       | `sha256:a63ae8a7dba14e26a9b3ef6d15238e85ed0b01d0a022086ec9b1f4c821129b2f`                                                                                                                                            |
| RepoTags      | `rocker/r-ver:4`, `rocker/r-ver:4.3`, `rocker/r-ver:4.3.2`, `rocker/r-ver:latest`, `ghcr.io/rocker-org/r-ver:4`, `ghcr.io/rocker-org/r-ver:4.3`, `ghcr.io/rocker-org/r-ver:4.3.2`, `ghcr.io/rocker-org/r-ver:latest` |
| RepoDigests   | `rocker/r-ver@sha256:cadfc14b9f6d72649b3b7db79d4f4d53b70fe4e848b72f16bfb3fafa74bf356a`, `ghcr.io/rocker-org/r-ver@sha256:cadfc14b9f6d72649b3b7db79d4f4d53b70fe4e848b72f16bfb3fafa74bf356a`                           |
| ImageSource   | <https://github.com/rocker-org/rocker-versioned2>                                                                                                                                                                    |
| ImageRevision | ea4f9f882a1562d7443eb06326e43517d3802395                                                                                                                                                                             |
| BaseImage     | `docker.io/library/ubuntu:jammy`                                                                                                                                                                                     |
| CreatedTime   | 2023-10-31T10:27:43.86688296Z                                                                                                                                                                                        |
| Size          | 833MB                                                                                                                                                                                                                |
| Env           | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.3.2, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://packagemanager.posit.co/cran/__linux__/jammy/latest>, LANG=en_US.UTF-8        |
| ExposedPorts  |                                                                                                                                                                                                                      |
| Entrypoint    |                                                                                                                                                                                                                      |
| Cmd           | \["R"\]                                                                                                                                                                                                              |

You can install this image with a command with a RepoDigests, like the
following:

``` shell
docker pull rocker/r-ver@sha256:cadfc14b9f6d72649b3b7db79d4f4d53b70fe4e848b72f16bfb3fafa74bf356a
```

### Platforms

The digests for each platform are as follows.

| platform    | RepoDigests                                                                                        |
|:------------|:---------------------------------------------------------------------------------------------------|
| linux/amd64 | `docker.io/rocker/r-ver@sha256:3f13ed75b45d69ef3563b5995e613b26f19c8dad21df3046e11cc25dbb562cd6`   |
| linux/arm64 | `docker.io/rocker/r-ver@sha256:1f8e3164604990d68aff9f56a2b7a28cd7e900baeeaaaea452f361cb28189bb6`   |
| linux/amd64 | `ghcr.io/rocker-org/r-ver@sha256:3f13ed75b45d69ef3563b5995e613b26f19c8dad21df3046e11cc25dbb562cd6` |
| linux/arm64 | `ghcr.io/rocker-org/r-ver@sha256:1f8e3164604990d68aff9f56a2b7a28cd7e900baeeaaaea452f361cb28189bb6` |

## Installed packages

### apt packages

| package                   | version                                 |
|:--------------------------|:----------------------------------------|
| adduser                   | 3.118ubuntu5                            |
| apt                       | 2.4.10                                  |
| base-files                | 12ubuntu4.4                             |
| base-passwd               | 3.5.52build1                            |
| bash                      | 5.1-6ubuntu1                            |
| bash-completion           | 1:2.11-5ubuntu1                         |
| binutils                  | 2.38-4ubuntu2.3                         |
| binutils-common           | 2.38-4ubuntu2.3                         |
| binutils-x86-64-linux-gnu | 2.38-4ubuntu2.3                         |
| bsdutils                  | 1:2.37.2-4ubuntu3                       |
| ca-certificates           | 20230311ubuntu0.22.04.1                 |
| coreutils                 | 8.32-4.1ubuntu1                         |
| cpp                       | 4:11.2.0-1ubuntu1                       |
| cpp-11                    | 11.4.0-1ubuntu1~22.04                   |
| dash                      | 0.5.11+git20210903+057cd650a4ed-3build1 |
| debconf                   | 1.5.79ubuntu1                           |
| debianutils               | 5.5-1ubuntu2                            |
| diffutils                 | 1:3.8-0ubuntu2                          |
| dpkg                      | 1.21.1ubuntu2.2                         |
| e2fsprogs                 | 1.46.5-2ubuntu1.1                       |
| file                      | 1:5.41-3ubuntu0.1                       |
| findutils                 | 4.8.0-1ubuntu3                          |
| fontconfig                | 2.13.1-4.2ubuntu5                       |
| fontconfig-config         | 2.13.1-4.2ubuntu5                       |
| fonts-texgyre             | 20180621-3.1                            |
| freeglut3                 | 2.8.1-6                                 |
| g++                       | 4:11.2.0-1ubuntu1                       |
| g++-11                    | 11.4.0-1ubuntu1~22.04                   |
| gcc                       | 4:11.2.0-1ubuntu1                       |
| gcc-11                    | 11.4.0-1ubuntu1~22.04                   |
| gcc-11-base               | 11.4.0-1ubuntu1~22.04                   |
| gcc-12-base               | 12.3.0-1ubuntu1~22.04                   |
| gfortran                  | 4:11.2.0-1ubuntu1                       |
| gfortran-11               | 11.4.0-1ubuntu1~22.04                   |
| gpgv                      | 2.2.27-3ubuntu2.1                       |
| grep                      | 3.7-1build1                             |
| gsfonts                   | 1:8.11+urwcyr1.0.7~pre44-4.5            |
| gzip                      | 1.10-4ubuntu4.1                         |
| hostname                  | 3.23ubuntu2                             |
| init-system-helpers       | 1.62                                    |
| libacl1                   | 2.3.1-1                                 |
| libapt-pkg6.0             | 2.4.10                                  |
| libasan6                  | 11.4.0-1ubuntu1~22.04                   |
| libatomic1                | 12.3.0-1ubuntu1~22.04                   |
| libattr1                  | 1:2.5.1-1build1                         |
| libaudit-common           | 1:3.0.7-1build1                         |
| libaudit1                 | 1:3.0.7-1build1                         |
| libbinutils               | 2.38-4ubuntu2.3                         |
| libblas-dev               | 3.10.0-2ubuntu1                         |
| libblas3                  | 3.10.0-2ubuntu1                         |
| libblkid1                 | 2.37.2-4ubuntu3                         |
| libbrotli1                | 1.0.9-2build6                           |
| libbsd0                   | 0.11.5-1                                |
| libbz2-1.0                | 1.0.8-5build1                           |
| libbz2-ocaml              | 0.7.0-1build1                           |
| libc-bin                  | 2.35-0ubuntu3.4                         |
| libc-dev-bin              | 2.35-0ubuntu3.4                         |
| libc6                     | 2.35-0ubuntu3.4                         |
| libc6-dev                 | 2.35-0ubuntu3.4                         |
| libcairo2                 | 1.16.0-5ubuntu2                         |
| libcap-ng0                | 0.7.9-2.2build3                         |
| libcap2                   | 1:2.44-1ubuntu0.22.04.1                 |
| libcc1-0                  | 12.3.0-1ubuntu1~22.04                   |
| libcom-err2               | 1.46.5-2ubuntu1.1                       |
| libcrypt-dev              | 1:4.4.27-1                              |
| libcrypt1                 | 1:4.4.27-1                              |
| libctf-nobfd0             | 2.38-4ubuntu2.3                         |
| libctf0                   | 2.38-4ubuntu2.3                         |
| libcurl4                  | 7.81.0-1ubuntu1.14                      |
| libdatrie1                | 0.2.13-2                                |
| libdb5.3                  | 5.3.28+dfsg1-0.8ubuntu3                 |
| libdebconfclient0         | 0.261ubuntu1                            |
| libdeflate0               | 1.10-2                                  |
| libdrm-amdgpu1            | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-common             | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-intel1             | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-nouveau2           | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm-radeon1            | 2.4.113-2~ubuntu0.22.04.1               |
| libdrm2                   | 2.4.113-2~ubuntu0.22.04.1               |
| libedit2                  | 3.1-20210910-1build1                    |
| libelf1                   | 0.186-1build1                           |
| libexpat1                 | 2.4.7-1ubuntu0.2                        |
| libext2fs2                | 1.46.5-2ubuntu1.1                       |
| libffi8                   | 3.4.2-4                                 |
| libfontconfig1            | 2.13.1-4.2ubuntu5                       |
| libfreetype6              | 2.11.1+dfsg-1ubuntu0.2                  |
| libfribidi0               | 1.0.8-2ubuntu3.1                        |
| libgcc-11-dev             | 11.4.0-1ubuntu1~22.04                   |
| libgcc-s1                 | 12.3.0-1ubuntu1~22.04                   |
| libgcrypt20               | 1.9.4-3ubuntu3                          |
| libgfortran-11-dev        | 11.4.0-1ubuntu1~22.04                   |
| libgfortran5              | 12.3.0-1ubuntu1~22.04                   |
| libgl1                    | 1.4.0-1                                 |
| libgl1-mesa-dri           | 23.0.4-0ubuntu1~22.04.1                 |
| libglapi-mesa             | 23.0.4-0ubuntu1~22.04.1                 |
| libglib2.0-0              | 2.72.4-0ubuntu2.2                       |
| libglib2.0-data           | 2.72.4-0ubuntu2.2                       |
| libglvnd0                 | 1.4.0-1                                 |
| libglx-mesa0              | 23.0.4-0ubuntu1~22.04.1                 |
| libglx0                   | 1.4.0-1                                 |
| libgmp10                  | 2:6.2.1+dfsg-3ubuntu1                   |
| libgnutls30               | 3.7.3-4ubuntu1.2                        |
| libgomp1                  | 12.3.0-1ubuntu1~22.04                   |
| libgpg-error0             | 1.43-3                                  |
| libgraphite2-3            | 1.3.14-1build2                          |
| libgssapi-krb5-2          | 1.19.2-2ubuntu0.2                       |
| libharfbuzz0b             | 2.7.4-1ubuntu3.1                        |
| libhogweed6               | 3.7.3-1build2                           |
| libicu70                  | 70.1-2                                  |
| libidn2-0                 | 2.3.2-2build1                           |
| libisl23                  | 0.24-2build1                            |
| libitm1                   | 12.3.0-1ubuntu1~22.04                   |
| libjbig0                  | 2.1-3.1ubuntu0.22.04.1                  |
| libjpeg-turbo-progs       | 2.1.2-0ubuntu1                          |
| libjpeg-turbo-test        | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8            | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8-dbg        | 2.1.2-0ubuntu1                          |
| libjpeg-turbo8-dev        | 2.1.2-0ubuntu1                          |
| libjpeg8                  | 8c-2ubuntu10                            |
| libk5crypto3              | 1.19.2-2ubuntu0.2                       |
| libkeyutils1              | 1.6.1-2ubuntu3                          |
| libkrb5-3                 | 1.19.2-2ubuntu0.2                       |
| libkrb5support0           | 1.19.2-2ubuntu0.2                       |
| liblapack-dev             | 3.10.0-2ubuntu1                         |
| liblapack3                | 3.10.0-2ubuntu1                         |
| libldap-2.5-0             | 2.5.16+dfsg-0ubuntu0.22.04.1            |
| libllvm15                 | 1:15.0.7-0ubuntu0.22.04.3               |
| liblsan0                  | 12.3.0-1ubuntu1~22.04                   |
| liblz4-1                  | 1.9.3-2build2                           |
| liblzma-doc               | 5.2.5-2ubuntu1                          |
| liblzma5                  | 5.2.5-2ubuntu1                          |
| libmagic-mgc              | 1:5.41-3ubuntu0.1                       |
| libmagic1                 | 1:5.41-3ubuntu0.1                       |
| libmd0                    | 1.0.4-1build1                           |
| libmount1                 | 2.37.2-4ubuntu3                         |
| libmpc3                   | 1.2.1-2build1                           |
| libmpfr6                  | 4.1.0-3build3                           |
| libncurses6               | 6.3-2ubuntu0.1                          |
| libncursesw6              | 6.3-2ubuntu0.1                          |
| libnettle8                | 3.7.3-1build2                           |
| libnghttp2-14             | 1.43.0-1build3                          |
| libnsl-dev                | 1.3.0-2build2                           |
| libnsl2                   | 1.3.0-2build2                           |
| libopenblas-dev           | 0.3.20+ds-1                             |
| libopenblas-pthread-dev   | 0.3.20+ds-1                             |
| libopenblas0              | 0.3.20+ds-1                             |
| libopenblas0-pthread      | 0.3.20+ds-1                             |
| libp11-kit0               | 0.24.0-6build1                          |
| libpam-modules            | 1.4.0-11ubuntu2.3                       |
| libpam-modules-bin        | 1.4.0-11ubuntu2.3                       |
| libpam-runtime            | 1.4.0-11ubuntu2.3                       |
| libpam0g                  | 1.4.0-11ubuntu2.3                       |
| libpango-1.0-0            | 1.50.6+ds-2ubuntu1                      |
| libpangocairo-1.0-0       | 1.50.6+ds-2ubuntu1                      |
| libpangoft2-1.0-0         | 1.50.6+ds-2ubuntu1                      |
| libpciaccess0             | 0.16-3                                  |
| libpcre2-16-0             | 10.39-3ubuntu0.1                        |
| libpcre2-32-0             | 10.39-3ubuntu0.1                        |
| libpcre2-8-0              | 10.39-3ubuntu0.1                        |
| libpcre2-posix3           | 10.39-3ubuntu0.1                        |
| libpcre3                  | 2:8.39-13ubuntu0.22.04.1                |
| libpixman-1-0             | 0.40.0-1ubuntu0.22.04.1                 |
| libpng16-16               | 1.6.37-3build5                          |
| libprocps8                | 2:3.3.17-6ubuntu2                       |
| libpsl5                   | 0.21.0-1.2build2                        |
| libquadmath0              | 12.3.0-1ubuntu1~22.04                   |
| libreadline8              | 8.1.2-1                                 |
| librtmp1                  | 2.4+20151223.gitfa8646d.1-2build4       |
| libsasl2-2                | 2.1.27+dfsg2-3ubuntu1.2                 |
| libsasl2-modules-db       | 2.1.27+dfsg2-3ubuntu1.2                 |
| libseccomp2               | 2.5.3-2ubuntu2                          |
| libselinux1               | 3.3-1build2                             |
| libsemanage-common        | 3.3-1build2                             |
| libsemanage2              | 3.3-1build2                             |
| libsensors-config         | 1:3.6.0-7ubuntu1                        |
| libsensors5               | 1:3.6.0-7ubuntu1                        |
| libsepol2                 | 3.3-1build1                             |
| libsmartcols1             | 2.37.2-4ubuntu3                         |
| libss2                    | 1.46.5-2ubuntu1.1                       |
| libssh-4                  | 0.9.6-2ubuntu0.22.04.1                  |
| libssl3                   | 3.0.2-0ubuntu1.10                       |
| libstdc++-11-dev          | 11.4.0-1ubuntu1~22.04                   |
| libstdc++6                | 12.3.0-1ubuntu1~22.04                   |
| libsystemd0               | 249.11-0ubuntu3.10                      |
| libtasn1-6                | 4.18.0-4build1                          |
| libthai-data              | 0.1.29-1build1                          |
| libthai0                  | 0.1.29-1build1                          |
| libtiff-doc               | 4.3.0-6ubuntu0.6                        |
| libtiff-opengl            | 4.3.0-6ubuntu0.6                        |
| libtiff-tools             | 4.3.0-6ubuntu0.6                        |
| libtiff5                  | 4.3.0-6ubuntu0.6                        |
| libtiffxx5                | 4.3.0-6ubuntu0.6                        |
| libtinfo6                 | 6.3-2ubuntu0.1                          |
| libtirpc-common           | 1.3.2-2ubuntu0.1                        |
| libtirpc-dev              | 1.3.2-2ubuntu0.1                        |
| libtirpc3                 | 1.3.2-2ubuntu0.1                        |
| libtsan0                  | 11.4.0-1ubuntu1~22.04                   |
| libturbojpeg              | 2.1.2-0ubuntu1                          |
| libubsan1                 | 12.3.0-1ubuntu1~22.04                   |
| libudev1                  | 249.11-0ubuntu3.10                      |
| libunistring2             | 1.0-1                                   |
| libuuid1                  | 2.37.2-4ubuntu3                         |
| libwebp7                  | 1.2.2-2ubuntu0.22.04.2                  |
| libx11-6                  | 2:1.7.5-1ubuntu0.3                      |
| libx11-data               | 2:1.7.5-1ubuntu0.3                      |
| libx11-xcb1               | 2:1.7.5-1ubuntu0.3                      |
| libxau6                   | 1:1.0.9-1build5                         |
| libxcb-dri2-0             | 1.14-3ubuntu3                           |
| libxcb-dri3-0             | 1.14-3ubuntu3                           |
| libxcb-glx0               | 1.14-3ubuntu3                           |
| libxcb-present0           | 1.14-3ubuntu3                           |
| libxcb-randr0             | 1.14-3ubuntu3                           |
| libxcb-render0            | 1.14-3ubuntu3                           |
| libxcb-shm0               | 1.14-3ubuntu3                           |
| libxcb-sync1              | 1.14-3ubuntu3                           |
| libxcb-xfixes0            | 1.14-3ubuntu3                           |
| libxcb1                   | 1.14-3ubuntu3                           |
| libxdmcp6                 | 1:1.1.3-0ubuntu5                        |
| libxext6                  | 2:1.3.4-1build1                         |
| libxfixes3                | 1:6.0.0-1                               |
| libxi6                    | 2:1.8-1build1                           |
| libxml2                   | 2.9.13+dfsg-1ubuntu0.3                  |
| libxrender1               | 1:0.9.10-1build4                        |
| libxshmfence1             | 1.3-1build4                             |
| libxxf86vm1               | 1:1.1.4-1build3                         |
| libxxhash0                | 0.8.1-1                                 |
| libzstd1                  | 1.4.8+dfsg-3build1                      |
| linux-libc-dev            | 5.15.0-88.98                            |
| locales                   | 2.35-0ubuntu3.4                         |
| login                     | 1:4.8.1-2ubuntu2.1                      |
| logsave                   | 1.46.5-2ubuntu1.1                       |
| lsb-base                  | 11.1.0ubuntu4                           |
| make                      | 4.3-4.1build1                           |
| mawk                      | 1.3.4.20200120-3                        |
| mount                     | 2.37.2-4ubuntu3                         |
| ncurses-base              | 6.3-2ubuntu0.1                          |
| ncurses-bin               | 6.3-2ubuntu0.1                          |
| ocaml-base                | 4.13.1-3ubuntu1                         |
| openssl                   | 3.0.2-0ubuntu1.12                       |
| passwd                    | 1:4.8.1-2ubuntu2.1                      |
| perl-base                 | 5.34.0-3ubuntu1.2                       |
| procps                    | 2:3.3.17-6ubuntu2                       |
| readline-common           | 8.1.2-1                                 |
| rpcsvc-proto              | 1.4.2-0ubuntu6                          |
| sed                       | 4.8-1ubuntu2                            |
| sensible-utils            | 0.0.17                                  |
| sysvinit-utils            | 3.01-1ubuntu1                           |
| tar                       | 1.34+dfsg-1ubuntu0.1.22.04.1            |
| tzdata                    | 2023c-0ubuntu0.22.04.2                  |
| ubuntu-keyring            | 2021.03.26                              |
| ucf                       | 3.0043                                  |
| unzip                     | 6.0-26ubuntu3.1                         |
| usrmerge                  | 25ubuntu2                               |
| util-linux                | 2.37.2-4ubuntu3                         |
| zip                       | 3.0-12build2                            |
| zlib1g                    | 1:1.2.11.dfsg-2ubuntu9.2                |

### R packages

| package    | version  |
|:-----------|:---------|
| docopt     | 0.7.1    |
| littler    | 0.3.18   |
| base       | 4.3.2    |
| boot       | 1.3-28.1 |
| class      | 7.3-22   |
| cluster    | 2.1.4    |
| codetools  | 0.2-19   |
| compiler   | 4.3.2    |
| datasets   | 4.3.2    |
| foreign    | 0.8-85   |
| graphics   | 4.3.2    |
| grDevices  | 4.3.2    |
| grid       | 4.3.2    |
| KernSmooth | 2.23-22  |
| lattice    | 0.21-9   |
| MASS       | 7.3-60   |
| Matrix     | 1.6-1.1  |
| methods    | 4.3.2    |
| mgcv       | 1.9-0    |
| nlme       | 3.1-163  |
| nnet       | 7.3-19   |
| parallel   | 4.3.2    |
| rpart      | 4.1.21   |
| spatial    | 7.3-17   |
| splines    | 4.3.2    |
| stats      | 4.3.2    |
| stats4     | 4.3.2    |
| survival   | 3.5-7    |
| tcltk      | 4.3.2    |
| tools      | 4.3.2    |
| utils      | 4.3.2    |
